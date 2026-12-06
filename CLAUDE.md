# CLAUDE.md — sismo-granada

> **Repo PÚBLICO.** Nada de claves, teléfonos, tokens ni datos personales en el código, los commits o los issues.

## Qué es
- Avisos de terremotos cerca de Granada (IGN y EMSC): `check_terremotos.py`, ejecutado por GitHub Actions (`.github/workflows/terremotos.yml`), con avisos por WhatsApp (CallMeBot), Telegram o ntfy.
- PWA de consulta (`index.html`, `app.js`, `styles.css`, `sw.js`). `config.json` guarda los parámetros (radio, magnitud mínima, frecuencia) y la PWA puede editarlo con un token de GitHub que vive solo en el móvil.
- `seen_events.json` lo actualiza el workflow (commits del bot con `[skip ci]`).
- Detalle: `README.md`.

## Reglas
- Secretos solo en los secretos de GitHub (`PHONE_NUMBER`, `CALLMEBOT_API_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NTFY_TOPIC`).
- Haz `git pull` antes de tocar nada: el bot hace commits a menudo.
- Identidad de commits: `Luis E. Salido <Luensana@gmail.com>` (con `Co-Authored-By: Claude`).

## Traspaso con el chat (obligatorio)
Luis trabaja también desde el chat de Claude, que no ve las sesiones de Code y solo lee este repo (y al revés).
- Al empezar: leer "Estado" y "Decisiones" antes de tocar nada.
- Al terminar cualquier sesión (chat o Code): actualizar "Estado" (qué cambió, qué queda pendiente) y anotar con fecha en "Decisiones" lo importante.
- Nunca terminar con cambios sin commit y push.

## Estado
_Última actualización: 2026-12-06 (chat)._
- Revisado: el código actual no contiene claves ni datos personales (solo números de ejemplo en el README).
- La copia local de `01_IA/SismoGranada` en Google Drive es idéntica al repo (salvo saltos de línea) y queda obsoleta.

## Decisiones
- 2026-12-06 — El repo de GitHub es la única fuente; se trabaja con Code en la nube, sin copia local.
