# template-case-multi-template-repo

One repository with multiple templates. Use `--subdir` to select one.

## Covers

- CLI `create --subdir <path>`
- Local resource registration with `res add template --subdir <path>`
- Independent config per template

## Suggested tests

```powershell
node dist\cli\index.js create --git-url <clone-url> --subdir templates/api --target D:\tmp\template-case-api --var serviceName=orders --json
node dist\cli\index.js create --git-url <clone-url> --subdir templates/web --target D:\tmp\template-case-web --var appTitle=Dashboard --json
```
