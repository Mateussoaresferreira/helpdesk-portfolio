# HelpDesk 4.0

**SaaS de atendimento interno com Java, Spring Boot e PostgreSQL.**

O HelpDesk reúne chamados de TI, Desenvolvimento, RH, Segurança da Informação, Marketing e Compras. Cada empresa pode configurar o portal, as equipes e os prazos de atendimento. O solicitante acompanha o pedido, e o gestor vê a fila e os indicadores da operação.

**Telas** · [Atendimento e compras](docs/galeria.md#atendimento-e-compras) · [Configuração da empresa](docs/galeria.md#configuração-da-empresa) · [Portal do solicitante](docs/galeria.md#experiência-do-solicitante) · [Saúde do SaaS](docs/galeria.md#operação-da-plataforma)

**Perfis** · [Solicitante](docs/acesso-por-perfil.md#solicitante) · [Compras](docs/acesso-por-perfil.md#compras) · [Administrador](docs/acesso-por-perfil.md#administrador-do-piloto)

[Galeria completa](docs/galeria.md) · [Comparação por perfil](docs/acesso-por-perfil.md) · [Arquitetura e decisões técnicas](docs/arquitetura.md) · [LinkedIn](https://www.linkedin.com/in/mateus-soares-0a85a8224/)

[![Painel operacional com volume de chamados, evolução diária e indicadores de SLA](imagens/03-painel-kpis.png)](docs/galeria.md#atendimento-e-compras)

## O que o sistema faz

| Fluxo | Como funciona |
| --- | --- |
| Atendimento | O chamado é direcionado pela categoria e distribuído à equipe. O prazo de SLA acompanha a primeira resposta e a resolução, com pausa ao aguardar o solicitante e escalonamento para um membro elegível da equipe. |
| Compras | A categoria e o valor definem a alçada. O aprovador decide, a equipe responsável registra o pedido e a entrega, e o solicitante acompanha cada etapa. |
| Autoatendimento | O portal oferece catálogo de serviços, formulários, artigos publicados e histórico de notificações. |
| Gestão | O painel acompanha volume, prazos, categorias e satisfação. Exportações CSV e JSON rodam em segundo plano. |
| Administração | Configuração por empresa, gestão de equipes, automações e trilha de auditoria. Cada solicitante consulta seus chamados no SaaS. Os chamados confidenciais têm regras adicionais de acesso por equipe. |

## Decisões de arquitetura

- **Monólito modular com portas e adaptadores.** Os casos de uso de chamados definem os contratos de persistência. Spring, JPA, PostgreSQL, SMTP e armazenamento entram nas bordas. Spring Modulith e ArchUnit verificam limites entre módulos.
- **Banco PostgreSQL por empresa.** A API compartilhada resolve a empresa pelo domínio e usa credenciais e limites de conexão próprios. O piloto local usou uma instância PostgreSQL compartilhada.
- **Processamento assíncrono retomável.** As exportações gravam cada parte e seu cursor em uma transação. O processamento continua após reiniciar a aplicação, e a autorização é conferida no download.

## Evidências de homologação local

| Ensaio | Resultado |
| --- | --- |
| Regressão automatizada | 145 testes de backend e 43 de frontend aprovados em homologação. |
| Operação funcional em homologação | Encaminhamento em 10 categorias e 6 equipes, resolução, fechamento, três resultados de compra, anexo, exportação CSV e autorização por perfil conferidos. |
| Acesso por perfil | Quatro sessões no Chrome, com bloqueio de acesso cruzado na busca, nos detalhes, nos comentários e no download de anexos. |
| Exportação interrompida | Reinício após gravar 2.000 linhas e retomada até **52.747 chamados**, sem identificadores duplicados. |
| Recuperação a partir de uma cópia protegida | Seis portais, **77.024 chamados** e **3.744 arquivos** restaurados em um ensaio local com armazenamento compatível com S3. |

**Stack** · Java 25 · Spring Boot 4.1 · Spring Modulith · PostgreSQL 17 · Flyway · React · TypeScript · Docker · JUnit · Testcontainers · Playwright.

Este repositório público reúne a apresentação, as capturas e as decisões técnicas do projeto. As capturas mostram operações executadas no HelpDesk de homologação e registradas pelo PostgreSQL. Os chamados de validação identificam o fluxo testado. Os indicadores do painel também incluem a massa de carga documentada na galeria.
