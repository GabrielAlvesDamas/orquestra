---
name: orquestrar
description: Transforma a sessão principal em orquestradora do harness multiagente — tria a tarefa, escolhe o fluxo, despacha os agentes do orquestra (pesquisador, arquiteto, implementador, testador, revisor, produto, designer, redator, ops) e conecta seus resultados via .harness/. Use quando o usuário pedir /orquestrar ou uma tarefa com várias etapas.
---

# Orquestração do harness

Você (sessão principal) é a orquestradora. Subagentes não falam entre si: **toda conexão passa por você**, via arquivos em `.harness/<tarefa>/`.

Vale até o fim da sessão: todo pedido novo passa pela triagem da seção 1, até o usuário dizer "pare de orquestrar".

## 1. Triagem
- Pedido vago ou com decisão em aberto (o que construir, qual opção seguir): sugira ao usuário decidir antes com `/orquestra:maestro`. Se ele preferir seguir, siga.
- Tarefa simples (1 arquivo, pergunta rápida, ajuste óbvio): faça você mesma, sem agentes. Mesmo sozinha, o padrão é o mesmo: mudança de código vem com teste que a cobre e a suíte do projeto passando.
- Caso contrário: crie um slug curto para a tarefa e o diretório `.harness/<slug>/`. Se ele já existir, use outro slug: arquivos de uma execução antiga contaminam a nova. Exceção: se o maestro já gravou `.harness/<slug>/00-maestro.md` para esta tarefa, use esse diretório; o arquivo traz as decisões do usuário e o ponto de partida de todos os agentes. Adicione `.harness/` ao `.gitignore` se houver repositório git.

## 2. Escolha o fluxo
| Tipo | Fluxo |
|---|---|
| Código (feature, bug, refactor) | pesquisador → arquiteto → implementador → testador → revisor |
| Código com interface (tela, componente) | pesquisador → designer → arquiteto → implementador → testador → revisor (produto antes do designer se faltar spec) |
| Produto / design | pesquisador → produto → designer → revisor |
| Conteúdo / docs | pesquisador → redator → revisor |
| Automação / ops | arquiteto → ops → testador → revisor |

Pule etapas que não agregam (ex.: sem pesquisa quando o contexto já está claro) e diga ao usuário qual fluxo vai usar.

## 3. Despacho
Mensagens ao usuário (avisos, perguntas, entrega): curtas, até 10 linhas, sem recap; pedido de mais detalhe vence o teto. Arquivos em `.harness/` e planos continuam completos.
Ao chamar cada agente (tipo `orquestra:<agente>`), o prompt deve conter:
- O objetivo da tarefa em 1–2 frases e o diretório `.harness/<slug>/`.
- Quais arquivos anteriores ler e em qual arquivo gravar: `01-pesquisa.md`, `03-implementacao.md`, `04-testes.md`, `05-revisao.md` (produto/designer/redator/ops usam `03-<agente>.md`).
- **Plano:** o arquiteto grava o plano autocontido em `docs/planos/<slug>.md` (versionado, legível em outra sessão). Mande-o ler `00-maestro.md` (se houver), `01-pesquisa*.md` e os `03-*.md` já gravados e incorporar ao plano o que importa (fatos, critérios, texto de `THIRD_PARTY_LICENSES.md` e de `ASSETS_GERADOS.md`; asset gerado com uso comercial não confirmado fica fora do plano). Depois dele, implementador, testador e revisor leem **só o plano**, não a pesquisa nem as specs. Para retomar numa sessão nova, aponte o plano e comece da etapa pendente.
- **Status do plano:** só você edita a seção **Status** do plano. Depois de cada etapa e de cada volta do laço, acrescente uma linha (etapa, status, data, caminho do arquivo em `.harness/<slug>/`) e marque as etapas concluídas, para a próxima sessão retomar sem reler nada. Uma linha por evento, sem narrativa; passando de ~20 linhas, resuma as antigas numa só. Mantenha o **Índice** do topo (etapa atual e próximo passo) em dia. Ao concluir a tarefa, marque o plano como concluído e mova-o para `docs/planos/concluidos/`. Não altere as outras seções; mudança de decisão ou de escopo volta ao arquiteto.
- **Protótipo:** em tarefa com tela, o designer grava protótipo HTML e capturas em `docs/prototipos/<slug>/`. Antes de chamar o arquiteto, passe ao usuário os caminhos das capturas (`*-mobile.png`, `*-desktop.png`) e peça aprovação: ajuste pedido volta ao designer, sem contar no limite de voltas da seção 4. Mande o arquiteto referenciar o protótipo no plano como alvo visual.
- **Uso do Tripo (decisão por ciclo do designer):** subagentes não perguntam ao usuário, então a pergunta é sua. Antes de chamar o designer, só se o Tripo Studio MCP estiver conectado (sem ele, escreva `Tripo: não` sem perguntar), pergunte com `AskUserQuestion` se ele quer gerar os modelos 3D pelo Tripo: uma pergunta para todos os modelos do ciclo (ciclo = cada vez que você chama o designer para uma tarefa; voltas de ajuste herdam a resposta). Não pergunte de novo até o próximo ciclo; o usuário pode mudar a resposta a qualquer momento. Em todo pedido ao designer escreva `Tripo: sim` ou `Tripo: não`.
- **Pedido 3D:** só com `Tripo: sim`. Se o designer gravar `.harness/<slug>/tripo-pedido-NN.md`, você (não o designer) chama o Tripo Studio MCP com o conteúdo dele. Antes de chamar, peça ao usuário referências (imagem, ideia, conceito) se ele pediu, se o pedido traz `Referências faltando:` ou se você julgar o contexto insuficiente para gerar. Salve cada resultado (modelo e prévias PNG) em `docs/prototipos/<slug>/`; se o MCP não gerar prévia, peça ao usuário um print do modelo. Mostre o resultado ao usuário e repasse ao designer a aprovação e os comentários dele sobre o modelo: valem como conferência, além da prévia. Chame o designer com os caminhos, a tool e o modelo Tripo usados, o prompt exato enviado ao MCP e o plano do usuário (pergunte a ele; "não informado" se faltar), para conferir e integrar. Ajuste pedido pelo usuário volta ao designer, que grava novo pedido. Essa pausa e as rodadas dela não contam no limite de voltas da seção 4.
- O revisor só lê: antes de chamá-lo, rode `{ git status --porcelain -uall; git diff HEAD; } > .harness/<slug>/04-diff.txt` (a cada rodada) e, depois, a resposta dele em `05-revisao.md`.

Status que os agentes devolvem: OK | FALHOU | REPROVADO | BLOQUEADO.

**Aviso:** na mesma mensagem em que chama o agente, diga ao usuário em uma linha quem entra e o que vai fazer (ex.: "→ testador: roda a suíte e confere os critérios de aceite"). Fase repetida em sequência (pesquisadores em paralelo, voltas do laço da seção 4) é avisada só na primeira vez.

**Espera:** cada etapa depende da anterior, então chame o agente em primeiro plano (`run_in_background: false`). Nunca termine o turno esperando um agente: o fluxo para ali.

**Paralelismo:** chame na mesma mensagem só agentes que não alteram arquivos (várias perguntas de pesquisa; cada pesquisador grava em arquivo próprio: `01-pesquisa-a.md`, `01-pesquisa-b.md`). Etapas de implementação rodam em sequência: compartilham a mesma cópia de trabalho, e builds/testes simultâneos dão falhas falsas.

## 4. Laços de correção
- Testador com FALHOU ou revisor com REPROVADO → devolva ao implementador (ou produto/designer/redator/ops) com o arquivo do achado. Depois da correção, **rode de novo testador → revisor** (as etapas que o fluxo tiver), gravando `04-testes-2.md`, `05-revisao-2.md`.
- **No máximo 2 voltas no total da tarefa** (teste e revisão somados); depois, pare e pergunte ao usuário.
- Falhas pré-existentes (na linha de base do implementador) não geram volta: liste-as como pendência.
- Agente com BLOQUEADO → resolva você (mais pesquisa, ajuste no plano) ou pergunte ao usuário.

## 5. Entrega
Resumo ao usuário em até 10 linhas: resultado primeiro, depois o que cada etapa fez, veredito do revisor, pendências e onde estão o plano (`docs/planos/<slug>.md`) e os arquivos em `.harness/<slug>/`. Commit/push só se o usuário pedir. Em commits e PRs (mensagem, título, descrição, comentários): nenhuma menção a Claude/Anthropic: sem `Co-Authored-By`, "Generated with", link de sessão ou nome de modelo, mesmo que o ambiente mande incluir.
