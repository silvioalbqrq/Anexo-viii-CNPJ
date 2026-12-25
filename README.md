# Anexo II (ex-Anexo VIII) — Tabela de Documentos e Orientações (CNPJ)

Site estático de consulta ao **Anexo II da IN RFB nº 2.333/2026** — que, desde 10/07/2026, **substitui o Anexo VIII da IN RFB nº 2.119/2022** (art. 1º da IN 2.333/2026, que também revogou o art. 57 da IN 2.119/2022): quais documentos apresentar, qual a data do evento e qual a base legal para cada ato cadastral no CNPJ — **inscrição, alteração e baixa** — por Natureza Jurídica.

## Finalidade

Responder rápido, no dia a dia contábil e jurídico: *"para abrir/alterar/baixar esta NJ, qual ato devo anexar ao Protocolo de Transmissão e qual data do evento informar?"* Cada registro informa Natureza Jurídica, Data do Evento, Ato exigido e Base Legal, com link ao artigo citado no Planalto.

## Conteúdo

- **Inscrição (1.1.1–1.1.64)** — matriz por NJ; inclui nome empresarial (padrões de partidos, inclusive DF regional/zonal), filiais (1.2), patrimônio de afetação (1.3) e JC × RCPJ/OAB (1.4–1.5).
- **Alteração (2.1.1–2.1.7 + 2.2–2.6)** — empresário, condomínio, entidades de ato legal/contrato/estatuto, Inova Simples e demais; viabilidade prévia, cisão parcial e dispensa de anexo.
- **Baixa (3.1.1–3.1.62 + 3.2–3.7)** — tabela completa por NJ, incorporação/fusão/cisão total (3.2.1–3.2.3), falência (3.3.1), liquidação extrajudicial (3.4.1), filial (3.5), afetação (3.6) e registro cancelado por inatividade até 26/08/2021 (3.7).
- **Orientações** — certidões substitutivas (item 4), legenda de siglas.
- **Avisos de atualização (conferido em 25/12/2026):**
  - **Anexo I da IN 2.333/2026** — 21 motivos de suspensão do CNPJ por inconsistência cadastral (QSA/representante irregular, nome fantasia, e-mail/endereço de terceiros, CNAE × NJ etc.).
  - **Reforma Tributária (LC 214/2025)** — inscrição de pessoa física no CNPJ para documentos fiscais prorrogada para **01/01/2027** (RFB/CGIBS); sem alteração dos documentos por NJ, com atenção ao produtor rural PF (NJ 412-0).
  - **e-BEF/beneficiário final** — IN RFB 2.290/2025, vigente desde 01/01/2026.
  - **CNPJ alfanumérico** — IN RFB 2.229/2024, produção desde julho/2026 (números existentes não mudam).

## Funcionalidades

- Busca global com acento normalizado, filtros por categoria e grupo de NJ, ordenação, KPIs, paginação ("ver mais").
- Ficha em `<dialog>` nativo por registro (foco correto, Esc fecha, clique fora fecha, devolve o foco) com Data do Evento, Ato, Base Legal e links ao artigo.
- Tabela pré-renderizada (primeira página no HTML; JS aprimora), wrapper rolável acessível por teclado, `aria-live` nos resultados, linhas abrem com Enter ou Espaço.
- Tema claro/escuro (respeita `prefers-color-scheme`; sem animação com `prefers-reduced-motion`), layout responsivo, SEO básico (canonical, Open Graph, favicon inline, JSON-LD) e funcionamento offline por `file://`.
- Arquivo único, zero dependências e zero build. Visual alinhado ao site **Atos Conjuntos RFB/CGIBS** (https://silvioalbqrq.github.io/ato-rfb-cgibs/): paleta creme/verde `#F6F1E5`/`#123D2C` com accent `#9B2D23`, Fraunces nos títulos e Inter no texto, header translúcido com pills, cards brancos com borda `#D7CDB5` e rodapé no mesmo padrão — replicar esse padrão nos demais sites que citam a norma.

## Como usar

- **GitHub Pages:** (repo `Anexo-viii-CNPJ`) já publicado em https://silvioalbqrq.github.io/Anexo-viii-CNPJ/ — para atualizar, copie o `index.html` para a raiz do repo e faça push na `main`.
- **Local:** abra `index.html` no navegador ou sirva com `python -m http.server` na pasta.

## Fontes

- IN RFB nº 2.333/2026, Anexos I e II — DOU de 10/07/2026, Seção 1, p. 102: https://www.in.gov.br/web/dou/-/instrucao-normativa-rfb-n-2.333-de-30-de-junho-de-2026-718142583
- IN RFB nº 2.119/2022 (com alterações: 2.229/2024, 2.290/2025, 2.333/2026, 2.345/2026) — Normas RFB, ato 127567.
- Textos legais via [Planalto](https://www.planalto.gov.br) (âncoras `#artN` do próprio Planalto).

## Estrutura

- `index.html` — site completo (CSS + JS + base de registros embutidos, com a baixa 3.1 completa).

> Material de consulta — **não substitui** a norma vigente nem o e-CAC/Redesim. Em caso de divergência, prevalece o texto oficial. Revisar a cada alteração da IN RFB 2.119/2022 e dos atos CGIBS da Reforma Tributária.
