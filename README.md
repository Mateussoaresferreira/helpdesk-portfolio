# HelpDesk Profissional

**Central de atendimento para conectar usuários, Infraestrutura e Desenvolvimento.**

![Java 25](https://img.shields.io/badge/Java-25-ED8B00?style=flat-square)
![Spring Boot 4.1](https://img.shields.io/badge/Spring_Boot-4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![React 18](https://img.shields.io/badge/React-18-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis 8](https://img.shields.io/badge/Redis-8-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Do registro da solicitação à resolução: chamados, equipes, prazos de atendimento, base de conhecimento e rastreabilidade em uma aplicação full stack.

> **Repositório de apresentação.** Aqui estão apenas a documentação e as capturas de tela. O código-fonte, as credenciais, o banco de dados e o histórico de desenvolvimento não são distribuídos neste repositório.

![Painel de atendimento do HelpDesk](./04-painel.png)

[Funcionalidades](#funcionalidades) · [Perfis de acesso](#perfis-de-acesso) · [Visão do usuário](#visão-do-usuário) · [Arquitetura](#arquitetura) · [Tecnologias](#tecnologias) · [Galeria do sistema](#galeria-do-sistema) · [Contato](#contato)

## O projeto

O HelpDesk organiza o atendimento interno em um único lugar. O usuário registra e acompanha suas solicitações; as equipes técnicas trabalham com filas, prioridades, responsáveis e histórico. A gestão acompanha a operação por indicadores, acordos de nível de serviço e registros de auditoria.

O frontend utiliza React e TypeScript. O backend é uma API Java com Spring Boot, organizada como **monólito modular**, com responsabilidades separadas por domínio. O objetivo é manter a organização do código e das regras sem exigir a operação de vários microsserviços para este contexto.

## Funcionalidades

| Área | Recursos |
| --- | --- |
| Atendimento | Abertura, classificação, pesquisa, filtros, atribuição e acompanhamento de chamados. |
| Equipes | Filas de Desenvolvimento e Infraestrutura, com roteamento por categoria. |
| Colaboração | Conversas, notas internas, anexos, histórico e identificação de possíveis duplicidades. |
| Gestão operacional | Prioridades, SLA, indicadores, relatórios, exportações e operações em lote. |
| Conhecimento | Criação, revisão, publicação e leitura de artigos, com avaliação de utilidade. |
| Administração | Usuários, categorias, parâmetros, respostas predefinidas e regras de automação. |
| Comunicação | Notificações na aplicação, modelos de mensagem e fila persistente de e-mails. |
| Conta e segurança | Autenticação, MFA TOTP, políticas de senha, controle e revogação de sessões. |
| Privacidade | Aviso público, exportação dos próprios dados, solicitações de direitos e registro de incidentes. |
| Operação técnica | Auditoria administrativa, diagnóstico da aplicação e métricas da JVM e da API. |

## Perfis de acesso

| Perfil | Chamados | Administração de usuários |
| --- | --- | --- |
| **Desenvolvedor** | Visão global, incluindo Desenvolvimento e Infraestrutura. | Gerencia Infraestrutura e Usuários. |
| **Infraestrutura** | Visão global para atendimento e colaboração entre equipes. | Gerencia Usuários. |
| **Usuário** | Acompanha somente os próprios chamados. | Sem acesso administrativo. |

A divisão das filas organiza o trabalho. As permissões são verificadas na API, não apenas pela presença ou ausência de menus no frontend.

## Visão do usuário

**Esta seção mostra exclusivamente o acesso do perfil `USUARIO`, sem os menus administrativos.** Na versão atual, Atendente não é um cargo separado: a antiga conta de demonstração de atendente também utiliza o perfil Usuário.

| Menu disponível | O que o usuário pode acessar |
| --- | --- |
| **Início** | Painel e indicadores dos próprios chamados. |
| **Chamados** | Listagem, pesquisa e filtros restritos às solicitações que criou. |
| **Meus chamados** | Acompanhamento dos próprios chamados. Não abre a fila de outras pessoas. |
| **Novo chamado** | Registro de uma solicitação, com categoria, prioridade, descrição e anexos. |
| **Base de conhecimento** | Pesquisa, leitura e avaliação dos artigos publicados. Sem criação ou edição de artigos. |
| **Minha conta** | Somente as abas pessoais **Perfil**, **Segurança** e **Privacidade**. |

Não aparecem os menus **Usuários**, **Categorias**, **Relatórios** ou **Saúde do sistema**. As filas internas de Desenvolvimento e Infraestrutura também não estão disponíveis para esse perfil.

Em **Minha conta**, o usuário pode cuidar do próprio perfil, senha, MFA, sessões e solicitações de privacidade. Não vê configurações gerais, SLA, modelos de notificação, respostas predefinidas, automações, auditoria ou gestão de incidentes.

Nos seus chamados, pode acompanhar a conversa pública e os anexos. **Notas internas e histórico administrativo não são exibidos.** As notificações do cabeçalho também pertencem à própria conta.

<details open>
<summary><strong>Início: painel e os seis menus do Usuário</strong></summary>

![Painel do perfil Usuário, com apenas seus seis menus permitidos](./33-visao-usuario.png)

</details>

<details>
<summary><strong>Chamados e Meus chamados: apenas solicitações próprias</strong></summary>

![Menu Chamados no perfil Usuário, sem acesso a chamados de terceiros](./44-usuario-chamados.png)
![Menu Meus chamados no perfil Usuário](./34-chamados-usuario.png)
![Conversa pública de um chamado próprio, sem notas internas ou histórico administrativo](./51-usuario-conversa.png)
![Anexos de um chamado próprio](./52-usuario-anexos.png)

</details>

<details>
<summary><strong>Novo chamado: abertura de solicitação pelo Usuário</strong></summary>

![Formulário de novo chamado com acesso de Usuário](./45-usuario-novo-chamado.png)

</details>

<details>
<summary><strong>Base de conhecimento: leitura, sem administração</strong></summary>

![Base de conhecimento do Usuário, sem botões de criação ou edição](./46-usuario-conhecimento.png)
![Leitura e avaliação de artigo com perfil Usuário](./47-usuario-artigo.png)

</details>

<details>
<summary><strong>Minha conta: Perfil, Segurança e Privacidade pessoais</strong></summary>

![Perfil pessoal do Usuário](./48-usuario-perfil.png)
![Segurança da própria conta, sem políticas administrativas](./49-usuario-seguranca.png)
![Solicitações e dados pessoais, sem atendimento de pedidos de terceiros](./50-usuario-privacidade.png)

</details>

<details>
<summary><strong>Notificações pessoais e menu mobile do Usuário</strong></summary>

![Notificações da própria conta](./54-usuario-notificacoes.png)
![Menu mobile com os seis itens permitidos ao Usuário](./53-usuario-menu-mobile.png)

</details>

## Arquitetura

```mermaid
flowchart TB
    pessoa[Usuário no navegador] --> web[React + TypeScript]
    web --> entrada[Nginx / API HTTP]
    entrada --> api[Java + Spring Boot\nMonólito modular]
    api --> banco[(PostgreSQL)]
    api --> redis[(Redis)]
    api --> objetos[Armazenamento S3 / MinIO]
    api --> antivirus[ClamAV]
    api --> email[Fila persistente + SMTP]
    api --> observabilidade[Actuator + Micrometer]
```

**Frontend:** organização por funcionalidades, componentes reutilizáveis, formulários validados e gerenciamento de dados remotos com TanStack Query.

**Backend:** módulos de identidade, chamados, catálogo, equipes, notificações, conhecimento, configurações, automação, auditoria e privacidade. Spring Modulith apoia a organização e a verificação dos limites entre módulos.

**Persistência e integrações:** PostgreSQL com migrações Flyway; Redis para controles compartilhados e cache; armazenamento compatível com S3; verificação de arquivos com ClamAV; entrega assíncrona de notificações e e-mails.

**Controles implementados:** autorização por perfil e recurso, validação das entradas, consultas parametrizadas via persistência, limitação de requisições, auditoria sem credenciais e políticas de sessão. Estes controles não equivalem a uma garantia de ausência de vulnerabilidades.

## Tecnologias

| Camada | Tecnologias presentes no projeto |
| --- | --- |
| Interface | React 18, TypeScript, Vite, React Router, Tailwind CSS, Radix UI e Lucide. |
| Dados e formulários | TanStack Query, React Hook Form e Zod. |
| API | Java 25, Spring Boot 4.1, Spring MVC, Bean Validation e Spring Modulith. |
| Segurança | Spring Security, OAuth2 Resource Server, JWT e autenticação TOTP. |
| Dados | Spring Data JPA, Hibernate, PostgreSQL 17, Flyway e Redis 8. |
| Arquivos e comunicação | AWS SDK para S3/MinIO, ClamAV, Spring Mail e Mailpit no ambiente local. |
| Observabilidade e contratos | Spring Boot Actuator, Micrometer e OpenAPI/Springdoc. |
| Testes | JUnit, Testcontainers, JaCoCo, Vitest, Testing Library e Playwright. |
| Ambiente | Docker Compose, Nginx, Maven e npm. |

## Galeria do sistema

Capturas reais do ambiente local de demonstração, realizadas em **9 de setembro de 2026**. Os registros e endereços com domínio `.local` pertencem à demonstração. Identificadores técnicos e endereços de rede foram ocultados nas telas sensíveis.

Os números, estados e prazos exibidos refletem a base de testes naquele momento. As imagens documentam a interface; não representam um ensaio de carga, certificação de segurança ou implantação pública do sistema.

Clique nas seções para expandir. Cada imagem pode ser aberta em tamanho original.

**Separação por perfil:** as telas exclusivas do Usuário estão na [seção acima](#visão-do-usuário). Na galeria abaixo, a seção de acesso é pública; as demais mostram a operação dos perfis internos de Desenvolvimento e Infraestrutura. Os controles administrativos dessas imagens não ficam disponíveis ao Usuário.

<details>
<summary><strong>01. Acesso, cadastro e aviso de privacidade</strong></summary>

### Acesso
![Tela de acesso com fundo de central de atendimento](./01-acesso.png)

### Cadastro
![Formulário de cadastro de usuário](./02-cadastro.png)

### Transparência sobre dados pessoais
![Aviso público de privacidade](./03-aviso-privacidade.png)

</details>

<details>
<summary><strong>02. Painel, chamados e filas de atendimento</strong></summary>

![Painel operacional](./04-painel.png)
![Central de chamados com pesquisa e filtros](./05-chamados.png)
![Meus chamados](./06-meus-chamados.png)
![Fila de Desenvolvimento](./07-fila-desenvolvimento.png)
![Fila de Infraestrutura](./08-fila-infraestrutura.png)
![Formulário de abertura de chamado](./09-novo-chamado.png)

</details>

<details>
<summary><strong>03. Conversas, anexos, histórico e notificações</strong></summary>

![Detalhes e conversa do chamado](./24-detalhe-chamado.png)
![Área de anexos do chamado](./25-anexos.png)
![Histórico do chamado](./26-historico.png)
![Central de notificações](./32-central-notificacoes.png)

</details>

<details>
<summary><strong>04. Base de conhecimento</strong></summary>

![Catálogo de artigos operacionais](./10-conhecimento.png)
![Leitura e avaliação de artigo](./27-artigo.png)
![Editor de novo artigo](./39-novo-artigo.png)

</details>

<details>
<summary><strong>05. Administração de usuários, categorias e perfil Infraestrutura</strong></summary>

![Diretório e gestão de usuários](./11-usuarios.png)
![Cadastro administrativo de usuário](./38-novo-usuario.png)
![Catálogo de categorias](./12-categorias.png)
![Formulário de categoria](./37-nova-categoria.png)
![Painel com perfil de Infraestrutura](./35-visao-infraestrutura.png)
![Fila de atendimento com perfil de Infraestrutura](./36-fila-perfil-infraestrutura.png)

</details>

<details>
<summary><strong>06. Relatórios e saúde do sistema</strong></summary>

![Relatórios e indicadores do atendimento](./13-relatorios.png)
![Operações em lote](./28-operacoes-lote.png)
![Diagnóstico da aplicação e métricas](./14-saude.png)
![Fila persistente de e-mails](./29-fila-emails.png)

</details>

<details>
<summary><strong>07. Perfil, segurança, privacidade e auditoria</strong></summary>

![Perfil e alteração de senha](./15-configuracoes-perfil.png)
![MFA e políticas de segurança](./16-configuracoes-seguranca.png)
![Gerenciamento de sessões com identificadores ocultados](./40-sessoes.png)
![Direitos e dados pessoais](./17-configuracoes-privacidade.png)
![Atendimento de solicitações de privacidade](./41-direitos.png)
![Registro e acompanhamento de incidentes](./42-incidentes.png)
![Auditoria administrativa com endereços de rede ocultados](./22-configuracoes-auditoria.png)

</details>

<details>
<summary><strong>08. SLA, mensagens e automações</strong></summary>

![Parâmetros gerais e acordos de nível de serviço](./18-configuracoes-geral-e-sla.png)
![Modelos e canais de notificação](./19-configuracoes-notificacoes.png)
![Biblioteca de respostas predefinidas](./20-configuracoes-respostas.png)
![Regras de automação](./21-configuracoes-automacao.png)

</details>

<details>
<summary><strong>09. Tema escuro e navegação mobile</strong></summary>

![Painel em tema escuro](./43-tema-escuro.png)

| Painel mobile | Menu mobile |
| --- | --- |
| ![Painel no celular](./30-mobile.png) | ![Menu no celular](./31-menu-mobile.png) |

</details>

## Sobre esta publicação

- Contém somente este README e as imagens da apresentação.
- Não inclui frontend, backend, arquivos de configuração, segredos, binários ou dados exportados.
- Não disponibiliza credenciais de acesso nem uma instância pública do HelpDesk.
- O código do projeto permanece fora deste repositório, assim como seu histórico de desenvolvimento.

## Contato

Desenvolvido por **Mateus Soares Ferreira**.

[Perfil no GitHub](https://github.com/Mateussoaresferreira)
