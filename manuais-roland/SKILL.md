# Manuais Roland — hardware + plugins Roland Cloud — Reborn 338

Referência viva para corrigir o motor e as máquinas do Reborn a partir dos
manuais originais da Roland (hardware TR-909/TR-808/TB-303 e plugins Roland
Cloud). Comparar cada função com o código do repo e aplicar as correções
priorizadas. Análise do 909 em
`~/workspace/research_notes/tr-909-manual-sampler/tr-909-aplicado-sampler.md`;
spec da migração `.RBS`→MIDI em
`~/workspace/src/OpenRB-338/memory/rbs-para-midi-ableton.md`.

## 0. Enquadramento (ordem do Elton, 06/12/2026)

- **O ReBirth é uma aplicação DEPRECADA** (Propellerhead RB-338, 1997) —
  referência histórica morta, não produto vivo para copiar. **O OpenRB-338
  é a continuação open-source** dele (projeto ABERTO, `esaaraujo-lab/Reborn-338`).
- **Os manuais são a referência viva** (hardware Roland + plugins Roland
  Cloud): **citar e referenciar, NÃO reproduzir** os manuais. O programa
  original (`Rebirth.exe`/`ReBirth.dll`) nunca entra no git (copyright) —
  vive só na máquina do usuário; o que se sabe do motor está em `docs/`.
- **A conversão `.RBS`→MIDI é a migração para fora do app deprecado**: as
  músicas saem do `.rbs` e passam a viver como MIDI por instrumento no
  Ableton, tocadas pelos VSTs separados. O `.rbs` **grava performance ao
  vivo** (tracks TRAK com timestamps — ver §6), não só patterns estáticos.

## Quando usar

- Para corrigir o comportamento de uma máquina (303, 808, 909, sampler)
  contra o original documentado — ler a tabela da máquina antes de mexer
  no motor (`crates/orb-engine/src/`).
- Para comparar um parâmetro ou função dos plugins Roland Cloud com o
  nosso código — ver §5 e a lista de material do Elton (§7).
- Para converter `.rbs` em MIDI — ver §6 e a spec completa.

## 1. Fontes (todas convertidas para .md antes de ler — Regra de Ouro)

Conversor: `~/workspace/tools/pdf-to-md/convert.py` (usar o venv do
conversor: `./venv/bin/python convert.py convert <arquivo-da-fila> --out`;
o `process` com o python do sistema falha). `.md` em
`~/workspace/tools/pdf-to-md/converted/`.

| Fonte | .md convertido |
|---|---|
| TR-909 Owner's Manual (Roland, 1983) | `tr-909-owners-manual.md` |
| TR-909 Service Notes 1ª ed. (15/06/1984) | `tr-909-service-notes.md` |
| TR-909 análise de circuito (Gazillion, 20/09/2026) | `tr-909-gazillion.md` |
| TR-909 tabela por voz (Tapechild) | `tr-909-tapechild.md` |
| TB-303 accent sweep (Robin Whittle, 1999) | `tb-303-whittle-accent.md` |
| TB-303 Software Bass Line — manual do plugin | `tb-303-roland-manual.md` |
| TR-808 hardware — manual + Service Notes | PENDENTE (análise 808/303 em andamento; pasta `research_notes/tr-808-tb-303-analise/` criada, sem conteúdo) |
| TR-808 Software — manual do plugin (2018) | `tr-808-software-manual.md` |
| TR-909 Software — manual do plugin (2018) | `tr-909-software-manual.md` |

## 2. TR-909 — tabela canônica (hardware)

| Voz | Fonte | Controles | Accent por voz | Flam |
|---|---|---|---|---|
| Bass Drum | analógico | Level, Tune, Attack, Decay | sim | sim |
| Snare Drum | analógico | Level, Tune, Tone, Snappy | sim | sim |
| Low/Mid/Hi Tom | analógico | Level, Tune, Decay (cada) | sim | sim |
| Rim Shot | analógico | Level | só Total | não |
| Hand Clap | analógico | Level | só Total | não |
| Closed Hi-Hat | sample 6-bit | Level (compartilhado), CH Decay | sim | não |
| Open Hi-Hat | sample 6-bit | Level (compartilhado), OH Decay | só Total | não |
| Crash | sample 6-bit | Level, Tune | só Total | não |
| Ride | sample 6-bit | Level, Tune | só Total | não |

- **Retrigger = restart:** TRIG é pulso 5 V/2 ms que zera contadores
  (digitais) e descarrega o VCO-1 travando a fase (analógicas) — o som
  recomeça do zero.
- **Accent — dois tipos:** Total (por passo, todas as vozes, com knob de
  intensidade) + por voz (só BD, SD, LT, MT, HT, CH). Accent **alonga o
  decay** junto com o ganho (manda tensão aos envelopes) — não é só
  volume. Passo tem 3 estados: apagado / fraco / forte (accent).
- **Flam:** só nas 5 vozes (BD/SD/toms), 8 intervalos, tempo **absoluto**
  (não escala com BPM), checado no tick sem shuffle. Primeiro hit no
  passo, segundo depois.
- **Choke CH→OH — uma voz só:** dividem o mesmo ROM e contadores; qualquer
  TRIG reinicia a voz — o CH corta o OH. Level compartilhado, decays
  separados.
- **TUNE do kick:** tempo de decay de um pitch sweep descendente
  (~30–120 ms), não pitch base. ATTACK = nível de click. Nas vozes
  sampleadas, TUNE = taxa de leitura do ROM (pitch + duração juntos).
- **Pattern/song:** troca de pattern só no início do próximo compasso
  (Manual p. 14); Track Play encadeia patterns (até 896 compassos/banco).
- **MIDI original:** mapa 35–51 (BD 35/36, RS 37, SD 38/40, CP 39, LT
  41/43, CH 42/44, MT 45/47, OH 46, HT 48/50, CC 49, RC 51; resto
  ignorado; duplicatas = tecla preta/branca). Receber: Note On = trigger
  (velocity NÃO vira volume nem accent; Note Off e vel 0 ignorados).
  Transmitir: velocity 64 (normal) / 96 (accented) — só 2 velocidades.
  Ao ligar: receber Omni, transmitir canal 11.
- **O manual NÃO dá:** tabela numérica de decay/accent em dB, nem os 8
  intervalos de flam em ms — são decisão de implementação (medir num 909
  real ou emulação de referência).

**No nosso código:** motor 909 em `crates/orb-engine/src/tr909.rs`
(KV_LT 1,2 / KV_MT 1,1 / KV_HT 1,4 / C_CP 2,3; tabela DT em
`tables::tr909_decay`, `dt()`; `simple()`/`pitched()`; `live_note_on`).
Choke CH→OH existe no 909 (multiplicador do OH em 0,996 quando o CH
toca). O sampler usa o motor de passos do 909 — ver §4.

## 3. TB-303 — accent, slide, filtro (hardware + plugin)

- **Dois envelopes (Whittle, 1999):** VEG (volume, decay fixo e longo)
  e MEG (filtro, tempo variável pelo Decay; em nota acentuada o tempo é
  curto e fixo, igual ao Decay no mínimo).
- **Accent Sweep Circuit:** na nota acentuada, o MEG soma corrente ao
  VCA (mais alto) **e** ao filtro (mais aberto), pelo pot de Accent — e
  a resposta é uma curva suave ("Wow"), não angular. **Acentos repetidos
  sobem mais alto** (o capacitor de 1 µF não descarrega entre eles) — é
  o choro da 303.
- **Env Mod nunca zera:** mesmo com o pot no mínimo, o MEG afeta o
  filtro. **Slide:** a nota ligada não dispara o envelope de novo
  (portamento; no motor: passo com slide pula o note-off).
- **Pattern:** 16 passos `{note, slide, accent, up, down, rest}` com
  flag de shuffle; defaults cutoff 20, resonance 90, envmod 20, decay
  100, accent 64, saw (`crates/orb-engine/src/tb303.rs`).
- **Plugin TB-303 Software Bass Line:** manual já convertido
  (`tb-303-roland-manual.md`) — ACCENT/SLIDE, OCTAVE DOWN/UP, SHUFFLE,
  SCALE, PLAY MODE, RANDOMIZE (GENERATE/MODIFY + UNDO), waveform
  serra/quadrada, VOLUME, VCF TRIM, POSITION LOCK TO DAW, teclado de
  preview. Lista de parâmetros e MIDI — ver a nota dos plugins
  (`research_notes/roland-cloud-plugins/nota.md`).

**No nosso código:** `crates/orb-engine/src/tb303.rs` — envelope de
accent (`+0xCBC`), feedback do envelope de accent (`+0xCEC`), cutoff
clamp, `live_note_on/off`. **Verificar:** se acentos repetidos sobem
(como o capacitor do Accent Sweep) — medir no render antes de afirmar.

## 4. TR-808 + sampler 3-M4T1C — o que já se sabe

**808 (hardware — PENDENTE a análise completa; o que o código já mostra):**
- `crates/orb-engine/src/tr808.rs` — accent por linha de step (coluna 0),
  `ACCENT_VELOCITY = 100` no note mode, choke: "every SIMPLE voice's hold
  is cleared (the choke)" (os hats se cortam), `live_note_on`. **Sem
  flam** (o hardware 808 não tem flam). Original sem MIDI (DIN sync).
- A tabela de vozes/controles do hardware 808 entra aqui quando a análise
  808/303 pousar.

**Sampler 3-M4T1C (motor 909, gaps da revisão 06/12/2026):**
- Pool de 4 vozes por lane **descarta** hits (o 909 reinicia a voz) —
  com LT 3,44 s / CC 3,43 s a 160 BPM o pool esgota em ~0,4 s.
- Sem choke CH→OH; sem song mode/latch de pattern/enable; sem MIDI
  (canal 5 sem destino); pattern selecionado não persiste (SMPL sem
  campo); no plugin o SMPL nunca é aplicado; flam usa o tick com shuffle.
- Kit desequilibrado (toms ~24 dB abaixo do BD em RMS); ganho quente +
  clip duro no master sem limitador (acento chega a ×4,0); DECAY
  inventado (τ 0,02–2,02 s), não a tabela DT do 909.
- **NÃO é bug (confirmado pelo manual):** ciclo de 3 estados do passo;
  knobs "faltando" (RS/CP sem TUNE, CC/RC sem DEC, SD sem DEC, CH/OH
  dividem HH) é o layout do próprio 909; knobs só com arrasto vertical.

## 5. Plugins Roland Cloud — TR-808 / TR-909 / TB-303 Software

Manuais oficiais (2018/2019, versão de lançamento — o VST3 do Elton pode
ter mais parâmetros). Nota completa em
`~/workspace/research_notes/roland-cloud-plugins/nota.md`.

**Arquitetura comum:** patterns × variações + kits/patches, bancos
ilimitados exportáveis como arquivo; 808/909: 128 patterns × 8 variações
(A–H) + 128 kits; 303: 64 patterns + 64 patches, 8 variações por pattern.
**Pattern-only — sem modo song/track** (o hardware compunha tracks; o
arranjo fica para a DAW). Drag & drop do pattern como MIDI ou áudio;
Position Lock to DAW; MIDI Learn (botão direito em qualquer knob);
multi-out por instrumento na DAW.

**MIDI — 808 e 909 compartilham o mesmo mapa de CCs** (um controlador
mapeia os dois sem reconfigurar): CC 9 SHUFFLE; 20–24 BD (TUNE/TONE/
**COMP**/DECAY/LEVEL); 25–29 SD (TONE/SNAPPY/**COMP**/DECAY/LEVEL);
46–57 LT/MT/HT/RS; 58–60 CP; 61–63 CH; **71 TOTAL ACCENT**; 80–82 OH;
83–85 CY (TONE/DECAY/LEVEL no 808; CC TONE no 909); 86–88 CB (808) /
RC TUNE/DECAY/LEVEL (909). Notas 35–51 = as do hardware 909; mais
24–31 Variation Select A–H e (só 909) 32 Start / 33 Stop.

**MIDI — TB-303 Software:** CC 1 VCF BEND DOWN, 11 MASTER LEVEL, 12 ENV
MOD, 16 ACCENT, 17 DRIVE DEPTH, 18 DELAY TIME, 19 DELAY LEVEL, 64 HOLD,
71 RESONANCE, 74 CUT OFF, 75 DECAY, 104 TUNING (mapa "for TB-3": DECAY
no CC 13, sem delay). Notas com KEYBOARD OFF: 60–72 variações 1–8, 73
RUN, 75 STOP, 78 GENERATE, 80 MODIFY, 82 UNDO.

**Flam em ms (documentado):** TYPE1 = 0 ms; TYPE2–9 = 20–48 ms em
passos de 4 ms — valor concreto para calibrar o nosso flam (o manual do
hardware só diz "absoluto, 8 intervalos", sem ms).

**Extras vs hardware:** WEAK, SUB STEP (duplet/triplet/quadruplet),
LAST STEP por instrumento, shuffle por instrumento, mute/solo por
instrumento, GAIN/PAN por instrumento, **COMP no BD e no SD** (CC 22/27
— compressor por voz, inexistente no hardware), INVERT/ALL, editor
visual; 303: **CONDITION** (idade simulada), **DRIVE** (tipo/tom/
profundidade), **DELAY** + TEMPO SYNC, VCF TRIM / MASTER TUNE,
**RANDOMIZE GENERATE/MODIFY** com SCALE SETTING (tônica + notas
constituintes), ROTATE/TRANSPOSE. O que o plugin **perde**: modo
track/song, DIN sync, trigger outs, CV/gate (303), tape/cartridge (909).

**Confirmar no VST3 do Elton (o manual não diz):** accent da 909 é só
TOTAL ou também por voz (e alonga o hit?); flam — quais vozes e
intervalos reais; choke CH→OH existe?; ciclo de 3 estados por passo
existe?; COMP do BD/SD — o que faz de fato; CONDITION da 303 — o que
muda; distribuição do RANDOMIZE; versão instalada; lista de parâmetros
que a DAW expõe; canal MIDI; se o plugin envia CCs.

**Caveats:** os manuais não dão faixas numéricas dos knobs nem internos
de DSP; o manual da 909 tem erros de copia-e-cola (cita "TR-808" em duas
opções; a descrição do SNAPPY é cópia da do DECAY) — não confiar
cegamente no texto.

## 6. .RBS→MIDI — a migração (spec completa em `memory/rbs-para-midi-ableton.md`)

- **Correção à premissa D9:** o `.rbs` **grava performance ao vivo** —
  tracks TRAK com timestamps (ex.: `A Taste of Haste.rbs`, 140 BPM, 177
  compassos: 3.656 eventos; cutoff da 303-1 com 916 eventos). O gravador
  que falta (D9) é só para performance **nova dentro do Reborn**.
- **Converte:** patterns 303 → notas (key 36+nota, accent vel 127,
  slide legato); 808/909 → notas GM com velocity bands; arranjo barra a
  barra; `enabled` → gate; estáticos → CCs no tick 0 (**usar TRAK tick
  0, não DEVL**); TRAK → lanes de CC; FX master CC 94–107; shuffle
  CC 108; tempo = meta Set Tempo. Saída: MIDI tipo 1, 192 PPQ, tracks
  303-1/303-2/808/909/3-M4T1C (vazia)/Master.
- **Não converte:** vintage, kits/samples do mod, racks de FX dedicados
  (só no `.rbse`), sampler, automações do host, performance nova no
  Reborn (D9).
- **Gaps no Fluxo A:** estado inicial tick-0, TRAK→CCs, tempo no
  ficheiro, dist/pcf/comp/enabled (D10), flam grace-note vs
  velocity-band, track Master + sampler vazia, verificar no Ableton.

## 7. Material do Elton — pedir / quando chegar

- **Plugins Roland (tem os 3, comprados):** ele ofereceu mandar os
  arquivos VST3 para análise. **Ficam PRIVADOS — nunca no repo nem no
  backup.** Limite honesto: nesta máquina Linux **não dá para EXECUTAR**
  plugins VST3 de Windows/macOS (não dá para ouvir nem testar ao vivo);
  dá para inspecionar estrutura/parâmetros/recursos e comparar com o
  nosso código.
- **Quando o material chegar:** comparar parâmetro por parâmetro com o
  nosso código (motor + UI) e anotar na §5 o que falta/diverge.
- **.RBS dele (2000–2004):** chegaram no Drive 06/12 14:41 (pasta
  `1Zuf2kVqnFKzHohWRQczHTpCvvnSbMpVR`, 19 .RBS: 2002 Arrogancia,
  Arrogancia Rmx, MORFINA, JEOVÁ, Eb@ss, Eb@ss Rmx, Pandeiro Remix,
  Pandeiro Remix2, ILEGAN; 1997 Cancan, Plateu, Piano Bar; 2006
  Pandeiro, Bumbo; 2024 AC1D 1L3G4N, ILEGAN; + São Paulo e 4- Binha) —
  `Arrogancia.rbs` baixado (`~/workspace/rbs-elton/`); dump no arquivo
  real lançado 14:41; revalidar a spec §6 contra ele quando o dump
  voltar (o formato é o mesmo; mudam valores, patterns e densidade
  dos TRAK).

## 8. Correções priorizadas (o que aplicar primeiro)

1. **Sampler retrigger = restart** (uma voz por lane; pool de 4 vira
   teto, nunca descarte) — acaba com o sumiço de hits.
2. **Choke CH→OH no sampler** (uma voz só, como o 909).
3. **Accent alonga o decay + Total vs por-voz** (só 6 vozes têm accent
   próprio) — o groove acentuado do 909.
4. **Flam absoluto, só 5 vozes, no tick sem shuffle.**
5. **Latch de pattern na virada do compasso** (+ song mode no sampler).
6. **MIDI canal 5 com o mapa original 35–51** — Decide: alinhar ou
   manter o 36+i do sampler (hoje: 36..46, AC = accent).
7. **Trim por lane + limiter/soft-clip no master** (medir por render
   solo, não por duração).
8. **303: verificar o Accent Sweep com acentos repetidos** (subir como
   o capacitor) e o Env Mod que nunca zera.
9. **Fluxo A (Converter para MIDI):** arranjo barra a barra, TRAK→CCs,
   tick-0, tempo no ficheiro, verificar no Ableton (gaps §6).
10. **Flam calibrado em ms** (plugin: TYPE1 0 ms, TYPE2–9 20–48 ms em
    passos de 4 ms) — aplicar aos 8 intervalos do nosso flam.
11. **Mapa de CCs compartilhado 808/909 do plugin** (CC 9, 20–29, 46–63,
    71, 80–88) como referência de MIDI do Reborn — um controlador mapeia
    os dois.
12. **COMP no BD/SD (CC 22/27) e extras do plugin** — investigar no VST3
    do Elton; RANDOMIZE da 303 com SCALE SETTING como modelo para a
    Reborn AI gerar patterns.

## 9. O que NÃO fazer

- **Não reproduzir os manuais** — citar e referenciar (fonte + seção).
- **Não baixar binário pirata/crack** — os plugins são comerciais; o
  Elton tem os originais.
- **Não commitar os VST3 dele** — ficam privados, fora do repo e do
  backup.
- **Não inventar valores** que o manual não dá (decay/accent em dB,
  intervalos de flam em ms) — são decisão de implementação, medir num
  909 real ou emulação de referência.
