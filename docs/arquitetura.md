# Arquitetura e decisões técnicas

[Voltar ao portfólio](../README.md) · [Galeria do sistema](galeria.md) · [Tecnologias e por que foram escolhidas](tecnologias.md) · [Segurança, LGPD e desempenho](seguranca-e-desempenho.md)

[Hexagonal](#arquitetura-hexagonal) · [DDD](#ddd-no-domínio) · [SOLID](#solid-no-código) · [Padrões de projeto](#padrões-de-projeto)

## Componentes

```mermaid
flowchart LR
    Pessoa[Solicitante, atendente ou gestor] --> Web[Portal React e TypeScript]
    Web --> Entrada[Nginx e seleção de empresa pelo domínio]
    Entrada --> API[API Spring Boot com módulos de negócio]
    API --> Catalogo[(Catálogo de empresas)]
    API --> Dados[(Banco PostgreSQL de cada empresa)]
    API --> Anexos[Armazenamento local ou S3]
    API --> Jobs[Tarefas de SLA, automação e exportação]
    Jobs --> Dados
    Jobs --> SMTP[Transportador SMTP]
```

## Organização do backend

O backend é um monólito modular. Chamados, identidade, equipes, catálogo, conhecimento, notificações, privacidade e cobrança operam em módulos com responsabilidades distintas. O domínio de chamados concentra transições de estado, regras de compras e SLA. A aplicação coordena os casos de uso e os adaptadores traduzem as operações para persistência e integrações. Testes de arquitetura verificam as dependências entre as camadas.

## Arquitetura hexagonal

Na abertura de um chamado, `ControladorChamados` recebe o pedido HTTP e o converte em `ComandoAberturaChamado`. `ServicoCriacaoChamado` coordena o cálculo do SLA, a gravação do chamado e do histórico e a publicação de `ChamadoCriado`.

A aplicação define o contrato de persistência que usa. Este é o contrato de abertura no código do HelpDesk.

```java
public interface PersistenciaAberturaChamado {
    Chamado registrar(Chamado chamado);
    void registrarHistoricos(List<HistoricoChamado> historicos);
}
```

`PersistenciaJpaAberturaChamado` implementa essa porta. O adaptador usa JPA para gravar os registros e carregar o número gerado pelo banco. O caso de uso consegue testar prioridade, prazos e eventos com implementações de teste das portas. O mapeamento de `Chamado` fica em `META-INF/orm.xml`, junto das configurações de persistência.

## DDD no domínio

**Contextos e linguagem de negócio.** Chamados trata abertura, prazos e atendimento. Identidade trata contas e sessões. Cobrança trata assinatura e capacidade contratada. As regras são expressas com os termos do atendimento, como *solicitante*, *alçada*, *primeira resposta* e *escalonamento*.

**Agregado de chamado.** `Chamado` recebe comandos como `decidirCompra`, `registrarPedidoCompra` e `confirmarEntregaCompra`. O domínio protege a sequência aprovação, pedido e entrega, inclusive quando a operação é chamada diretamente pela API. Este trecho de `confirmarEntregaCompra` exige a existência do pedido.

```java
if (pedidoCompra == null) throw new ErroDeNegocio("PEDIDO_NAO_REGISTRADO", "Registre o pedido antes da entrega.");
```

**Políticas e valores.** `PoliticaAlcadasCompra` representa as faixas de valor e os aprovadores por categoria. `PoliticaPrazosChamado` calcula os três prazos a partir da prioridade e do calendário. `Chamado.atualizarEspera` pausa o SLA ao aguardar o solicitante e usa o calendário para retomar o tempo restante. Isso concentra as regras em pontos previsíveis para testar e evoluir. [Ver uma compra entregue](../imagens/perfis/08-compras-entrega-registrada.png) · [Ver um chamado com SLA pausado](../imagens/07-sla-em-pausa.png)

## SOLID no código

| Princípio | Exemplo real | Por que usamos |
| --- | --- | --- |
| **S · Responsabilidade única** | `ServicoDecisaoCompra` coordena a decisão e o registro da aprovação. `ServicoAcompanhamentoCompra` cuida do pedido e da entrega após a aprovação. | A regra de alçada e o acompanhamento logístico podem evoluir em pontos próprios. |
| **O · Aberto para extensão** | `InterceptadorLimiteRequisicoes` usa `ArmazenamentoLimiteRequisicoes`. A configuração pode selecionar a implementação em memória ou em Redis. | A seleção do armazenamento ocorre na configuração, preservando as regras do interceptador. |
| **L · Substituição de Liskov** | `ServicoAnexos` lê o conteúdo pela porta `ArmazenamentoObjetos`. Tanto `ArmazenamentoObjetosLocal` quanto `ArmazenamentoObjetosS3` carregam o conteúdo a partir da chave gravada pelo adaptador ativo. | A leitura do anexo usa o mesmo contrato nos dois ambientes, com a autorização aplicada pelo caso de uso. |
| **I · Segregação de interfaces** | `PersistenciaAberturaChamado` expõe somente o registro do chamado e de seu histórico. `PublicacaoChamadoCriado` expõe a publicação do evento da abertura. | O caso de uso recebe contratos com as operações de que precisa. |
| **D · Inversão de dependência** | `ServicoCriacaoChamado` recebe `PersistenciaAberturaChamado` pelo construtor. `PersistenciaJpaAberturaChamado` implementa o contrato definido pela aplicação. | A camada de aplicação define a dependência. Isso permite testar o fluxo de abertura sem iniciar JPA ou o banco. |

## Padrões de projeto

| Padrão | Onde aparece no HelpDesk | Por que usamos |
| --- | --- | --- |
| **Adapter** | `ArmazenamentoObjetosS3` converte as operações da porta de armazenamento em chamadas ao SDK S3. `TransportadorEmailSmtp` adapta a porta de envio para SMTP. | As integrações com armazenamento e e-mail ficam atrás dos contratos usados pela aplicação. |
| **Strategy** | `ArmazenamentoLimiteMemoria` e `ArmazenamentoLimiteRedis` implementam estratégias para manter os contadores de requisições. | A opção local é simples de operar. Com Redis, as réplicas compartilham os contadores. |
| **Observer** | Após a decisão de uma compra, `PublicadorSpringAlteracaoChamado` publica `DecisaoCompraRegistrada`. `OuvinteEventosChamado` reage ao evento e registra a notificação. | O fluxo de decisão publica um evento de negócio. A lógica de notificação fica no módulo que a executa. |
| **Repository** | `RepositorioAnexos` implementa `AnexosChamado` com Spring Data. | O caso de uso trabalha com os metadados dos anexos por uma porta, com consultas e persistência no adaptador. |
| **Transactional Outbox** | Na abertura ou na mudança de status, `GravadorCaixaSaidaAutomacao` registra o evento no PostgreSQL na transação da operação. `ProcessadorCaixaSaidaAutomacao` lê os pendentes e executa as regras em outra etapa. | O registro pendente sobrevive ao reinício e pode ser processado novamente. O teste de concorrência verifica que a mesma regra é executada uma vez quando o mesmo evento chega simultaneamente. |

Os estados de `StatusChamado` formam também uma **máquina de estados**. Por exemplo, um chamado resolvido pode ser fechado. A regra de transição fica no domínio, junto das demais invariantes do chamado.

## Fluxos do sistema

### Atendimento e SLA

1. A empresa é resolvida pelo domínio e a API autentica a conta no banco associado.
2. A abertura grava o chamado, calcula os prazos e aplica a regra de encaminhamento da categoria.
3. A equipe recebe a solicitação. Se houver atendentes elegíveis, o sistema atribui um responsável. Ao aguardar resposta do solicitante, a política pode pausar o relógio. A resposta pública retoma o prazo restante.
4. No escalonamento, o sistema tenta o responsável ativo e um substituto da equipe. As restrições de confidencialidade se aplicam também ao destinatário dos avisos.

### Compras e autorização

No modo SaaS, o solicitante acessa seus próprios chamados. A mesma autorização vale para o detalhe, a conversa e os anexos. O atendimento interno segue o escopo do perfil e as regras de confidencialidade por equipe.

A alçada identifica quem pode aprovar pelo setor e pelo valor estimado. O solicitante acompanha o andamento e recebe a decisão. Depois da aprovação, pedido e entrega são ações da equipe responsável ou da administração. O histórico registra a decisão e as mudanças do pedido.

### Dados e capacidade

| Decisão | Motivo |
| --- | --- |
| PostgreSQL por empresa | Isola os dados e facilita restaurar ou mover o banco de um cliente. Os limites de conexão reduzem a disputa entre empresas na API compartilhada. |
| Paginação por cursor nas filas principais | Carrega janelas pequenas usando a ordenação e os índices da consulta. |
| Exportação em segundo plano | Processa até 500 linhas por lote. Parte do arquivo, cursor e progresso são gravados na mesma transação. O download revalida o escopo de acesso. |
| SMTP separado do atendimento | A fila persistente guarda o estado e permite nova tentativa de entrega. A resposta ao chamado conclui sem esperar pelo servidor de e-mail. |

## Como foi validado

- `ArquiteturaModularTest` usa Spring Modulith para verificar dependências entre módulos. Com ArchUnit, verifica que domínio e aplicação evitam dependências diretas de JPA, JDBC e HTTP.
- `ServicoCriacaoChamadoTest` testa prioridade, prazos, histórico e publicação de evento pelas portas.
- `CalendarioAtendimentoTest` verifica a contagem de horas úteis e a retomada do prazo após a pausa.
- `ConcorrenciaAutomacaoIntegracaoTest` usa PostgreSQL para testar o processamento concorrente do mesmo evento.

No navegador, os fluxos dão a cada perfil sua própria sessão, cobrem atendimento e compras e conferem acesso a notificações e anexos. A homologação também validou exportações sob uso concorrente e recuperação a partir de cópias protegidas.

As medições foram feitas em homologação local. As capturas mostram o estado persistido após operações funcionais, e o painel agrega também os registros sintéticos do teste de carga. O diagnóstico da plataforma fica em um painel local separado, com acesso de leitura. A cobrança da galeria está no modo de homologação.
