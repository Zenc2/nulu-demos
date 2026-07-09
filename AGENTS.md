# AGENTS.md - Nulu-Demos

Este repo es publico y se publica por GitHub Pages en:

`https://zenc2.github.io/nulu-demos/`

## Reglas criticas

- Tratar todo lo que este aqui como publico.
- No agregar `.env`, tokens, claves, RFC, documentos fiscales, credenciales ni notas privadas.
- Antes de commitear, revisar `git status --short --branch`.
- Solo publicar HTML/CSS/JS estatico y assets necesarios para demos.
- No agregar datos inventados de prospectos. Si un dato no esta confirmado, usar texto neutro.

## Flujo normal

Los demos se generan desde:

`C:\Users\Dom\Desktop\Nulu-Plantillas\dental`

Comandos para publicar:

```powershell
cd "$env:USERPROFILE\Desktop\Nulu-Demos"
git status --short --branch
git add .
git commit -m "Update Nulu demos"
git push origin master
```

Despues de push, verificar que las URLs respondan 200.
