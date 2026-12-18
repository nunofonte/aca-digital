# ACA Digital
Portal institucional de aplicações digitais.

## Publicação
Settings → Pages → Deploy from a branch → main → / (root) → Save.

## Integração
Adicionar entradas a `config/apps.json` conforme `docs/INTEGRACAO.md`. Não publicar credenciais nem código privado. Executar `node --test tests/catalog.test.mjs` antes de publicar. Para ensaio local: `python3 -m http.server 8000`.
