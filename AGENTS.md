<!-- bmad:context -->
<!-- Verified 2026-11-30 against 9cac4e6. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## freelanceflow

Kanban para freelancers com controle de tempo e faturamento por cliente. Vite + React 18 + TypeScript + shadcn/Tailwind, npm. Sem backend: todo o estado vive no navegador (localStorage). Artefatos de planejamento BMAD ficam em `_bmad-output/`.

## Onde ficam as coisas

- Mude o estado só por actions do reducer em `src/context/AppContext.tsx`; nunca escreva direto no localStorage, porque o `saveState` (`src/lib/storage.ts`) sobrescreve a chave `freelancer-kanban-data` a cada mudança de estado.
- Textos de interface e traduções `en`/`pt`: `src/context/LanguageContext.tsx`.

## Rodar e verificar

- Typecheck: `npx tsc -p tsconfig.app.json --noEmit`. O `npm run build` não verifica tipos, e `npx tsc --noEmit` na raiz não verifica nada (`files: []`).
- `npm run lint` já falha com 3 erros que existiam antes (`src/components/ui/command.tsx`, `src/components/ui/textarea.tsx`, `tailwind.config.ts`). Compare a contagem antes e depois da mudança; não exija saída limpa.
- `npm test` só roda um teste placeholder. Passar não valida comportamento; escreva testes para o que você mudar.

## Armadilhas conhecidas

- Neste checkout WSL em `/mnt/c`, o `git status` mostra ~89 arquivos modificados só por fim de linha (CRLF). Confira com `git diff --ignore-cr-at-eol --stat` antes de commitar ou reverter qualquer coisa.

<!-- /bmad:context -->
