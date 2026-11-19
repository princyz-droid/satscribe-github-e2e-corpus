# satscribe-github-e2e-corpus (scaffold)

Copy this tree into the private repo `princyz-droid/satscribe-github-e2e-corpus`,
add `manifest/corpus-v1.json` (copy from `../corpus-v1.example.json`), and push.

All `corpus/` pages are **original SatScribe content** (macros, admonitions, tables, links, nested paths) for gate tests—not copies from external doc repos. Theme brands are not stored here. `09-theme-apply/` names the four scenarios that render these notes with a fixture from `smartpdf-mcp/test/fixtures/theme_corpus/`.

```bash
cp -R scripts/github_e2e/scaffold/* /path/to/satscribe-github-e2e-corpus/
cp scripts/github_e2e/corpus-v1.example.json /path/to/satscribe-github-e2e-corpus/manifest/corpus-v1.json
```

After changing paths or scenario tables, re-run `python scripts/github_e2e/run.py` and refresh the remote corpus `main` branch.
