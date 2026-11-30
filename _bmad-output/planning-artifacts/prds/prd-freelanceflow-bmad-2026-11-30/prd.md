---
title: 'PRD — freelanceflow'
status: draft
created: '2026-11-30'
updated: '2026-11-30'
---

# PRD: freelanceflow — Fechamento de Cobrança
*Título provisório — confirmar.*

## 0. Propósito do Documento

Este PRD orienta as próximas etapas BMad (arquitetura, épicos e stories) para o freelanceflow, um Kanban para freelancers que já controla tempo e valor/hora por tarefa. Ele cobre um único tema: **fechar a cobrança** — levar as horas registradas até um valor que o freelancer envia ao cliente. Os termos seguem o Glossário (§3); suposições não confirmadas estão marcadas `[ASSUMPTION]` e indexadas em §9. Uma spec técnica anterior a este PRD existe em `_bmad-output/implementation-artifacts/spec-gerar-cobranca.md` (implementação pausada); este documento é a referência de produto e a spec deve ser revalidada contra ele.

## 1. Visão

O freelanceflow já sabe quanto tempo cada tarefa levou e quanto vale a hora de cada cliente — mas esse conhecimento para dentro do app. Na hora de cobrar, o freelancer ainda copia números à mão para mensagens, e-mails ou planilhas, com risco de errar valores e de esquecer de cobrar.

O fechamento de cobrança fecha esse ciclo: quando uma tarefa é concluída, o app monta a cobrança pronta — o que foi feito, quanto tempo levou, quanto custa — e entrega em um formato que o cliente entende, pelo canal que o freelancer já usa (WhatsApp, e-mail, PDF). Cobrar passa a ser um clique no fim do trabalho, não uma tarefa administrativa separada.

## 2. Usuário-Alvo

### 2.1 Jobs To Be Done
- **Funcional:** ao terminar uma tarefa, comunicar ao cliente o que foi entregue e quanto cobrar, sem recalcular nada.
- **Emocional:** sentir segurança de que o valor está certo e de que nenhuma hora trabalhada ficou sem cobrança.
- **Social:** parecer profissional para o cliente — resumo claro, consistente, no idioma dele.

### 2.2 Não-Usuários (v1)
- Agências ou equipes com vários freelancers no mesmo quadro. `[ASSUMPTION: uso individual, um navegador]`
- Quem precisa de nota fiscal ou fatura com valor fiscal.

### 2.3 Jornadas
- **UJ-1. Ana cobra uma tarefa assim que a entrega.** Ana, designer freelancer que atende 3–4 clientes por mês `[ASSUMPTION: persona ilustrativa]`, termina os wireframes da Acme Corp e arrasta o card para *Done*. No card aparece **Gerar cobrança**; ela clica e vê o resumo: tarefa, cliente, 2h30, R$ 85/h, total R$ 212,50. Toca em **WhatsApp**, o app abre a conversa com o texto pronto, e ela só escolhe o contato e envia. O card continua em *Done*. **Edge case:** a tarefa não tinha valor/hora nem cliente — o resumo mostra total zero com aviso, e Ana corrige a taxa no painel antes de enviar.
- **UJ-2. Ana avisa a entrega de um trabalho não faturável.** Ana conclui um ajuste combinado como cortesia (não faturável). Mesmo assim gera o resumo, que vem como "tarefa entregue", sem horas nem valores, e envia por e-mail para o cliente saber que está pronto.

## 3. Glossário

- **Tarefa** — card do quadro; pertence a uma Coluna e opcionalmente a um Cliente.
- **Coluna de concluídas** — Coluna cujo título é "Done", "Concluído" ou "Feito" (sem diferenciar maiúsculas). Um quadro pode ter zero ou mais.
- **Cliente** — para quem o trabalho é feito; tem nome e valor/hora padrão.
- **Valor/hora efetivo** — valor/hora da Tarefa, se definido; senão o do Cliente; senão zero.
- **Tempo registrado** — tempo acumulado da Tarefa, incluindo o timer em andamento.
- **Tarefa faturável** — Tarefa marcada como cobrável; só ela tem valores na Cobrança.
- **Cobrança** — resumo de uma Tarefa concluída preparado para o Cliente: dados da Tarefa e, se faturável, Tempo registrado, Valor/hora efetivo e total.
- **Resumo de entrega** — Cobrança de uma Tarefa não faturável: sem tempo nem valores.

## 4. Funcionalidades

### 4.1 Cobrança de Tarefa concluída

**Descrição:** Toda Tarefa em uma Coluna de concluídas oferece a ação **Gerar cobrança**, no card e no painel de detalhe. A ação abre a Cobrança na tela, e dela o freelancer escolhe como enviar. A Cobrança é calculada na hora, a partir dos dados atuais da Tarefa — não é salva nem numerada. Realiza UJ-1 e UJ-2.

#### FR-1: Disponibilidade da ação
O freelancer pode gerar a Cobrança de qualquer Tarefa que esteja em uma Coluna de concluídas. Realiza UJ-1.
- A ação aparece no card e no painel de detalhe apenas para Tarefas em Coluna de concluídas.
- Ao mover uma Tarefa para (ou de) uma Coluna de concluídas, a ação aparece (ou some) sem recarregar a página.
- Acionar a ação no card não abre o painel nem inicia arraste.

#### FR-2: Conteúdo da Cobrança
O freelancer vê, para uma Tarefa faturável: título, descrição (se houver), Cliente (ou "Sem cliente"), Tempo registrado, Valor/hora efetivo, total (Tempo registrado × Valor/hora efetivo) e data de emissão. Realiza UJ-1.
- Valor/hora efetivo zero exibe aviso de "sem valor/hora definido" e total zero.
- Tarefa não faturável gera Resumo de entrega (FR-3).

#### FR-3: Resumo de entrega
O freelancer pode gerar Cobrança de Tarefa não faturável, que mostra título, descrição, Cliente e data, sem Tempo registrado, valor/hora nem total. Realiza UJ-2.

#### FR-4: Idioma e moeda
A Cobrança usa o idioma atual da interface (pt ou en) em rótulos e texto, com moeda `R$` e formato `1.234,56` em pt, e `$` e formato `1,234.56` em en. Não há conversão de valores.

#### FR-5: Envio ao Cliente
O freelancer pode, a partir da Cobrança: copiar o texto formatado; abrir o WhatsApp com o texto; abrir o e-mail com assunto (título da Tarefa) e corpo preenchidos; usar o compartilhamento nativo do dispositivo, quando disponível; e imprimir ou salvar como PDF uma página contendo só a Cobrança. Realiza UJ-1, UJ-2.
- Cópia bem-sucedida ou falha gera aviso visível.
- O compartilhamento nativo não aparece quando o navegador não suporta.

**Notas:** A Cobrança é só leitura — gerar uma Cobrança não altera Tarefas, Clientes nem dados salvos.

## 5. Não-Objetivos
- Não é um sistema de faturamento fiscal: sem nota fiscal, impostos, numeração de fatura.
- Não processa pagamentos nem integra gateways.
- Não envia nada sozinho: todo envio passa por um app que o freelancer já usa.
- Não tem backend nem conta de usuário; os dados continuam só no navegador.

## 6. Escopo do MVP

### 6.1 Dentro
- FR-1 a FR-5 para uma Tarefa por vez.

### 6.2 Fora do MVP
- Fechamento mensal agrupando várias Tarefas de um Cliente — v2; natural depois de validar a Cobrança por Tarefa. `[NOTE FOR PM: provável maior valor para quem cobra por mês]`
- Status de pagamento (cobrado / pago / atrasado) — v2; exige guardar histórico de Cobranças.
- Dados do freelancer na Cobrança (nome, chave PIX, dados bancários) — v2 `[ASSUMPTION]`.
- Data de conclusão da Tarefa — o app não guarda hoje; usa-se data de emissão.
- Moeda configurável por Cliente.

## 7. Métricas de Sucesso
Projeto pessoal: **sucesso = usar a Cobrança em toda Tarefa faturável concluída durante um mês, sem recorrer a planilha ou cálculo manual.** `[ASSUMPTION]` Valida FR-1 a FR-5.
- **Contra-métrica:** não aumentar o número de passos para concluir uma Tarefa — a Cobrança é opcional e não interrompe o arraste para *Done*.

## 8. Perguntas Abertas
1. A Cobrança deve trazer dados do freelancer (nome, contato, PIX) já no MVP?
2. Como tratar Tarefas cujo timer ainda está rodando ao gerar a Cobrança — incluir o tempo em andamento (comportamento atual da spec) ou pedir para parar o timer?

## 9. Índice de Suposições
- §2.2 — uso individual, em um único navegador.
- §2.3 — persona Ana é ilustrativa.
- §6.2 — dados do freelancer ficam para a v2.
- §7 — critério de sucesso pessoal (uso por um mês).
- Geral — projeto de estudo/portfólio; PRD enxuto, sem pesquisa de mercado.
