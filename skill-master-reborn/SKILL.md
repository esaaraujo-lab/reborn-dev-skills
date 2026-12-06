# MASTER DO REBORN — mapa ramificado das skills do Reborn 338

**Mapa das 46 skills do Reborn (16 `ia-*` + `qc-reborn-338` + 28 de desenvolvimento + master de desenvolvimento) — 1 linha por skill: o que cobre, caminho, quando usar. Ler este arquivo primeiro; depois, só a skill do que vai fazer.**

- Criado em 05/12/2026, por ordem do Elton — igual ao master da MiMi, mas só com as skills do Reborn, no chat do Reborn.
- **NADA de MiMi roda aqui.** O master da MiMi vive em `~/workspace/custom-skills/skill-master/SKILL.md`.
- **Regra de Ouro (Elton, 06/12/2026):** todo aprendizado, descoberta, decisão ou procedimento novo vira skill (ou entra numa skill existente) no ramo certo — nada aprendido fica só no chat ou enterrado numa nota. Toda skill nova ou alterada é espelhada no Drive e no GitHub.
- **Hub da Reborn AI:** `ia-master` roteia qualquer pedido da Reborn AI para a sub-skill certa (por link ou por slug) e cria timbres novos. Este arquivo é o MAPA (o que existe, onde está, quando usar); o `ia-master` é o ROTEADOR.
- **Regra de manutenção:** quando uma skill do Reborn mudar, atualizar a linha dela aqui.

## 1 — Reborn AI: o motor (hub + núcleo)

- **ia-master** — `custom-skills/ia-master/SKILL.md` — **hub/roteador da Reborn AI**; cria QUALQUER TIMBRE NOVO a partir das sub-skills. Usar: quando o pedido é "gera/monta" e você não sabe por qual skill começar.
- **ia-patterns** — `custom-skills/ia-patterns/SKILL.md` — **motor de geração de patterns e MÚSICA COMPLETA** (303, 808, 909, sampler), offline-first. Usar: para gerar patterns ou a faixa inteira (patterns + arranjo).
- **ia-arquitetura** — `custom-skills/ia-arquitetura/SKILL.md` — como a Reborn AI é hospedada, carregada e executada (skills no GitHub via jsDelivr, cache local offline, motor Python silencioso). Usar: para decidir onde/como o motor roda.
- **ia-303-completa** — `custom-skills/ia-303-completa/SKILL.md` — tudo sobre a TB-303: síntese, sequenciador e notação musical. Usar: para o motor gerar e o usuário programar a 303.
- **ia-estilos** — `custom-skills/ia-estilos/SKILL.md` — estilos de música eletrônica (BPM, baixo, bumbo, 303 por estilo). Usar: quando a geração precisa de um estilo (acid house, techno, deep house…).
- **ia-manual-rebirth** — `custom-skills/ia-manual-rebirth/SKILL.md` — manual do ReBirth RB-338 original (Propellerhead, 1998). Usar: quando o comportamento original estiver em dúvida.
- **ia-tb303-roland** — `custom-skills/ia-tb303-roland/SKILL.md` — TB-303 oficial da Roland (Roland Cloud, manual 2019). Usar: como referência do som/comportamento oficial da 303.

## 2 — Reborn AI: synths (receitas de timbre na 303)

- **ia-synth-303** — `custom-skills/ia-synth-303/SKILL.md` — a 303 reproduzindo ela mesma e suas variantes acid. Usar: para o timbre ácido de referência.
- **ia-synth-analog-mono** — `custom-skills/ia-synth-analog-mono/SKILL.md` — receitas de synths analógicos mono na 303 (Minimoog, SH-101…). Usar: para reproduzir um baixo mono analógico na 303.
- **ia-synth-analog-poly** — `custom-skills/ia-synth-analog-poly/SKILL.md` — receitas de synths analógicos polifônicos na 303 (Juno-106, Prophet-5…). Usar: para aproximar pad/brass poly com 1 voz.
- **ia-synth-digital** — `custom-skills/ia-synth-digital/SKILL.md` — receitas de timbres digitais e FM na 303 (DX7, wavetable…). Usar: para reproduzir um timbre digital/FM na 303.

## 3 — Reborn AI: entrada, saída e integrações

- **ia-mp3-midi** — `custom-skills/ia-mp3-midi/SKILL.md` — MP3 → MIDI, remix e músicas inspiradas. Usar: para transcrever uma música e gerar patterns inspirados nela.
- **ia-mcps** — `custom-skills/ia-mcps/SKILL.md` — MCPs integradas no motor de IA (motor como servidor e como cliente). Usar: para expor o motor por MCP ou ampliar o que ele alcança.
- **ia-apis-opcionais** — `custom-skills/ia-apis-opcionais/SKILL.md` — APIs free opcionais (motor continua offline-first, sem chave). Usar: quando o usuário quiser ligar sugestões de API — chaves só no cofre, nunca em arquivo.
- **ia-pattern-standalone** — `custom-skills/ia-pattern-standalone/SKILL.md` — gerador de patterns no app standalone (orb-ui + orb-player). Usar: para o botão "Gerar" no editor de pattern do standalone.
- **ia-pattern-web** — `custom-skills/ia-pattern-web/SKILL.md` — gerador de patterns no app web (orb-web, wasm). Usar: para o botão "Gerar" no editor de pattern da web.

## 4 — QC do Reborn

- **qc-reborn-338** — `custom-skills/qc-reborn-338/SKILL.md` — **certifica que uma tarefa terminada está de acordo com o roadmap e o plano, antes de ser reportada como pronta**. Usar: SEMPRE que terminar uma tarefa — o agente roda antes de reportar "pronto", e o principal roda de novo antes de integrar.

## 5 — Frentes do projeto (não são skills — docs do repo)

- **Roadmap** — `~/workspace/src/OpenRB-338/ROADMAP.md` — fases e ordem do projeto. Usar: para saber o que vem antes/depois.
- **Fila sequencial** — `~/workspace/src/OpenRB-338/memory/plano-sequencial.md` — loop criar → iterar → corrigir → iterar → deploy → próximo, e a ordem das frentes. Usar: para saber o que está em andamento e o que vem a seguir.
- **Estado atual** — `~/workspace/src/OpenRB-338/memory/state.md` — estado, decisões e vermelhos conhecidos. Usar: antes de começar qualquer frente.
- **Sampler 3-M4T1C** — `~/workspace/src/OpenRB-338/memory/sampler-909-plano.md` + `memory/t8-sampler.md` — sampler como máquina 909 (samples, LOAD por lane, chunk SMPL). Usar: para trabalho no sampler.
- **MIDI** — `~/workspace/src/OpenRB-338/memory/state.md` + `memory/plano-sequencial.md` (fila) — MIDI standalone, conversão MIDI → patterns, editor de pattern MIDI. Usar: para trabalho de MIDI.
- **VST** — `~/workspace/src/OpenRB-338/memory/vst3-plano.md` + `memory/vst-plugin-suite-plano.md` + `memory/vst3-host-pesquisa.md` + `memory/t10-daw.md` — host VST3, suíte de 5 plugins, DAW. Usar: para trabalho de VST/plugin.
- **Skins e clones** — `~/workspace/src/OpenRB-338/memory/orb-303-clone-plano.md` + `memory/orb-808-909-clone-plano.md` + `memory/skin-topo-plano.md` — clones ORB 303/808/909, skins por máquina. Usar: para trabalho visual nas máquinas.
- **Rack modular** — `~/workspace/src/OpenRB-338/memory/t9-rack.md` + `memory/rack-interaction-plano.md` — rack, módulos, FX dedicado. Usar: para trabalho no rack.
- **Funções do ORB** — `~/workspace/src/OpenRB-338/memory/orb-338x-features-plano.md` + `memory/orb-338x-features-plano-parte2.md` — GENERATE, LFO, LEDs, .rbsx e as 10 funções. Usar: para trazer funções do ORB-338X.
- **Deploy** — `~/workspace/src/OpenRB-338/memory/deploy.md` — como o site é publicado (Pages, manual). Usar: para deployar.
- **DJ LIVE** — `~/workspace/src/OpenRB-338/memory/dj-live-plano.md` + `memory/dj-live-midi-maps.md` + `memory/dj-live-bcd.md` — modo DJ (dois decks, sync de um toque, crossfader equal-power, AUTO MIX), mapas MIDI de 50 controladoras, BCD3000/BCD2000. Skill: `reborn-dj-live`. Usar: para trabalho no modo DJ.
- **Samples (biblioteca)** — repo `esaaraujo-lab/reborn-338-samples`, `index.json` na raiz — 3.709 arquivos por estilo/tipo, sem nomes de pacotes. Usar: para buscar samples; o app lê o `index.json` em tempo de execução, sem novo deploy.

## 6 — Desenvolvimento (skills criadas 05/12/2026 a partir dos repos, docs e scripts; +4 em 06/12/2026: suíte VST3, MIDI, bitcrusher/medidores, sampler/kit; +1 em 06/12/2026: pedidos-admin; +1 em 06/12/2026: manuais-roland; +7 em 06/12/2026: plugins Roland — uma skill + skin por plugin; +4 em 06/12/2026: DJ LIVE, copiar patterns, coleções, timbres)

- **openrb-orb-acid** — `custom-skills/openrb-orb-acid/SKILL.md` — **mapa comparativo dos 4 codebases** (Reborn, upstream, ORB-338X, Acid-Recall): o que cada um tem, crates, as 10 funções do ORB, Graphite/medidores do Acid, quando usar cada um como referência. Usar: antes de buscar qualquer coisa num dos repos.
- **reborn-deploy** — `custom-skills/reborn-deploy/SKILL.md` — build, empacotamento, release e deploy (scripts `build*.sh`, `package*.sh`, `qc.sh`, `validate-plugin.sh` + Actions `ci.yml`, `pages.yml`, `release.yml`, `standalone.yml`; Pages manual, release sempre DRAFT). Usar: para buildar, empacotar, validar o plugin ou deployar.
- **reborn-github-actions** — `custom-skills/reborn-github-actions/SKILL.md` — os 4 workflows em detalhe (`ci.yml`, `pages.yml`, `release.yml`, `standalone.yml`): triggers de cada um, como deployar cada coisa (Pages manual, standalone rolling, release via tag sempre DRAFT), formato de versão (hora UTC), branch policy do environment `github-pages` (só `main`) e o OOM do Windows no rustc (fix na branch `standalone-windows-oom-fix`, fora do `main`). Usar: para mexer nos workflows ou deployar pelo Actions.
- **reborn-mobile-android** — `custom-skills/reborn-mobile-android/SKILL.md` — APK Android: o nosso híbrido WebView v1.0.2 (`android/build-apk.sh`, sem Gradle, SDK `~/Android/Sdk`, build-tools 34.0.0, JDK 17) + o repo `Kyoaikun/openrb-338-android` (motor nativo via JNI, 2 runs em falha, APK nunca verificado). Usar: para buildar, instalar ou evoluir o APK.
- **reborn-mobile-ios** — `custom-skills/reborn-mobile-ios/SKILL.md` — iOS/IPA: o repo indicado `tocolo/iOpenRB-338` está **404** (re-confirmado em 06/12/2026) e não existe nada de iOS no repo — documenta o gap e o que falta para existir um IPA (casca, build, assinatura, distribuição, validação). Usar: antes de qualquer trabalho de iOS.
- **reborn-motor** — `custom-skills/reborn-motor/SKILL.md` — motor bit-exato (f64, sem FMA, ordem dos operandos), formatos `.rbs`/`.rbse`/`.rbsx`, corpus golden. Usar: para mexer no engine, nos formatos ou nos testes de compatibilidade.
- **reborn-ui-arte** — `custom-skills/reborn-ui-arte/SKILL.md` — arte vetorial (`orb-ui-art`, `layout.tsv` 624×740, `panel.svg`, parts; nunca editar SVG à mão), geometria clonada do ORB, skins. Usar: para mexer no visual, nos painéis ou nos controles.
- **reborn-docs** — `custom-skills/reborn-docs/SKILL.md` — onde está cada doc (`docs/`, `memory/`, `AGENTS.md`, `ROADMAP.md`) e o fato de que **não existe manual do usuário dedicado**. Usar: para achar (ou escrever) documentação.
- **reborn-qc-gates** — `custom-skills/reborn-qc-gates/SKILL.md` — gates (`qc.sh`, fmt pinado, clippy, corpus_golden), falhas conhecidas (9 + `frame_cost`), muro da VM, regra do revisor independente, regras de commit/merge. Usar: no fim de cada tarefa, antes de dizer que está pronta.
- **reborn-como-foi-feito** — `custom-skills/reborn-como-foi-feito/SKILL.md` — **COMO cada função foi desenvolvida** (o caminho da implementação): sampler, `.rbse`/`.rbsx`, skins, clones ORB, MIDI, rack, VST3, e as funções do ORB e do Acid, com arquivos e commits. Usar: para melhorar o nosso repo sabendo como cada mudança foi feita.
- **reborn-codigo-master** — `custom-skills/reborn-codigo-master/SKILL.md` — **arquitetura completa do master + TODAS as branches**: crates e módulos, como se ligam, onde mora cada função, e a tabela das 40 branches. Usar: para achar rápido onde cada coisa mora e o que cada branch fez.
- **skill-master-desenvolvimento** — `custom-skills/skill-master-desenvolvimento/SKILL.md` — **master de desenvolvimento**: mapa ramificado de todas as skills de dev (codebases, por área, QC/processo). Usar: quando o trabalho for mexer no código — ler este master primeiro.
- **reborn-vst3-suite** — `custom-skills/reborn-vst3-suite/SKILL.md` — **a suíte de 5 plugins VST3** (rack completo + 303/808/909/sampler, um instalador): pergunta qual 303, racks dedicados interligados, fluxos MIDI (Converter para MIDI com automações, Import, arrastar), `.rbm` por instrumento, fases e `Decide`s. Usar: para trabalho na suíte VST3.
- **reborn-midi** — `custom-skills/reborn-midi/SKILL.md` — **MIDI**: standalone (canais 1–5, Learn, slave clock — no main), conversão MIDI → patterns, editor de patterns MIDI (smart import, modo, partes), MIDI no plugin (note mode, Standard Mapping, clip/drag, 119 parâmetros). Usar: para trabalho de MIDI.
- **reborn-bitcrusher-meters** — `custom-skills/reborn-bitcrusher-meters/SKILL.md` — **bitcrusher F38-BCSH + medidores com CLIP** (3 modos, RATE/BITS/MIX/LEVEL, chunk `BCSH` v1; 6× 10 segmentos, release 24 dB/s, hold 1 s, latch 3 s). Usar: para trabalho no Master Rack.
- **reborn-sampler-kit** — `custom-skills/reborn-sampler-kit/SKILL.md` — **sampler 3-M4T1C + kit padrão de 11 lanes** (motor 909, LOAD por lane, chunk `SMPL` v1, kit embutido em `App::fresh()`). Usar: para trabalho no sampler ou no kit.
- **manuais-roland** — `custom-skills/manuais-roland/SKILL.md` — **manuais Roland (hardware TR-909/TR-808/TB-303 + plugins Roland Cloud)** como referência viva: tabelas por máquina (voz, accent, flam, choke, decay, MIDI, pattern/song), comparação com o código do repo e correções priorizadas; migração `.RBS`→MIDI. Usar: para corrigir uma máquina contra o original documentado ou comparar um parâmetro dos plugins Roland com o nosso código.
- **plugin-tr-909** — `custom-skills/plugin-tr-909/SKILL.md` (+ `SKIN.md`) — **TR-909 Software Roland Cloud (v1.1.3, motor TR-8S)**: todos os parâmetros, patches, samples, estilos, ritmos, MIDI, flam em ms, COMP/BOOST por voz, LAST STEP/shuffle por voz; skin ramificada para o Reborn. Usar: para corrigir/implementar qualquer função da 909 contra o plugin.
- **plugin-tr-808** — `custom-skills/plugin-tr-808/SKILL.md` (+ `SKIN.md`) — **TR-808 Software Roland Cloud**: todos os parâmetros, patches, samples, estilos, ritmos, MIDI, TUNE/DECAY/PAN/GAIN por voz, COMP por voz e por kit, sequenciador rico; skin ramificada para o Reborn. Usar: para corrigir/implementar qualquer função da 808 contra o plugin.
- **plugin-tb-303** — `custom-skills/plugin-tb-303/SKILL.md` (+ `SKIN.md`) — **TB-303 Software Bass Line**: todos os parâmetros, patches, samples, estilos, ritmos, MIDI, RANDOMIZE GENERATE/MODIFY, CONDITION/DRIVE/DELAY com TEMPO SYNC; skin ramificada para o Reborn. Usar: para corrigir/implementar qualquer função da 303 contra o plugin e como modelo da Reborn AI.
- **plugin-tr-707** — `custom-skills/plugin-tr-707/SKILL.md` (+ `SKIN.md`) — **TR-707 Software Roland Cloud**: todos os parâmetros, patches, samples, estilos, ritmos, MIDI, primeira máquina PCM (8 variações A–H, last step por instrumento); skin ramificada para o Reborn. Usar: para trazer a 707 como máquina nova do Reborn.
- **plugin-re-201** — `custom-skills/plugin-re-201/SKILL.md` (+ `SKIN.md`) — **RE-201 Space Echo**: todos os parâmetros, patches, estilos, modos, multi-tap (3 cabeçotes, 12 modos), filtro na realimentação, mola, sync por nota; skin ramificada para o Reborn. Usar: para trazer o eco de fita para o rack de efeitos (Delay).
- **plugin-jv-1080** — `custom-skills/plugin-jv-1080/SKILL.md` (+ `SKIN.md`) — **JV-1080 Software**: todos os parâmetros, patches (512 decodificados), samples (1.083 ondas), estilos, ritmos, arquitetura 4 tons × 142 params, 79 MFX, kit rítmico por tecla; skin ramificada para o Reborn. Usar: para timbres da Reborn AI e modelo do kit rítmico do sampler.
- **plugin-jupiter-8** — `custom-skills/plugin-jupiter-8/SKILL.md` (+ `SKIN.md`) — **JUPITER-8 Software**: todos os parâmetros, patches, estilos, ritmos, arquitetura (877 params, 43 blocos), CONDITION + CIRCUIT MOD, arpejador + sequenciador; skin ramificada para o Reborn. Usar: para timbres da Reborn AI (receita Júpiter-8) e instrumento futuro.
- **pedidos-admin** — `custom-skills/pedidos-admin/SKILL.md` — **todos os pedidos do Elton desde o início do chat Reborn, reorganizados por tema** (citação original + versão canônica clara para agentes MCP/LLMs + status com evidência). Usar: antes de afirmar que algo foi pedido, feito ou está pendente.
- **reborn-dj-live** — `custom-skills/reborn-dj-live/SKILL.md` — **modo DJ LIVE** (dois decks, dois motores, sync de um toque, crossfader equal-power, pitch lateral, AUTO MIX, MIDI Learn, BCD3000/BCD2000 com navegação de instrumentos, mapas MIDI de 50 controladoras, 17 projetos de DJ pesquisados). Usar: para trabalho no modo DJ.
- **reborn-copiar-patterns** — `custom-skills/reborn-copiar-patterns/SKILL.md` — **copiar patterns de uma música RBS para outra** (File > Copy Patterns from Another Song...; pattern vs automação TRAK vs som ao vivo; Decides D-CP-1..6 aprovados; `Engine::copy_machine`, tag 38 `COPY_MACHINE`). Usar: para trabalho na cópia de patterns entre músicas.
- **reborn-colecoes** — `custom-skills/reborn-colecoes/SKILL.md` — **mods e banco de RBS do Elton linkados** (`orb web-index --owner/--exclude-dir`, pasta 1999 excluída, Elton Matic primeiro, diagnóstico do `.rbs` rejeitado). Usar: para trabalho nas coleções (mods/músicas) ou no diagnóstico de `.rbs` que o app recusa.
- **reborn-timbres** — `custom-skills/reborn-timbres/SKILL.md` — **timbres em projetos paralelos no GitHub** (6 repos: Open303 MIT, jc303, ReplicantTr8s, Vinegar303, mpc-vst-open303, Replicant303Android; catálogo de 81 timbres; Decides D-1/D-2/D-3 aprovados). Usar: para o motor fiel da 303 (RBR Fase 2) e bancos de fábrica.
