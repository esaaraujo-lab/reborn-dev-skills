# QC Reborn 338

Certifica que uma tarefa/etapa terminada está de acordo com o roadmap e o plano de implantação, antes de ser reportada como pronta. Usar SEMPRE que terminar uma tarefa — o agente roda esta skill antes de reportar "pronto", e o agente principal roda de novo no relatório de conclusão antes de integrar.

## Fontes (ler antes de certificar)

- `ROADMAP.md` na raiz do repo (marcos, fases, ordem) — `~/workspace/src/OpenRB-338/ROADMAP.md`
- `memory/state.md` (estado atual, decisões, vermelhos conhecidos)
- O plano da tarefa: `memory/t9-rack.md` (T9 modular), `memory/rack-interaction-plano.md` (Módulo 5), `memory/vst3-plano.md` + `memory/vst3-host-pesquisa.md` (T10 host VST3), `memory/vst-plugin-suite-plano.md` (T11 suíte VST), `memory/t10-daw.md`
- Os critérios de aceitação da tarefa (brief do agente / tarefa do backlog)

## Checklist

1. **Roadmap:** o trabalho corresponde ao marco/fase e à ordem do `ROADMAP.md`; nada de fase posterior foi contrabandeado; nada da fase atual ficou faltando.
2. **Plano:** cada critério de aceitação verificado COM EVIDÊNCIA (comando + saída), não afirmado. Um critério sem evidência é um critério não cumprido.
3. **Gates:** `scripts/qc.sh --ui` verde exceto as 9 falhas pré-existentes conhecidas (1 `part_textures` 188 vs 189 + 2 `skin` + 6 `wired`); comparar antes/depois com `--no-fail-fast` — a lista não pode aumentar. Formatação com o nightly pinado `nightly-2026-10-18`; clippy wasm; engine + orb-ui verdes.
4. **Compatibilidade:** músicas antigas byte-idênticas (`corpus_golden` verde); `.rbs` abre no ReBirth comum com os padrões, sem erro; `.rbse` é um `.rbs` válido + chunk extra; sem salvar `.rbs` + `.rbse` lado a lado; ação "Exportar .rbs padrão" existe.
5. **Skins:** só a moderna muda, salvo se a tarefa disser o contrário; a clássica fica congelada no `15b3197` (sem fileira de sampler); nada de SVG esticado; erros de rótulo da IA nos mockups NUNCA vão para a tela real; cores da moderna são os hex extraídos do mockup aprovado.
6. **Regras do repo:** um commit por tarefa; assunto `<área>: <o quê>` com no máximo 72 caracteres, sem `#N`; agentes nunca empurram para o main e nunca disparam deploys do Pages; `memory/state.md` atualizado; docs atualizados onde o plano exige.
7. **Sem regressões:** a lista das 9 falhas não mudou; nenhuma falha nova; nenhum arquivo não commitado deixado para trás (salvo os que a tarefa possui).
8. **Decisões:** qualquer `Decide` registrado em `state.md` com contexto, opções e recomendação — o agente NUNCA decide sozinho o que é do Elton.

## Veredito

- **APROVADO:** todos os itens passam com evidência → pode reportar a tarefa como pronta.
- **REPROVADO:** listar cada defeito com arquivo:linha e corrigir antes de reportar. Um reprovado não é reportado como pronto.

## Quando rodar

No fim de CADA tarefa/etapa, antes do relatório de conclusão. Também vale para trabalho feito pelo agente principal: rodar a skill antes de dizer ao Elton que algo está pronto.
