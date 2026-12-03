# Sem Metricool — nota de mudança de fluxo

**Data:** 03/12/2026
**Status:** Metricool **removido** do fluxo do Hora Política.

## O que mudou

O fluxo antigo, registrado no manual v1.0, usava o Metricool como ponte
de agendamento/publicação entre a produção (IA) e as redes sociais
(Facebook e Instagram). Esse fluxo **não existe mais**.

## Como é agora

- **Motor único:** Muse.
- **Publicação social direta via Muse:** Instagram, Facebook e Threads já conectados; a publicação é feita diretamente pelo Muse, sem intermediário, sem agendador externo e sem ponte de terceiros.
- **Grade e regras inalteradas:** os nove slots (06h–22h, a cada 2h, America/Sao_Paulo), os estados de slot, a antiduplicação e a auditoria diária das 22h30 continuam valendo exatamente como no manual v1.0 / `MANUAL_SIMPLIFICADO.md`.
- **Legenda sem URL externa:** mantida — CTA nativa "Leia mais no Hora Política RS".
- **Arte 1080×1080:** mantida — com bloqueio `HOLD_VISUAL` enquanto os arquivos oficiais (logo, marca-d'água, barra de apoio) não forem localizados.

## O que NÃO fazer

- Não reativar o Metricool, não criar conta, conexão ou agendamento nele sem autorização expressa do responsável.
- Não tratar rascunho ou agendamento em ferramenta externa como publicação.
- Não afirmar que o pipeline antigo está ativo.

## Pendência relacionada

- **Página do Facebook:** sem consentimento profissional verificado. A publicação direta na Página depende dessa confirmação — ver `README.md` (bloqueios) e `docs/fluxo-slot.md` (Passo 6).
