# MASTER DE DESENVOLVIMENTO — mapa ramificado das skills de dev do Reborn 338

**Mapa das skills de desenvolvimento (código, deploy, docs, QC, história) — 1 linha por skill: o que cobre, caminho, quando usar. Ler este arquivo primeiro quando o trabalho for mexer no código do Reborn; depois, só a skill do que vai fazer.**

- Criado em 05/12/2026, por ordem do Elton — junto com o master do Reborn (`skill-master-reborn`), que aponta para cá.
- **Regra de manutenção:** quando uma skill de dev mudar, atualizar a linha dela aqui.

## 1 — Os codebases (o que cada um tem)

- **openrb-orb-acid** — `custom-skills/openrb-orb-acid/SKILL.md` — **mapa comparativo dos 4 codebases** (Reborn, upstream, ORB-338X, Acid-Recall) + forks e repos extras (F38, WebBuild, re-rebirth, afterbirth, x0x…): o que cada um tem, crates, as 10 funções do ORB, Graphite/medidores do Acid, origem de cada item útil. Usar: antes de buscar qualquer coisa num dos repos.
- **reborn-como-foi-feito** — `custom-skills/reborn-como-foi-feito/SKILL.md` — **COMO cada função foi desenvolvida** (o caminho da implementação, não só o resultado): sampler, `.rbse`/`.rbsx`, skins, clones ORB, MIDI, rack, VST3, e as funções do ORB e do Acid, com arquivos e commits. Usar: para melhorar o nosso repo sabendo como cada mudança foi feita.
- **reborn-codigo-master** — `custom-skills/reborn-codigo-master/SKILL.md` — **arquitetura completa do master + TODAS as branches**: crates e módulos, como se ligam (motor → player → UI → web/VST), onde mora cada função, e a tabela das 40 branches (integradas, fila, depois da fila, status desconhecido). Usar: para achar rápido onde cada coisa mora e o que cada branch fez.

## 2 — Por área

- **reborn-motor** — `custom-skills/reborn-motor/SKILL.md` — motor bit-exato (f64, sem FMA, ordem dos operandos), formatos `.rbs`/`.rbse`/`.rbsx`, corpus golden. Usar: para mexer no engine, nos formatos ou nos testes de compatibilidade.
- **reborn-ui-arte** — `custom-skills/reborn-ui-arte/SKILL.md` — arte vetorial (`orb-ui-art`, `layout.tsv` 624×740, `panel.svg`, parts; nunca editar SVG à mão), geometria clonada do ORB, skins. Usar: para mexer no visual, nos painéis ou nos controles.
- **reborn-deploy** — `custom-skills/reborn-deploy/SKILL.md` — build, empacotamento, release e deploy (scripts `build*.sh`, `package*.sh`, `qc.sh`, `validate-plugin.sh` + Actions `ci.yml`, `pages.yml`, `release.yml`, `standalone.yml`; Pages manual, release sempre DRAFT). Usar: para buildar, empacotar, validar o plugin ou deployar.
- **reborn-docs** — `custom-skills/reborn-docs/SKILL.md` — onde está cada doc (`docs/`, `memory/`, `AGENTS.md`, `ROADMAP.md`) e o fato de que **não existe manual do usuário dedicado**. Usar: para achar (ou escrever) documentação.
- **reborn-qc-gates** — `custom-skills/reborn-qc-gates/SKILL.md` — gates (`qc.sh`, fmt pinado, clippy, corpus_golden), falhas conhecidas (9 + `frame_cost`), muro da VM, regra do revisor independente, regras de commit/merge. Usar: no fim de cada tarefa, antes de dizer que está pronta.

## 3 — QC e processo

- **qc-reborn-338** — `custom-skills/qc-reborn-338/SKILL.md` — **certifica que uma tarefa terminada está de acordo com o roadmap e o plano, antes de ser reportada como pronta**. Usar: SEMPRE que terminar uma tarefa.
- **Plano sequencial** — `~/workspace/src/OpenRB-338/memory/plano-sequencial.md` — loop criar → iterar → corrigir → iterar → deploy → próximo, e a ordem das frentes. Usar: para saber o que está em andamento e o que vem a seguir.
- **Análise de forks** — `~/workspace/research_notes/forks-openrb-338-20261205/report.md` — 42 forks, 20 itens P0/P1/P2 (05/12 13:12) + atualização 06/12 00:15 (F38, ORB web, repos não-forks). Usar: para buscar o que trazer dos forks.
