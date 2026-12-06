# MASTER DE DESENVOLVIMENTO — mapa ramificado das skills de dev do Reborn 338

**Mapa das skills de desenvolvimento (código, deploy, docs, QC, história) — 1 linha por skill: o que cobre, caminho, quando usar. Ler este arquivo primeiro quando o trabalho for mexer no código do Reborn; depois, só a skill do que vai fazer.**

- Criado em 05/12/2026, por ordem do Elton — junto com o master do Reborn (`skill-master-reborn`), que aponta para cá.
- **Regra de Ouro (Elton, 06/12/2026):** todo aprendizado, descoberta, decisão ou procedimento novo vira skill (ou entra numa skill existente) no ramo certo — nada aprendido fica só no chat ou enterrado numa nota.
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
- **reborn-github-actions** — `custom-skills/reborn-github-actions/SKILL.md` — os 4 workflows (`ci`, `pages`, `release`, `standalone`), triggers, deploys (Pages manual, rolling `standalone-latest`, release via tag sempre DRAFT), versão UTC, branch policy do `github-pages`, OOM do Windows. Usar: para deployar.
- **reborn-mobile-android** — `custom-skills/reborn-mobile-android/SKILL.md` — APK híbrido v1.0.2 (`build-apk.sh` sem Gradle), online + offline pendente, repo Kyoaikun. Usar: para trabalho no APK Android.
- **reborn-mobile-ios** — `custom-skills/reborn-mobile-ios/SKILL.md` — iOS/IPA: repo iPad 404, gap total (sem pipeline, sem código). Usar: para saber o que falta para existir IPA.
- **reborn-vst3-suite** — `custom-skills/reborn-vst3-suite/SKILL.md` — a suíte de 5 plugins VST3 (pergunta qual 303, racks interligados, Converter para MIDI com automações). Usar: para trabalho na suíte VST3.
- **reborn-midi** — `custom-skills/reborn-midi/SKILL.md` — MIDI no standalone, conversão MIDI → patterns, editor de patterns MIDI, MIDI no plugin. Usar: para trabalho de MIDI.
- **reborn-bitcrusher-meters** — `custom-skills/reborn-bitcrusher-meters/SKILL.md` — bitcrusher F38-BCSH + medidores com CLIP (chunk `BCSH` v1). Usar: para trabalho no Master Rack.
- **reborn-sampler-kit** — `custom-skills/reborn-sampler-kit/SKILL.md` — sampler 3-M4T1C + kit padrão de 11 lanes (chunk `SMPL` v1). Usar: para trabalho no sampler ou no kit.
- **manuais-roland** — `custom-skills/manuais-roland/SKILL.md` — manuais Roland (hardware TR-909/TR-808/TB-303 + plugins Roland Cloud) como referência viva: tabelas por máquina, comparação com o código e correções priorizadas; migração `.RBS`→MIDI. Usar: para corrigir uma máquina contra o original documentado.
- **plugin-tr-909** — `custom-skills/plugin-tr-909/SKILL.md` (+ `SKIN.md`) — TR-909 Software (v1.1.3, motor TR-8S): parâmetros, patches, samples, estilos, ritmos, MIDI, flam em ms, COMP/BOOST por voz, LAST STEP/shuffle por voz; skin ramificada. Usar: para trabalho na 909 contra o plugin.
- **plugin-tr-808** — `custom-skills/plugin-tr-808/SKILL.md` (+ `SKIN.md`) — TR-808 Software: parâmetros, patches, samples, estilos, ritmos, MIDI, TUNE/DECAY/PAN/GAIN por voz, COMP por voz e por kit; skin ramificada. Usar: para trabalho na 808 contra o plugin.
- **plugin-tb-303** — `custom-skills/plugin-tb-303/SKILL.md` (+ `SKIN.md`) — TB-303 Software Bass Line: parâmetros, patches, samples, estilos, ritmos, MIDI, RANDOMIZE GENERATE/MODIFY, CONDITION/DRIVE/DELAY; skin ramificada. Usar: para trabalho na 303 contra o plugin e como modelo da Reborn AI.
- **plugin-tr-707** — `custom-skills/plugin-tr-707/SKILL.md` (+ `SKIN.md`) — TR-707 Software: parâmetros, patches, samples, estilos, ritmos, MIDI, primeira máquina PCM (8 variações A–H, last step por instrumento); skin ramificada. Usar: para trazer a 707 como máquina nova.
- **plugin-re-201** — `custom-skills/plugin-re-201/SKILL.md` (+ `SKIN.md`) — RE-201 Space Echo: parâmetros, patches, estilos, modos, multi-tap (3 cabeçotes, 12 modos), filtro na realimentação, mola, sync por nota; skin ramificada. Usar: para o eco de fita no rack de efeitos.
- **plugin-jv-1080** — `custom-skills/plugin-jv-1080/SKILL.md` (+ `SKIN.md`) — JV-1080 Software: parâmetros, patches (512 decodificados), samples (1.083 ondas), estilos, ritmos, arquitetura 4 tons, 79 MFX, kit rítmico por tecla; skin ramificada. Usar: para timbres da Reborn AI e modelo do kit rítmico.
- **plugin-jupiter-8** — `custom-skills/plugin-jupiter-8/SKILL.md` (+ `SKIN.md`) — JUPITER-8 Software: parâmetros, patches, estilos, ritmos, arquitetura (877 params), CONDITION + CIRCUIT MOD, arpejador + sequenciador; skin ramificada. Usar: para timbres da Reborn AI e instrumento futuro.
- **reborn-dj-live** — `custom-skills/reborn-dj-live/SKILL.md` — **modo DJ LIVE** (dois decks, dois motores, sync de um toque, crossfader equal-power, pitch lateral, AUTO MIX, MIDI Learn, BCD3000/BCD2000 com navegação de instrumentos, mapas MIDI de 50 controladoras, 17 projetos de DJ pesquisados). Usar: para trabalho no modo DJ.
- **reborn-copiar-patterns** — `custom-skills/reborn-copiar-patterns/SKILL.md` — **copiar patterns de uma música RBS para outra** (File > Copy Patterns from Another Song...; pattern vs automação TRAK vs som ao vivo; Decides D-CP-1..6 aprovados; `Engine::copy_machine`, tag 38 `COPY_MACHINE`). Usar: para trabalho na cópia de patterns entre músicas.
- **reborn-colecoes** — `custom-skills/reborn-colecoes/SKILL.md` — **mods e banco de RBS do Elton linkados** (`orb web-index --owner/--exclude-dir`, pasta 1999 excluída, Elton Matic primeiro, diagnóstico do `.rbs` rejeitado). Usar: para trabalho nas coleções (mods/músicas) ou no diagnóstico de `.rbs` que o app recusa.
- **reborn-timbres** — `custom-skills/reborn-timbres/SKILL.md` — **timbres em projetos paralelos no GitHub** (6 repos: Open303 MIT, jc303, ReplicantTr8s, Vinegar303, mpc-vst-open303, Replicant303Android; catálogo de 81 timbres; Decides D-1/D-2/D-3 aprovados). Usar: para o motor fiel da 303 (RBR Fase 2) e bancos de fábrica.

## 3 — QC e processo

- **qc-reborn-338** — `custom-skills/qc-reborn-338/SKILL.md` — **certifica que uma tarefa terminada está de acordo com o roadmap e o plano, antes de ser reportada como pronta**. Usar: SEMPRE que terminar uma tarefa.
- **pedidos-admin** — `custom-skills/pedidos-admin/SKILL.md` — todos os pedidos do Elton desde 03/12/2026, por tema, com citação original + versão canônica para LLMs + status com evidência. Usar: antes de afirmar o status de qualquer pedido.
- **Plano sequencial** — `~/workspace/src/OpenRB-338/memory/plano-sequencial.md` — loop criar → iterar → corrigir → iterar → deploy → próximo, e a ordem das frentes. Usar: para saber o que está em andamento e o que vem a seguir.
- **Análise de forks** — `~/workspace/research_notes/forks-openrb-338-20261205/report.md` — 42 forks, 20 itens P0/P1/P2 (05/12 13:12) + atualização 06/12 00:15 (F38, ORB web, repos não-forks). Usar: para buscar o que trazer dos forks.
