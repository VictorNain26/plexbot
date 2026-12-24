# Vérifier

- `npm run check` : format, lint, types et tests. Le test audio lance le vrai `ffmpeg`, qui doit être installé.
- Un seul fichier : `npx vitest run test/queue.test.ts`
- `npm run mutation` : absent de `check`, mais la CI le lance et échoue sous 80 %. À lancer après un changement
  dans un fichier listé sous `mutate` dans `stryker.config.json`.
