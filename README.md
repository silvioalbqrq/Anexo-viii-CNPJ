# Anexo VIII — Tabela de Documentos e Orientações (CNPJ)

Site estático de consulta ao **Anexo VIII da IN RFB nº 20119/2022**: quais documentos apresentar, qual a data do evento e qual a base legal para cada ato cadastral no CNPJ — **inscrição, alteração e baixa** — por Natureza Jurídica.

## Finalidade

Responder rápido, no dia a dia contábil e jurídico: *"para abrir/alterar/baixar esta NJ, qual ato devo anexar ao Protocolo de Transmissão e qual data do evento informar?"* Cada um dos **85 registros** informa Natureza Jurídica, Data do Evento, Ato exigido e Base Legal, com **link direto ao artigo citado** no Planalto.

## Conteúdo (fiel ao Anexo VIII)

- **Inscrição (1.1.1–1.1.64)** — matriz por NJ: órgãos públicos, autarquias, fundações, empresas públicas, S.A., Ltda, empresário individual, cooperativas, simples (pura/Ltda), cartórios, condomínios, sindicatos, religiosas, partidos, associações, produtor rural, entidades no exterior e mais; inclui regras de nome empresarial, filiais (1.2), patrimônio de afetação (1.3) e JC × RCPJ/OAB (1.4–1.5).
- **Alteração (2.1.1–2.1.7 + 2.2–2.6)** — empresário, condomínio, entidades de ato legal/contrato/estatuto, Inova Simples e demais; regras de viabilidade prévia, cisão parcial e dispensa de anexo.
- **Baixa (3.1 + 3.2–3.9)** — regra geral espelho da inscrição, incorporação/fusão/cisão total, falência, liquidação extrajudicial, filial, afetação e registro cancelado por inatividade.
- **Orientações** — certidões substitutivas (item 4) e legenda de siglas.

## Funcionalidades

- Busca global com acento normalizado (ex.: `condominio`, `213-5`, `distrato`), filtros por categoria e grupo de NJ, ordenação, KPIs clicáveis e paginação.
- Ficha lateral por registro com Data do Evento, Ato, Base Legal e **chips que abrem direto no artigo** (Planalto; CVM/TSE/MTE/Tratados via busca dirigida).
- Tema claro/escuro, layout responsivo, acessibilidade (skip-link, `aria-live`, navegação por teclado) e funcionamento offline por `file://`.
- Arquivo único, zero dependências e zero build.

## Como usar

- **GitHub Pages:** publique a pasta `site-anexo-viii/` (Settings → Pages → Deploy from a branch) e acesse o `index.html`.
- **Local:** abra `site-anexo-viii/index.html` no navegador ou sirva com `python -m http.server` dentro da pasta.

## Fontes

- IN RFB nº 20119/2022, Anexo VIII — Tabela de Documentos e Orientações.
- Textos legais via [Planalto](https://www.planalto.gov.br) (links verificados; âncoras `#artN` do próprio Planalto).

## Estrutura

- `site-anexo-viii/index.html` — site completo (CSS + JS + base de 85 registros embutidos).
- `docs/superpowers/specs/2026-10-10-anexo-viii-design.md` — especificação.
- `docs/superpowers/plans/2026-10-10-anexo-viii.md` — plano de implementação.

> Material de consulta — **não substitui** a norma vigente nem o e-CAC/Redesim. Em caso de divergência, prevalece o texto oficial.
