# hooks

Git hooks that notify the brain on every commit. Global install:

```bash
git config --global core.hooksPath ~/projetos/gitchi/hooks
```

> **Note:** This overrides each repository's local hooks; the global hook must call the local one if it exists.
