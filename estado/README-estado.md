# Estado da automação — como atualizar os logs

**Fuso:** America/Sao_Paulo. **Grade:** 06h, 08h, 10h, 12h, 14h, 16h, 18h, 20h, 22h.
**Arquivos:** `log-slots.csv`, `log-publicacoes.csv`, `dedup.json` (nesta pasta).

## 1. Como atualizar os logs a cada slot

### `log-slots.csv` — uma linha por slot por canal

Colunas: `data,slot_hora,canal,pauta_titulo,estado,hora_publicacao,link_ou_id,erro_ou_motivo,evidencia`

- **Uma linha por slot e por canal.** Um slot pode gerar até 3 linhas: `portal`, `facebook`, `instagram` (cada canal tem estado próprio).
- `data`: `AAAA-MM-DD`. `slot_hora`: `06h`, `08h`, etc.
- `estado`: um de `PUBLISHED`, `HOLD`, `HOLD_VISUAL`, `FAILED`, `MISSED`, `PENDING`, `NO_EVIDENCE`.
- `hora_publicacao`: hora efetiva confirmada (ex.: `10:04`); deixar vazio se não publicado.
- `link_ou_id`: link ou ID da publicação quando houver; vazio se não publicado.
- `erro_ou_motivo`: motivo da retenção/falha (ex.: `sem pauta verificada`, `fonte insuficiente`, `arte sem logo oficial`, `erro de API: ...`).
- `evidencia`: o que foi consultado para determinar o estado (ex.: `link da publicação`, `log da plataforma`, `fonte X aberta em ...`).
- Preencher a linha do slot **assim que o slot for resolvido** — não deixar slots do dia sem linha.
- Nunca apagar linhas antigas. Correção se faz com nova linha ou nota no campo de motivo, preservando o histórico.

### `log-publicacoes.csv` — só publicações confirmadas

Colunas: `data,slot_hora,titulo,slug,url_fonte,hash,canal,link_publicacao,id_publicacao,estado`

- Registrar **uma linha por publicação confirmada, por canal**.
- `hash`: hash do conteúdo/fonte usado na checagem de duplicação (ver seção 2).
- `estado` aqui é normalmente `PUBLISHED`; se uma publicação confirmada for depois removida/corrigida, registrar o novo estado sem apagar a linha original.
- Nada entra neste arquivo sem evidência (link ou ID da publicação).

### `dedup.json` — antiduplicação

Estrutura:

```json
{"publicados": [], "fontes_ja_usadas": [], "titulos_ja_usados": []}
```

- `publicados`: lista de objetos com `slug`, `titulo`, `url_fonte`, `hash`, `canal`, `data`, `slot_hora` e `link_publicacao` de cada publicação confirmada.
- `fontes_ja_usadas`: lista de URLs de fontes já utilizadas.
- `titulos_ja_usados`: lista de títulos (ou slugs) já publicados.
- Atualizar o `dedup.json` **no mesmo momento** em que se registra a publicação no `log-publicacoes.csv`.

## 2. Como checar duplicação antes de publicar

Antes de publicar qualquer pauta, verificar os três critérios — basta um deles bater para considerar duplicado:

1. **URL da fonte:** a `url_fonte` já está em `fontes_ja_usadas`? (Mesma fonte = mesmo fato já coberto.)
2. **Título/slug:** o título ou o `slug` já está em `titulos_ja_usados` ou em `publicados`? (Mesmo assunto com título igual ou muito semelhante.)
3. **Hash:** o `hash` do conteúdo (título + fonte + fato principal) já existe em `publicados`? (Mesmo conteúdo com título reescrito.)

Se duplicado: **não publicar novamente**. Registrar o slot como `HOLD` com motivo `duplicado: <referência à publicação original>` no `log-slots.csv`. Não cancelar o slot por causa de publicação manual — impedir somente a duplicação do conteúdo; se houver outra pauta verificada, usar a outra pauta no slot.

## 3. Regra de ouro — nunca declarar PUBLISHED sem evidência

- `PUBLISHED` exige **link ou ID da publicação** no canal correspondente.
- Agendamento, rascunho, chamada de API ou tarefa agendada **não** são prova de publicação.
- Se não há evidência suficiente para determinar o resultado, o estado é `NO_EVIDENCE` — nunca `PUBLISHED`.
- Em caso de dúvida, prefira `HOLD` (factual) ou `HOLD_VISUAL` (arte) a publicar algo incorreto.
