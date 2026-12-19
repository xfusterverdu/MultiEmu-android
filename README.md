# MultiEmu Android — Emulator Frontend

Aplicación Android nativa en Kotlin que organiza bibliotecas de juegos y deriva la apertura a emuladores instalados. No contiene ROMs, BIOS, firmware ni motores de emulación.

## Funciones implementadas
- Catálogo de sistemas (3DS, DS, GameCube, Wii, GB/GBC/GBA, N64, PS1, PSP, SNES, NES, Sega y Arcade).
- Selector de carpeta SAF independiente por consola y permiso persistente de lectura.
- Selección y recuerdo de una aplicación instalada por sistema.
- Detección de extensiones de juego en el primer nivel de la carpeta.
- Lista de juegos y lanzamiento mediante `ACTION_VIEW` con URI `content://` y permiso temporal de lectura.
- Si no se selecciona una app, ofrece el selector de Android.

## Limitaciones reales de Android
La app puede seleccionar una aplicación instalada, pero eso **no garantiza** que dicha aplicación acepte abrir una ROM desde otra app. El emulador debe exportar un Activity que acepte `ACTION_VIEW`, el tipo de archivo y una URI compartida. Algunos emuladores solo permiten abrir juegos desde su propia biblioteca o requieren un flujo/API específico. En esos casos MultiEmu mostrará un error y permitirá elegir otra aplicación; no puede forzar una función que el emulador no ofrece.

La selección de apps muestra las aplicaciones con icono de launcher instaladas en el dispositivo; no hace una clasificación automática perfecta por consola. El usuario elige cuál corresponde a cada sistema.

## Compilar
Sube el contenido del ZIP a un repositorio GitHub. El workflow `Build MultiEmu Android APK` se ejecuta en cada push a `main`/`master` o manualmente desde Actions. Descarga el artefacto `MultiEmu-debug-apk`.

## Siguientes mejoras recomendadas
- Perfiles de integración por emulador (package ID, MIME y URI/Intent específico).
- Escaneo recursivo opcional y metadatos/portadas.
- Validar compatibilidad de apertura directa por emulador y consola.
- Historial, favoritos y mandos.

## Privacidad
MultiEmu no envía ROMs ni datos de juegos a servidores. Los permisos de carpetas se conceden mediante el selector del sistema Android.
