# DJ LIVE — Reborn 338

Dois decks, A e B. Cada deck carrega uma música `.rbs` e toca o arranjo
dela; o DJ mistura ao vivo com pitch, SYNC, crossfader e cue. O rack
normal não muda: o modo DJ é uma **visão** por cima do app, como o modo
foco. Sair do modo DJ volta ao rack com a música de antes, intocada.
Especificação: `~/workspace/src/OpenRB-338/memory/dj-live-plano.md`.

## Arquitetura: dois motores, não um motor com duas músicas

- **Dois `Engine` independentes, um por deck**, misturados pelo player.
  Um motor com duas músicas exigiria dois sequenciadores e dois tempos
  num só `Frame` — reescrever o coração do motor e arriscar o bit-exato.
  **Rejeitado.** O motor já prevê mais de um motor no processo (`Engine`
  tem `id`, `frame/mod.rs:1778`; o `Player` da web guarda receitas de até
  8 motores, `remote.rs: RECIPES = 8`).
- **Nativo:** o callback renderiza os dois motores no mesmo bloco e soma
  (ganho do deck × ganho do crossfader). Um só stream, um só relógio.
- **Web:** dois nós `AudioWorkletNode` `"orb-engine"` (um por deck) +
  `GainNode` por deck + crossfader. O grafo do Web Audio faz a mistura.
- **Crossfader de potência igual (equal-power):** ganho A = cos(x·π/2),
  ganho B = sin(x·π/2), x = posição 0..1. Linear somaria +3 dB no meio.
- **Tempo:** cada deck tem o seu (`Globals.tempo`, BPM × 1000). BPM
  efetivo = BPM do arquivo × (1 + pitch). Sem relógio único.
- **Memória/CPU:** dois motores ≈ 2× a memória de um (cada `Studio` com
  sua música, seu sampler, seu convolver). Se os dois decks usam o mesmo
  kit/mod, compartilhar UM `SampleSet`. CPU ≈ 2× o render de um motor.

## O deck: o que mostra, o que controla

- **Visor:** título, BPM do arquivo + BPM efetivo, compasso atual / total
  de compassos (o total vem do **fim do conteúdo**, não do loop — conteúdo
  pode ir além do loop, até o compasso 381 no `Arrogancia.rbs`), estado,
  SYNC, deck mestre do sync.
- **Onda (v1):** um painel com as duas ondas, **UMA EMBAIXO DA OUTRA** (A
  em cima, B embaixo), na MESMA escala de tempo, com grade de compassos —
  o kick é o pico mais alto; decks sincronizados têm os kicks nas mesmas
  colunas. A onda vem do áudio renderizado de cada deck (picos por coluna).
- **Controles por deck (v1):** LOAD, PLAY/PAUSE, CUE, SYNC, GAIN, jog /
  nudge (empurrão fino via `set_position`). **PITCH: fader vertical na
  lateral externa do deck** (A à esquerda, B à direita), ±8% (padrão CDJ),
  com o BPM efetivo e o compasso junto a ele — decisão do Elton
  06/12/2026 18:06 (sai o slider horizontal embaixo de cada deck).
- **EQ por deck:** só na P4 (futuro). **Cue:** estéreo dividido (master no
  esquerdo, deck em cue no direito — split cue); segunda saída fica para
  depois.

## Sync: casar tempo e compasso

- **SYNC de um toque (v1):** o escravo (1) copia o BPM efetivo do mestre
  (`set_tempo`) e (2) alinha a posição ao próximo compasso do mestre
  (`set_position`/`relocate`). Depois segue no seu próprio tempo,
  igualado — **não é trava contínua**. Trava contínua é futuro (§8).
- **Pitch manual (sempre):** o DJ ouve e ajusta o pitch até os BPMs
  casarem; nudge alinha o compasso no ouvido.

## Entrar, sair e os dois modos

- **Entrar:** botão "DJ LIVE" (menu View e/ou transporte). Deck A carrega
  uma cópia da música atual do rack; deck B começa vazio. **Sair:** "‹
  Back" ou View > Rack — o rack volta intocado; pitch/sync/crossfader não
  vazam para o documento.
- **Modo Simples:** deck compacto — visor + controles e nada mais.
  **Modo Reborn:** cada deck é o rack COMPLETO (303-1, 303-2, 808, 909,
  sampler, MIX e FX), um ao lado do outro, com a onda de ponta a ponta em
  cima. O motor e o sync são os mesmos — só muda o que se vê.
- **Layout (lição do modo foco):** a visão DJ é desenhada do zero para
  caber, com escala uniforme, sem deformar. No celular retrato: ondas em
  cima, decks empilhados, crossfader + master no meio. Cores: A laranja,
  B teal, padrão industrial do rack.
- **Mockups:** `~/workspace/your_files/dj-live-mockup*.jpg` (simples e
  Reborn, desktop e celular, com o pitch na lateral).

## Fases (P0–P6) e estado (06/12/2026)

- **P0 — dois motores** + **P1 — decks** + **P2 — sync:** CONCLUÍDO
  06/12/2026, branch `dj-live`, commit `0da4229` (13 arquivos):
  `DjMix` + crossfader equal-power + split cue (`orb-player/src/dj.rs`),
  `Deck`/`DjState`/`Waveform` 96 colunas (`orb-ui/src/dj.rs`), SYNC de
  um toque, pitch ±8%, nudge de 32 ticks, MIDI Learn genérico
  (`LearnedTarget::Dj` + `Action::Dj`). Gates NÃO rodados (VM ocupada).
- **P3 — visão DJ: implementação PRONTA, QC PENDENTE, push BLOQUEADO
  (06/12/2026 19:01):** visão completa (`dj_view.rs` ~1.100 linhas:
  waveforms empilhadas A-sobre-B, decks lado a lado/empilhados, pitch
  vertical lateral com BPM + compasso, crossfader + master, modos
  Simples e Reborn com D-BCD-1 por toque na tela), LOAD por deck,
  segundo engine + dreno de `pending_cmds`, lado web (dois nós
  worklet), mapas BCD3000/BCD2000, D-BCD-1/2/3 aplicados; commit local
  `092d95b` (15 arquivos, +3075/−120), fmt `FMT_CLEAN`. QC PENDENTE:
  gates nunca rodaram (VM ocupada a sessão inteira, load ~9,2 —
  `cargo test`/clippy pendentes). BLOQUEIO: push rejeitado
  (non-fast-forward) + fetch travado na verificação de risco — precisa
  do aval DIRETO do Elton ("Pode seguir") para o force-push do
  histórico rebaseado (reescreve o branch remoto `dj-live`: local
  `092d95b` sobre `31c2c8f`, remoto em `0da4229` pré-rebase). Rebase
  sobre main `969f797` pendente, para depois do push. Sequência: aval →
  push → gates em VM quieta → rebase → revisor + QC. Gate: ao vivo no
  celular do Elton (retrato e paisagem) sem nada cortado.
- **P4 — master e cue** (medidor do mix + split cue). **P5 — set ao vivo**
  de 15 min com dois `.rbs` do Elton. **P6 — AUTO MIX:** botão que deixa
  o set tocando sozinho (sorteio sem repetição, virada nos últimos 8
  compassos, SYNC + crossfader automáticos; gate: 30 min sozinho).
- Cada fase com revisor independente + QC, como o resto da fila.

## MIDI: Learn, BCD3000/BCD2000 e mapas das 50 controladoras

- **MIDI Learn genérico** no DJ: `LearnedTarget::Dj` + `Action::Dj`,
  persistência `cc:dj:controle:knob|button`, mapa de notas no canal de
  mapeamento (padrão 16). EQ por deck = futuro (P4).
- **Controladora do Elton: BCD3000** (a BCD2000 também listada).
  Mapa completo para o Reborn: **20 CCs, 37 botões, 25 LEDs**
  (`memory/dj-live-bcd.md`, worktree `dj-live`) — cada um com função no
  modo DJ e no modo live, com o banco do instrumento em foco e feedback
  de LED. Manual convertido: `research_notes/bcd3000/manual.md`
  (capítulo MIDI completo, tabelas 6.1–6.8; o PDF oficial não baixou).
- **Navegação de instrumentos pela controladora (vale nos dois modos):**
  foco em 5 instrumentos (303-1 → 303-2 → 808 → 909 → sampler); FX ▲/▼
  navega, ACTION volta para 303-1, 5 LEDs mostram o foco; o banco FX
  Data 1–4 (CC 13–16) segue o foco (303 = Cutoff/Reso/EnvMod/Decay;
  808/909 = voz Level/Tune/Decay/Extra; sampler = lane Level/Tune/
  Decay). No live, jog A = seletor do foco e jog B = posição em
  compassos; no DJ os jogs são scratch/nudge e a voz/lane é por toque.
- **Correção (06/12/2026):** os CCs de LED de PLAY/CUE estavam trocados
  no mapa — certo é deck A PLAY CC 18, CUE CC 17; deck B PLAY CC 10,
  CUE CC 9 (manual tabela 6.5 + Mixxx). O `dj.rs` hoje só tem mapas de
  entrada — a saída de LED ainda não existe no código; o doc é a
  especificação.
- **Decides BCD — DECIDIDOS (Elton, 06/12/2026 18:29):** D-BCD-1 seleção
  de voz/lane no DJ por toque na tela; D-BCD-2 crossfader no live =
  balanço 303-1↔303-2; D-BCD-3 jog B no live = posição em compassos.
- **Implementação BCD nos dois sistemas (Elton, 06/12/2026 18:33):**
  o mapeamento da BCD3000 (entrada + saída de LED + navegação) vai para
  o modo DJ E para a live performance — branch `bcd3000-live`, a partir
  do `dj-live` `31c2c8f`.
- **BLOQUEADO na largada (06/12/2026 18:39):** a frente travou na
  primeira chamada git pela verificação de risco de execução do ambiente
  (mesmo bloqueio dos timbres e do Elton Matic) — nada criado (sem
  worktree, branch, commit ou build). Precisa do aval DIRETO do Elton
  ("Pode seguir") para executar. Entregue no lugar: desenho completo
  em `research_notes/bcd3000-live/design.md`.
- **Achados do desenho:** a P3 já fez parte do trabalho na cópia suja
  dela (`live_balance` D-BCD-2, `bcd_led_cc`, Xfade → `mixer1/2.level`
  e Jog B → Locate por compassos D-BCD-3) — **reaproveitar, não
  duplicar**; saída de LED não precisa de infra nova
  (`MidiOutputPort`/`MidiRuntime.output` já existem, falta `send_cc` +
  cálculo dos 25 LEDs); o roteador não muda; tabelas autoritativas em
  `link.rs::controls()`; arquitetura em módulo novo `bcd.rs`, BCD2000
  intocada, web fora. Ponto em aberto: no DJ a faixa de 5 LEDs mostra
  o foco do deck selecionado (proposta, o QC decide). Main andou para
  `969f797` — o rebase final passa por ele.
- **Projeto de engenharia da BCD3000 NÃO é público** (sem service
  manual, esquemáticos ou firmware em lugar nenhum) — manual + MIDI
  implementation + Mixxx cobrem tudo o que o app precisa.
- **Mapas MIDI convertidos (06/12/2026): 53 mapas, 50 modelos únicos**,
  todos no formato Reborn DJ, em `memory/dj-live-midi-maps.md` (1.253
  linhas, 61 seções): Mixxx 22, Traktor `.tsi` 15, VirtualDJ 3, Serato 2
  parciais, djay 11. Relatório:
  `research_notes/dj-mapas-midi-20261206/report.md`. **Ressalvas:**
  valores são dos arquivos, não medidos no hardware — confirmar no
  aparelho antes de virar mapa padrão; jog/LEDs dependentes de `.js`
  marcados "via .js"; canais MIDI variam por mapa. Não achados: 7 no
  Mixxx, Kontrol S2/S3/S4 só HID, mapa Serato completo não existe como
  arquivo público, DJUCED/Cross/edjing 0 repos.

## Projetos de DJ pesquisados — o que aproveitar

- **17 projetos pesquisados** (06/12/2026). Os 3 melhores: **Mixxx**
  (★7.482, GPL-2.0 — BPM/key/beatgrid, AutoDJ, ~25 FX, DVS, gravação),
  **FadeWerk DJ** (★9, Rust, GPL-3.0 — AUTO MIX com auto-fade, bass
  swap e AUTO SYNC, o mais próximo da P6) e **ClubCraft** (★61, Rust,
  MIT/Apache — beatgrid/key/seções + 8 hot cues automáticos).
- **Autorização do Elton (06/12/2026 18:30, "Se necessário copia e
  adapta para nossos projetos"):** vale copiar e adaptar dos projetos
  pesquisados para os nossos, onde for necessário. Regra: onde copiar
  código GPL, manter o cabeçalho de licença e a atribuição, e o trecho
  copiado segue GPL; onde der, reimplementar a ideia.
- **Diferencial só nosso:** nenhum dos 17 mistura músicas `.rbs`
  sequenciadas com racks editáveis ao vivo.
- **Mapas para outras plataformas (Traktor/VDJ/Serato/Rekordbox) são
  SECUNDÁRIOS** (Elton, 06/12/2026 18:23) — vêm depois, sem atrasar o
  trabalho principal. Notas em `research_notes/bcd3000/plataformas-notas.md`
  (Traktor: link NI morto, `.tsi` é NIXML com base64; VDJ: suporte
  nativo; Serato: BCD3000 não suportada; Rekordbox: CSV por engenharia
  reversa).

## Decides (§11 do spec)

- Sync de um toque vs trava contínua; EQ de 3 bandas na v1 vs v2;
  fontes das músicas na v1 (arquivo local + coleção, recomendado);
  deck B vazio ou com a próxima da coleção. Cobertos pelo aval geral do
  Elton ("Tudo aprovado, se passar pela qc", 06/12/2026 17:20) — onde há
  recomendação registrada, seguir ela; onde não há, a frente propõe e o
  QC valida. D-BCD-1/2/3 decididos (acima).

## Onde está cada coisa

- Spec: `memory/dj-live-plano.md` (§0–§11). Mapas: `memory/dj-live-midi-maps.md`,
  `memory/dj-live-bcd.md` (worktree `dj-live`), `memory/dj-live-integracao.md`.
- Código: `crates/orb-player/src/dj.rs`, `crates/orb-ui/src/dj.rs` (branch `dj-live`).
- Pesquisa: `research_notes/dj-mapas-midi-20261206/` (report + projetos +
  mapas-mixxx + mapas-outros + decodificadores `.tsi`/djay),
  `research_notes/bcd3000/` (manual + plataformas-notas).
- Mockups: `~/workspace/your_files/dj-live-mockup*.jpg`.
- Fila: `memory/plano-sequencial.md` (item 13).
