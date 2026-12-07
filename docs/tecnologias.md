# Tecnologias e por que foram escolhidas

[Voltar ao README](../README.md) · [Ver o desenho da arquitetura](arquitetura.md)

## Backend e dados

| Tecnologia | Onde entra e por que foi escolhida |
| --- | --- |
| Java 25, Spring Boot 4.1 e Spring MVC | A API Java concentra as regras de chamados, compras e SLA. O Spring reúne HTTP, configuração, transações e validação de entradas no mesmo processo. |
| Spring Modulith e ArchUnit | Verificam as fronteiras entre módulos como chamados, identidade e compras. O monólito modular permite implantar uma única API e manter transações que abrangem etapas do atendimento. |
| Spring Data JPA, Hibernate, JDBC e HikariCP | O JPA mapeia entidades e acompanha alterações nas transações. JDBC e SQL explícito dão controle sobre consultas de painel, relatórios e exportação. O HikariCP limita e reutiliza conexões de cada empresa. |
| PostgreSQL 17 | Sustenta relacionamentos, índices, transações e concorrência nas filas. Um banco por empresa permite restaurar ou mover os dados de um cliente separadamente. Persistir e-mails, automações e exportações no mesmo banco reduz dependências de implantação e permite retomar trabalhos após interrupções. |
| Flyway | Versiona as migrações e aplica a mesma sequência de mudanças ao banco de cada empresa. |
| ShedLock | Coordena tarefas agendadas, como verificações de SLA, quando há mais de uma instância da API. |
| Spring Security, OAuth2 Resource Server, JWT e TOTP | Validam identidade, sessão e segundo fator. A API verifica o papel e o acesso ao chamado antes de retornar dados, registrar uma decisão ou liberar um anexo. |
| Springdoc, OpenAPI e Swagger UI | Geram e permitem conferir o contrato HTTP da API. O acesso à documentação segue o ambiente de implantação. |

## Portal

| Tecnologia | Onde entra e por que foi escolhida |
| --- | --- |
| React 18, TypeScript e React Router | Organizam as telas e rotas de cada perfil. A tipagem torna explícitos os dados usados pela interface, como estados de chamado, compras e métricas. |
| TanStack Query | Controla cache, carregamento, novas consultas e atualização dos dados depois de operações como responder um chamado ou decidir uma compra. |
| React Hook Form e Zod | Validam os formulários do portal e exibem erros perto dos campos. A API também valida as entradas com Bean Validation. |
| Vite, Tailwind CSS, Radix UI e Lucide | O Vite compila o portal. Tailwind define estilos e pontos de quebra para diferentes telas. Radix fornece componentes como abas e diálogos. Lucide mantém os ícones consistentes. |
| SVG no React, date-fns e QRCode | Os gráficos do painel são renderizados no próprio portal. date-fns ajuda a exibir datas e prazos. QRCode monta o código visual para cadastrar o aplicativo autenticador. |
| hCaptcha | Pode ser ativado na autenticação para reduzir tentativas automatizadas. A verificação do desafio é feita pelo backend. |

## Implantação, integrações e operação

| Tecnologia | Onde entra e por que foi escolhida |
| --- | --- |
| Docker, Docker Compose e Nginx | Os contêineres tornam o ambiente reproduzível. O Nginx serve o portal, termina HTTPS e encaminha a API conforme o domínio da empresa. |
| Redis, via Spring Data Redis | Permite que várias instâncias da API compartilhem os contadores do limite de requisições. A homologação local também pode usar o limitador em memória. |
| Armazenamento local, AWS SDK S3 e MinIO | Arquivos locais atendem a uma instalação individual. O adaptador S3 permite compartilhar anexos e separar os objetos por empresa. O Compose de desenvolvimento inclui MinIO, e a compatibilidade S3 foi exercitada também com RustFS. |
| ClamAV | Examina anexos e avatares antes de armazená-los quando a verificação está ativa. |
| Spring Mail, SMTP e Mailpit | O processador lê a fila persistida e entrega e-mails via SMTP. O Mailpit captura mensagens na homologação para validar convites, recuperação de senha e notificações. |
| Stripe | O adaptador usa a API do provedor para checkout e recorrência. O backend verifica os eventos recebidos por webhook. A galeria mostra a cobrança no modo simulado da homologação. |
| Actuator, Micrometer, Prometheus e Alertmanager | Actuator disponibiliza o diagnóstico de saúde. Micrometer instrumenta a aplicação, e Prometheus coleta os indicadores de API, latência e conexões. Alertmanager encaminha alertas quando um destino é configurado. |
| OpenTelemetry e OTLP | Permitem enviar rastros amostrados para um coletor privado quando o rastreamento é habilitado. |
| Node.js, PowerShell, `pg_dump` e `pg_restore` | Automatizam tarefas como publicar o portal, verificar o isolamento e restaurar um banco de empresa a partir de sua cópia. A validação confere os registros e os anexos restaurados. |

## Build, testes e entrega

| Tecnologia | Onde entra e por que foi escolhida |
| --- | --- |
| Maven Wrapper, npm, TypeScript e ESLint | Padronizam o build, instalam dependências e verificam tipos e regras de código. |
| JUnit, Spring Test, MockMvc, H2 e Testcontainers | Cobrem regras de domínio e endpoints. H2 executa testes com um banco em memória. Testcontainers executa PostgreSQL para provar migrações, SQL, índices e concorrência no banco usado pela aplicação. |
| JaCoCo, Vitest e Testing Library | JaCoCo mede a cobertura Java. Vitest roda os testes do portal, e Testing Library verifica a interação com os componentes. |
| Playwright e Chromium | Exercitam o sistema pelo navegador, incluindo login, compras, relatórios e o bloqueio de acesso a chamados de outra conta. |
| GitHub Actions | Executa verificações de frontend e backend, os testes de isolamento e os cenários de navegador. O pipeline guarda artefatos da compilação para as etapas seguintes. |
