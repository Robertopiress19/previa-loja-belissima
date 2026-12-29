# Fotos da Belíssima: como trocar

Todas as fotos ficam em `public/img/ai/`. Para trocar, salve a foto nova **com o mesmo nome** do arquivo
e rode o build de novo. Nenhuma linha de código precisa mudar.

As fotos atuais são de **demonstração** (geradas). Na loja real entram as fotos do provador da Belíssima.

| Uso | Arquivo | Proporção | Tamanho |
|---|---|---|---|
| Produtos | `p-*.jpg` (nomes em `src/config/catalog.ts`) | 4:5 | 1100 × 1375 |
| Categorias | `c-vestidos.jpg`, `c-macacoes.jpg`, `c-calcas.jpg`, `c-blusas.jpg` | 4:5 | 1100 × 1375 |
| Hero desktop / celular | `h-verao.jpg` / `h-verao-m.jpg` | 16:9 / 4:5 | 1920 × 1080 / 1100 × 1375 |
| Banner Plus desktop / celular | `b-plus.jpg` / `b-plus-m.jpg` | 16:9 / 4:5 | 1920 × 1080 / 1100 × 1375 |
| Provador Slim e Plus | `s-slim.jpg` / `s-plus.jpg` (mesmo look) | 4:5 | 1100 × 1375 |
| Loja | `loja.jpg` | 4:5 | 1100 × 1375 |
| Compartilhamento (WhatsApp) | `../brand/og.jpg` | 1200 × 630 | `python scripts/make-og.py` |

Logo real (não redesenhar): `../brand/logo-*.png` (versões `-white` para fundo escuro e sobre foto).
