---
title: ""
subtitle: ""
seoTitle: ""
seoDescription: ""
status: published
date: ""
publishAt: ""
category: ""
city: ""
author: "Redação Hora Política"
image: ""
imageAlt: ""
tags: ""
service: false
source: "Hora Política"
featured: false
lead: false
---

# TÍTULO

<!-- Título objetivo, forte e fiel aos fatos. Não prometer mais do que a matéria comprova. -->

# SUBTÍTULO

<!-- Linha fina que acrescente informação ao título. -->

# MATÉRIA

<!-- Lead: o que aconteceu, quem está envolvido, onde, quando e por quê/como.
Desenvolvimento em ordem lógica, com contexto, dados e declarações atribuídos às fontes.
Contraponto quando a pauta exigir. Fechamento informativo, sem opinião disfarçada.
Não inventar fatos, falas, números ou fontes.
Este corpo é o campo `body` do PagesCMS: é o texto da matéria, em Markdown. -->

# TAGS

<!-- Tags relevantes, separadas por vírgula. Ex.: Balneário Pinhal, Litoral Norte, saúde -->

# LEGENDA

<!-- Legenda social curta, sem URL externa. Ver templates/legenda-social.md.
CTA nativa: "Leia mais no Hora Política RS". -->

# SEO

<!-- Título SEO: -->
<!-- Meta description: (objetiva, sem clickbait) -->
<!-- Slug: (curto, legível e descritivo — é o nome do arquivo, não um campo do frontmatter) -->
<!-- Categoria: -->
<!-- Município: -->
<!-- Texto alternativo da imagem: -->
<!-- Imagem de compartilhamento: -->

---

## Formato PagesCMS — onde isto vai

- **Repositório do portal (verdadeiro, privado):** `williamserra05/litoral-norte-em-foco`.
- **Arquivo:** `src/content/noticias/AAAA-MM-DD-slug.md` — o slug é o nome do arquivo, no formato `{year}-{month}-{day}-{slug}.md`.
- **Foto de capa:** enviar primeiro para `public/uploads/` no mesmo repositório; no frontmatter, `image: /uploads/<arquivo>`.
- **Configuração:** `.pages.yml` desse repositório.
- O repositório público `williamserra05/hora-politica-RS-litoral-norte` é só arquivo de documentação do Muse v2 — **não é o portal**. Uma cópia do Markdown pode ser guardada lá, como arquivo, mas isso não publica no portal.

## Campos do frontmatter (exatos do `.pages.yml`)

| Campo | Preenchimento |
|---|---|
| `title` | Igual ao TÍTULO da matéria. Obrigatório. |
| `subtitle` | Igual ao SUBTÍTULO / linha fina. |
| `seoTitle` | Opcional. Versão mais curta da manchete para o Google; vazio = o portal cria automaticamente. |
| `seoDescription` | Opcional. Resumo do principal em uma frase; vazio = o portal usa a linha fina. |
| `status` | `published` para publicar no portal; `draft` só salva no GitHub sem exibir. Obrigatório. |
| `date` | Data da publicação, formato `AAAA-MM-DD`. Ex.: `2026-12-03`. Obrigatório. |
| `publishAt` | Data e horário da publicação, formato `AAAA-MM-DDT HH:MM` (hora do slot, America/Sao_Paulo). Ex.: `2026-12-03T10:00`. |
| `category` | Uma de: `politica`, `cidades`, `cultura`, `entrevistas`, `videos`, `vozes`. Obrigatório. |
| `city` | Da lista do `.pages.yml`: Balneário Pinhal, Cidreira, Tramandaí, Imbé, Osório, Palmares do Sul, Capivari do Sul, Capão da Canoa, Xangri-Lá, Torres, Arroio do Sal, Terra de Areia, Maquiné, Caraá, Santo Antônio da Patrulha, Mostardas, Litoral Norte, Rio Grande do Sul, Brasil. Obrigatório. |
| `author` | `Redação Hora Política` (padrão). |
| `image` | Caminho da imagem principal, ex.: `/uploads/foto.jpg`. Obrigatório. |
| `imageAlt` | Descrição objetiva do que aparece na imagem. |
| `tags` | Assuntos separados por vírgula. |
| `service` | `true` quando a matéria tem utilidade prática imediata (inscrições, vacinação, alertas, horários, concursos, serviços públicos); senão `false`. |
| `source` | `Hora Política` (padrão). |
| `featured` | `true` para notícia em destaque; senão `false`. |
| `lead` | `true` para manchete principal / carrossel (até quatro); senão `false`. |
| `body` | Não é campo do frontmatter: é o corpo da matéria, em Markdown, após o segundo `---`. Obrigatório. |
