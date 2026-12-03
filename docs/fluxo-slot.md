# Fluxo de um slot — passo a passo

**Fuso:** America/Sao_Paulo. **Grade:** 06h, 08h, 10h, 12h, 14h, 16h, 18h, 20h, 22h.
**Modo:** publicar sozinho, com HOLD em qualquer dúvida. Sem etapa de aprovação humana prévia.

## Passo 0 — Checar o robô antigo (antiduplicação, antes de tudo)

Antes de pesquisar qualquer pauta, leia no repositório do portal
`williamserra05/litoral-norte-em-foco`:
`public/automation/hora-politica-status.json` e
`public/automation/slot-ledger.json`.

- Se o robô antigo do GitHub já preparou uma matéria para o slot de
  hoje (mesma data + horário, ex.: `2026-12-03|06:00`), **USE essa
  matéria e NÃO crie uma segunda** — publique as redes a partir dela
  e registre o fato no log.
- O workflow antigo (`.github/workflows/hora-politica-auto.yml`) deve
  ficar **desligado** pelo responsável na interface do GitHub
  (Actions > workflow > Disable workflow); o Muse não consegue
  editá-lo. Esta checagem existe para o período de transição e para
  qualquer reativação acidental.

## Passo 1 — Descobrir

- Pesquisar pautas atuais de interesse público no Litoral Norte (Balneário Pinhal, Cidreira, Palmares do Sul, Balneário Quintão, Tramandaí, Osório, Magistério).
- Priorizar: acontecimentos recentes, serviços e decisões públicas, obras, saúde, educação, segurança, emprego, eventos, meio ambiente.
- Eliminar pautas repetidas ou sem valor público.
- Não depender exclusivamente de releases oficiais ou de uma única fonte.

## Passo 2 — Verificar

- Abrir as fontes originais (sites oficiais, órgãos públicos, veículos confiáveis).
- Confirmar datas (não confundir data da postagem com data do acontecimento), nomes, cargos, números e declarações.
- Buscar **2ª fonte independente** quando possível.
- Para comunicados oficiais, identificar que a informação foi divulgada pelo órgão.
- Para acidentes, ocorrências policiais e denúncias: não publicar nomes, causas ou detalhes não confirmados.
- Registrar: título/assunto, município, data do fato, data da fonte, fonte original e link, fontes adicionais, fatos confirmados, pontos não confirmados, relevância e risco.
- **Nunca inventar fatos, falas, números, fontes ou imagens documentais.**

## Passo 3 — Decisão editorial: APROVAR / HOLD / HOLD_VISUAL

| Decisão | Quando |
|---|---|
| **APROVAR** | Pauta com interesse público e base factual suficiente; fontes abertas e conferidas; sem divergência não resolvida. Segue para produção. |
| **HOLD** | Falta de pauta segura, fonte insuficiente, divergência entre fontes, risco de desinformação ou dúvida factual relevante. Não publicar; registrar o motivo no log. |
| **HOLD_VISUAL** | A matéria está aprovada, mas a arte falhou na inspeção visual (logo, marca-d'água, barra de apoio, foto ou legibilidade). Ver `templates/arte-1080x1080.md`. |

- Se não houver pauta segura para o slot, a decisão é **HOLD** — nunca inventar conteúdo para preencher horário.
- Uma publicação manual não consome, desloca ou cancela o slot; só serve para a checagem de duplicação (Passo 5).

## Passo 4 — Produzir

- **Matéria do portal:** usar `templates/materia.md` (frontmatter completo + blocos TÍTULO, SUBTÍTULO, MATÉRIA, TAGS, LEGENDA, SEO).
- **Legenda social:** usar `templates/legenda-social.md` — sem URL externa, CTA nativa "Leia mais no Hora Política RS", hashtags moderadas.
- **Arte 1080×1080:** seguir `templates/arte-1080x1080.md`. Sem os arquivos oficiais de logo, marca-d'água e barra de apoio, a arte é **HOLD_VISUAL**.
- Revisar o checklist rápido (editorial, site, redes, arte, automação) do `MANUAL_SIMPLIFICADO.md`, seção 12.

## Passo 5 — Antiduplicação

Antes de publicar, checar em `estado/dedup.json` e `estado/log-publicacoes.csv`:

1. A URL da fonte já foi usada?
2. O título/slug já foi publicado?
3. O hash do conteúdo já existe?

Se qualquer um bater: **não publicar novamente**. Registrar `HOLD` com motivo `duplicado: <referência>` e, se houver outra pauta verificada, usá-la no slot.

## Passo 6 — Publicar / registrar (por canal)

Publicar e confirmar **cada canal separadamente** (portal, Facebook, Instagram). Registrar uma linha por canal em `estado/log-slots.csv`.

### Passo do portal — publicar no formato PagesCMS

- **Repositório do portal (verdadeiro, privado):**
  `williamserra05/litoral-norte-em-foco`. O repositório público
  `williamserra05/hora-politica-RS-litoral-norte` é só arquivo de
  documentação do Muse v2 — **não é o portal**.
- **Foto de capa:** enviar primeiro para `public/uploads/` no mesmo
  repositório (o PagesCMS usa `public/uploads` como entrada e
  `/uploads` como saída).
- **Matéria:** criar o arquivo
  `src/content/noticias/AAAA-MM-DD-slug.md`, no formato exato do
  PagesCMS (`.pages.yml`): frontmatter com `title`, `subtitle`,
  `status: published`, `date: AAAA-MM-DD`,
  `publishAt: AAAA-MM-DDT<HH:MM>` (hora do slot, America/Sao_Paulo),
  `category` (politica|cidades|cultura|entrevistas|videos|vozes),
  `city` (da lista do `.pages.yml`), `author: Redação Hora Política`,
  `image: /uploads/<arquivo-da-foto>`, `source: Hora Política`,
  `featured`/`lead` conforme o caso, e o corpo em Markdown.
  Ver `templates/materia.md`.
- **Confirmar:** ler o arquivo de volta no repositório. O site
  atualiza sozinho após o envio; conferir a página ao vivo alguns
  minutos depois e registrar o link no log.
- **Cópia:** gravar também uma cópia do Markdown em
  `~/workspace/hora-politica/` e no repositório de documentação
  `williamserra05/hora-politica-RS-litoral-norte` (arquivo, não portal).
- **Não afirmar publicação ao vivo no portal** sem evidência
  (arquivo confirmado + página ao vivo conferida).
- Não alterar DNS, hospedagem, repositório ou deploy sem autorização e sem diagnóstico.

### Redes sociais (publicação direta via Muse)

- **Destinos obrigatórios, somente Hora Política:** Instagram **@horapoliticalitoralrs** e Página do Facebook do **Hora Política**. **Nunca** publicar notícias no Instagram @williamserra05, no Facebook pessoal de William Serra, nem no Threads @williamserra05.
- Publicar diretamente pelo Muse nas contas acima, sem Metricool e sem ponte externa.
- Legenda sem URL externa (CTA nativa).
- Confirmar a publicação em cada canal individualmente e registrar link/ID no log.
- **Página do Facebook:** verificada em 03/12/2026 após a conexão do Meta Business Manager — a Página **Hora Política** aparece na lista de Páginas gerenciadas. Publicar na Página; se a verificação falhar num slot, registrar `HOLD` com o motivo no canal `facebook`. Não usar a conta pessoal como substituto.

## Passo 7 — Registro

- Registrar a publicação confirmada em `estado/log-publicacoes.csv` (uma linha por canal) e atualizar `estado/dedup.json` (URL, título/slug e hash) no mesmo momento.
- Completar a linha do slot em `estado/log-slots.csv` com estado, hora efetiva, link/ID, motivo e evidência.
- **Só marcar `PUBLISHED` com evidência real (link ou ID).** Agendamento, rascunho ou chamada de API não são prova.
- Sem evidência suficiente: `NO_EVIDENCE` — nunca `PUBLISHED`.

## Passo 8 — Auditoria diária (22h30)

- Auditoria somente de leitura dos nove slots do dia, às 22h30 (America/Sao_Paulo).
- Para cada slot: horário, canal, pauta/título, estado, hora efetiva, link/ID, erro/motivo, evidência consultada.
- Conferir o portal no repositório `williamserra05/litoral-norte-em-foco` (últimas matérias em `src/content/noticias`, mais `public/automation/hora-politica-status.json` e `slot-ledger.json` — sinalizar se o robô antigo preparou algo para algum slot). Não usar o repositório público `williamserra05/hora-politica-RS-litoral-norte` como fonte do portal.
- Resumo final: publicados, retidos, falhas, perdidos, sem evidência, duplicações detectadas, problemas recorrentes.
