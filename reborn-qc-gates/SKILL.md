# QC e gates do Reborn 338

Como verificar que um trabalho está pronto para integrar. Rodar no fim de CADA tarefa, antes do relatório de conclusão (ver também a skill `qc-reborn-338`, que certifica contra roadmap + plano).

## O script de gates

- `scripts/qc.sh [--ui]` — roda os gates e escreve `docs/status.json` (ver `docs/dashboard.html`).
- O que roda: `cargo fmt --all --check`, `cargo clippy --target wasm32-unknown-unknown -p orb-web --all-targets -- -D warnings`, `cargo test -p orb-engine` (+ `cargo test -p orb-ui` com `--ui`).
- **`scripts/qc.sh --ui` NÃO roda nesta VM** (sem headers ALSA). Os gates da `orb-ui` precisam de VM quieta ou de re-rodar alvo por alvo.

## Comandos de gate (um por vez, VM quieta)

```sh
export PATH="$HOME/.cargo/bin:$PATH"
export CARGO_INCREMENTAL=0
cargo +nightly-2026-10-18 fmt --all --check   # nightly pinado do CI; stable não impõe 100 colunas
cargo clippy --all-targets -- -D warnings
cargo check -p orb-ui
cargo test -p orb-engine --test corpus_golden  # tem que ficar 4/4
cargo test -p rbs
CARGO_BUILD_JOBS=1 cargo test -p orb-ui --lib <alvo>  # suíte lib da UI é a que mais sofre SIGTERM
```

## Falhas conhecidas (baseline — a lista NÃO pode crescer)

- **9 falhas pré-existentes no main:** 1 `part_textures` + 2 `skin` + 6 `wired` (em `cargo test -p orb-ui`).
- **`frame_cost`** virou a 10ª após o clone da 303 (painel com 805–846 shapes vs teto 680/650 de 2026-10-30). Decide pendente do Elton: subir o teto ou reduzir shapes.
- Regra: o trabalho NÃO pode aumentar essa lista. Comparar antes/depois com `--no-fail-fast`.

## Muro da VM (limite conhecido, não é defeito do código)

- Builds completos de teste da `orb-ui` são mortos por SIGTERM/SIGKILL sob carga (1,5 CPU compartilhada, ~6 GB RAM). Mitigação: VM quieta, `CARGO_BUILD_JOBS=1`, um alvo por vez, retomar do cache quente.
- **Nunca dois builds cargo em paralelo.** `scripts/qc.sh --ui` não roda aqui (sem ALSA).

## Regra do revisor (inegociável)

- O supervisor NUNCA se auto-revisa. Antes de oferecer um merge, um **revisor independente (só leitura)** re-confere o branch contra a **ordem ORIGINAL do Elton (as palavras dele)**, COM EVIDÊNCIA, e devolve veredito merge/devolver com os defeitos (arquivo:linha).
- Um agente nunca decide o que a tarefa não resolve — vira uma decisão proposta (`Decide`), não uma escolha dele.
- Nada entra na integração sem revisor MERGE + QC APROVADO.
- **QC valida com a skill de dev (Elton, 06/12/2026 16:53):** o QC
  usa a `skill-master-desenvolvimento` como referência, além da
  `qc-reborn-338` (build, testes, gates). O veredito tem que CITAR a
  skill de dev — não basta a substância dos gates bater com a lista
  dela. Observação de um revisor (06/12/2026, fix do foco): o QC citou
  só a `qc-reborn-338`, sem menção à skill de dev — a substância estava
  certa, mas a citação faltou; anotado no `state.md` como observação de
  processo, não defeito.

## Regras de commit e merge

- Um commit por tarefa; assunto `<area>: <what>`, ≤72 caracteres; áreas `engine,player,cli,ui,tools,tests,docs,backlog`; sem `#N`; corpo Change / Result / Testing / `Task: task-NNN` / atribuição.
- Agentes nunca dão push no main e nunca disparam deploys do Pages. Commit + push no branch após cada passo (ordem do Elton, 16:12) para não perder progresso se a VM resetar.
- Integração: um item por vez no main → deploy por item → verificação ao vivo no site antes do próximo (ver `memory/plano-sequencial.md`).

## Compatibilidade (parte do QC)

- Músicas antigas byte-idênticas (`corpus_golden` verde).
- `.rbs` abre no ReBirth comum, sem erro. `.rbse` é um `.rbs` válido + chunk extra. Ação "Exportar `.rbs` padrão" existe.
- Skins: só a moderna muda (classic congelada no `15b3197`); nada de SVG esticado.
