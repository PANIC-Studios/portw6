## Local preview

Any static server works. On Windows without Node or Python:

```powershell
powershell -ExecutionPolicy Bypass -File tools/serve.ps1 -Port 8080
```

Then open http://localhost:8080. To try the scout locally with Node 20+, run `node scripts/scout.mjs --dry-run`. Setting `GITHUB_TOKEN` avoids the 60-requests-per-hour anonymous limit.
