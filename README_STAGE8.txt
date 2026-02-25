# Longevità - pacote atualizado (Stage 8)

## Como abrir localmente (sem servidor)
- Abra `dist/index.html` (não o `index.html` da raiz).
- Este pacote já foi ajustado para usar assets relativos (`./assets`) no `dist`.

## Como publicar na Vercel
- Faça upload deste projeto **pela raiz** (onde estão `package.json`, `vite.config.ts` e `vercel.json`).
- A Vercel deve detectar Vite automaticamente.
- Build command: `npm run build`
- Output directory: `dist`

## Observação
Também mantive uma cópia em `app/` para continuidade das próximas etapas.
