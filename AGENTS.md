- Commit directly to main branch for now.
- Don't leave co-developed notes in commit message.
- dsh-pi-signin is a dsh plugin, out of dsh's tree: use dsh's
  extensibility, don't change dsh's core.
- Code follows Google's TypeScript style guide
  (https://google.github.io/styleguide/tsguide.html), checked by
  `pnpm lint` (eslint.config.js: gts with the guide's rules) and the
  build's isolatedDeclarations; `pnpm fix` formats and fixes what it can.
