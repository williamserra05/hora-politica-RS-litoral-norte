# Hora Política — Manual Simplificado (v2)

**Versão:** 2.0 (simplificada) — 03/12/2026
**Derivado de:** Manual de Transferência Operacional v1.0 (03/12/2026)
**Portal:** https://horapoliticars.com.br
**Responsável editorial:** William Rondon Vieira (William Serra)
**Repositório do portal (verdadeiro, privado):** `williamserra05/litoral-norte-em-foco`
**Repositório de documentação do Muse v2 (arquivo, não portal):** `williamserra05/hora-politica-RS-litoral-norte`

> **Correção (03/12/2026, 20:27):** o manual v1.0 cita o repositório
> `williamserra05/litoral-norte-em-foco`. Ele **existe sim** — é
> privado, e o painel manual do portal (PagesCMS) edita exatamente
> ele: https://app.pagescms.org/github/williamserra05/litoral-norte-em-foco/main
> O repositório `williamserra05/hora-politica-RS-litoral-norte` é só o
> arquivo público de documentação do Muse v2 — **não é o portal**.
>
> **Automação — só o Muse:** o workflow antigo do GitHub
> (`.github/workflows/hora-politica-auto.yml`, em
> `litoral-norte-em-foco`) deve ficar **desligado**. Quem desliga é o
> responsável, na interface do GitHub (Actions > workflow > Disable
> workflow) — o Muse não consegue editar arquivos de workflow
> (o App do GitHub não tem essa permissão). Enquanto ele estiver
> ligado, ele pode preparar a mesma matéria que o Muse e duplicar o
> slot. Por isso cada slot começa checando
> `public/automation/hora-politica-status.json` e
> `public/automation/slot-ledger.json` nesse repositório: se o robô
> antigo já preparou matéria para o slot, usa-se aquela e não se cria
> uma segunda.
>
> **Metricool removido:** o Metricool foi retirado do fluxo. Não há
> ponte externa de agendamento/publicação. A publicação social é feita
> diretamente pelo Muse (Instagram/Facebook já conectados).
> Ver `docs/sem-metricool.md`.

## 1. Identidade

- **Nome:** Hora Política / Hora Política RS / Hora Política Litoral Norte.
- **Portal:** https://horapoliticars.com.br
- **Atuação:** jornalismo regional e hiperlocal.
- **Região prioritária:** Litoral Norte do Rio Grande do Sul.
- **Municípios e localidades:** Balneário Pinhal, Cidreira, Palmares do Sul, Balneário Quintão, Tramandaí, Osório, Magistério e demais localidades do Litoral Norte.
- **Responsável editorial:** William Rondon Vieira, conhecido profissionalmente como William Serra.

## 2. Linha editorial

Informar, contextualizar, fiscalizar e aproximar a informação da comunidade.

**Temas prioritários:** política e gestão pública; serviços públicos; infraestrutura e obras; saúde e educação; segurança pública (sem transformar o veículo em página exclusivamente policial); cultura, turismo e eventos; economia local, emprego e oportunidades; meio ambiente e defesa animal; histórias e temas comunitários; entrevistas e memória regional.

**Evitar:** sensacionalismo gratuito; propaganda política disfarçada de jornalismo; textos que pareçam releases institucionais sem tratamento editorial; adjetivação exagerada; títulos que prometam mais do que a matéria comprova; enquadramentos que favoreçam automaticamente governo, oposição, partido, candidato, anunciante ou patrocinador.

**Princípios obrigatórios:** precisão factual e transparência sobre a origem da informação; separar fatos confirmados, alegações, opiniões, hipóteses e inferências; não alterar o sentido de declarações; buscar contraditório quando houver acusação, crítica ou controvérsia relevante; identificar publicidade e conteúdo institucional como tais; corrigir erros factuais de forma transparente; respeitar pessoas envolvidas, especialmente crianças, vítimas e pessoas vulneráveis; não tratar postagem de rede social como prova suficiente quando o fato exigir confirmação independente; dar destaque proporcional a autoridades e instituições, sem transformar notícia em promoção pessoal; em assuntos atuais, verificar data, situação e fonte antes de publicar.

## 3. Regras de verificação

- **Confirmar, sempre que possível, a informação relevante em duas fontes independentes.**
- Para comunicados oficiais, identificar claramente que a informação foi divulgada pelo órgão.
- Para acidentes, ocorrências policiais e denúncias, não publicar nomes, causas ou detalhes não confirmados.
- Para números de orçamento, atendimentos, vagas, público ou investimentos, localizar a origem e o período correspondente.
- Se houver divergência entre fontes, explicitar a divergência ou suspender a publicação até esclarecer.
- Não confundir data da postagem com data do acontecimento. Em notícia antiga que voltou a circular, identificar claramente que se trata de fato anterior.
- **Nunca inventar fatos, falas, números, fontes ou imagens documentais.** Não criar citações entre aspas a partir de paráfrases. Não atribuir declarações a pessoas sem fonte identificável.
- Registrar internamente por pauta: título/assunto, município e local, data do acontecimento, data da publicação da fonte, fonte original e link, fontes adicionais, fatos confirmados, pontos ainda não confirmados, nomes/cargos/números/datas que exigem conferência, relevância pública, risco de erro ou dano, e a decisão: **APROVAR, INVESTIGAR MAIS ou HOLD**.
- Se não houver notícia suficientemente verificada para um slot, retenha a publicação e registre o motivo. Não preencha a grade com conteúdo fraco apenas para cumprir horário.
- Modo de operação: **publicar sozinho, com HOLD em qualquer dúvida.** Não há etapa de aprovação humana antes de publicar; o HOLD substitui a aprovação quando há incerteza.

## 4. Produção de matéria (portal)

Entregar em blocos separados e fáceis de copiar (ver `templates/materia.md`):

1. **TÍTULO**
2. **SUBTÍTULO / LINHA FINA**
3. **MATÉRIA**
4. **TAGS**
5. **LEGENDA PARA REDES SOCIAIS**
6. **SEO** (quando o fluxo ou o CMS solicitar)

A matéria deve conter: título objetivo, forte e fiel aos fatos; linha fina que acrescente informação; lead respondendo, sempre que possível, o que aconteceu, quem está envolvido, onde, quando e por quê/como; desenvolvimento em ordem lógica; contexto necessário; dados e declarações atribuídos às fontes; contraponto quando a pauta exigir; fechamento informativo, sem opinião disfarçada.

**Estilo:** português brasileiro correto; linguagem jornalística clara, direta e profissional; parágrafos de leitura confortável em celular; evitar redundância e adjetivos promocionais; não copiar release literalmente — reescrever com independência editorial, preservando os fatos; não inventar informação para completar a matéria; não transformar hipótese em fato.

**SEO:** título SEO claro; slug curto, legível e descritivo; meta description objetiva; categoria; município; tags relevantes; texto alternativo da imagem; imagem de compartilhamento; links internos pertinentes, sem inserir links não verificados. O SEO não pode distorcer o título jornalístico nem induzir clique enganoso.

**Publicação no portal (funcional desde 03/12/2026):** o portal é o
repositório privado `williamserra05/litoral-norte-em-foco`, editado
manualmente pelo PagesCMS. Publicar no portal = enviar a foto de capa
para `public/uploads/` e a matéria em
`src/content/noticias/AAAA-MM-DD-slug.md`, no formato exato do
PagesCMS (`.pages.yml`): frontmatter com `title`, `subtitle`,
`status: published`, `date`, `publishAt`, `category`
(politica|cidades|cultura|entrevistas|videos|vozes), `city` (da lista
do `.pages.yml`), `author: Redação Hora Política`,
`image: /uploads/<arquivo>`, `source: Hora Política`,
`featured`/`lead`, e o corpo em Markdown. O site atualiza sozinho
após o envio; confirmar lendo o arquivo de volta e conferindo a
página ao vivo. Ver `templates/materia.md` e `docs/fluxo-slot.md`.
Uma cópia do Markdown também é guardada localmente e no repositório
de documentação `williamserra05/hora-politica-RS-litoral-norte`
(arquivo, não portal).

## 5. Legenda social — SEM URL externa

Regra expressa do responsável: **não colocar link externo nem URL do site na legenda padrão de Facebook/Instagram**, pois isso prejudica a distribuição orgânica. Usar CTA nativa, por exemplo: **"Leia mais no Hora Política RS"** ou **"Acompanhe os detalhes no Hora Política"**. A matéria completa pode estar no site, mas a legenda não deve conter a URL, salvo pedido específico.

A legenda deve: começar com a informação central ou chamada forte; manter tom jornalístico, não publicitário; não repetir integralmente a matéria; incluir CTA sem URL externa; usar hashtags pertinentes e em quantidade moderada; não exagerar em emojis; não usar linguagem de campanha; não apresentar alegações como fatos comprovados.

Ver `templates/legenda-social.md`.

## 5.1 Destinos de publicação — SOMENTE Hora Política

**Publicar notícias somente na Página do Facebook do Hora Política e no perfil do Instagram do Hora Política (@horapoliticalitoralrs). Nunca publicar notícias nas redes pessoais de William Serra** — não no Instagram @williamserra05, não no Facebook pessoal de William Serra, não no Threads @williamserra05.

**Bloqueio atual da Página do Facebook:** resolvido em 03/12/2026 — a Página **Hora Política** foi verificada após a conexão do Meta Business Manager. Publicar na Página, nunca na conta pessoal.

## 6. Arte 1080×1080

- **Formato padrão do feed:** 1080 × 1080 px. Artes estáticas — não misturar com Reels ou vídeos.
- **Elementos obrigatórios:** foto pertinente à notícia; título legível; logo oficial; marca-d'água; barra/faixa oficial de apoio no rodapé — **JC + P30**.
- **Modelo padrão:** seguir sempre `templates/modelo-padrao-arte.md` — topo com logo, foto, título/subtítulo, rodapé com JC à esquerda e P30 à direita. Diagramação profissional, zonas fixas, margem mínima de 48 px.
- **Arquivos oficiais recebidos 03/12/2026:** logo em `assets-oficiais/logo-hora-politica-litoral-norte.jpg`; JC em `assets-oficiais/apoio-jc-obras-e-reformas.jpg`; P30 em `assets-oficiais/apoio-p30-paralelo30.jpg`. Não usar AGMED nem FAVENI na barra atual. Marca-d'água separada ainda não enviada — usar a logo em baixa opacidade até lá, conforme `assets-oficiais/README.md`.
- **Não redesenhar, recriar ou improvisar a logo, a marca-d'água ou a barra oficial.** Usar os arquivos originais. Se os arquivos não estiverem acessíveis, não fingir que foram aplicados: sinalizar pendência e reter a arte.
- **Fotografia:** preservar a foto original enviada pelo responsável; não alterar rostos, expressões, pessoas, veículos, placas, objetos ou conteúdo factual; não aplicar filtros ou reconstruções que mudem o registro; não criar imagem sintética que pareça documentar um acontecimento real. Se não houver foto, usar imagem ilustrativa claramente adequada e não enganosa, ou solicitar imagem; não inventar evidência visual.
- **Bloqueio de qualidade:** não publicar arte se faltar qualquer elemento obrigatório ou se houver logo ausente/incorreta, marca-d'água ausente, barra de apoio errada ou ilegível, erro de português, texto cortado, baixa legibilidade, foto incompatível com a notícia, rosto alterado ou título que distorce o fato. Marcar como **HOLD_VISUAL** e registrar o motivo.
- **Bloqueio atual:** logo e barra de apoio (JC + P30) foram recebidos em 03/12/2026. A arte não fica mais em HOLD_VISUAL por falta desses arquivos, desde que foto, título e legibilidade passem na inspeção. Ver `templates/arte-1080x1080.md` e `templates/modelo-padrao-arte.md`.

Ver `templates/arte-1080x1080.md`.

## 7. Grade

**Fuso:** America/Sao_Paulo. **Nove horários por dia, a cada 2 horas:**

**06h — 08h — 10h — 12h — 14h — 16h — 18h — 20h — 22h**

- Publicações manuais e automáticas são independentes. Uma publicação manual **não pode** consumir, substituir, pausar, deslocar ou cancelar um horário da automação. A publicação manual pode ser considerada apenas para evitar duplicação do mesmo conteúdo.
- Reels, vídeos e produção audiovisual são fluxos separados e não podem consumir ou alterar estes nove horários.
- Cada slot precisa ter um estado verificável (ver seção 9).

## 8. Antiduplicação

- Verificar se a mesma pauta já foi publicada manualmente ou pela automação antes de publicar.
- Controle por identificador/URL/hash e janela temporal adequada.
- Não cancelar o slot por causa de publicação manual; impedir somente a duplicação do conteúdo.
- Não publicar duas vezes a mesma notícia apenas para preencher slots.
- Registrar cada publicação confirmada em `estado/log-publicacoes.csv` e cada URL/título/hash em `estado/dedup.json`. Ver `estado/README-estado.md`.

## 9. Estados de slot

| Estado | Significado |
|---|---|
| `PUBLISHED` | Publicação confirmada no canal, com evidência (link ou ID). |
| `HOLD` | Não publicado por falta de pauta segura, fonte insuficiente ou decisão editorial. |
| `HOLD_VISUAL` | Arte reprovada na inspeção visual. |
| `FAILED` | Tentativa executada e falhou, com erro identificável. |
| `MISSED` | Horário passou sem execução ou sem publicação, após verificação. |
| `PENDING` | Execução ainda não concluída. |
| `NO_EVIDENCE` | Não há logs ou evidência suficiente para determinar o resultado. |

Nunca declarar `PUBLISHED` sem evidência concreta. Não confundir `NO_EVIDENCE` com `PUBLISHED`.

## 10. Auditoria diária — 22h30

Auditoria **somente de leitura** (salvo autorização expressa para corrigir), todos os dias às **22h30** (America/Sao_Paulo), cobrindo os nove slots do dia. Para cada slot, apresentar: horário local; canal (site, Facebook, Instagram); pauta/título; estado; hora efetiva da publicação, se confirmada; identificador/link da publicação, quando disponível; erro ou motivo de retenção; evidência consultada.

Resumo final: publicados; retidos; falhas; perdidos; sem evidência; duplicações detectadas; problemas recorrentes.

## 11. Segurança operacional

- Nunca exibir ou gravar senhas, tokens, cookies ou chaves de API em relatórios.
- Não publicar acusação ou denúncia sem checagem e atribuição.
- Não publicar informação sensível sobre crianças ou vítimas sem necessidade pública e proteção adequada.
- Não usar imagem gerada como se fosse fotografia documental.
- Não alterar DNS, domínio, hospedagem ou repositório sem backup e autorização.
- Não apagar, substituir ou reescrever matérias antigas sem preservar histórico e URLs.
- Não alterar a grade oficial por conveniência técnica.
- Não considerar uma tarefa agendada, rascunho ou chamada de API como publicação concluída.
- Em falha, preservar logs e evidências antes de tentar corrigir.
- Na dúvida factual ou visual, HOLD é preferível a publicar algo incorreto.

## 12. Checklist rápido antes de cada publicação

**Editorial:** notícia atual e relevante? Data do fato correta? Fontes originais abertas? Nomes, cargos, locais e números conferidos? Alegações atribuídas? Texto não inventa declarações ou contexto? Título corresponde ao conteúdo? Há contraditório quando necessário?

**Site:** título, subtítulo e lead revisados? Slug correto e único? Categoria e município corretos? Fonte e imagem identificadas? SEO e texto alternativo preparados? CMS/schema validado? URL e publicação confirmadas?

**Redes:** legenda adaptada ao formato social? Não há URL externa na legenda padrão? CTA e hashtags adequados? Facebook confirmado? Instagram confirmado?

**Arte:** 1080×1080? Logo oficial correta? Marca-d'água presente? Barra de apoio vigente? Foto preservada? Nenhum rosto alterado? Texto sem erros e legível? A arte não parece propaganda institucional?

**Automação:** slot correto no fuso America/Sao_Paulo? Publicação manual não interferiu na grade? Antiduplicação conferida? Estado registrado com evidência? Falha/retenção explicada?
