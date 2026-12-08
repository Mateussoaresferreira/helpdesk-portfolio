# Segurança, privacidade e desempenho

[Arquitetura](arquitetura.md) · [Portfólio do HelpDesk](../README.md) · [Resultados agregados em JSON](evidencias-homologacao.json)

## Isolamento por empresa

1. O Nginx associa o domínio HTTPS cadastrado à empresa. A informação de roteamento que chega à API vem dessa associação.
2. Antes da autenticação, o Spring seleciona o contexto da empresa. O catálogo aponta para seu banco PostgreSQL, com credencial de execução e pool de conexões próprios. As migrações Flyway usam uma credencial separada.
3. A sessão é validada no contexto selecionado. A renovação usa um cookie restrito ao host, com `Secure`, `HttpOnly` e `SameSite=Strict`. As operações do navegador que alteram a sessão usam proteção CSRF. A conta também pode usar MFA TOTP, conforme a política do ambiente.
4. Dentro da empresa, o solicitante acessa seus próprios chamados. A API verifica a autorização também no detalhe, nos comentários e no download de anexos. Chamados de RH e Segurança da Informação têm restrições adicionais por equipe. O armazenamento separa os objetos por empresa.

O reteste em 7 de dezembro de 2026 conferiu **seis domínios HTTPS**. Tokens de outra empresa receberam HTTP 401. A checagem confirmou a separação dos cookies por domínio e o bloqueio das rotas de diagnóstico no portal. Na prova por perfil, a conta solicitante recebeu HTTP 404 ao abrir o chamado ou baixar o anexo de outra pessoa. [Ver a prova por perfil](acesso-por-perfil.md)

Cada empresa tem banco, credencial e pool próprios. No ambiente de homologação, esses bancos compartilham uma instância PostgreSQL e, portanto, os recursos de CPU, memória e disco.

O ambiente pode compartilhar limites de requisições entre réplicas por Redis. Com a verificação de anexos ativa, o ClamAV examina o conteúdo antes da gravação. A trilha de auditoria usa identificadores de correlação, e os registros novos omitem credenciais, conteúdo de requisição e parâmetros da URL.

## Privacidade e LGPD

| Recurso | Como funciona |
| --- | --- |
| Aviso de privacidade por empresa | A administração publica uma versão com data de vigência, contatos do controlador e encarregado, retenção de chamados e informações de compartilhamento. As versões anteriores ficam registradas. |
| Cópia dos próprios dados | Em **Minha conta → Privacidade**, o titular pode baixar uma cópia em JSON. A saída exclui senhas, hashes de senha, tokens e segredos de MFA. A leitura sensível entra na auditoria. |
| Solicitações do titular | A interface recebe pedidos como acesso detalhado, correção, exclusão, anonimização e portabilidade. O titular acompanha seus pedidos. A equipe autorizada registra o responsável, o andamento e a resposta. Pedidos de exclusão e anonimização passam por análise. |
| Incidentes e retenção | A equipe autorizada registra risco, medidas adotadas, comunicações e encerramento. A retenção é configurável e as rotinas preservam pedidos em andamento. |

Na regressão de 7 de dezembro, **os cinco testes de privacidade passaram**. Eles cobrem a publicação e as versões do aviso, as permissões de gestores, a cópia sem credenciais, a separação das solicitações por titular e o registro de incidentes. A implantação define as bases legais, os prazos operacionais e os responsáveis pelo atendimento. [Tela de privacidade do HelpDesk](../imagens/16-configuracao-privacidade.png) · [Direitos dos titulares segundo a ANPD](https://www.gov.br/anpd/pt-br/assuntos/titular-de-dados-1/direito-dos-titulares)

## Índices e consultas do PostgreSQL

| Consulta | Índice e motivo |
| --- | --- |
| Fila geral e fila do solicitante | **Flyway V29 e V30.** Índices pela última atualização e pelo ID de desempate. O índice da fila do solicitante começa pelo ID do titular, para filtrar e ordenar na mesma consulta. |
| Fila de SLA e escalonamento automático | **V31 e V43.** A fila usa vencimento e ID. O índice parcial de escalonamento considera chamados ativos, com escalonamento previsto, ainda não escalonados e sem pausa de SLA. |
| Comentários e histórico | **V32 e V33.** Índices por chamado, data e ID permitem buscar a página a partir da última posição, inclusive quando vários registros têm o mesmo horário. |
| Busca por texto | **V13 e V38.** Índices GIN com `pg_trgm` apoiam a busca parcial no título e na descrição do chamado e nos campos dos artigos da base de conhecimento. |
| Indicadores de SLA e resolução | **V47 e V48.** Índices apoiam as consultas por período. O histórico preserva a data e o prazo de cada resolução quando o chamado é reaberto. |
| Exportação | **V52.** Data de abertura e número do chamado ordenam os lotes. O cursor é gravado junto com cada parte do arquivo para que o processamento possa retomar do último lote concluído. |

A conferência no catálogo do PostgreSQL encontrou **13 índices prontos e válidos em cada um dos seis bancos**. A navegação das filas usa cursor. A contagem exata é solicitada à parte quando a interface precisa apresentar o total.

### Medição SQL com 200 mil chamados

Em 7 de dezembro de 2026, o ensaio `validar-planos-fila-postgresql.mjs` usou uma tabela temporária, massa sintética e `EXPLAIN (ANALYZE, BUFFERS)`. Os tempos são as medianas de cinco execuções por consulta e etapa. Os blocos são os blocos locais acessados na execução da mediana.

| Consulta | Antes | Depois | Blocos antes → depois |
| --- | ---: | ---: | ---: |
| Primeira página da fila geral | 43,432 ms | **0,139 ms** | 10.000 → 23 |
| Primeira página da fila do solicitante | 2,349 ms | **0,176 ms** | 2.007 → 24 |
| Primeira página da fila de SLA | 0,214 ms | 0,206 ms | 45 → 45 |
| Contagem exata da fila de SLA | 55,486 ms | 55,120 ms | 10.000 → 10.000 |

O ensaio já tinha um índice equivalente para a ordenação da fila de SLA. A contagem continuou a percorrer 10 mil blocos. Esses tempos medem somente a execução SQL. As latências HTTP abaixo também incluem autenticação, espera por conexão e processamento da resposta.

## Resultados de carga HTTP

As rodadas usaram a API de homologação local com chamados sintéticos e operações simultâneas de leitura, abertura, resposta, anexos e relatórios. O p95 foi calculado por operação e representa o tempo até o qual 95% das medições ficaram.

### Efeito do pool em uma empresa de carga

Em 6 de dezembro de 2026, cada rodada de 180 segundos usou 12 atendentes adicionais. Três também consultaram o painel ou os relatórios. A empresa de carga tinha cerca de 51 mil chamados.

| Medida | 3 conexões por empresa | 4 conexões por empresa |
| --- | ---: | ---: |
| Requisições medidas | 15.627 | 18.570 |
| Fila geral, p95 | 309 ms | 133 ms |
| Painel da conta mestre, p95 | 560 ms | 202 ms |
| Relatório de mil chamados, p95 | 1.051 ms | 696 ms |
| Abertura de chamado, p95 | 752 ms | 351 ms |
| Upload de anexo, p95 | 1.202 ms | 374 ms |
| Amostras com espera no pool | 129 de 166 | 45 de 169 |
| HTTP 503 de relatórios | 3 | 2 |

### Carga simultânea em seis empresas

Em 7 de dezembro de 2026, as rodadas combinaram atendimento, painel, relatórios síncronos e geração de arquivos em segundo plano. O limite de admissão das consultas analíticas preserva conexões para atendimento. O portal pode repetir uma leitura após o intervalo indicado pelo servidor.

| Cenário | Duração | Requisições medidas | HTTP 503 de relatórios | HTTP 503 do painel |
| --- | ---: | ---: | ---: | ---: |
| Versão anterior com 4 conexões por empresa | 180 s | 19.732 | 4 | 2 |
| Versão ajustada com 4 conexões por empresa | 180 s | 19.694 | 3 | 1 |
| Versão ajustada com 5 conexões por empresa | 180 s | 19.556 | 2 | 6 |
| Confirmação com 4 conexões por empresa | 120 s | 12.368 | 5 | 0 |

Na confirmação, os cinco HTTP 503 ocorreram em relatórios síncronos ao atingir o prazo de admissão. A API devolveu `Retry-After`. Fila, painel, SLA, abertura, resposta e anexos concluíram suas requisições. As duas maiores exportações em segundo plano geraram **52.665 chamados por arquivo**, cada uma em cerca de 166 s.

Em outra rodada, quatro portais concluíram **17.521 requisições em 180 s** enquanto duas exportações de **51.935 chamados** eram geradas. Houve quatro HTTP 503 controlados em relatórios síncronos. Em um ensaio separado de retomada, o reinício ocorreu após a gravação de 2.000 linhas e o arquivo final reuniu **52.747 chamados**, sem identificadores duplicados.

### Ajuste no resumo de relatórios

Uma prova controlada reteve temporariamente a vaga analítica da empresa e fez **12 pedidos idênticos** de resumo em paralelo. Antes do ajuste, quatro passaram e oito receberam HTTP 503 por fila cheia. Com o compartilhamento do cálculo em andamento para a mesma conta de administrador, empresa e período, **os 12 passaram**, com 11 pedidos atendidos pelo mesmo cálculo. A fila de SLA respondeu HTTP 200 nas duas versões. As consultas detalhadas com bloqueio prolongado continuam protegidas pelo HTTP 503 com `Retry-After`.

### Picos de leitura em taxa fixa

A prova de 7 de dezembro de 2026 usou os seis portais via HTTPS. O gerador programou etapas de dez segundos com fila, SLA, painel e resumo de relatórios. A API, o PostgreSQL e o gerador rodaram na mesma máquina, com dois núcleos físicos e quatro conexões por empresa. O gerador registrou as solicitações que deixou de enviar ao chegar ao seu limite de 96 requisições simultâneas. O p95 utiliza as respostas HTTP 200. [Modelo de teste por taxa de chegada](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/)

A consulta de autorização passou a validar sessão, revogação e MFA em uma única leitura sem transação explícita. O teste no SaaS confirmou que um JWT emitido antes do logout passou a receber HTTP 401 após o encerramento da sessão.

| Taxa programada | Enviadas antes → depois | p95 antes → depois | HTTP 503 depois |
| --- | ---: | ---: | ---: |
| 60 req/s | 600 → 600 | 256 ms → 133 ms | 0 |
| 120 req/s | 1.057 → 1.200 | 1.693 ms → 355 ms | 0 |
| 168 req/s | 1.443 → 1.066 | 1.170 ms → 2.135 ms | 3 |


A tabela compara os retestes com a aplicação já exercitada. A 120 req/s, as 1.200 solicitações foram enviadas e concluídas. A 168 req/s, o gerador deixou de enviar 614 e a espera chegou a 15 requisições no mesmo pool. As quatro rodadas, incluindo as iniciais, estão no JSON de evidências. O teste mede picos curtos de leitura na homologação.

Os resultados descrevem esses cenários e essa infraestrutura de homologação. Os agregados incluem os p95 e p99, o tamanho do pool, a espera por conexões e os tempos das exportações. [Consultar os dados das rodadas](evidencias-homologacao.json)
