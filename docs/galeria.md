# Galeria do HelpDesk 4.0

[Voltar ao portfólio](../README.md) · [Arquitetura e decisões técnicas](arquitetura.md) · [Comparação por perfil](acesso-por-perfil.md)

As capturas foram feitas no navegador após executar o HelpDesk na homologação SaaS local. A galeria geral reúne 33 imagens e a comparação por perfil inclui outras 10. Os chamados com o prefixo “Validação operacional” foram abertos e atendidos pela API da aplicação. Categorias, responsáveis, transições, notificações, anexos e exportações foram gravados no PostgreSQL. Os endereços das contas foram ocultados nas imagens.

O painel também contabiliza os registros do ensaio de carga já presentes no piloto. Seus indicadores descrevem aquele ambiente na hora da captura. A fatura foi gerada e confirmada no modo de simulação da homologação.

## Atendimento e compras

![Painel operacional com volume de chamados, indicadores de SLA e satisfação](../imagens/03-painel-kpis.png)

| Fluxo | Evidência |
| --- | --- |
| Filtrar e encaminhar | [Chamados da categoria Desenvolvimento](../imagens/10-categoria-desenvolvimento.png) |
| Resolver e fechar | [Chamado resolvido](../imagens/05-chamado-resolvido.png) · [Chamado fechado](../imagens/06-chamado-fechado.png) |
| Pausar o SLA | [Aguardando retorno do solicitante](../imagens/07-sla-em-pausa.png) |
| Revisar compras | [Fila pendente](../imagens/04-compras-pendentes.png) · [Compra entregue](../imagens/08-compra-entregue.png) · [Compra recusada](../imagens/09-compra-recusada.png) |
| Ver o histórico | [Anexo da validação](../imagens/11-anexo-validado.png) · [Trilha do chamado](../imagens/12-auditoria-do-chamado.png) |
| Exportar | [Relatório com CSV pronto para baixar](../imagens/13-relatorios-e-exportacao.png) |

## Configuração da empresa

![Equipes com responsáveis pela distribuição dos chamados](../imagens/20-configuracao-equipes.png)

| Configuração | Evidência |
| --- | --- |
| Perfil e segurança | [Perfil](../imagens/14-configuracao-perfil.png) · [Segurança da conta](../imagens/15-configuracao-seguranca.png) · [Privacidade](../imagens/16-configuracao-privacidade.png) |
| Organização do atendimento | [Calendário de SLA](../imagens/17-configuracao-sla.png) · [Portal e catálogo](../imagens/18-configuracao-catalogo.png) · [Convites](../imagens/19-configuracao-convites.png) |
| Compras e plano | [Alçadas](../imagens/21-configuracao-compras.png) · [Fatura em modo simulado](../imagens/22-configuracao-assinatura.png) |
| Comunicação | [Notificações](../imagens/23-configuracao-notificacoes.png) · [Resposta predefinida](../imagens/24-configuracao-respostas.png) · [Automação](../imagens/25-configuracao-automacao.png) |
| Rastreabilidade | [Auditoria administrativa](../imagens/26-configuracao-auditoria.png) |

## Experiência do solicitante

![Lista de chamados na sessão da pessoa que os abriu](../imagens/27-meus-chamados.png)

| Fluxo | Evidência |
| --- | --- |
| Acesso à conta | [Login](../imagens/01-login.png) · [Recuperação de senha](../imagens/02-recuperacao.png) |
| Autoatendimento | [Catálogo](../imagens/28-catalogo.png) · [Base de conhecimento](../imagens/29-base-de-conhecimento.png) |
| Acompanhar atualizações | [Central de notificações](../imagens/30-notificacoes.png) |
| Acessar pelo celular | [Portal](../imagens/31-portal-mobile.png) · [Minha conta](../imagens/32-conta-mobile.png) |

A prova abriu casos com duas contas de solicitante. A API confirmou que a segunda conta só listava seus registros e devolveu 404 ao consultar o detalhe, a conversa e o anexo do chamado de outra pessoa. O navegador também conferiu a tentativa de abrir o chamado por um link direto.

## Operação da plataforma

![Painel local de saúde da plataforma com API, Java e espera do banco](../imagens/33-saude-da-plataforma.png)

O diagnóstico agrega as métricas reais da API compartilhada. O acesso de leitura é independente da administração das empresas.
