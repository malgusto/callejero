# 048 · Texturas sin saltos · validación

- `uploadCachedTextures()` waits for shared `TextureLoader` requests to settle, then calls `WebGLRenderer.initTexture()` before the final shader warmup and first playable frame. It loops if another texture request appeared while waiting. Failed loads remain non-blocking.
- `npm run typecheck`: limpio.
- `npm run build`: correcto.
- `node scripts/smoke.mjs malaga-centro malaga-huelin --drive=1 --q=medium`: ambas zonas arrancaron y condujeron sin errores de consola. Cargas observadas: 26,9 s en Centro y 16,3 s en Huelin.
- Captura de Centro al estar lista la partida: `smoke-output/malaga-centro-start.png`; superficies de asfalto, acera y plaza ya muestran sus materiales.
- `node scripts/continue-test.mjs malaga-huelin --from=3 --legs=1 --speed=40`: Huelin → Centro, 2,7 km, 4 relevos, 0 s parado, último cambio 80,3 ms, sin errores de consola.

## Límite

La comprobación confirma que las texturas compartidas descargadas se inicializan en GPU antes del juego. No hay captura de cada fotograma previo a `gameReady`, así que no mide el destello gris percibido de forma directa. Los tiempos de carga no tienen baseline comparable; esta mejora adelanta trabajo a la pantalla de carga y puede aumentar su duración.
