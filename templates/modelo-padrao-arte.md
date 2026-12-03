# Modelo padrão da arte — Hora Política — 1080×1080

**Versão:** 1.0 — 03/12/2026
**Base:** arquivos oficiais em `assets-oficiais/` (logo Hora Política, JC, P30).
**Formato:** 1080 × 1080 px, arte estática, feed. Não misturar com Reels ou vídeos.

## Diagramação profissional — zonas fixas

A arte tem sempre a mesma grade, para o leitor reconhecer o veículo à primeira vista. Nada muda de lugar de uma notícia para outra — só mudam foto, título e subtítulo.

```
┌─────────────────────────────────────┐
│ TOPO — IDENTIDADE  (0–180 px)      │
│ fundo azul escuro #0B2A6B           │
│ logo Hora Política, centralizada,   │
│ legível, sem cortar o relógio       │
├─────────────────────────────────────┤
│ FOTO  (180–700 px)                  │
│ foto pertinente à notícia,          │
│ preservada, sem alterar rostos,    │
│ sem filtro que mude o registro      │
├─────────────────────────────────────┤
│ TÍTULO + SUBTÍTULO  (700–920 px)    │
│ fundo branco ou azul escuro,        │
│ título em negrito, alto contraste,  │
│ subtítulo menor, sem texto cortado  │
├─────────────────────────────────────┤
│ BARRA DE APOIO  (920–1080 px)       │
│ fundo escuro, distinguível do       │
│ editorial; JC à esquerda,           │
│ P30 à direita, ambos legíveis       │
└─────────────────────────────────────┘
```

## Regras de diagramação

- **Hierarquia:** título maior que subtítulo; título com no máximo 8–10 palavras, legível em tela pequena.
- **Margens:** mínimo de 48 px em todos os lados; nada encostado na borda.
- **Contraste:** texto sempre com contraste alto sobre o fundo; nunca texto claro sobre foto clara sem faixa de fundo.
- **Foto:** nunca cobrir rostos nem elementos centrais com título, logo ou barra. Se a foto não permitir isso, trocar a foto ou marcar HOLD_VISUAL.
- **Logo:** usar somente `logo-hora-politica-litoral-norte.jpg`, sem redesenhar, sem trocar cores, sem cortar.
- **Marca-d'água:** logo oficial em baixa opacidade num canto da foto, sem cobrir rostos ou texto. Arquivo separado ainda não enviado — ver `assets-oficiais/README.md`.
- **Barra de apoio:** somente JC + P30, lado a lado, no rodapé. Não incluir AGMED ou FAVENI na barra atual. A barra deve ser visualmente distinguível do conteúdo editorial — não pode parecer parte da matéria.
- **Cores:** azul escuro, vermelho, branco — as cores da logo. Amarelo só como detalhe, nunca como fundo de texto.
- **Texto:** português correto, sem erro, sem texto cortado, sem excesso de texto. Se o título não couber, encurtar o título, nunca reduzir a fonte até ficar ilegível.

## Checklist antes de publicar a arte

- [ ] 1080×1080?
- [ ] Logo oficial correta e visível?
- [ ] Marca-d'água presente, sem cobrir rosto ou texto?
- [ ] Barra de apoio com JC + P30, legível?
- [ ] Foto pertinente e preservada?
- [ ] Título legível, sem texto cortado, sem distorcer o fato?
- [ ] Sem erro de português?
- [ ] A arte não parece propaganda institucional?

Se qualquer item falhar: **HOLD_VISUAL**, registrar o motivo no log, não publicar nas redes.
