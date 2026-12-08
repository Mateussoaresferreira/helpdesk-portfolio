# HelpDesk 4.0

**SaaS de atendimento interno com Java, Spring Boot e PostgreSQL.**

O HelpDesk reúne chamados de TI, Desenvolvimento, RH, Segurança da Informação, Marketing e Compras. Cada empresa pode configurar o portal, as equipes e os prazos de atendimento. O solicitante acompanha o pedido, e o gestor vê a fila e os indicadores da operação.

Este portfólio reúne a documentação, as telas do sistema e os resultados dos testes. O código da aplicação fica em um repositório separado.

**Telas** · [Atendimento e compras](docs/galeria.md#atendimento-e-compras) · [Configuração da empresa](docs/galeria.md#configuração-da-empresa) · [Portal do solicitante](docs/galeria.md#experiência-do-solicitante) · [Saúde do SaaS](docs/galeria.md#operação-da-plataforma)

**Perfis** · [Solicitante](docs/acesso-por-perfil.md#solicitante) · [Compras](docs/acesso-por-perfil.md#compras) · [Administrador](docs/acesso-por-perfil.md#administrador-do-piloto)

[Galeria completa](docs/galeria.md) · [Comparação por perfil](docs/acesso-por-perfil.md) · [Arquitetura e decisões técnicas](docs/arquitetura.md) · [Tecnologias e por que foram escolhidas](docs/tecnologias.md) · [Segurança, LGPD e testes de carga](docs/seguranca-e-desempenho.md) · [LinkedIn](https://www.linkedin.com/in/mateus-soares-0a85a8224/)

[![Painel operacional com volume de chamados, evolução diária e indicadores de SLA](imagens/03-painel-kpis.png)](docs/galeria.md#atendimento-e-compras)

## O que o sistema faz

| Fluxo | Como funciona |
| --- | --- |
| Atendimento | O chamado é direcionado pela categoria e distribuído à equipe. O prazo de SLA acompanha a primeira resposta e a resolução, com pausa ao aguardar o solicitante e escalonamento para um membro elegível da equipe. |
| Compras | A categoria e o valor definem a alçada. O aprovador decide, a equipe responsável registra o pedido e a entrega, e o solicitante acompanha cada etapa. |
| Autoatendimento | O portal oferece catálogo de serviços, formulários, artigos publicados e histórico de notificações. |
| Gestão | O painel acompanha volume, prazos, categorias e satisfação. Exportações CSV e JSON rodam em segundo plano. |
| Administração | Configuração por empresa, gestão de equipes, automações e trilha de auditoria. Cada solicitante consulta seus chamados no SaaS. Os chamados confidenciais têm regras adicionais de acesso por equipe. |

## Uma compra do pedido à entrega

1. O solicitante abre o pedido e acompanha a aprovação na própria conta. [Ver como o solicitante acompanha](docs/acesso-por-perfil.md#solicitante)
2. A equipe de Compras recebe a requisição. A categoria e o valor determinam quem pode aprová-la. [Ver a decisão e o registro da entrega](docs/acesso-por-perfil.md#compras)
3. O administrador consulta os relatórios e configura as alçadas usadas pelo sistema. [Ver a configuração do administrador](docs/acesso-por-perfil.md#administrador-do-piloto)

## Decisões de arquitetura

- **Monólito modular com arquitetura hexagonal.** Os casos de uso definem os contratos, e os adaptadores conectam HTTP, persistência e serviços externos. [Ver exemplos de hexagonal, DDD, SOLID e padrões de projeto](docs/arquitetura.md#arquitetura-hexagonal)
- **Banco PostgreSQL por empresa.** A API compartilhada resolve a empresa pelo domínio e usa credenciais e limites de conexão próprios. O piloto local usou uma instância PostgreSQL compartilhada.
- **Filas persistidas no PostgreSQL.** E-mails e exportações são processados em segundo plano. Os trabalhadores de exportação usam `FOR UPDATE SKIP LOCKED` para pular trabalhos já bloqueados por outro trabalhador. Cada lote grava o avanço junto com os dados do arquivo, permitindo retomar após um reinício. [Ver as decisões de dados e capacidade](docs/arquitetura.md#dados-e-capacidade)

## Evidências de homologação local

**Teste desde a partida da API.** Seis empresas geraram **42.333 requisições em seis minutos**, incluindo **1.303 relatórios síncronos**, 285 aberturas de chamados e 270 envios de anexos. O ensaio registrou **zero timeout de conexão e zero HTTP 5xx**. As sete exportações foram conferidas, com **54.286 chamados** em cada um dos dois maiores arquivos.

A API valida as conexões de cada empresa antes de liberar o portal. Painel e relatórios usam uma fila limitada. Os trabalhadores de exportação pausam entre lotes quando o atendimento precisa das conexões. [Ver as rodadas anteriores, os índices e os testes de isolamento](docs/seguranca-e-desempenho.md)

| Ensaio | Resultado |
| --- | --- |
| Regressão automatizada | 146 testes de backend e 43 de frontend aprovados em homologação. |
| Operação funcional em homologação | Encaminhamento em 10 categorias e 6 equipes, resolução, fechamento, três resultados de compra, anexo, exportação CSV e autorização por perfil conferidos. |
| Acesso por perfil | Quatro sessões no Chrome, com bloqueio de acesso cruzado na busca, nos detalhes, nos comentários e no download de anexos. |
| Exportação interrompida | Reinício após gravar 2.000 linhas e retomada até **52.747 chamados**, sem identificadores duplicados. |
| Recuperação a partir de uma cópia protegida | Seis portais, **77.024 chamados** e **3.744 arquivos** restaurados em um ensaio local com armazenamento compatível com S3. |

**Stack** · Java 25 · Spring Boot 4.1 · Spring Modulith · PostgreSQL 17 · Flyway · React · TypeScript · Docker · JUnit · Testcontainers · Playwright.

As capturas e os ensaios vêm da homologação local. O painel inclui a massa de teste de carga, e a cobrança da demonstração usa o modo simulado.
