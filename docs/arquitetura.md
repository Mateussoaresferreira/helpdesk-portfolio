# Arquitetura e decisões técnicas

[Voltar ao portfólio](../README.md) · [Galeria do sistema](galeria.md) · [Tecnologias e por que foram escolhidas](tecnologias.md)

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

Os testes de backend incluem regras de domínio, arquitetura e integração com PostgreSQL. No navegador, os fluxos dão a cada perfil sua própria sessão, cobrem atendimento e compras e conferem acesso a notificações e anexos. A homologação também validou exportações sob uso concorrente e recuperação a partir de cópias protegidas.

As medições foram feitas em homologação local. As capturas mostram o estado persistido após operações funcionais, e o painel agrega também os registros sintéticos do teste de carga. O diagnóstico da plataforma fica em um painel local separado, com acesso de leitura. A cobrança da galeria está no modo de homologação.
