# Hora Política — Automação simplificada (v2)

**Versão:** 2.0 (simplificada) — 03/12/2026
**Base:** Manual de Transferência Operacional v1.0 (03/12/2026)
**Portal:** https://horapoliticars.com.br
**Responsável editorial:** William Rondon Vieira (William Serra)
**Repositório do portal (verdadeiro, privado):** `williamserra05/litoral-norte-em-foco`
**Repositório de documentação do Muse v2 (arquivo, não portal):** `williamserra05/hora-politica-RS-litoral-norte`
**Região:** Litoral Norte do Rio Grande do Sul — Balneário Pinhal, Cidreira, Palmares do Sul, Balneário Quintão, Tramandaí, Osório, Magistério e demais localidades do Litoral Norte.
**Fuso:** America/Sao_Paulo

> Correção (03/12/2026, 20:27): o repositório citado no manual v1.0,
> `williamserra05/litoral-norte-em-foco`, **existe sim** — é privado,
> e o painel manual do portal (PagesCMS) edita exatamente ele:
> https://app.pagescms.org/github/williamserra05/litoral-norte-em-foco/main
> O repositório `williamserra05/hora-politica-RS-litoral-norte` é só o
> arquivo público de documentação do Muse v2, não o portal.

## Visão v2 — o que mudou

O motor único da automação é o **Muse**. Não há Metricool, não há ponte
externa de agendamento/publicação, não há serviço intermediário entre o
Muse e os canais. A publicação social é feita diretamente pelo Muse nas
contas já conectadas (Instagram e Página do Facebook do Hora Política),
e a publicação no portal é feita pelo Muse enviando a matéria no
formato PagesCMS para o repositório privado
`williamserra05/litoral-norte-em-foco` (foto em `public/uploads/`,
matéria em `src/content/noticias/AAAA-MM-DD-slug.md`).

O workflow antigo do GitHub (`.github/workflows/hora-politica-auto.yml`,
em `litoral-norte-em-foco`) deve ficar **desligado** — quem desliga é
o responsável, na interface do GitHub (Actions > workflow > Disable
workflow); o Muse não consegue editar arquivos de workflow. Cada slot
começa checando `public/automation/hora-politica-status.json` e
`public/automation/slot-ledger.json` nesse repositório: se o robô
antigo já preparou matéria para o slot, usa-se aquela e não se cria
uma segunda.

O fluxo completo do manual v1.0 (10 etapas) foi condensado em 4 passos:

| Passo | O que acontece |
|---|---|
| 1. Descobrir | Pesquisar pautas atuais de interesse público no Litoral Norte, priorizando fontes oficiais e veículos confiáveis. |
| 2. Verificar | Abrir as fontes originais, confirmar datas, nomes, cargos e números; buscar 2ª fonte quando possível; decidir APROVAR ou HOLD. |
| 3. Produzir | Redigir a matéria do portal, a legenda social e a arte 1080×1080; checar duplicação antes de publicar. |
| 4. Publicar / Registrar | Publicar nos canais, confirmar com evidência (link/ID) e registrar o resultado nos logs de estado. |

## Grade oficial

Nove slots por dia, a cada 2 horas, fuso America/Sao_Paulo:

**06h — 08h — 10h — 12h — 14h — 16h — 18h — 20h — 22h**

- Publicações manuais **não** consomem, substituem, pausam, deslocam ou cancelam slots da automação.
- Uma publicação manual só serve para evitar duplicação do mesmo conteúdo.
- Reels, vídeos e produção audiovisual são fluxos separados e não usam estes slots.
- Se não houver pauta segura para um slot, registre **HOLD** com o motivo. Nunca invente conteúdo para preencher horário.

## Estados de slot

| Estado | Significado |
|---|---|
| `PUBLISHED` | Publicação confirmada no canal, com evidência (link ou ID). |
| `HOLD` | Não publicado por falta de pauta segura, fonte insuficiente ou decisão editorial. |
| `HOLD_VISUAL` | Arte reprovada na inspeção visual (logo, marca-d'água, barra de apoio, foto ou legibilidade). |
| `FAILED` | Tentativa executada e falhou, com erro identificável. |
| `MISSED` | Horário passou sem execução ou sem publicação, após verificação. |
| `PENDING` | Execução ainda não concluída. |
| `NO_EVIDENCE` | Não há logs ou evidência suficiente para determinar o resultado. |

Regras duras:

- Nunca declarar `PUBLISHED` sem evidência concreta (link ou ID da publicação).
- `NO_EVIDENCE` não é `PUBLISHED`.
- Na dúvida factual ou visual, HOLD é preferível a publicar algo incorreto.

## O que está funcional

- **Motor Muse:** pesquisa, verificação, redação e publicação direta (portal, Instagram, Facebook).
- **Portal ao vivo:** publicação pelo Muse no formato PagesCMS para `williamserra05/litoral-norte-em-foco` (foto em `public/uploads/`, matéria em `src/content/noticias/AAAA-MM-DD-slug.md`, `status: published`). O site atualiza sozinho após o envio; confirmar lendo o arquivo de volta e conferindo a página ao vivo.
- **Grade, estados e regras editoriais:** definidos e herdados do manual v1.0, documentados nesta base.
- **Templates e logs:** prontos em `templates/` e `estado/` (ver estrutura abaixo).
- **Auditoria diária 22h30:** rotina somente de leitura dos nove slots (ver `docs/fluxo-slot.md` e `MANUAL_SIMPLIFICADO.md`).

## O que está bloqueado / pendente

| Bloqueio | Detalhe |
|---|---|
| Workflow antigo do GitHub | `.github/workflows/hora-politica-auto.yml` em `litoral-norte-em-foco` deve ficar **desligado** pelo responsável na interface do GitHub (Actions > Disable workflow). O Muse não consegue editá-lo (o App do GitHub não tem permissão de workflow). Enquanto ligado, ele pode duplicar slots. |
| Arte oficial | **Recebida 03/12/2026:** logo Hora Política, JC e P30 em `assets-oficiais/`. Barra vigente: JC + P30. Marca-d'água separada ainda não enviada — usar logo em baixa opacidade até lá. Modelo padrão em `templates/modelo-padrao-arte.md`. |
| Página do Facebook | **Verificada em 03/12/2026** após a conexão do Meta Business Manager. Página Hora Política gerenciada. **Nunca publicar notícias na conta pessoal de William Serra como substituto.** |
| Destinos de publicação | Somente Página do Facebook do Hora Política e Instagram @horapoliticalitoralrs. Nunca @williamserra05 (Instagram/Threads) nem Facebook pessoal. |

## Estrutura desta base

```
hora-politica/
├── README.md                    # este arquivo
├── MANUAL_SIMPLIFICADO.md       # versão curta do manual v1.0
├── templates/
│   ├── materia.md               # template de matéria do portal
│   ├── legenda-social.md        # template de legenda sem URL externa
│   └── arte-1080x1080.md        # especificação da arte + bloqueio visual
├── estado/
│   ├── log-slots.csv            # estado de cada slot (9/dia)
│   ├── log-publicacoes.csv      # publicações confirmadas
│   ├── dedup.json               # antiduplicação (URLs, títulos, hashes)
│   └── README-estado.md         # como atualizar os logs
└── docs/
    ├── fluxo-slot.md            # passo a passo de um slot
    └── sem-metricool.md         # nota: Metricool removido
```

## Regra de ouro

**Não inventar fatos, falas, números, fontes ou imagens documentais.
Se não houver notícia suficientemente verificada para um slot, HOLD e
registre o motivo.**
