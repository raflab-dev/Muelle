# raflab-dev/Muelle (fork limpio)

Fork de https://github.com/crafter-station/Muelle con dos cambios de privacidad:

1. **Uso de IA desactivado en código** (`AI_USAGE_DISABLED` en
   `apps/dock/src/usage/clients.rs`): no escanea procesos, no lee
   `~/.claude`, `~/.codex`, `~/.gemini` ni llaves de OpenCode/Z.ai, y no
   llama a ninguna API de proveedores, aunque el ajuste esté encendido.
2. **Actualizaciones desactivadas en código** (`UPDATES_DISABLED` en
   `apps/dock/src/app/lifecycle.rs` y `apps/settings/src-tauri/src/main.rs`):
   nunca descarga ni instala releases de upstream.

Además: `ai_usage`, `check_updates` y `auto_update` vienen en `false`, y se
quitó el workflow de WinGet.

## Traer cambios de upstream (revisándolos)

    git remote add upstream https://github.com/crafter-station/Muelle
    git fetch upstream
    git log --oneline main..upstream/main      # qué cambió
    git diff main...upstream/main -- apps/dock/src/usage apps/settings/src-tauri
    git merge upstream/main

## Compilar (Windows)

Requisitos: Rust stable (MSVC), Visual Studio Build Tools (C++), Node 24, pnpm 11.

    cd apps/settings && pnpm install --frozen-lockfile && pnpm build && cd ../..
    cargo build --release
    # binarios: target/release/muelle.exe y muelle-settings.exe

## Build sin instalar nada (GitHub Actions)

Cada push a `main` corre el workflow **Build** y deja el artifact
`muelle-portable-<sha>` (30 días): `muelle.exe`, `muelle-settings.exe` y
`SHA256SUMS.txt`. Bájalo desde la pestaña Actions → el run → Artifacts,
descomprime en una carpeta fija (ej. `C:\Tools\Muelle`) y corre `muelle.exe`.
También se puede lanzar a mano: Actions → Build → Run workflow.

Los binarios no están firmados: SmartScreen pedirá "Más información → Ejecutar de todas formas".
