# Galeria do HelpDesk 4.0

[Voltar ao portfólio](../README.md) · [Arquitetura e decisões técnicas](arquitetura.md)

Capturas da aplicação em execução no Chrome. Preparei um ambiente descartável com PostgreSQL, API Java e a interface compilada. Configurei um portal fictício e cadastrei usuários, chamados, pedidos e artigos de demonstração. Em seguida, naveguei com sessões separadas para gestor, atendente e solicitante. Os números das telas vêm dessa base sintética.

## Atendimento e indicadores

![Painel de atendimento e indicadores de SLA por período](../imagens/04-painel-operacional.png)

<details>
<summary>Ver o painel completo, a fila e o detalhe de um chamado</summary>

**Painel completo**
![Indicadores, distribuição por categoria e histórico do painel](../imagens/05-painel-indicadores-completos.png)

**Fila de chamados**
![Chamados com filtros, prioridade e situação](../imagens/06-fila-de-chamados.png)

**Fila de SLA**
![Fila com prazos de primeira resposta e resolução](../imagens/07-fila-de-sla.png)

**Conversa do chamado**
![Detalhe com conversa, responsável e dados do SLA](../imagens/08-detalhe-e-conversa.png)

**Anexos e histórico**
![Arquivos vinculados ao chamado](../imagens/09-anexos.png)
![Histórico de interações do chamado](../imagens/10-historico.png)

**Visão do atendente em tema escuro**
![Painel da equipe de atendimento](../imagens/24-painel-do-atendente.png)

</details>

## Compras e aprovações

<details open>
<summary>Ver alçadas, decisão, pedido e entrega</summary>

![Solicitação de compra aguardando aprovação](../imagens/11-aprovacao-de-compra.png)
![Compra aprovada com registro do pedido e da entrega](../imagens/12-pedido-e-entrega.png)
![Configuração de faixas e aprovadores de compras](../imagens/17-alcadas-de-compra.png)

</details>

## Autoatendimento

<details>
<summary>Ver a experiência do solicitante</summary>

**Início, abertura e acompanhamento**
![Portal inicial do solicitante com atalhos de atendimento](../imagens/25-inicio-do-solicitante.png)
![Formulário para abrir um chamado](../imagens/26-abertura-de-chamado.png)
![Meus chamados com os pedidos do solicitante](../imagens/27-meus-chamados.png)

**Catálogo e conhecimento**
![Catálogo de serviços com formulários da empresa](../imagens/28-catalogo-de-servicos.png)
![Formulário específico de solicitação de acesso](../imagens/41-formulario-de-servico.png)
![Base de conhecimento com busca e artigos](../imagens/29-base-de-conhecimento.png)
![Artigo publicado de exemplo na base](../imagens/30-artigo-da-base.png)

**Notificações**
![Central de notificações do solicitante com filtros](../imagens/31-central-de-notificacoes.png)

</details>

## Relatórios e exportações

<details>
<summary>Ver indicadores, exportações e operações em lote</summary>

![Relatório por período com exportação pronta para baixar](../imagens/13-relatorios-e-exportacao.png)
![Operações administrativas em lote](../imagens/14-operacoes-em-lote.png)

</details>

## Administração da empresa

<details>
<summary>Ver equipes, SLA, personalização, assinatura e auditoria</summary>

![Cadastro e gerenciamento de equipes de atendimento](../imagens/15-equipes-e-distribuicao.png)
![Configuração de horário de atendimento e prazos](../imagens/16-calendarizacao-do-sla.png)
![Personalização do portal e configuração de catálogo](../imagens/18-configuracao-do-portal.png)
![Plano, consumo e cotas em modo simulado](../imagens/19-assinatura-simulada.png)
![Regra de automação para avisar sobre chamado urgente](../imagens/20-automacoes.png)
![Preferências de notificações por evento](../imagens/36-modelos-de-notificacao.png)
![Respostas predefinidas para o atendimento](../imagens/37-respostas-predefinidas.png)
![Auditoria administrativa](../imagens/21-auditoria.png)
![Gerenciamento de usuários e seus perfis](../imagens/22-usuarios.png)
![Categorias de atendimento e seus estados](../imagens/23-categorias.png)
![Diagnóstico local e indicadores da aplicação](../imagens/39-saude-do-sistema.png)

</details>

## Acesso, conta e privacidade

<details>
<summary>Ver login, cadastro, segurança e direitos do titular</summary>

![Tela de login do HelpDesk](../imagens/01-acesso.png)
![Formulário de cadastro](../imagens/02-cadastro.png)
![Aviso público de privacidade](../imagens/03-aviso-de-privacidade.png)
![Segurança da conta e configuração de autenticação em duas etapas](../imagens/32-seguranca-da-conta.png)
![Perfil pessoal do solicitante](../imagens/40-perfil-do-solicitante.png)
![Página do titular para copiar dados ou registrar um pedido](../imagens/33-direitos-de-privacidade.png)
![Fila de privacidade para a equipe responsável](../imagens/38-atendimento-de-privacidade.png)

</details>

## Interface no celular

<details>
<summary>Ver o portal e o menu em uma tela de 390 pixels</summary>

![Início do solicitante em celular](../imagens/34-portal-no-celular.png)
![Menu móvel do solicitante](../imagens/35-menu-no-celular.png)

</details>
