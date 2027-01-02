# CLAUDE.md — Málaga Road

## Derrape e impulso · 060

El freno de mano carga el impulso al deslizar sobre asfalto. Al completar la barra naranja, suelta el freno y acelera. La barra azul muestra la reserva de los 0,9 segundos de impulso. El HUD lee `DriftBoost.reserve` y la estela interpola posiciones entre fotogramas para mantener la continuidad.

La cámara de calle se inclina con el deslizamiento lateral y abre el campo de visión durante el impulso. El ajuste de movimiento reducido desactiva ambos efectos. Pruebas y detalles en [specs/060-derrape](specs/060-derrape/tasks.md).

**Málaga Road es un juego solo de Málaga (decisión del usuario, 23-12-2026):** sin otras ciudades ni zonas de España, sin selector de mapa y sin zona personalizada. Todo lo que se añada trata de Málaga. Ver «Solo Málaga» al final, que manda sobre cualquier otra sección (las de «Estado y pendientes» conservan el historial de cuando había más ciudades).

Juego web de conducción en mundo abierto por Málaga, con la cámara detrás del coche por defecto y cámaras cenital, aérea y de cabina opcionales (tecla C). Las calles y los edificios son los reales. Es un juego original: toma el género de los clásicos de los 90, pero sin copiar nombres, arte, textos ni interfaz de ningún juego existente. Todo el texto visible va en **español**.

## Decisiones del usuario (no cambiar sin preguntar)
- **Sin armas ni violencia (decisión del usuario, 30-12-2026, sustituye a «violencia permitida»).** El juego va de conducción libre y de trabajos al volante (taxi; en el futuro, autobús y llevar pasajeros tipo VTC). No hay disparos, muertes, sangre, explosiones, enemigos armados ni trabajos delictivos. Se mantienen las infracciones, las estrellas y la detención; los peatones esquivan y, si los atropellas, se caen y se levantan. Ver «Sin armas · 051».
- **Edificios como los reales y muy bien hechos (decisión del usuario, 23-12-2026).** Cada edificio se divide en sus cuerpos reales (patios, áticos, alturas distintas) y hay monumentos modelados. El detalle de fachada y de azotea se dibuja en el material. Los rótulos son inventados.
- **Nunca subas el código fuente a GitHub (decisión del usuario, 23-12-2026).** Ni a `main`, ni a otra rama, ni a otro repositorio, aunque sea privado; tampoco lo propongas. «Sube a GitHub» significa publicar solo la web compilada (`dist/`) desde `.cache/github-pages-publish` con `git push origin HEAD:main`. No hagas nunca `git push` de `master` ni de ninguna rama local: el código se queda en el git de este ordenador.
- Se lanza con `Jugar.bat`, que ejecuta npm install, fetch-assets y `vite --open` en el puerto 5173.

## Stack
Vite 8 + TypeScript 7 (sin `.js` en `src/`), Three.js 0.187, `@dimforge/rapier2d-compat` (física 2D), `clipper2-js` y `earcut` (geometría). Para los tests, Vitest y Playwright (usa el Edge del sistema, sin descargar navegadores).

## Comandos
| Comando | Qué hace |
|---|---|
| `npm run dev` | servidor de desarrollo (5173) |
| `npm run typecheck` | `tsc --noEmit`; debe salir limpio |
| `npm test` | vitest (ver el aviso de la letra de unidad) |
| `npm run build` | build estático en `dist/` (avisa del chunk de 4 MB por el WASM de Rapier; es normal) |
| `node scripts/smoke.mjs [zona…] [--drive=N] [--time=H] [--weather=rain] [--zoom=K] [--q=low\|medium\|high] [--extraQ=k:v,…] "--script=JS"` | arranca Vite en el 5199, abre cada zona, conduce, guarda capturas en `smoke-output/` y falla si hay errores de consola. `--script` se evalúa en la página (`game` es global) y se imprime lo que devuelva; `--extraQ` añade parámetros de URL |
| `node scripts/portada.mjs [zona] [--time=18.7] [--cam=dx,dy,dz] [--look=dx,dz] [--fov=34] [--out=…]` | regenera la portada del menú (`public/assets/portada-malaga.jpg`), en calidad alta y sin HUD. La actual, la Catedral: `malaga-centro --en=36.72015,-4.4194 --cam=-85,62,75 --look=5,-8,16 --fov=48 --time=17` |
| `node scripts/props-test.mjs [zona] [--time=H] [--no-restore]` | lanza el coche contra una farola, un semáforo, un contenedor, un banco y una marquesina; prueba que a 11 km/h la farola aguanta, una explosión, el trazado de un disparo y la recomposición (28 s lejos). Capturas `smoke-output/props-*.png`; falla si algo no se rompe o hay errores de consola |
| `node scripts/continue-test.mjs [barrio] [--speed=28] [--from=N] [--legs=N] [--headed]` | recorrido largo: un coche fantasma cruza Málaga siguiendo una ruta calculada sobre el callejero de toda la ciudad mientras las zonas se relevan; falla si no llega, si se queda parado contra el borde o si hay errores de consola. Capturas en `smoke-output/recorrido/` |
| `npm run bake-city` | callejero de toda Málaga → `public/malaga/osm` (reanudable; `--offline` usa solo la caché) |
| `python -I -X utf8 scripts/fetch-foto.py` | descarga la ortofoto a 0,25 m y la altura de la vegetación a `.cache` (reanudable) |
| `python -I -X utf8 scripts/bake-foto.py [--solo=lat,lon,radio] [--ver]` | foto de cubiertas y suelo, árboles reales y `colores.json` → `public/malaga/foto` (unos 8 min la ciudad entera) |
| `node scripts/repaso.mjs [vista…] [--out=…] [--port=5194]` | 15 capturas con las cámaras del juego en puntos reales, para comparar antes y después; con dos `--port` distintos corren dos a la vez |
| `npm run bake-buildings` | edificios → `public/malaga/vol` (antes: `python -I -X utf8 scripts/fetch-buildings.py`) |
| `python -I -X utf8 scripts/fetch-relieve.py` → `node scripts/ejes.mjs` → `.cache/venv/Scripts/python -I -X utf8 scripts/bake-relieve.py` → `node scripts/bake-lejos.mjs` | relieve, montes y ciudad lejana → `public/malaga/relieve` (el último, también después de `bake-buildings`) |
| `node scripts/panorama.mjs [vista…] [--en=lat,lon,altura,rumbo,incl,hora]` | 9 vistas lejanas (montes, mar, noche, lluvia); capturas en `smoke-output/panorama` |
| `node scripts/puentes-test.mjs [--en=lat,lon]` | cruza con un coche de la IA los puentes de una zona y saca 4 vistas de cada una; falla si salta de altura, choca o se sale |
| `node scripts/cabina-test.mjs [--port=5192]` | cámara dentro del coche: solo al volante, sale y entra con el jugador, conduce, modo foto y sin shaders tardíos (~40 s). Capturas en `smoke-output/cabina/` |
| `node scripts/bake-motions.mjs` | animaciones de las personas (100STYLE y Quaternius, en `C:/Users/alfbu/.cache/malaga-road`) → `humans/motions.glb` |
| `node scripts/gente-shot.mjs`, `node scripts/gente-calle.mjs [terraza\|peatones\|subir\|caida]` | hojas de contactos de personas y animaciones; escenas en la calle |
| `node scripts/footwork.mjs` | respuesta del control a pie y cuánto patinan los pies (límite, 3 cm) |
| `node scripts/bake-hands.mjs [carpeta] [--ver]` | manos del conductor desde la malla base de MakeHuman (por defecto `.cache/makehuman`) → `public/assets/models/cockpit/hand.bin` |
| `node scripts/menu-test.mjs` | recorre menú → ciudades → Sevilla → pausa y guarda capturas |
| `node scripts/progression-test.mjs` (`npm run progression-test`) | progresión en partida real con guardado aislado: migración de guardado antiguo, taxi completo, derrape, pausa, relevo de zona (`prepareWorld` + `swapWorld`), cobro único, golpe, recarga y «Mi progreso» desde menú y pausa. Capturas e informe en `smoke-output/progression/` |
| `node scripts/perf.mjs [zona…] [--secs=12] [--wait=3] [--vsync] [--q=…] [--time=H] [--weather=rain] [--dyn]` | conduce y mide ms por sistema y por pase de render, draw calls por categoría, picos y **shaders compilados en plena partida** (`links`/`culprits`, deben salir vacíos). Por defecto desactiva la resolución dinámica (`?dyn=0`) para medir siempre igual; `--dyn` la activa. Sin `--vsync` el render va sin límite y aparecen picos de cola de GPU que no existen jugando: para juzgar la fluidez usa `--vsync` |
| `node scripts/cpuprof.mjs [zona] [--secs=6] [--wait=0]` | perfil de CPU de DevTools: funciones con más tiempo propio |
| `node scripts/handling.mjs [modelo…]` | banco de pruebas de manejo con el `Vehicle.step` real en un mundo vacío: 0-100, frenada, giro, respuesta, eslalon de teclado, frenar en curva, freno de mano y subida de bordillo a 40 km/h (`curb40`: velocidad perdida, rebote, cabeceo). `--trace` añade la traza de frenar en curva |
| `node scripts/arranque.mjs [barrio] [--dist=dist] [--mbps=100] [--visitas=2] [--pesos] [--faltan]` | carga de la web **compilada** como la vive un jugador: segundos hasta jugar, MB, fases y shaders que no se adelantaron. La segunda visita usa la ciudad guardada |
| `node scripts/construccion.mjs [barrio…] [--ayudantes=2]`, `node scripts/shaders.mjs` | tiempo por fase de `buildCity` y su huella (con `--ayudantes`, la construcción repartida tiene que dar la misma) y coste de compilar cada shader |
| `node scripts/borde-test.mjs` | peor caso del relevo: la zona siguiente no llega nunca y el coche sigue rodando por el terreno de fuera, sin frenar ni saltos de altura (puerto 5187). Capturas en `smoke-output/borde/` |
| `node scripts/fachadas-shot.mjs [barrio] [--dist=] [--estilos=0,4,8] [--out=]` | fachadas de cerca, por estilo |
| `python -I scripts/bake-piel.py`, `node scripts/bake-textures.mjs` | ladrillo, revoco y arenisca → `textures/piel.webp`; suelos en webp a 1024 y 512 |
| `node scripts/fetch-assets.mjs [--force]` | descarga los assets CC0 a `public/assets` (caché en `.cache/downloads`) |

**Aviso:** en Windows, vitest falla ("Cannot read properties of undefined (reading 'config')") si el cwd empieza por `d:` en minúscula. Hay que ejecutarlo desde PowerShell con `Set-Location 'D:\…'` o `cd 'D:/…'`.

Para revisar algo visual: ejecuta el smoke y lee las capturas de `smoke-output/*.png`. Así se ajustaron cámara, colores y luces.

## Convenciones de coordenadas (importante)
- Unidades en **metros**. Three usa Y hacia arriba y el suelo es el plano XZ, con **x = este y z = sur** (el norte es −z). La cámara mira hacia abajo con `up = (0,0,-1)`, así que el norte queda arriba en pantalla.
- Rapier 2D: `(x, y)` de Rapier equivale a `(x, z)` del mundo.
- Ángulo de Rapier `θ`: delante = `(cos θ, sin θ)`. El rumbo del modelo es `rotation.y = h`, con delante = `(sin h, cos h)`. Se convierte con `h = π/2 − θ` (`headingToTheta` y `thetaToHeading` en `Vehicle.ts`).
- Lateral "derecha en pantalla" de un vector `(tx,tz)`: `(-tz, tx)`. En `offsetPolyline(pts, d)`, un `d > 0` desplaza a la derecha del sentido de avance.
- Los datos de zona guardan las coordenadas como **enteros en decímetros** (`ZoneWay.g`). Al construir se dividen entre 10.
- Clipper trabaja en enteros con escala `CS = 100` (cm).
- **Pose en caché:** `Vehicle.x/z/theta/forward/vx/vz` y `Player.position` NO leen Rapier: se refrescan tras cada `physics.step()` (`refreshPose`). Para mover algo usa `Vehicle.setTransform()` o `Player.teleport()`, que refrescan la caché sin interpolar. `forward` es un objeto compartido: no lo modifiques.
- **Interpolación:** la física va a 60 Hz y el dibujo interpola entre los dos últimos pasos con `game.alpha` (`syncVisual(dt, night, alpha)`, `lerpPos`). La cámara sigue la posición interpolada.
- **Colores por vértice:** se pasan en sRGB a `MeshBuilder.vertex()`, que los convierte a lineal. Si no, salen lavados o blancos. `THREE.Color.setRGB` necesita `THREE.SRGBColorSpace` cuando el valor está en sRGB.
- Los colores hex de luces se convierten a lineal y tienden a calentar mucho. Por eso las luces del sol son casi blancas.

## Flujo de datos
1. **Zona** (`src/map/zoneLoader.ts`). Un cuadro de 1300 m se arma con los bloques incluidos en el juego (`osmTiles.ts` para calles, `volumes.ts` para edificios): `compactOverpass` (`osm/compact.ts`, sin imports porque lo usan los scripts) quita duplicados y pasa a `ZoneData` en coordenadas locales. En partida no se consulta ningún servidor de mapas.
2. **Construcción de la ciudad** (`src/map/build/buildCity.ts`, se ejecuta en `worker/buildCity.worker.ts`). Devuelve `CityData` (`src/map/types.ts`), con transferencia de buffers. Pasos:
   - Grafo de calles (`roads.ts`):
     - Clasificación, anchos y velocidades.
     - Se parte en nodos compartidos.
     - Se marca `ai` solo en las componentes fuertemente conexas grandes (Tarjan).
   - Superficies **por tiles de 100 m**:
     - Las primitivas (`Prim`) llevan caja envolvente.
     - Las líneas largas se trocean en tramos de unos 40 m (`lineChunks`).
     - Los polígonos enormes, como el mar, ríos o parques grandes, se parten con un quadtree (`splitBig`).
     - En cada tile, asfalto, agua, plaza, césped y caminos se calculan con unión, diferencia e intersección de Clipper, y la acera es el resto del tile.
     - Bordillos y orillas son paredes a lo largo de los anillos, sin las aristas del borde del tile (`onBorder`). El bordillo lleva además su cara superior de granito (`curbTops`, 30 cm sobre la acera): desde la cámara cenital las paredes de 15 cm no se ven.
   - Costa (`natural=coastline`): el mar es una franja de 260 m desplazada a la derecha de la línea, según la convención de OSM.
   - Marcas viales, semáforos (`assignSignals`), farolas (también al tresbolillo en calles peatonales), contenedores, marquesinas, árboles, POI y direcciones.
   - Edificios (`buildings.ts`): trozos de 200 m con paredes, azoteas planas y tejas, más `roofProps`. El pretil usa `innerRoofRings` (anillo interior validado) y `parapetTop` (albardilla como tira por arista, sin earcut). La paleta `FLAT_ROOF` incluye láminas claras (tono neutro), gravilla u hormigón (según el tono) y terrazas de rasilla (terracota): el shader elige el acabado por el color.
     - **Estilo de fachada** (`facadeStyle`) codificado en la U de las paredes: `u = estilo · FACADE_STRIDE (4096) + metros`. 0-2 residencial con balcones y contraventanas (verdes, pardas, blancas), 3 sin balcones con persiana enrollable, 4 ladrillo visto, 5 ventanas corridas, 6 muro cortina (oficinas, edificios altos), 7 nave o edificio bajo.
     - **Instalaciones de azotea** (`placeRoofProps`, `roofProps` con `ROOF_PROP_STRIDE` = 11: x, y, z, sx, sy, sz, rot, tipo, r, g, b; tipos en `RoofProp`): casetón de escalera del color de la fachada, depósitos de agua junto a él, aire acondicionado, filas de placas solares hacia el sur, lucernarios y antenas en las planas; chimeneas en las de teja. Alineadas con la arista más larga y sin solaparse.
   - Rejilla de superficie (`Surface`, 1 m por celda) y colisiones: huellas de edificios y orillas como polilíneas.
   - **Campos de distancia** (`distanceFields`, `surface.field`): textura RGBA8 de 1 m. R y G: distancia con signo (byte = 128 + m·16, positivo fuera) al borde de los edificios y de la calzada (chaflán (1, √2) y caja 3×3; ~200 ms en el worker). B y A (`roofFields` en `buildings.ts`), solo en tejados de teja: distancia **exacta** al contorno del propio edificio (byte = m·24) y dirección de la arista más cercana (0..π → 0..255). Además `surface.heights` (un byte por celda, m·4): altura del edificio, para saber en la CPU si un edificio tapa al jugador.
   - Tiempo de construcción por zona: 2-5,5 s (lo más denso). Importa: manda en si la zona vecina llega a tiempo yendo deprisa. Si sube mucho, mide las fases (`progress`) y mira qué primitivas abarcan muchos tiles. Los recuadros de suelo urbano se juntan antes en una rejilla (`urbanRects`): unidos uno a uno con Clipper costaban 6 s.
3. **Runtime** (`src/game/Game.ts`):
   - Bucle con física de paso fijo a 60 Hz (`fixedUpdate`) más `update` por fotograma.
   - Sistemas registrados en `game.systems`.
   - Bus de eventos `game.on/emit`. Eventos: `crash`, `carjack`, `enterVehicle`, `exitVehicle`, `pedDodge`, `pedKnocked`, `pedKilled`, `shot`, `explosion`, `ammo`, `wasted`, `pedShout`, `wanted`, `busted`, `money`, `message`, `missionStart`, `missionEnd`, `checkpoint`, `collect`, `taller`, `horn`, `puncture`, `curb` (el coche del jugador sube o baja un bordillo; intensidad 0-1), `propBreak(kind, x, z, k)` (se rompe una pieza de mobiliario; `kind` es `PropKind`), `propLand(kind, x, z, k)` (un poste caído o un contenedor volcado golpea el suelo), `propBump(x, z, k)` (un coche arrastra un poste caído o empuja un contenedor suelto), `serviceCompleted({kind})` (una vez por servicio terminado con éxito: taxi, reparto, carrera en podio, ambulancia, buscar coche) y los de la progresión: `skillBank`, `skillLost`, `driverChallenge` y `driverLevel`.
   - `game.groundY(x, z)`: altura del suelo pisable (0 en calzada, 0,15 en aceras, plazas y césped). Los personajes llevan los pies a 0,15 en su modelo, así que su raíz va a `groundY − 0,15`.

## Mapa de módulos
- `src/main.ts`: flujo menú → ciudad → carga → partida y pausa. Parámetros URL de depuración: `?zone=<id>` (arranque directo), `q`, `time`, `weather` y `zoom`. Expone `window.game`, `window.gameReady` y `window.gameError`.
- `src/core/Input.ts`: teclado y mando (Gamepad API). `read()` devuelve controles analógicos; `consume(acción)` gestiona las pulsaciones. **Apuntado a pie:** en reposo el ratón orienta durante el movimiento del cursor y 240 ms después o mientras se dispara con clic; con mando, el stick derecho apunta y el gatillo derecho dispara. `Game.resolveAim` lo convierte en `controls.aiming/aimDx/aimDz` (rayo de la cámara al plano y = 1,1 para el ratón; ejes de la cámara para el stick, con ayuda de ~11° hacia el peatón más alineado). El jugador mira al objetivo y anda de lado; `Weapons.muzzle` dispara exactamente en esa dirección. A pie el cursor es una cruz y con stick se dibuja la retícula `.hud-reticle`. En coche se sigue disparando hacia delante.
- `src/core/assets.ts`: caché de GLB y texturas (`loadGLTF`, `loadTexture`, `loadHDR`).
- `src/map/RoadGraph.ts`:
  - Carriles: `laneGeometry`, `laneOffset` y `lane()`, que devuelve un `LanePath` en caché.
  - `parkingOffset`, índice espacial (`edgesNear` y `nearestEdge`), `streetName`, `findSpawn` y `route()` (A* que respeta sentidos). La polilínea se recorta en los tramos de salida y llegada. `tests/graph.test.ts` comprueba el recorrido parcial de una misma calle en ambos sentidos.
- `src/render/`:
  - `Renderer.ts`: postproceso según calidad (GTAO solo en alta, bloom, SMAA, pase de gradación con viñeta y tilt-shift opcional) y los presets `QUALITY` (sombras y cantidad de tráfico y peatones).
  - `CityRenderer.ts`: capas de suelo agrupadas en celdas de 400 m; árboles, farolas, semáforos (`setSignal`), contenedores, marquesinas e instalaciones de azotea instanciados (un `InstancedMesh` por tipo; la placa solar usa una textura de lienzo, `solarTexture`). Los árboles van por celdas de 160 m para que funcione el culling.
  - `materials.ts`:
    - Uniforms compartidos en `shared` (`uTime`, `uNight`, `uWet`, `uPlayer`, `uCamPos`, `uCloud`, `uField`, `uFieldXf`). `setGroundField()` sube los campos de distancia de la ciudad; `FIELD_GLSL` da `cjField(xz)` → (distancia a edificio, distancia a calzada) en metros.
    - El suelo PBR acumula charcos según la humedad. Las gotas ondulan su superficie y las ruedas levantan agua al ganar velocidad sobre asfalto mojado.
    - `groundMaterial` con albedo calibrado: si se da `texMean` (luminancia lineal media de la foto) la textura se normaliza y el tinte ES el albedo; `contrast` actúa solo en la luminancia (no lava el tono). Opciones `ao` (mapa de oclusión de la textura), `aspect` (texturas 2:1, como el adoquín) y `road` (parches de reasfaltado, suciedad y agua en la reguera). Con los campos de distancia: oclusión al pie de las fachadas (entera en la luz ambiente, a medias en la directa). Albedos: asfalto ~0,055, acera ~0,2, adoquín de plazas neutro.
    - Azoteas: manchas de humedad, terrazas de rasilla (baldosa de 28 cm con junta que se funde con la distancia) y oscurecimiento al pie del pretil (no en la albardilla).
    - `crownMaterial`: copas con racimos de hojas por ruido (color y normal) y un mínimo de luz de noche. `softRectTexture`: mancha de sombra de contacto.
    - Agua animada.
    - **Fachadas** (`wallMaterial`, `FACADE_GLSL`) por estilo: planta baja con escaparates (toldo o letrero luminoso), persianas metálicas, portales y zócalo; plantas con balcones (losa, sombra y barandilla), contraventanas, persianas enrolladas a distintas alturas, ladrillo, ventanas corridas o muro cortina; suciedad en chorretones. El vidrio tiene rugosidad 0,1 (refleja el cielo) y de noche se encienden ventanas y escaparates. El detalle fino se funde con la distancia (`fine`) para no hacer moaré. Luz rebotada cálida en las paredes de día (sin ella, las fachadas en sombra salían azul marino).
    - **Tejados de teja** (`TILE_MAP_GLSL`): la pendiente sale del gradiente del canal B (distancia exacta al alero): normal inclinada (0,8), limatesas y cumbrera rectas, caballete claro, canalón oscuro; teja árabe procedural en hileras paralelas al alero (dirección del canal A, constante en cada faldón), solape, líquenes. Las azoteas planas (`FLAT_MAP_GLSL`): lámina con solapes cada metro, gravilla (textura `gravel`), hormigón y rasilla; todo patrón por baldosa o teja se funde a distancia.
    - **Rayos X** (`XRAY_GLSL`): recorte limpio (sin tramado) de lo que tapa al jugador, con un filo cálido en las azoteas. Solo se abre, como un iris, cuando `Game.occluded` detecta que un edificio tapa al jugador (línea jugador→cámara contra `surface.heights`); uniform `shared.uXray`. Antes recortaba siempre y dejaba arcos en las fachadas de cualquier calle estrecha.
    - Los climatizadores instanciados usan el atlas local `public/assets/textures/rooftop-unit.png`.
    - **Sombras de nubes** (`addCloudShadow`): manchas que se mueven con el viento y multiplican la luz saliente de suelo, calles, marcas, paredes y azoteas (solo materiales NO instanciados). Intensidad `shared.uCloud`. Suelo mojado: anillos de gotas en la normal.
  - `Renderer.ts` también hace **resolución dinámica** (`adapt(dt)`, llamada desde `Game.frame`): si más del 15 % de ~1,5 s de fotogramas pasan de 22 ms baja la escala (mín. 0,6) y sondea subirla con espera creciente; se desactiva con `?dyn=0`. El tamaño de partícula usa `bufferHeight` (píxeles reales). El pase de gradación incluye una curva S de contraste (`uContrast`). Con GTAO, `samples: 8` en AO y denoise: GTAO es lo que hunde «alta» a 30 fps en la GPU de pruebas (reutilizar la profundidad del render principal empeoró: el coste está en el shader de AO).
  - `Environment.ts`: keyframes de día y noche, clima, niebla y HDRI. Fija `shared.uCloud` (sombras de nubes). El sol sale por el este (+x) a las 6 h y se pone por el oeste a las 20 h, inclinado al sur. La noche usa cielo y luna poco saturados (`0xa3b2d4`, 0,42) y suelo algo cálido: antes las azoteas claras salían azul eléctrico.
  - Gradación (`Renderer.ts`): además de tinte, saturación, curva S y viñeta, viraje partido (`uShadowTint`/`uHighTint`): sombras algo frías y luces cálidas de día; de noche, sombras azules y luces de sodio.
  - `CameraRig.ts`: FOV 14°, altura entre 118 y 250 m según la velocidad (máxima a 44 m/s), anticipación con tope proporcional a la altura, sacudida y seguimiento inclinado. C alterna entre norte arriba y seguimiento del rumbo.
  - `Effects.ts`: marcas de frenada, partículas (Points), piezas sueltas y lluvia. Las salpicaduras de lluvia tienen su propio pool (`drops`); antes compartían el del humo, lo saturaban y se veían como discos grises enormes. Sombras de contacto de los coches (`effects.contact`): un único `InstancedMesh` que `Game.update` rellena cada fotograma con los coches a menos de 110 m del foco. Las piezas sueltas de un choque toman el color de la carrocería (materiales por color en caché; la variante pintada se precompila en `warmupObjects`).
- `src/physics/PhysicsWorld.ts`: mundo Rapier, grupos (`G_WORLD`, `G_VEHICLE`, `G_PLAYER` y `G_PROP`) y `rayFree`. Todo lo estático va agrupado con `StaticBatch`: un colisionador (polilínea con segmentos sueltos) por celda de 64 m; los árboles son octógonos. Con miles de colisionadores sueltos el paso costaba ~1 ms; agrupados, ~0,3 ms. El **mobiliario rompible** (`props`, de `buildProps`) va en celdas propias de 64 m (`PropCell`, dueño del colisionador en `owners`): `setPropSolid(id, on)` marca la celda y se rehace antes del paso siguiente. `propSolid[id]` dice si la pieza está de pie.
- `src/map/props.ts`: lista única del mobiliario rompible (`PropDef`: farolas, semáforos, contenedores, bancos y marquesinas, en el mismo orden que sus instancias de `CityRenderer`) y geometría pura: `vehicleTouchesProp` (círculo o rectángulo contra el rectángulo del coche, SAT), `impactSpeed` (normal entera + 35 % de la tangencial) y `poleAngularAccel`. Tests en `tests/props.test.ts`.
- `src/gameplay/StreetProps.ts` (`StreetPropSystem`, `game.props`): en `fixedUpdate` (después del tráfico y antes de `physics.step`) mira qué coches tocarán una pieza en ese paso. Por encima de `BREAK_V` (farola 4,5 m/s, semáforo 4,2, banco 3, marquesina 4, contenedor 1,2) la pieza deja de chocar y el coche pierde solo el impulso que se lleva (`MASS`), con algo de giro y daño; por debajo, Rapier la trata como obstáculo. Farolas y semáforos caen como una barra que pivota en la base (el brazo queda tumbado, la luminaria sale despedida y se apaga su charco de luz); los coches arrastran los postes caídos; si caen sobre un coche lo abollan. Los contenedores pasan a ser cuerpos dinámicos (`LooseProp`, 140 kg, CCD) que se empujan y vuelcan con golpes fuertes (dibujo interpolado con `game.alpha`); los bancos se rompen en tablones y a las marquesinas les estalla el cristal (la estructura se queda). `blast()` (lo llama `Weapons.explode`) rompe y empuja todo en el radio; `shot()` revienta cristales y empuja contenedores. Lo roto se recompone pasados 25 s si está a más de 110 m del foco de la cámara y nada ocupa su sitio; como mucho 32 contenedores sueltos. Las instancias se ocultan con matriz de escala 0 y se suben solo los rangos cambiados (`addUpdateRange`). Romper mobiliario a la vista de la policía es una infracción (`report`).
- `src/vehicles/`:
  - `specs.ts`: fichas de 16 modelos Kenney, `PAINTS` y `MODEL_SCALE = [1.25, 1.3, 1.6]`. Las fichas son «realistas» y `S()` les aplica el ajuste arcade (`ARCADE_POWER` 1,45, `ARCADE_FORCE` 1,25, `ARCADE_DRAG` 0,8). La punta la marca sobre todo el amortiguamiento lineal de Rapier (0,05·m·v), no solo el aire: usa `Vehicle.topSpeed()` (resuelve P = d·v³ + k·v²), no `cbrt(power/drag)`.
  - `Vehicle.ts` (ajuste «GTA clásico»): `CORNER_K = 6.5` (rigidez de neumático; con 9 iba clavado), `ASSIST_SCALE = 0.7` y umbral de deriva del control de estabilidad en 0,2 rad. **Ajuste arcade** (constantes al principio del fichero): agarre ×1,1 más hasta +16 % con la velocidad (`ARCADE_GRIP*`); solo el 55 % de la transferencia de peso longitudinal cuenta para el agarre (`ARCADE_WT`: acelerar apenas quita giro); `DRIVE_K` 0,3; tracción lateral fuera de los neumáticos (`ARCADE_LAT`, 2,2/s hasta 0,32 g) para que el coche siga al volante; freno de mano con guiñada objetivo (`HANDBRAKE_W` 1,8 rad/s, frena el giro por encima de 1,3 veces: sin trompos), freno de mano de 0,16 g, ayudas y tracción lateral que vuelven en `HAND_FADE` (0,4 s) y derrape que devuelve hacia delante parte de la velocidad perdida de lado (`DRIFT_REDIRECT`). Dirección más rápida (6/s girando, 9/s al centro, 12/s contravolante). El tráfico usa el mismo modelo: se atasca algo menos que antes y no derrapa. Cada eje consulta el firme bajo su punto de contacto. Jugador y tráfico comparten la humedad del asfalto. El balanceo y el cabeceo responden a las aceleraciones lateral y longitudinal. Material de coche: el shader clasifica cada celda de la paleta de Kenney (16×4) en cristal (fila 3, cols 0-1), goma (fila 2, cols 2-5), plata (6-7) y cromo (10-11) y les da rugosidad, metal y reflejo propios; la pintura refleja 2,4× más cielo.
  - `Vehicle.ts`: modelo de neumáticos con ángulos de deriva, círculo de fricción y transferencia de peso. Frenos separados de la tracción con ABS y reparto electrónico (62/38; cada eje frena como mucho al 90 % delante y 55 % detrás de su adherencia), prioridad del giro sobre el motor en el eje motriz (el motor usa el agarre que deja libre el giro, con un mínimo `GAS_MIN`; si no, un tracción delantera no giraba acelerando) y control de estabilidad (par corrector si gira más de lo que pide el volante o la deriva pasa de ~8°). Su intensidad es `spec.assist` (0-1) y el freno de mano las desactiva para poder derrapar. CCD solo por encima de 14 m/s. También:
    - Repintado mediante shader: detecta la celda de pintura de la paleta `colormap` de Kenney. El mismo shader atenúa el cielo que refleja y recibe la carrocería cerca de las fachadas (campos de distancia): en una calle estrecha y en sombra el coche ya no sale rosáceo.
    - **Suspensión** (`susp`, `stepSuspension`, en el paso fijo): balanceo, cabeceo y altura como muelles amortiguados (~1,5-2 Hz, poco amortiguamiento: rebota un poco al frenar). La inclinación escala con `spec.cgHeight`. Cada eje mira si pisa algo elevado (acera, plaza, césped): el coche sube 15 cm a la acera, cabecea con un eje arriba y otro abajo y, al cruzar el bordillo, recibe un golpe y pierde algo de velocidad (`bump` → evento `curb`: sonido, sacudida de cámara y vibración).
    - `spec.cgHeight`: altura del centro de gravedad (0,36 m el bólido, 0,47-0,55 m turismos, 0,66-0,85 m SUV y furgonetas, 0,9-1,1 m camiones). Manda en la transferencia de peso; el bólido trompeaba al frenar en curva con la altura común de 0,55 m.
    - Daño a partir de Δv (`prevVel`).
    - Abolladuras: se encolan (`Vehicle.dents`) y `Game.update` aplica una por fotograma (`flushDents`); la primera de cada coche copia la geometría (~3 ms) y en un choque se abollan los dos coches.
    - Luces: faros, haz en el suelo, luces de freno y marcha atrás, y sirena.
- `src/entities/`: `Character.ts` (ver «Personas · 024») y `Player.ts` (a pie o en coche).
- `src/ai/`:
  - `TrafficLights.ts`: dos grupos de fase por cruce, con el mismo algoritmo de grupos que `buildCity`.
  - `Traffic.ts`: `Driver` con modos `cruise`, `parked`, `chase`, `goto`, `race` y `flee`. Usa pure pursuit e IDM, reserva cruces, cede el paso a sirenas, sale marcha atrás si se atasca, aparca de forma determinista y gestiona el despawn en anillo. `adopt()` y `spawnOnLane()` sirven para crear coches desde las misiones y la policía.
  - `Pedestrians.ts`: aceras derivadas de las aristas, esquinas y cruces, esquivas, bocadillos y reutilización de personajes (pool).
- `src/gameplay/`:
  - `Weapons.ts` (`WeaponSystem`): **Sistema de armas completo** con 4 tipos. Disparo hacia delante (a pie con `Player.heading`; en coche con `Vehicle.forward`). Trazado instantáneo (`trace`): raycast de Rapier para paredes y vehículos, círculos para peatones y jugador. Detalles:
    - **Pistola**: 1 disparo/pulsación, daño 34 a peatones, cadencia 0,26 s, 120 balas. Sonido: pitch bandpass ~1800 Hz.
    - **Metralleta**: ráfaga automática, daño 16 por bala, cadencia 0,085 s, 180 balas. Sonido: pitch ~2400 Hz, cadencia rápida.
    - **Escopeta**: 8 perdigones por disparo (abanico ~25°), daño 25 cada uno, cadencia 0,6 s, 32 balas. Sonido: pitch bajo ~900 Hz.
    - **Lanzacohetes**: proyectil visual, radio explosión 9 m, daño 130 en centro (cae por distancia), empuje radial a coches, 4 cohetes. Sonido: retumbo profundo ~75 Hz.
    - Cohetes con proyectil (`Rocket`): collider esférico, dibujado como cilindro girado, explota al tocar. `explode()` aplica daño y `applyImpulse` a los coches dentro del radio.
    - **Daño a coches** (`Vehicle.shotDamage`): resta de salud multiplicada por `damageScale` (varía por modelo). Coches con `health <= 0` arden (`uBurn`) y explotan tras mecha (si el jugador dentro, muere).
    - **Daño a peatones** (`Pedestrians.hurt`): reduce `hp`. Si mueren (`hp <= 0`), entran en estado `'dead'`, reproducen animación `'die'`, generan mancha de sangre (`bloodPool`) y emiten `pedKilled`. Los vivos huyen del origen. Los muertos desaparecen tras ~90 s fuera de cámara.
    - **Daño al jugador** (`Player.hp`, máx 100): regenera tras 8 s sin daño a pie. En coche no regenera. `shootT` anima el disparo («holding-right-shoot»).
    - **Munición**: 4 cajas naranjas instanciadas, se recolocan en spawn tras recoger. Array `ammo[weapon]` rastrea cantidad. HUD muestra arma actual (1-4), nombre, munición y color rojo si está vacía.
    - **Policía armada** (`updateCops`): desde 2 estrellas, coches patrulla y agente a pie (officer) disparan (`gunshot` sintetizado). Acierto depende de distancia y velocidad del jugador. Agente muerto (`state === 'dead'`) suma estrella, se detiene de ser especial y se elimina.
    - **Teclas**: J/X/clic izquierdo dispara; Q o 1-4 cambian arma; en mando, X dispara.
    - **Eventos nuevos**: `shot(id, x, z)` al disparar (id = nombre arma), `explosion(x, z, r)` al explotar, `ammo()` al recoger munición, `pedKilled(ped)` al matar peatón, `wasted(reason)` al morir jugador.
  - `ballistics.ts`: geometría pura de trazado (círculos para peatones, hit test). Tests en `tests/ballistics.test.ts`.
  - `Effects.ts`: partículas nuevas para armas. `tracer(x, z, ex, ez)` (estela), `muzzle(x, z, heading)` (destello), `impactSparks(x, z)`, `blood(x, z, dx, dz, count)` (salpicaduras directas con color), `bloodPool(x, z, wet)` (mancha en suelo), `scorch(x, z, r)` (quemado), `explosion(x, z, r)` (bola de fuego y humo), `fire(x, z, lifetime)` (fuego en coche ardiendo). Estelas y manchas son `InstancedMesh` con color por instancia, todas ocultas bajo tierra al inicio para precompilación de shaders.
  - `Audio.ts` (`gunshot`, `boom`): síntesis real‐time. `gunshot(id, x, z)` genera ruido filtrado (bandpass según arma) + tono grave (sine wave). `boom(x, z, r)` mezcla ruido grave + retumbo profundo, duración crece con radio. Ambos con atenuación por distancia y pan estéreo.
  - `Player.ts` nuevos campos: `hp` (100 máx), `hurtT` (segundos desde último daño), `dead` (flag de reaparición), `shootT` (duración de animación de disparo).
  - `Police.ts`: agente a pie (`officer`) que hiere/dispara. Si muere, se notifica y deja de ser marcado especial.
  - `Missions.ts`: misiones fallan si `wasted`.
  - `HUD.ts`: panel `.hud-wp` muestra arma, munición, barra de salud (verde → amarillo → rojo por HP). Se oculta en coche con salud completa.
  - `Missions.ts`: puntos de encargo sobre POI reales, misiones (Taxi, Reparto, Carrera, Ambulancia y BuscaCoche), talleres, chapas, GPS (malla de chevrones) y `Marker`. Fuera de misión, Tab pausa y permite marcar el servicio más cercano de cada tipo o quitar el destino. La ruta termina al llegar. Iniciar una misión da prioridad a su objetivo.
  - `SaveGame.ts`: localStorage `callejero.save.v1` con dinero, estadísticas, chapas, récords y ajustes. El campo opcional `lastCity` guarda el identificador y el nombre de la última ciudad predefinida cargada desde el menú. El acceso rápido inicia una partida allí desde el punto de salida. `progression` (`DriverProgress`) se normaliza al cargar (`normalizeProgress`): un guardado antiguo o dañado sale a cero sin tocar el resto.
  - `Progression.ts` (modelo puro, sin render ni reloj): XP y 8 rangos derivados de la XP, tres retos de 5 hitos (`distance`, `services`, `drift`; el hito se marca antes de pagar) y la serie de conducción (`ProgressionModel.sample`): derrape real (≥ 8 m/s, deriva lateral ≥ 2,5 m/s, `slip` ≥ 0,35 sobre asfalto, 0,35 s seguidos) y adelantamientos; multiplicador hasta ×3, tope de 5000 puntos, se cobra a los 3 s sin maniobra o a los 30 s (máximo 50 € y 100 XP). Odómetro propio con desplazamiento real del coche: descarta saltos, ruedas girando en el sitio y pasos de más de 0,2 s. Tests en `tests/progression.test.ts`.
  - `DrivingRewards.ts` (`game.driving`, sistema): alimenta el modelo con el `Vehicle` real, detecta adelantamientos ajustados (`NearMissTracker`: el otro coche pasa de delante a detrás con 0,18-1,15 m de holgura; 12 s de enfriamiento por coche), cancela la serie con golpe propio, atropello, daño, disparo, cambio o salida del coche, detención y muerte, paga con `missions.addMoney`, guarda cada 5 s y en cada premio y deja el aviso del HUD en `notice`. No avanza en pausa.
- `src/audio/`: `AudioSystem.ts` (mezcla, neumáticos, sirena de dos tonos, claxon, ambiente y lluvia; motores, choques y roces sintetizados: ver «Repaso gráfico y sonido · 018») y `Radio.ts` (3 emisoras generativas).
- `src/ui/`: `HUD.ts`, `Minimap.ts` (imagen pre-renderizada a partir de la rejilla; también el mapa grande), `Screens.ts` (todas las pantallas) y `styles.css`. El acento visual es `#ff7a2a`. El HUD muestra marcha, revoluciones, velocidad y distancia en línea recta al destino. La portada usa una captura del motor guardada en `public/assets/portada-barcelona.jpg`.

## Recetas
- **Nuevo barrio de salida:** añádelo a `BARRIOS` en `src/map/city.ts` y pasa `npm test` (`tests/barrios.test.ts` exige salida en calzada a menos de 250 m).
- **Nueva misión:** crea una clase que implemente `Mission` (con `status`, `update` que devuelve `'run'`, `'win'` o `'fail'`, `cleanup` y `reward`). Arráncala desde `startMission()`, añade su tipo a `GiverKind` y `GIVER_INFO`, y colócala en `placeGivers()`.
- **Nuevo vehículo:** añádelo a `SPECS` (modelos en `public/assets/models/cars`) con su `cgHeight`. Si es de tráfico, ponle `traffic > 0`. Pasa `node scripts/handling.mjs <id>`: si `brakeInTurn` supera ~30°, baja `cgHeight` o revisa el agarre.
- **Nuevo asset:** inclúyelo en `fetch-assets.mjs`, que solo extrae lo necesario. Todo debe ser CC0 y hay que añadirlo a `CREDITS.md`.
- **Ajustar daño de armas:** edita `WEAPONS` en `src/gameplay/Weapons.ts`. `pedDmg` es daño a peatones, `vehDmg` es daño base a vehículos (multiplicado por `damageScale` del modelo). Cadencia es segundos entre disparos. Recarga sin probar: daño de pistola, escopeta vs armadura de peatones, radio de explosión de cohetes.
- **Nueva arma:** añade a `WEAPONS` (id, nombre, `pedDmg`, `vehDmg`, cadencia, munición inicial), `WEAPON_NAMES`, y lógica en `shoot()`. Incluye sonido en `AudioSystem.gunshot()` (parámetros de bandpass y tono). Incluye en `Effects` si necesita estela o impacto especial. Verifica con `perf.mjs` que no haya shaders nuevos en partida.
- **Probar una mecánica:** usa el smoke con `--script`. Ejemplos: `--script="game.weapons.shoot('pistola')"` para disparar, `--script="game.police.addStar(3,'x')"` para sumar estrellas, `--script="game.player.char.hurt(50, 0, 0)"` para herir jugador. Con `--script="(()=>{const gv=game.missions.givers.find(x=>x.kind==='carrera');game.player.vehicle.setTransform(gv.x,gv.z,0)})()"` para teletransportarse a un encargo.

## Trampas conocidas
- **`clipper2-js` estropeaba sus propios datos:** `InternalClipper.getClosestPtOnSegment` e `getIntersectPoint` devuelven a veces el mismo objeto punto que reciben, y la librería lo modifica después. Salían polígonos deformados y, en una zona de Churriana, un bucle sin fin (la zona no terminaba nunca y el coche se quedaba parado en el borde). `src/map/build/clipperFix.ts` hace que devuelvan copias: impórtalo (`geom.ts` ya lo hace; los scripts que usen Clipper, también). `tests/clipper.test.ts` lo vigila.
- **No uses `ClipperOffset` para engrosar líneas abiertas** (clipper2-js devolvía bordes dentados en los caminos circulares): `inflateLines` hace una cápsula convexa por tramo, sin unir. Clipper sigue dejando alguna rendija entre capas; por eso cada tesela lleva una base de acera a −0,2 m (salvo donde hay agua).
- El suelo de fuera de la zona (`buildOutskirts`) es un **marco**. Como plano entero a −5 cm tapaba toda el agua (va a −1,1 m).
- earcut falla con anillos muy finos o huecos que tocan el contorno y genera triángulos fuera del polígono (se veían manchas grises de azotea tapando calles). `flatPolygon` comprueba el área con `deviation` y descarta los triángulos que se salen; las bandas finas (pretil) se calculan con una diferencia de Clipper, no como «contorno con hueco». Los contornos de OSM no tienen orientación fija: un offset negativo puede agrandar en vez de encoger. `tests/triangulation.test.ts` vigila que no vuelva.
- `clipper2-js`: `RectClip` falla (se usa `rectClip` propio por intersección con prefiltrado) y el `PolyTree` no funciona (el anidado de huecos se hace en `forEachPolygon` según la orientación). `ClipperOffset` trata `delta` como **anchura total** en caminos abiertos: `inflateLines` multiplica por 2. Su **inglete** (`JoinType.Miter`) mete a veces picos absurdos en aristas diminutas (vértices a cientos de metros): un offset que vaya a geometría visible hay que validarlo (ver `innerRoofRings`). Así salían más de 10 000 astillas de azotea por ciudad, que se veían como líneas negras cruzando calles y tejados. `tests/triangulation.test.ts` exige ahora que todo vértice de azotea quede junto a una celda de edificio.
- earcut con huecos que no pertenecen al contorno tiende puentes hacia ellos: a cada trozo de azotea se le pasan solo sus propios patios.
- **PowerShell 5.1** (`Get-Content -Raw` + `Set-Content`) lee el UTF-8 sin BOM como ANSI y deja «BÃ³lido»: no edites ficheros del proyecto así; usa el editor o Node.
- Three ya declara `attribute vec2 uv`. No lo redeclares en `onBeforeCompile`.
- Rapier: aplica impulsos en cada paso con `applyImpulse` y `applyTorqueImpulse`. Las fuerzas con `addForce` persisten de un paso a otro. Los coches aparcados duermen: solo se simulan si `!isSleeping()`.
- La cámara tiene que quedar por encima de los edificios. Las alturas están limitadas a 64 m (`MAX_H`) y el FOV es estrecho para conseguir el aspecto casi ortográfico.
- El collider redondeado recibe la masa mediante `setMass(spec.mass)`. Para cambiar un modelo, comprueba la masa simulada y las distancias de frenado con `node scripts/handling.mjs sedan` (sustituye `sedan` por su identificador).
- **Tirones por shaders:** todo lo que pueda aparecer en partida debe compilarse en `Game.warmup()`, que dibuja un fotograma con TODO visible y sin frustum culling (la compilación va por `Renderer.compileScene()`: `compileAsync` en paralelo con el render target del postproceso activo, porque las variantes de shader dependen de él; también precompila los pases de postproceso. Bajó la carga de ~8,7 s a ~5,5 s. Quedan 3 programas —OutputPass y SMAA— que se compilan en el primer render). Si añades un material, modelo u objeto nuevo, inclúyelo ahí y comprueba con `perf.mjs` que `links` sale vacío. Además:
  - No cambies en partida el número de luces ni su `visible`/`castShadow` (recompila todos los shaders). De noche el sol sigue encendido con intensidad 0 y `shadowMap.autoUpdate = false`.
  - `PCFSoftShadowMap` ya no existe en Three 0.187 (lo cambia a PCF en el primer pase de sombras): usa `PCFShadowMap`.
  - Todo objeto que proyecte sombra y se cree en partida necesita `useStableDepth(obj)` (`materials.ts`); si no, el material de profundidad compartido de Three genera variantes según el orden de dibujo.
  - Los `InstancedMesh` que vayan a usar color por instancia deben tenerlo desde el principio (si aparece después, cambia el shader).
- **Disparos y colisiones:** `Weapons.trace()` usa raycast de Rapier (`castRay` con `timeOfImpact`) para paredes y coches, pero círculos con broadphase para peatones (más rápido que raycast). La geometría pura está en `ballistics.ts`. Si añades una nueva forma de colisionador, actualiza ambos métodos.
- **Salud de peatones:** los peatones tienen `hp` iniciado a 60. No regeneran como el jugador. Cambiar `WEAPONS[id].pedDmg` cambia el daño directo. Explosiones usan `hurt()` con daño reducido por distancia.
- **Picos de física:** un pico notable ocurre cuando el jugador muere y reaparece (`Game.onWasted`): teleport costo (~64-85 ms). Es esperado. Si añades teleports frecuentes, ve a `PhysicsWorld` para optimizar.
- **Eventos nuevos:** `shot(id, x, z)` se emite al disparar (no al acertar). `explosion(x, z, r)` se emite tras explotar cohete. Ambos son capturados por `AudioSystem` para síntesis en tiempo real. No los emitas directamente desde el trazado, solo desde `shoot()`.
- La ciudad (`cityR.root`) tiene las matrices congeladas (`matrixAutoUpdate = false`, `matrixWorldAutoUpdate = false`): no muevas ni añadas hijos sin recalcularlas.
- La cámara de sombras se ajusta a lo visible (`Environment.fitShadow`) y se alinea con la rejilla de texels; los peatones fuera de cámara se ocultan (no se dibujan, ni animan, ni proyectan sombra).
- El `dt` de `requestAnimationFrame` puede salir negativo (su marca de tiempo es anterior a un `performance.now()` previo): `Game.start` lo limita a [0, 0,1].
- Los modelos Kenney apuntan hacia +Z y su +X es la **izquierda** del modelo. El suelo de los coches está en y = −0,3 (se compensa con `model.position.y`).
- El bloom de día debe tener el umbral por encima de 1, o el sol reflejado en los coches parece un faro.
- Atribución obligatoria de OSM (ODbL) en la pantalla de carga, el HUD y los créditos.
- **Overpass** (comprobado el 30-11-2026): overpass.openstreetmap.fr NO es público (solo usos autorizados: a los navegadores les responde 403/502) y no se usa; mail.ru tarda 5-25 s, admite dos consultas a la vez y corta con 504 las consultas de más de ~0,5 km² en el centro de una ciudad (por eso se pide de una o dos teselas); overpass-api.de responde 406 a agentes genéricos (`node`, `curl`, «Mozilla/5.0 (compatible…)») y a menudo 502; los scripts usan `Callejero/0.2 (videojuego de OpenStreetMap)`. kumi y private.coffee a veces no responden y sus páginas de error no llevan CORS (salen errores de consola que no son del juego). Una respuesta con `remark` de error trae datos a medias. overpass.osm.ch solo tiene Suiza y overpass-api.openhistoricalmap.org es otro mapa: no sirven.
- **Relevo de zona y texturas:** `Game.dispose(true)` no libera las texturas de la caché de assets (`isCachedTexture`): la zona siguiente usa las mismas y volver a subir las 2K con mipmaps congelaba ~0,7 s. En un relevo (`reused`), el precalentado no compila ni dibuja la ciudad entera (los programas ya existen): solo lo visible.

## Estado y pendientes

- **Nombre de calle discreto (30-11-2026).** Etiqueta de 11 px en esquina inferior izquierda de pantalla, fuera del minimapa. Nombre completo: sin puntos suspensivos, con salto de línea si hace falta. Se consulta calle cada 0,4 s y solo se cambia DOM cuando cambia nombre; se oculta si no hay calle identificada. Altura adicional desplaza controles táctiles inferiores para dejar sitio al texto. No volver a usar cartel central para calles. Verificado build, posición y cambio entre dos calles en artefacto estático.

- **Revisión de estabilidad y carreteras (30-11-2026).** Informe en [docs/revision-2026-11-30.md](docs/revision-2026-11-30.md). Corregidos en `roads.ts`: pasos de cebra perdidos en segmentos largos, selección incorrecta de vía peatonal y líneas de detención fuera de calzadas de sentido único/asimétricas. Seis regresiones nuevas en `tests/road-markings.test.ts`; `city.test.ts` comprueba mallas finitas e índices válidos en cinco ciudades. No modificar estas reglas sin pasar ambas pruebas. Revisión no equivale a garantía de cero glitches en toda la ciudad.
- **Móvil, HUD y pantalla completa.** Controles automáticos por capacidad táctil, ajustes Automático/Sí/No y HUD reducido; información completa de misión en mapa. Pantalla completa en menú/pausa y como primera opción de Más móvil, usando raíz del documento. `npm run mobile-test` verifica entrada, mapa, avisos y fullscreen. Evitar reintroducir carteles grandes o ayudas persistentes.
- **Publicación GitHub Pages.** `origin` apunta a `https://github.com/malgusto/callejero.git`; `main` remoto contiene build estático, no coincide con historial fuente local `master`. Publicar `dist/` mediante worktree separado conservando historial remoto; no forzar push ni sustituir main por fuente. Web: https://malgusto.github.io/callejero/ . Incluir `.nojekyll`, `CLAUDE.md` e informe de revisión. Validar artefacto bajo `/callejero/` y comprobar HTML/recursos públicos tras despliegue.

- **Progresión del conductor (30 de noviembre de 2026).** Especificación y validación en [Progresión de conductor](specs/006-progresion-conductor/validation.md). Series de derrapes y adelantamientos ajustados, XP y 8 rangos, tres retos de 5 hitos, rango y serie en el HUD y pantalla «Mi progreso» en menú y pausa. Arreglado de paso: avisos de dinero simultáneos que se pisaban y «Mi progreso» que no cabía a 1280×720. Verificado: typecheck, 99 pruebas, build, `progression-test.mjs` y `menu-test.mjs` sin errores, `perf.mjs --vsync` en Málaga (p99 17,1 ms, `DrivingRewards` 0,02 ms, sin shaders en partida). Sin probar a mano: el tacto de las series con teclado y mando y el equilibrio de premios en una partida larga.

- **Conducción arcade (30 de noviembre de 2026).** Coches ~20 % más rápidos y con mucha más aceleración, más agarre (más con la velocidad), acelerar ya casi no quita giro, tracción lateral arcade, freno de mano que cierra la curva sin trompos y sin comerse la velocidad, salida de derrape acelerando, dirección más rápida; cámara algo más alta a gran velocidad; policía (47 m/s) y rivales de carrera (28-38 m/s) acordes; marchas del HUD con la punta real; abolladuras repartidas por fotogramas. Verificado: typecheck, 41 pruebas, `handling.mjs` (cifras en «Referencia de manejo»), smoke en las 5 ciudades sin errores y `perf.mjs --vsync` sin programas nuevos. Visto de paso: con el coche **quieto** en Madrid salen fotogramas de 33 ms (73-142 de ~700, sin pico de CPU ni más draw calls); `perf.mjs` no lo veía porque siempre conduce, y ahora a veces sí porque el coche de la prueba choca y se queda parado. Sin investigar (¿la GPU baja de frecuencia con poca carga?). Sin probar a mano: el tacto del nuevo manejo con teclado y mando.

- **Repaso gráfico y tránsitos entre zonas (30 de noviembre de 2026).** Especificación, plan y tareas en [Gráficos y continuidad](specs/003-graficos-y-continuidad/tasks.md).
  - Gráficos: fachadas por estilos (balcones, contraventanas, bajos comerciales con toldos y letreros, ladrillo, muro cortina), tejados de teja a cuatro aguas con teja árabe a partir de la distancia exacta al alero, azoteas con lámina, gravilla y hormigón, casetones, depósitos, placas solares, lucernarios, antenas y chimeneas, luz rebotada en fachadas en sombra, noche menos azul y rayos X como recorte limpio que solo se abre si algo tapa al jugador. Nueva portada.
  - Tránsitos: rejilla de zonas solapadas a la mitad (relevo en mitad de terreno cargado, a ~380 m del centro; con misión activa, cerca del borde), caché de OSM por teselas en IndexedDB, descarga de fondo de las 8 vecinas, teselas precocinadas para las ciudades predefinidas, carrera escalonada entre servidores con salud medida y reintentos, y relevo con imagen congelada y fundido (sin negro). Relevo medido: ~1,1 s → ~0,35 s.
  - Verificado: typecheck limpio, 41 pruebas (5 nuevas en `tests/tilepack.test.ts`), build, smoke sin errores en las 5 ciudades (carga 4,2-6,5 s, ~1,6-1,7 M triángulos), `perf.mjs --vsync` en Madrid y Sevilla a 60 fps (p99 17 ms, CPU ~5,5 ms por fotograma) sin programas compilados en partida, cinco relevos seguidos sin crecer la memoria JS ni los programas (+2 texturas y +3 geometrías por relevo, ya existía) y `continue-test.mjs` en vivo en Sevilla: relevo de la celda 0_0 a la 1_0 en el mismo punto real (0,0 m) en 404 ms. Ese día Overpass tardaba hasta 4 minutos por tesela: sin teselas precocinadas, la primera descarga de una vecina puede tardar.
  - Arreglado después (mismo día): el coche se quedaba parado en el borde con «Cargando la zona siguiente…». Causas: la descarga de fondo seguía bajando las vecinas de la zona anterior y, con una sola consulta a la vez, tapaba la que hacía falta; y no había plan B si la red no llegaba. Ahora: descargas en paralelo por servidor, fondo cancelable, zona parcial con prisa y mejora en el sitio, y paquetes precocinados de 2 anillos.
  - Paquetes precocinados a 2 anillos completos en las 5 ciudades (Madrid 3,4 MB, Barcelona 8,1, Valencia 3,4, Sevilla 2,1, Málaga 2,7). Pendiente: conservar el tráfico cercano en el relevo; streaming sin relevo (losas en caliente y origen flotante). Sin probar a mano: el tacto del relevo conduciendo deprisa y la descarga en vivo en una zona personalizada nueva.

- **Mobiliario rompible, apuntado y optimización (29 de noviembre de 2026).** Farolas, semáforos, contenedores, bancos y marquesinas se rompen con choques, explosiones y disparos y se recomponen fuera de la vista (ver `StreetProps.ts`); marquesina rehecha en estructura opaca más cristal. Apuntado con ratón y stick derecho a pie. HUD: el dinero solo se formatea al cambiar y las ayudas se calculan cada 0,15 s; las partículas no se recorren ni se suben sin ninguna viva. `props-test.mjs` superado en Barcelona (día) y Málaga (noche). El proyecto está en git desde este día. Sin probar a mano: el apuntado con mando físico y el tacto de los choques contra mobiliario.
- **Continuar por el mapa** (`src/game/Continuation.ts`, `window.continuation`). Zonas en rejilla fija de paso medio lado (650 m), proyectadas con el mismo origen. La vecina se construye en el worker antes de llegar (`prepareWorld` + `pumpJobs`) y `swapWorld` cambia solo el mundo estático: coche, tráfico, policía, misión y cámara siguen. `covered()` limita los relevos a Málaga. La vecina que se pide es la del punto donde, a la velocidad actual, se cruzará el umbral de relevo (como mucho dos construyéndose a la vez); `window.continuation.lastSwap` da los tiempos del último. Con `?smoke=1` está desactivado salvo `&cont=1`.

- **Repaso gráfico y de física (29 de noviembre de 2026).** Suelo con albedos calibrados, oclusión junto a fachadas, reguera, parches de asfalto, cara superior del bordillo y adoquín en plazas; azoteas con rasilla, manchas y pretil sombreado; copas con hojas; sombras de contacto; viraje partido; farolas en calles peatonales; arco del sol corregido; suspensión con rebote y bordillos; altura del centro de gravedad por modelo; nueva portada. Arreglado el fallo de las astillas de azotea. Typecheck limpio, 30 pruebas superadas, smoke sin errores en las 5 ciudades (carga de 4,3 a 6,1 s) y `perf.mjs --vsync`: 60 fps en calidad media sin compilar shaders en partida (CPU ~5,3 ms por fotograma, 95-130 draw calls). Manejo: el bólido frena en curva con 27,7° de deriva (antes trompeaba, 61,6°); el deportivo, 20,6° (antes 28°); SUV, furgoneta y camión, ~23°; la berlina se queda en 22,2° y 42,3 m de frenada. Bordillo a 40 km/h: −3,5 km/h, rebote de 2 cm y ±3° de cabeceo. Sin probar a mano: el tacto de los golpes de bordillo con mando físico y el sonido del bordillo.

- **Validación del 29 de noviembre de 2026.** Compilación correcta y 30 pruebas superadas. En Edge se recorrieron la selección de Barcelona, el GPS al taller, la conducción, la cancelación de ruta, la pausa con teclado y el retorno tras recargar. Queda pendiente probar el mapa con un mando físico.
- **Referencia de manejo (ajuste arcade, 30-11-2026).** Berlina: 0-100 en 7,6 s (antes 12,2), punta 140 km/h (antes 115), frenada 37,9 m en seco y 46,9 m en mojado, 1,2 g en curva a 60 km/h, frenar en curva 17° de deriva, freno de mano a 60 km/h: 87° y sale a 28 km/h (antes 80° y 15 km/h). Deportivo 4,4 s y 213 km/h; patrulla 4,5 s y 191; bólido 4,8 s y 249; camión 16 s y 107. Antes del ajuste: la berlina frenaba en 42,3 m en seco y 53,1 m en mojado con 22,2° en frenar en curva. Los escenarios y resultados están en [Ciudad y conducción](specs/001-ciudad-conduccion/tasks.md) y [Experiencia de juego](specs/002-experiencia-de-juego/tasks.md).
- **Sistema de armas (completado 2026-11-29):** 4 armas (pistola, metralleta, escopeta, cohetes), trazado de disparos, daño a peatones/vehículos/jugador, explosiones, síntesis de audio, efectos visuales, HUD, animaciones, policía armada. Disparos verificados con smoke y `perf.mjs --script` (sin shaders nuevos): disparo, explosión, muerte de peatón/jugador, reaparición, policía disparando. Sin probar a mano: equilibrio fino de daño/munición, estrategia armada en misiones.
- Referencia anterior a las mejoras de conducción e interfaz: typecheck limpio, 29 tests, smoke sin errores en las 5 ciudades (unos 5,5-6,5 s de carga, 0,5-0,8 M triángulos y 95-210 draw calls en calidad media), capturas de menú, noche, lluvia y carrera, y `perf.mjs --vsync`: 60 fps estables sin compilar shaders en partida (física ~0,4-0,6 ms y render ~6 ms de CPU por fotograma).
- Sin probar a mano: manejo fino de los coches, una partida completa de cada misión con armas, la persecución larga hasta escapar, zona personalizada con Overpass en vivo desde el navegador.
- Ideas: streaming sin relevo (ver arriba), más draw-call batching (props y farolas por celdas), paradas de autobús con autobuses, prioridad a la derecha real en cruces sin semáforo, cambio de arma en mando (D-pad), persistencia de muertes en partida guardada.

## Manejo y paisaje urbano · 14 de diciembre de 2026

- A pie, `src/entities/locomotion.ts` limita el cambio de velocidad por paso de 1/60 s. WASD o flechas para trotar a 4,45 m/s. Mantener Z para andar a 1,65 m/s y Shift para esprintar a 7,2 m/s. La palanca tiene zona muerta circular de 0,15. El eje derecho de la cámara define la dirección de pantalla. La cámara de seguimiento conserva el rumbo al bajar y mantiene la altura a pie para evitar vaivenes al arrancar.
- `Player` toma la velocidad de Rapier tras las colisiones para elegir animación y cadencia. `Character` conserva la fase de la zancada entre paso y carrera. Evitar aplicar amortiguación adicional sobre el controlador.
- `Vehicle.step` ajusta la dirección del jugador según velocidad. Ambos pedales dan prioridad al freno. Tras frenar, mantener el pedal unos 0,19 s para retroceder. Desde reposo la marcha atrás es inmediata. Se conservan el manejo de la IA y la asistencia de derrape.
- `buildCity.ts` añade árboles en aceras anchas entre farolas y reserva espacio para cruces, mobiliario y arbolado existente. `CityRenderer` varía porte y color por semilla. `materials.ts` dibuja juntas y reflejos estilizados en el vidrio. No se descargan texturas adicionales.
- Comprobaciones reproducibles en `tests/locomotion.test.ts` y `node scripts/handling.mjs`. Las claves tap20 y tap100 miden grados de giro tras pulsar 0,1 s y soltar 0,3 s. El sufijo none usa el control anterior y player el nuevo. Véase [informe de revisión](docs/revision-2026-12-14.md).

## Arquitectura urbana · 14 de diciembre de 2026

Se mantienen cámara, luz, huellas OSM y colisiones. Todos los añadidos son visuales. Los símbolos de comercio son decorativos y no indican servicios reales ni puntos de interacción.

- En `src/map/build/buildings.ts`, `addFrontages` agrupa balcones y marquesinas con la pared. El material de `src/render/materials.ts` usa U negativa para distinguir lona (−2 a −1), balcón (−4 a −3) y tres símbolos (−6, −8 y −10 como inicio). Conservar el recorte de cámara, la orientación de las caras y la anchura de las crujías al editar estas piezas.
- En `placeRoofProps`, los tejados pueden llevar lucernarios alineados. Las cubiertas planas admiten jardines o terrazas de 5,8 × 4,2 m. El círculo que los contiene debe quedar separado de patios, bordes y máquinas. La semilla depende del edificio. En `CityRenderer.buildRoofProps` los índices de geometrías coinciden con `RoofProp` (7 terraza, 8 jardín). Se conserva el registro de 11 números.
- Verificación en `tests/architecture.test.ts` y `node scripts/smoke.mjs barcelona-eixample madrid-sol sevilla-centro --time=13 --drive=1`. [Comparativa y pruebas](docs/arquitectura-013.md).

## Control a pie · 014

El controlador actúa a 60 Hz. Acelera al girar y limita el cambio de velocidad sobre el vector completo. El collider circular de 0,35 m usa fricción y rebote mínimos para deslizarse junto a fachadas. Al moverse libremente, el cursor no desvía el rumbo. La pose se selecciona después de resolver contactos. Los clips laterales y de retroceso conservan la fase de la zancada.

Ejecutar `node scripts/footwork.mjs` para comprobar teclado y personaje con Rapier en un mundo aislado. [Mediciones y controles](docs/control-014.md).

## Calle realista y vida criminal · 015 (23 de diciembre de 2026)

Petición del usuario: rediseño, más opciones de juego y gráficos lo más realistas posible. Detalle en [especificación](specs/015-calle-realista/spec.md) y [validación](specs/015-calle-realista/validation.md). **Lo que dice esta sección manda sobre lo anterior** cuando se contradigan (cámara, personajes, estilo por defecto, teclas).

### Cámara y controles
- `CameraRig.mode`: 0 cenital con norte arriba, **1 cenital que sigue al coche (por defecto, decisión del usuario, 23-12-2026)**, 2 a pie de calle. `settings.look` es la versión de los valores de fábrica (3): súbela y añade la migración en `loadSave` si cambian. C los alterna; en scripts, `game.rig.mode = 1`. En la 2 el ratón o el stick derecho giran la vista y la cámara se acerca si un edificio la tapa (`surface.heights`).
- Todo lo que solo tenga sentido desde arriba (rayos X) o que estorbe de cerca (balizas, GPS) depende del modo: `Marker.eye` atenúa las balizas junto a la cámara y el GPS usa `uStreet`.
- Teclas nuevas: T teléfono, O modo foto, Shift/N/L3 nitro en coche, clic derecho o LT apuntar a pie, R3 claxon. M acepta lo que se ofrezca.
- **Tecla M**: cada sistema llama en cada fotograma a `game.suggest(texto, acción, prioridad)`; `Game.update` la consume justo antes del sistema de audio (sugerencia de más prioridad o, si no hay, `missions.missionKey()`). No leas `mission` en otro sitio.

### Módulos
- `src/render/Sky.ts` (cielo), `src/render/signs.ts` (rótulos inventados), `src/vehicles/bodywork.ts` (carrocerías), `src/entities/guns.ts` (armas en la mano).
- `src/entities/Character.ts`: personas de `public/assets/models/humans/` (MakeHuman CC0, tres niveles de detalle, un material, esqueleto común y `motions.glb`). Se regeneran con `scripts/bake-people.mjs`. Conservan los nombres `character-…` de los modelos anteriores.
- `src/gameplay/EmpireModel.ts` (puro, con pruebas) y `Empire.ts` (`game.empire`): mejoras, coches en propiedad, negocios y nitro. Se guarda en `save.empire`, normalizado con `normalizeEmpire`.
- `src/gameplay/Jobs.ts`: atraco, golpe, ladrón, persecución, duelo y banda; todos implementan `Mission` y arrancan con `missions.begin()`.
- `src/gameplay/StreetEvents.ts` (`game.events`): ofertas al azar; `start(kind)` fuerza una. `src/gameplay/Enemies.ts` (`game.enemies`): PNJ armados.
- `src/ui/Phone.ts`: `<dialog>` nativo con `showModal()`; pausa la partida. `src/ui/PhotoMode.ts`: cámara libre.
- Eventos nuevos: `hit` (el jugador acierta), `playerHurt`, `offer` y `businessBought`.

### Trampas
- `optimizeDeps.include` de `vite.config.ts` debe llevar **toda** dependencia importada en `src/`. Si falta una, Vite la descubre a mitad de carga y recarga la página, y con dos servidores a la vez se estropean la caché («Failed to fetch dynamically imported module»).
- Las piezas de doble cara (toldos, balcones) duplican vértices con la normal invertida (`underside()` en `buildings.ts`): compartir vértices rompe la luz y `architecture.test.ts`.
- Editar código mientras corren pruebas de navegador las recarga (HMR).
- Cada servidor con `--port` usa su propia caché (`node_modules/.vite/puerto-N`), así las pruebas de navegador pueden correr a la vez si no comparten puerto (5199: smoke, props y continue; 5198: menú y perf; 5197: móvil, portada y cpuprof).
- El botón táctil de misión llama directamente a `missions.missionKey()`; el aviso de la calle es el que acepta las ofertas.
- `portada.mjs`: `--cam=derecha,altura,delante` y `--look=derecha,delante`, en metros respecto al coche.
- Rendimiento en gráfica integrada: media 17-18 ms con resolución dinámica, 26 ms en Málaga a resolución fija. Lo que manda es la GPU; en la vista de calle, mira primero el coste de `wallMaterial` y del suelo.

## Solo Málaga (23 de diciembre de 2026)

Toda la ciudad (casco urbano, `CITY_BBOX` en `src/map/city.ts`); sin montes del término. Sin otras ciudades ni zona personalizada. El repositorio y la web siguen llamándose `callejero`; las claves de localStorage también, para no perder partidas.

- **Barrios de salida:** `BARRIOS` en `city.ts`. «Jugar» sale del Centro (`malaga-centro`); «Elegir barrio», de cualquiera. `?zone=malaga-<barrio>` para pruebas.
- **Datos, todo incluido en el juego (sin red de terceros en partida):** `public/malaga/osm/<bloque>.bin` (callejero) y `public/malaga/vol/<bloque>.bin` (edificios); un bloque son 4 × 4 teselas (≈ 2,2 × 2 km), JSON con gzip.
- **Regenerar:** `npm run bake-city` (OpenStreetMap, reanudable) → `python -I -X utf8 scripts/fetch-buildings.py` (Catastro, alturas y ortofoto del IGN) → `scripts/fetch-foto.py` → `scripts/bake-foto.py` → `npm run bake-buildings` (usa `colores.json`, así que va el último).
- **Carga:** `osmTiles.ts` y `volumes.ts` piden los bloques de la zona; `zoneLoader.loadZone` la arma. `Continuation.ts` recorre la ciudad por relevos y avisa en el borde del mapa. No hay zonas parciales ni descargas de Overpass.
- **Cubiertas:** teja en lo anterior a 2000, de hasta 5 plantas y al menos 150 m²; el color, de la ortofoto.
- **Límites:** `CITY_BBOX` va de Churriana y el aeropuerto hasta pasado El Candado (lat 36,655–36,765; lon −4,56 a −4,318). Si cambia, cambia también `BBOX` en `fetch-buildings.py`. Datos actuales: 943 teselas de calles (1084 con las del mar de fuera), 78 bloques y 11,7 MB; 138 263 volúmenes, 61 bloques y 4,45 MB.
- **Mar, aeropuerto y suelo:** `scripts/sea.mjs` une la línea de costa y la cierra en polígonos `water=sea`; `scripts/osm-extras.mjs` trae `aeroway` (pistas), murallas y monumentos en una consulta aparte. Fuera de lo urbanizado el suelo es matorral (`scrub`); las playas son arena. Los arroyos (`waterway=canal`) se dibujan como cauce seco, no como agua.
- **Mobiliario en su sitio:** semáforos, farolas, árboles, bancos, contenedores y marquesinas pasan por `clear(x, z, r)` en `buildCity.ts`; ninguno puede caer en calzada, edificio ni agua (un semáforo busca la acera más próxima o no se pone). Lo exige `tests/barrios.test.ts`.
- **Monumentos** (`landmarks/index.ts`): Catedral, Alcazaba y Gibralfaro (murallas y torres de `walls.ts`, generado con `scripts/bake-walls.mjs`), La Farola, plaza de toros de La Malagueta y La Equitativa. Dentro de las fortalezas los volúmenes del Catastro se rebajan a 2 plantas. Las huellas de monumento solo se recortan contra las calzadas cercanas: contra todas, el centro tardaba 256 s en construirse.
- **GPS** (`RoadGraph.route(..., aiOnly, gps)`): la zona corta calles de sentido único; con `gps` se admite el contrasentido (coste ×8) y, si el destino solo se une fuera de la zona, la ruta llega hasta lo más cerca. No lo uses para coches de la IA.
- **Tejados de teja** (`gableAxis` en `buildings.ts`): si la planta llena menos del 84 % de su caja orientada va a dos aguas con cumbrera recta; a cuatro aguas salían cumbreras curvas y tejas onduladas.
- **Coleccionables y negocios:** 42 chapas globales (`CHAPAS` en `city.ts`), negocios por barrio y récords de carrera por barrio: nada depende del barrio de salida.
- **Cámara aérea:** `CameraRig.mode` 3, en planta, norte arriba y 87 m de encuadre (`AERIAL_SPAN`; el usuario ha pedido acercarla tres veces: no la alejes). C alterna seguimiento → cenital norte → aérea → calle → dentro del coche (a pie se salta esta última).
- **Arboledas** (`src/map/build/groves.ts`): árboles grandes que no están en OpenStreetMap (ficus de la Alameda), como manchas [lat, lon, radio] medidas en la ortofoto. Con porte ≥ `FICUS_SCALE` no salen como palmeras. Para añadir otra, recórtala con `ortofoto.py` y añade sus círculos.
- **Comparar con la realidad:** `python -I -X utf8 scripts/ortofoto.py <lat> <lon> <lado_m> <salida.png>` recorta la ortofoto; `edificios-shot.mjs` imprime la posición real de cada vista en planta y `--monumentos` saca cada monumento.
- **Recorrido completo:** `node scripts/continue-test.mjs`. La ruta se calcula sobre toda la ciudad a propósito: la del juego solo conoce la zona cargada y el coche de pruebas se quedaba yendo y viniendo.
- **Pruebas:** `tests/zone.ts` arma la zona de un barrio desde los bloques.

## Repaso gráfico y sonido · 018 (23 de diciembre de 2026)

Petición del usuario: repaso gráfico completo, edificios más parecidos a los reales, cámara aérea un 20 % más baja y sonido de motor y golpes más realista. Detalle y mediciones en [validación](specs/018-repaso-grafico/validation.md). **Manda sobre lo anterior** cuando se contradigan.

### La ciudad sale de la foto aérea
- `public/malaga/foto` (37 MB): `<i>_<j>.webp` cubiertas a 0,5 m, `s<i>_<j>.webp` suelo a 1 m (teselas de 512 m desde el centro de `CITY_BBOX`, x = este, z = sur), `a<I>_<J>.bin` árboles (9 bytes cada uno, grupos de 4 × 4 teselas) e `indice.json`. `tests/foto.test.ts` exige que índice y ficheros coincidan.
- **Una cubierta no está en la foto encima de su huella**: se desplaza con la altura. `bake-foto.py` mide ese desplazamiento por celdas de 256 m, lo afina por edificio y deja cada tejado en su sitio. También quita bruma y sombras y mide el color de la fachada.
- `src/map/foto.ts`: `loadFoto` carga las teselas de la zona, `uploadFoto` las sube **por partes** (un generador, para no dar tirones en el relevo) y `withTrees` añade los árboles a la zona.
- En los shaders, `FOTO_GLSL` (`cjFoto`, `cjFotoFine`) y los uniforms `uFotoRoof`, `uFotoGround` y `uFotoXf`. De lejos manda la foto; de cerca (`cjNear`) mandan el color medio del cuerpo y el detalle dibujado, porque medio metro por píxel se ve borroso.
- Suelo: opciones `foto: [cerca, lejos]`, `tuft` (matas) y `slabs` (losas) de `groundMaterial`. Donde la foto es tierra o hierba, el pavimento pasa a terrones y matas.

### Edificios
- Cada volumen lleva `wall` (color de fachada medido; 0 = sin medir). Ladrillo visto solo si lo medido es rojizo; bajo teja no hay muro cortina.
- Toldos y marquesinas, casi solo en locales reales. La planta baja sin locales tiene zócalo, ventanas con reja, garajes y portal de comunidad o puerta de casa.
- **Relieve** (`src/map/build/relief.ts`, capa `relief` de cada trozo de `layers.buildings`): terrazas de obra, barrotes o vidrio, balcones de forja, cierros acristalados, cerramientos de aluminio, toldos, máquinas de aire, cornisas y aleros con volumen. Solo es visual: no toca huellas ni colisiones. A pie de calle se dibuja a menos de `RELIEF_REACH` (100 m) y más lejos el shader pinta las mismas piezas planas; desde arriba se dibuja siempre.
- `terraceAt` (TypeScript) y `cjTerrace` (GLSL) deben hacer **la misma cuenta**: si cambias una, cambia la otra. Ninguna prueba lo vigila.
- Primer byte de `aFac`: `estilo + 16 · variante` (15 variantes por edificio). Para leer el estilo, `% 16`. Todos los cuerpos de un edificio comparten estilo.
- **Reparto de estilos** (`facades.ts`): en los bloques de 1960 a 2000 manda el revoco claro; en la ortofoto solo un 15-20 % tira a rojizo. Estilos: 10, bloque revocado con terrazas; 11, señorial del XIX; 12, ladrillo visto con terrazas. `styleFromColor` corrige el estilo con el color medido.
- `ReliefMesh` usa matrices con tipo y atributos normalizados: con `MeshBuilder`, construir la zona tardaba 1 s más.

### Árboles
- `TREE_STRIDE = 6`: x, z, radio, altura, semilla, color de copa. Con datos reales sustituyen a los inventados; el tronco se aparta como mucho 3,2 m o el árbol no se pone.
- Mallas por celdas de 80 m con versión cercana y lejana (`userData.from/reach`) y otra (`big`) para copas grandes. Las copas y ramas entre la cámara y el jugador se aclaran.
- Los objetos llamados `trees` no entran en el pase de normales de GTAO: sin máscara, sus tarjetas dejaban un cerco claro.

### Cámara dentro del coche (petición del usuario)
- `CameraRig.mode` 4. Solo al volante: a pie se comporta como la de calle y al subir se vuelve a la cabina. `rig.street` = modos 2 y 4; `rig.inside` = hay habitáculo. `Game.updateCockpit` lo pone y lo quita; también lo llama el modo foto, que sale de la cabina.
- `src/vehicles/cockpit.ts`: un habitáculo por modelo, a la medida de su carrocería (`cabinOf(DESIGNS[id])`; `tests/cockpit.test.ts` comprueba los 16). Salpicadero, relojes con agujas, pantalla con hora, radio y calle, volante (deportivo o normal), asientos, puertas, techo, limpiaparabrisas y gotas en la luna.
- **Lo primero es ver la calle (petición del usuario, 23-12-2026):** ojos adelantados hacia la luna (`cabinOf`), mirada poco inclinada (`PITCH_IN` 0,12), campo de 66-73°, salpicadero y cuadro bajos (`SINK`), y retrovisor y pantalla pequeños (`MIRROR_K`, `SCREEN_K`; `mirrorY` mantiene el espejo en el encuadre en los coches altos). Si tocas una medida, mira al menos berlina, SUV y camión con `--coche=`.
- **Retrovisor de verdad:** `renderMirror` dibuja la escena hacia atrás en 512 × 150 uno de cada dos fotogramas. Sin luna trasera (camiones y ambulancia, `blind`) no hay espejo central y la imagen se toma desde el espejo izquierdo.
- **Manos:** malla de MakeHuman con los dedos cerrados sobre el aro y la muñeca ya doblada. Giran con el volante hasta unos 23° (más, y el brazo tapa los relojes); más allá, el aro resbala. La manga va de la muñeca al codo y se recalcula en cada fotograma.
- Materiales `cabMaterial` (plástico, cuero, piel, tela): el sol directo casi no entra y la luz viene de las lunas. Las láminas del interior llevan las dos caras: con una sola, GTAO veía las ruedas a través y manchaba el salpicadero. Lo que no deba entrar en GTAO lleva `userData.noAO`.
- Para verlo: `repaso.mjs dentro-centro --coche=truck --giro=0.7 --teclas=KeyW,KeyD --espera=700`.
- **Acabado (bloque de cabina, sin cambios de shader ni materiales nuevos):** los montantes van forrados de tela oscura (`PILLAR`, 3 cm en vez de 4,5 cm claros, que tapaban la calle de cerca); la palanca de cambios tiene vástago cromado, fuelle de goma y bola de cuero con aro metálico (`lev` en `shellGeometry`). `cabina-test` sin fallos y ningún shader en partida. Segunda ronda: salpicadero en una sola superficie curva (sin franjas de color), junta de goma negra alrededor de la luna, carcasa de retrovisor exterior en el sedán (`housing`) y cinturón del conductor. Pendiente: pedalier, parasoles con bisel, rejillas cromadas, manos y mangas (siguen como estaban) y grano de material.
- **Retrovisores exteriores:** la carcasa de la cabina tiene que envolver entero el espejo de la carrocería (`bodywork.ts`), o asoma un aro de pintura; el cristal va por delante de su cara.
- **Sombra de contacto:** `occlude()` oscurece los colores por vértice de los bajos y del techo del habitáculo.
- **Manos:** se probó un modelo procedural y se descartó: se veían de plástico frente a las de MakeHuman con piel de foto.

### Sonido
- `engineSynth.ts` (motores, bucles por régimen con gas y en retención) y `crashSynth.ts` (choques por capas y roces) se calculan en `synth.worker.ts`; `synthBank.ts` los guarda para la sesión. Sin grabaciones de motor: no vuelvas a añadir los WAV retirados.
- `EngineVoice` funde bucles según las vueltas y la carga. `Vehicle.stepGearbox` simula una caja de 6 marchas (`GEARS`) que manda en el sonido y en el HUD.
- Evento nuevo `scrape(k)`: roce contra pared u otro coche. Los deportivos petardean al soltar gas.

### Trampas
- El typecheck no ve los errores de GLSL: después de tocar un shader, pasa `repaso.mjs` y mira que diga «sin errores».
- Cambia `customProgramCacheKey` siempre que cambies el GLSL de un material.
- Hay ficheros con finales CRLF y otros LF: consérvalos al editar con scripts o el diff marca el fichero entero.

## Conducción libre, HUD y gráficos · 019 (24 de diciembre de 2026)

Petición del usuario: vista aérea un 35 % más cerca, modo de conducción libre, HUD y minimapa mejorados con los puntos cardinales, y repaso gráfico completo (personajes, interior, manos, edificios y monumentos). Mediciones en [validación](specs/019-triple-a/validation.md). **Manda sobre lo anterior** cuando se contradigan.

### Juego
- **Cámara aérea:** `AERIAL_SPAN` = 87 m (tercera vez que el usuario la acerca: no la alejes).
- **Conducción libre** (`Game.free`, `setFree`; `?libre=1` en pruebas): sin encargos, chapas, cajas, negocios, policía, sucesos, retos, daño ni dinero. Un sistema nuevo que ponga cosas en la calle o premie debe respetar `game.free`; lo vigila `node scripts/libre-test.mjs`.
- **HUD:** velocímetro redondo y minimapa con N, S, E y O que giran con la vista. En táctil y compacto se conserva el panel pequeño: tras tocar el HUD, pasa `mobile-test` (a 568×320 todo cabe por píxeles).
- `?en=lat,lon` arranca en un punto exacto.

### Monumentos (`src/map/build/landmarks/`)
- `kit.ts` (piezas: cornisas, pilastras, balaustradas, cúpulas, tejados), `works.ts` (cada edificio) e `index.ts` (identificador de OSM → obra; `shape` sustituye la huella). Para añadir uno: localiza su id, escribe la obra y míralo con `edificios-shot.mjs --monumentos --solo=nombre` junto a `ortofoto.py`.
- Acabados en `aFac.y` con estilo 8: 200 sillería, 201 mampostería, 202 vidriera, 203 ventana, 204 reja. Una cubierta con UV a cero usa su propio color, sin foto.
- **Desplazar mucho un contorno real (`grow`, `skirt`) saca picos** en las aristas diminutas: pásalo antes por `tidy(anillo, min)`. El Palacio Episcopal tenía tejas flotando sobre la plaza del Obispo; lo detecta `triangulation.test.ts` (los vuelos de los monumentos llegan a 4 m; más es un fallo).

### Personajes
- `node scripts/bake-people.mjs .cache/mhbase .cache/mhpack [ids]` (unos 2 minutos todas; las animaciones van aparte, en `bake-motions.mjs`). `mhbase` son `3dobjs`, `rigs` y `targets/macrodetails` de `makehuman/data`; `mhpack`, el paquete CC0 descomprimido (280 MB).
- 33 personas (ver «Personas · 024»). Cada una lleva **atlas de color y de relieve**: arrugas y costuras de la prenda, o deducidas de la foto en piel, pelo y zapatos. `folds` toma el relieve de otra prenda con el mismo patrón y `fold` inventa arrugas donde no hay mapa.
- `relax` acerca los brazos al cuerpo, gira las manos y cierra los dedos al pasar las animaciones.
- Para verlas de cerca: `repaso.mjs dentro-calle --gente [--modelos=a,b,c]`.

### Interior, manos y faros
- `hand.bin`: posición, normal, UV (f32), color (u8 × 4, con la oclusión) e índices u16; 36 bytes por vértice. La piel, en `hand.webp`.
- Las superficies del habitáculo usan `soft()` (suavizadas, a dos caras) y `stitches()` (pespuntes).
- El haz de los faros **multiplica** el suelo en vez de sumar luz: ilumina el asfalto sin velo blanco. Se dibuja antes que los charcos de las farolas (`renderOrder`); después, los quemaba.

### Suelo
- Asfalto y mampostería de Poly Haven: `bake-asphalt.py` y después `bake-textures.mjs`. `fetch-assets.mjs` ya no descarga el asfalto.
- `node scripts/carga.mjs` desglosa la carga de una zona.

## Mapa, calles e iglesias reales · 020 (24 de diciembre de 2026)

Petición del usuario: mapa completo con la M, calles y aceras como las reales, iglesias en su sitio, nombre de la calle arriba a la izquierda, sin choques con nada invisible y sin farolas que aparezcan o desaparezcan. Mediciones en [validación](specs/020-calles-reales/validation.md). **Manda sobre lo anterior** cuando se contradigan.

### Mapa y controles
- **M (o Tab) abre el mapa de toda la ciudad** (`src/ui/CityMap.ts`, `<dialog>` nativo; datos en `src/map/plano.ts`, `mapa.bin` y `plano.webp`): dónde estás, buscador, foto aérea y ruta GPS a cualquier punto. **V acepta lo que se ofrezca** (`missionKey`; antes era M).
- Nombre de la calle: arriba a la izquierda, 26 px.

### Calles y aceras
- `public/malaga/calles` (bordillos municipales, ejes recentrados y anchura por arista) → `src/map/calzada.ts`; `public/malaga/acera` (zonas verdes y mobiliario) → `src/map/build/acera.ts`. Regenerar: `fetch-municipal.py` → `ejes.mjs` → `bake-calzada.py` y `bake-acera.py` (con `.cache/venv`: shapely, scipy y opencv).
- `src/map/section.ts` reparte carriles y aparcamiento; lo usan `RoadGraph` y las marcas: los coches van por lo pintado. Con aparcamiento a un solo lado el haz de carriles va desplazado del eje.
- **Piezas menudas** (`SmallKind` en `props.ts`, modelos en `render/streetKit.ts`): papeleras, bolardos, terrazas, señales, motos, buzones… Salen despedidas (`Mode.Flying`). En `furniture` el tipo lleva el tono en la parte decimal: usa `Math.floor`. Las motos son las únicas que van en calzada.
- **Pavimento** (`PAVE_GLSL` en `materials.ts`): baldosa, losa, terrazo, adoquín o piedra, alineados con el bordillo o la fachada más cercanos (`build/pave.ts`, celdas de 2 m). `pads`: baldosas de botones en los pasos de cebra.

### Iglesias
- `landmarks/temples.ts` modela todo `building=church|chapel` de OSM: ermita, antigua o parroquia moderna, según época del Catastro y tamaño. Las conocidas llevan sus rasgos en `KNOWN`; las de `LANDMARKS` mandan. La fachada da a la calle más cercana.

### Que nada aparezca ni desaparezca
- A pie de calle cada pieza crece o se funde según su distancia (`growWithDistance`, `cjDither`), nunca un sector entero. Un tipo de malla nuevo necesita su alcance en `groupInstances`.
- Lo que se reparte por la calle usa `along()` y `wayHash()`, contando desde el inicio de la vía de OSM: así dos zonas vecinas ponen lo mismo. Lo vigila `tests/relevo.test.ts`.
- `tests/fantasmas.test.ts`: ningún colisionador sin nada que se vea.

### Trampas
- `server.watch.ignored` excluye `.cache`: vigilar sus miles de ficheros retrasaba el arranque de Vite y las pruebas caducaban a los 30 s.
- Las pruebas de navegador, de dos en dos como mucho: con tres, el equipo va tan lento que se pierden pulsaciones (cabina-test).

## Ciudad viva · 021 (24 de diciembre de 2026)

Petición del usuario: que conductores y peatones vayan por donde deben, mejores golpes, fuentes y lugares identificables y más gráficos. Mediciones en [validación](specs/021-ciudad-viva/validation.md). **Manda sobre lo anterior** cuando se contradigan.

### Conductores y peatones
- `src/ai/path.ts`: cada conductor sigue un `Leg` (carril más arco del cruce) pegado al asfalto (`keepOnRoad`), con velocidad limitada por la curvatura. `junctions.ts`: preferencia en los cruces, con paciencia para no bloquearse. `src/map/signals.ts`: los cruces a menos de 17 m comparten reloj y ejes; lo usan el semáforo dibujado y `TrafficLights`.
- `src/ai/walkGraph.ts`: red peatonal (aceras, esquinas, pasos con y sin semáforo). Los pasos del dibujo salen de `CityData.crossings`.
- `node scripts/ia-test.mjs [--secs=240] [--donde]` simula sin dibujar y mide salidas de la calzada, choques, mobiliario roto, atascos y peatones en la calzada. Pásalo después de tocar `src/ai`, las calles o el mobiliario.

### Lugares reconocibles
- `public/malaga/hitos.json` (`node scripts/fetch-hitos.mjs`): fuentes, estatuas, esculturas, bustos, obeliscos, monumentos, relojes y quioscos de OpenStreetMap. Modelos en `build/landmarks/hitos.ts`; `buildCity` les busca sitio antes que al resto del mobiliario y les pone colisión. El agua de los surtidores es `CityData.jets` → `Effects.fountains`.
- El vaso de una fuente viene en OSM como lámina de agua: `fountainPool` lo descarta, o quedaba un pozo de 1,1 m sin fuente.
- `node scripts/hitos-shot.mjs <nombre…>` saca capturas de cada uno (puerto 5195).
- **Trampa:** `sweep` descarta aristas de menos de 5 cm; un torneado de radio pequeño se queda sin cara (así salían las estatuas sin cabeza). `lathe` parte de un anillo de 0,5 m. Brazos y piernas: `tube` de `kit.ts`.

### Sonido y fachadas
- Bordillos, postes, contenedores y madera: `renderCurb` y `renderProp` en `crashSynth.ts`.
- `relief.ts`: macetas con geranios, bajantes y faroles. Nada del relieve puede bajar de 1,9 m (`architecture.test.ts`).

## Luz, sombras y suelo · 022 (24 de diciembre de 2026)

Primer bloque del salto visual (plan por bloques, con una parada tras cada uno: cuestas y montes, personas, coches, monumentos y repaso final quedan pendientes del visto bueno). Detalle en [validación](specs/022-luz-sombras-suelo/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- **Luz de calle:** `build/skyField.ts` → `surface.sky` y `surface.canopy`. En los materiales, `addCloudShadow(m)` aplica cielo visible, rebote, sombra lejana y nubes; `addCloudShadow(m, false)` en azoteas. **Todo material nuevo que se vea en la calle debe pasar por él** o saldrá más claro que lo de al lado.
- **Reflejos:** `cjReflect(p, r)` marcha sobre el mapa de alturas (coches y charcos).
- **Tono:** AgX copiado en el pase de gradación de `Renderer.ts` (la exposición llega en `uExposure`); las constantes de sol, ambiente y exposición están juntas al principio de `Environment.ts`.
- **Sombras a pie de calle:** caja de 40 m adelantada (`env.shadowLead`); más allá, `cc_far`.
- **Árboles:** `vegetation.ts` por especie (`Species`), atlas `textures/foliage.webp` de 4 × 2 celdas (`scripts/bake-foliage.py` con `.cache/venv`). La especie la decide `CityRenderer.speciesOf` y depende solo de la posición.
- **Comparar:** `repaso.mjs` tiene 28 vistas; `--donde` imprime la posición del coche. `perf.mjs` varía ±2 ms en el Centro: para comparar, alterna las dos versiones varias veces.
- **Calzada:** `tesela()` de `bake-calzada.py` devuelve también el margen; si se recorta a la tesela, vuelven los picos cada 512 m.

## Cuestas y montes · 023 (24 de diciembre de 2026)

Segundo bloque del salto visual; quedan pendientes del visto bueno personas, coches, monumentos y repaso final. Mediciones en [validación](specs/023-cuestas-y-montes/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- **Todo el juego sigue pensando en llano:** física, IA, efectos y cámaras usan alturas sobre el suelo de cada sitio. El relieve se suma al dibujar: `y dibujada = y llana + cota(x, z) − terrain.level` (cota bajo el jugador, suavizada). En la CPU: `terrain.y(x, z)`, `terrain.at` y `terrain.slope` (`src/render/terrain.ts`).
- `terrain.ts` cambia trozos de shader comunes de Three, así que vale para cualquier material. Se importa antes de compilar nada. Malla suelta: cada vértice sigue el terreno. Atributo `aLift` (cota + 1000): sube en bloque, los edificios. Instanciada: sube en bloque la cota de su origen; con `follow(mat)` sigue el terreno (marcas, manchas, sombras de contacto). `CJ_ABS`: alturas absolutas (montes, mar). `CJ_PLANO`: no se toca.
- **Rejilla única de 8 m** en dos triángulos por celda, con la diagonal de (0, 0) a (1, 1): la misma cuenta está en `cotaEn`, `cjTerr` (GLSL), `drape` y `bake-relieve.py`. Si cambias una, cambia todas. Lo vigila `tests/relieve.test.ts`.
- `src/map/build/drape.ts` parte cada capa del suelo por la rejilla. **Una capa nueva del suelo tiene que pasar por `plegar()`** en `buildCity.ts` o atravesará las cuestas. La capa que cierra rendijas bajo la acera va con media rejilla y siempre por debajo.
- Edificios: `cotas()` da la cota de cada bloque; si el desnivel pasa de `ESCALON` la planta baja baja crujía a crujía, con zócalo.
- `src/render/montes.ts`: anillo cercano por zona, cajas del resto de la ciudad, montes a 128, 256 y 512 m, y mar. Solo a pie de calle o en modo foto. Comparten bruma con el mar de la zona (`shared.uCielo`, `uAire`).
- Coches: `Vehicle.settle()` los inclina; `SLOPE_PULL` es el empuje de la cuesta (menor en la IA). Parado y sin gas no rueda.
- **Orden de dibujo** (`CityRenderer.ORDEN`): fachadas de cerca a lejos, luego la calzada, luego la acera, luego lo lejano y al final el cielo. Pintar el suelo antes que los edificios costaba 3 ms en el Centro.
- **Medir rendimiento:** compara siempre con una copia de la versión anterior y alterna las dos. Ni los triángulos ni las llamadas de dibujo explicaban el coste; lo aclararon las consultas de tiempo de GPU (`EXT_disjoint_timer_query_webgl2`) por malla.
- **Trampa:** `Frustum.intersectsObject` está cambiado para subir la esfera al terreno; lo que no cuelga de nada (los rectángulos del postproceso) no se toca, o la pantalla sale negra.

### Puentes y pasos elevados
- `public/malaga/relieve/puentes.bin` (177 tableros; lo genera `scripts/puentes.py` desde `bake-relieve.py`) → `src/map/puentes.ts` (`Puentes`: qué tablero hay en un punto, a qué cota y por cuál va cada uno) → `src/map/build/tableros.ts` (calzada, aceras, barandillas, estribos y pilares). Las calles de un tablero (`RoadEdge.puente`) no se pintan en el suelo.
- **Cotas absolutas al dibujar** (`terrain.ts`): lo que va por un puente se coloca a `ALTO` (1024) + su cota y los coches que van por el suelo, a `SOLIDO` (4096) + su cota, para que suban como una pieza rígida: vértice a vértice la carrocería se doblaba en los quiebros. En shaders, `cjSube(p)`; en la CPU, `terrain.sube(p)`. `CJ_SUELO` es para lo que un coche lleva pegado al suelo (haz de los faros).
- **Por qué altura va cada uno** (`Nivel`: `alto`, `tab`): se sigue por continuidad en cada paso. `setTransform(x, z, rumbo, alto)`: sin `alto`, por el suelo; `Infinity`, por el tablero más alto. **Todo sistema nuevo que mida distancias entre dos cosas, o entre una cosa y una calle, debe mirar `terrain.otroPiso` u `otraCalle`**, o actuará entre el puente y la calle de debajo. La física separa las dos plantas con `gruposDe`.
- El terreno se rebaja bajo los tableros (`rebaja`), y dos calzadas de autovía a la par comparten la mediana (`MEDIANA`).
- **Taludes** (`TALUD` en `buildCity.ts`): el asfalto con más de un 30 % de inclinación que cae fuera de los carriles de cualquier calle pasa a tierra con bordillo. No lo hagas en el shader mirando solo la inclinación: cubría de tierra las calles empinadas de verdad.
- **Orden de horneado:** `ejes.mjs` → `bake-calzada.py` → `bake-acera.py` → `bake-relieve.py` → `bake-lejos.mjs`.
- `node scripts/puentes-test.mjs [--en=lat,lon]` cruza cada puente con un coche de la IA (puerto 5191); `tests/puentes.test.ts` vigila gálibos, terreno que asome y cambios de altura.

## Personas · 024 (24 de diciembre de 2026)

Tercer bloque del salto visual. El usuario ha pedido seguir con los demás **sin parar entre bloques**. Mediciones en [validación](specs/024-personas/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- **Reparto** (`src/entities/cast.ts`): cada persona, su sexo, oficio y andares. `CHARACTER_MODELS` son los que salen paseando; policía, camarero y operario se piden aparte. Una persona nueva va ahí y en `bake-people.mjs`.
- **Marcha** (`Character.ts`, `gait.ts`): sale sola del desplazamiento de la raíz; no llames a `play('walk')`. `play` es para acciones y `play('idle')` las suelta. La fase avanza con los metros recorridos y todos los ciclos empiezan al apoyar el pie izquierdo; la velocidad natural de cada uno viene en `clip.userData.v`. Si añades un andar, pasa `footwork.mjs`.
- Pies con cinemática inversa sobre bordillos (`suelo`), cabeza que mira (`atiende`), parpadeo, `cae(dx, dz, muerto)` y `levanta()`. A más de 48 m de la cámara se anima un fotograma de cada dos: para medir poses, acerca `uCamPos`.
- **Subir al coche** (`Player.aborda`, `Game.toggleVehicle(true)`): 1,2 s como mucho y se salta con otra pulsación. Los scripts llaman a `toggleVehicle()` sin animación.
- **Gente quieta** (`src/gameplay/Posados.ts`): sentados, en paradas y camareros, instanciados con tres niveles de detalle. Con un tiro, una explosión o un mueble roto pasan a ser peatones de verdad. `hornea()` da la geometría de una persona en una pose: sirve para estatuas.
- **Trampa:** en el fragmento, el color por instancia es `USE_COLOR` con `vColor` de cuatro componentes; `USE_INSTANCING_COLOR` solo existe en el vértice.

## Calles sin fallos (24 de diciembre de 2026)

**Manda sobre lo anterior** cuando se contradigan.

- `node scripts/suelo-test.mjs [--en=lat,lon] [--raiz=carpeta]`: construye la ciudad entera sin navegador (100 s) y comprueba que en cada carril se ve asfalto, sin acera encima, edificios en medio ni pendientes imposibles. Pásalo tras tocar calles, relieve o capas del suelo.
- `scripts/carriles.mjs` (lo llama `bake-calzada.py`) da la franja de carriles que reparte el juego: lleva siempre asfalto aunque el bordillo municipal deje menos.
- `resto()` y `emit()` en `buildCity.ts` comprueban la superficie de lo que sale de Clipper y earcut y repiten por otro camino: sin eso, la acera tapaba teselas enteras.
- `src/map/build/pasajes.ts`: una calle que atraviesa un edificio abre un pasaje de 4 m (`minHeight`); los accesos que acaban dentro (garajes, naves) se quedan.
- `nivela()` en `bake-relieve.py` nivela los carriles junto a puentes sin mover sus estribos.

## Coches, sitios, túneles y repaso · 025-028 (25 de diciembre de 2026)

Cierra el salto visual. Lo que queda por mirar está en [docs/continuar.md](docs/continuar.md); mediciones en [coches](specs/025-coches/validation.md), [sitios](specs/026-sitios-de-malaga/validation.md), [monumentos](specs/027-monumentos/validation.md) y [túneles y repaso](specs/028-tuneles-y-repaso/validation.md). **Manda sobre lo anterior** cuando se contradigan.

### Coches
- `CABINA_GLSL` (`Vehicle.ts`): lo que se ve tras las lunas (gente, asientos, interior del autobús) lo calcula el shader por rayo; el cristal es opaco. `uCabina` = ojos del conductor y ocupación (1 conductor, 2 con acompañante, +4 autobús); `uGente` es el azar. No añadas mallas de ocupantes.
- Luces e intermitentes por uniform (`uHead`, `uTail`, `uBrake`, `uRev`, `uIndR`, `uIndL`); `inter` lo ponen la IA y el volante del jugador.
- **Orden de dibujo:** charcos de farola 0,6 y coches 0,7, todo opaco. Al revés, la luz teñía los bajos del coche.
- Autobús `bus`: como mucho dos y solo en calles anchas.
- Verlos: `coches-hoja.mjs`, `luces-shot.mjs` y `libreas-hoja.mjs` (`[modelo…] --port= --hora=`).

### Edificios singulares y estatuas
- **Compara siempre captura de antes y de después antes de aceptar una obra.** En los edificios grandes gana el volumen del Catastro: se quitaron 28 obras por eso. Tampoco mejoraron los modelos de Blender.
- `landmarks/obras-centro.ts`, `obras-resto.ts`, `obras-puntos.ts` (por punto, sin id de OSM) y `recintos.ts` (cementerios). `suelo: true` en `Landmark`: la obra sigue la ladera en vez de subir en bloque; sin eso, la tapia del cementerio flotaba 19 m.
- Estatuas: `estatuas.ts` y `figuras.ts`; mallas en `monumentos/figuras.bin`, que hornea `bake-figuras.mjs` con las personas del juego.
- `node scripts/cerca-shot.mjs "nombre:zona:lat:lon:dx:dz:altura:mira"`: cámara libre, salida en `smoke-output/cerca`. Si sale un balcón flotando, la cámara está dentro de un edificio.
- HUD: `LUGARES` (`src/ui/HUD.ts`) decide qué nombres salen en «Junto a X».

### Túneles y cauce
- `scripts/tuneles.py` (lo usan `bake-calzada.py` y `bake-relieve.py`) decide qué vías van bajo tierra, sus rampas y su rasante; `src/map/build/tuneles.ts` levanta la obra. En `puentes.bin` son tableros con `u` (2 = con bóveda). Cota al dibujar: `BAJO` (8192).
- `ajusta` alarga las rampas que no llegan a la calle; `pasos` levanta la calle de encima cuando no cabe la rampa; con `fija` la rasante queda congelada y es el terreno el que se arregla a ella (si se mueven los dos, no acaba nunca). `prolonga` (`puentes.py`) alarga los tableros de autovía hasta que cabe el talud.
- Bocas en curva: `juntas` rellena la muesca entre la rampa y el túnel (dejaba una pared dentro del carril) y `bake-relieve.py` nivela la calle de lado a lado a la salida. Tras tocar túneles, `puentes-test.mjs` y `suelo-test.mjs`.
- La rampa de un paso de peatones no entra en calles de coches y admite un 26 % de pendiente.
- `bake-relieve.py --desde-malla --solo-ciudad`: rehace túneles y puentes en 40 s sin el cálculo largo. `VER=1` lista cada túnel y `SALTOS=1`, los escalones. Si cambia el terreno de verdad, hornéalo entero y después `bake-lejos.mjs`.
- `cauce.ts`: lecho del Guadalmedina, muros y pasarelas. `tests/tuneles.test.ts` vigila escalones, tierra encima y mobiliario en las zanjas.

### Calles
- Placas: `build/placas.ts` elige la fachada y `render/placas.ts` dibuja el atlas. Navidad en Larios: `render/navidad.ts` (fecha del ordenador; `?navidad=1|0`).
- Rótulos (`signs.ts`): 4 series de 16 gremios en el mismo orden; índice = gremio + 16 · serie. Los índices de `facades.ts` son el gremio.
- Árboles: `limb()` hace troncos y ramas de una pieza (dos cilindros seguidos dejan grieta). Por encima de 26 m de cota mandan los pinos (`speciesOf`).

## Sitios característicos, museos y carga de zonas · 029 (25 de diciembre de 2026)

Detalle y mediciones en [validación](specs/029-sitios-y-museos/validation.md). **Manda sobre lo anterior** cuando se contradigan.

### Sitios (`src/map/build/plazas/`)
- Cada sitio es un `Sitio` (nombre, lat, lon, radio, `construye`) registrado en `plazas/index.ts`: Merced, Marina, Constitución, Larios, Teatro Romano y Alcazabilla, Puerta Oscura, Pedro Luis Alonso, Palmeral, Malagueta, Pedregalejo, Huelin, Parque del Oeste, Jardines de Picasso, Baños del Carmen, El Palo, Centre Pompidou y Palacio de Ferias.
- `obra.ts` es la caja de herramientas: tarimas, escalinatas, muretes, alcorques, bancos, farolas, estanques y edificios propios. Coordenadas en metros desde el punto del sitio, las mismas que imprime `node scripts/datos.mjs <lat> <lon> <radio>`.
- Un sitio solo se levanta si cabe entero en la zona. `sustituye` quita volúmenes del Catastro y `peatonal` paseos que el plano municipal da por calzada.
- Los desniveles que no están en el relieve son **tarimas** (`src/map/tarimas.ts`): suben a jugador, coches y gente.
- El cubo del Pompidou: medidas en `src/map/cubo.ts`, obra en `landmarks/cubo.ts` y vidrios en `render/cubo.ts`. Los demás museos, en `landmarks/obras-museos.ts`.
- Pruebas: `tests/plazas.test.ts` y `node scripts/plazas-test.mjs`.

### Carga de zonas y puentes
- `withVolumes` y `withTrees` devuelven **copias** de la zona; `withRelieve`, `withPuentes` y `withModelos` escriben en la original. `loadZone` las junta al final: sin eso, una zona podía salir llana o sin puentes según qué fichero llegase antes. Si añades una carga, mira cuál de las dos cosas hace.
- Una calle puede pasar por su propio puente (un lazo). Las piezas alargadas de un tablero (`zanja`) solo valen para los puntos que están sobre ellas (`enPieza` en `puentes.ts`), no para todo su contorno: las marcas de abajo aparecían pintadas arriba.
- `prolonga` (`puentes.py`) no corta hacia atrás: doblaba tres tableros y dejaba un hoyo en el acceso Este.
- `scripts/turno.mjs`: como mucho dos pruebas de navegador a la vez.

## Helicóptero, IA, choques y dos ruedas · 030 (25 de diciembre de 2026)

Detalle en [validación](specs/030-helicoptero-ia-y-choques/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- **Helicóptero** (`game.heli`, tecla K): vuelo puro en `gameplay/vuelo.ts`, modelo en `render/helicoptero.ts`. Un sistema que actúe sobre el jugador debe mirar `game.heli.activo`. Prueba: `node scripts/heli-test.mjs` (puerto 5190).
- **Motos y bicis** (`gameplay/Motoristas.ts`): figuras instanciadas sin cuerpo físico que van por los carriles. Los coches las ven en `Traffic.scan`; un sistema nuevo de obstáculos debe incluirlas. La postura se hornea con `alcanza()` (manos al manillar, pies a pedales).
- **IA:** `Traffic.scare` (tiros y explosiones); la policía solo usa la posición real cuando `sees`; los enemigos rodean con `ai/rodeo.ts`.
- **Puerta:** `Vehicle.puerta(lado, abre)`; la hoja gira sin mover sus vértices respecto al coche porque el sombreado de la chapa los lee así.
- **Borde de zona:** `game/borde.ts` frena en vez de dejar chocar.
- Una barandilla de puente no puede quedar en los carriles de otro tablero: lo decide `indiceCarriles` (`tableros.ts`), con las puntas de cada tramo redondeadas.

## Repaso por zonas · 031 (25 de diciembre de 2026)

Detalle en [validación](specs/031-repaso-por-zonas/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- Playas: piezas en `build/plazas/playa.ts` (`jabegaVarada`, `espetos`, `sombrilla`, `chiringuitoPlaya`); antes de poner un chiringuito, mira que el Catastro no tenga ya uno. La orilla del juego no coincide al metro con la de la foto: comprueba con captura.
- Palmeras por paseos: `PALMERALES` en `build/groves.ts` (contorno y proporción). La especie viaja en la semilla del árbol.
- Escolleras: `build/escollera.ts`, sobre los espigones de OpenStreetMap que no son pantalanes.
- Pistas y parques infantiles: `build/campos.ts`, en la capa de obra con cota por vértice. El deporte de cada pista
  (`sport`) lo añade a las teselas `node scripts/pistas-sport.mjs`: **pásalo después de `bake-city`**.
- **Trampa:** las pistas y parques siguen además como césped en `areaRings.grass`. Al quitarlos de ahí, Clipper entraba en un bucle sin fin al pavimentar la zona de la Carretera de Cádiz y `vitest` no terminaba nunca (`puentes.test.ts`).

## Calle viva y helicóptero realista · 032 (25 de diciembre de 2026)

Detalle en [validación](specs/032-calle-viva-y-helicoptero/validation.md). **Manda sobre lo anterior** cuando se contradigan.

### IA
- `src/ai/caracter.ts` (puro): carácter de cada conductor, aforo por hora, reacciones al susto y cono de visión. `cobertura.ts`: dónde cubrirse. `andante.ts`: seguir un camino a pie.
- `game.vida` (`gameplay/Vida.ts`): aparcar, subir y bajar, autobús y riñas. `game.emergencias`: ambulancia y bomberos. `Agentes.ts`: policías a pie.
- Para mover a un peatón desde un sistema: `peds.manda(p, x, z, paso, fin)` y `peds.deja(p)`; para bajarlo de un coche, `peds.baja`. Temporizadores de juego: `vida.tras(s, f)`, nunca `setTimeout` (no respeta la pausa).
- Un vehículo de servicio sale con `traffic.naceLejos(x, z, modelo, modo, evita)`. Si deja de avanzar se retira y el siguiente evita ese punto; sin eso, el relevo se atascaba en el mismo cruce.
- **Freno de la IA:** `DriveInput.atras` dice si el freno, ya parado, mete la marcha atrás. El tráfico lo pone a `false` salvo que quiera retroceder; sin eso los coches se iban solos hacia atrás.
- **Red peatonal** (`walkGraph.ts`): `trocea` parte la acera donde la corta la calzada y `poda` quita los trozos sueltos. Tras tocarla, `ia-test.mjs` en Centro, Teatinos y Huelin.
- Los uniformes no se tiñen (`getChar` en `Pedestrians.ts`).
- `node scripts/calle-viva-test.mjs [prueba…] [--zona=] [--port=5189] [--fotos]` simula cada situación sin dibujar. Depende del azar: repite antes de dar por bueno o malo un resultado.

### Helicóptero
- `gameplay/vuelo.ts` (puro): `pasoVuelo` inclina el aparato y el rotor inclinado tira de él; no toques la velocidad directamente. `aproxima` es el piloto automático (llegada, aterrizaje y policía).
- `render/helicoptero.ts`: `crearHelicoptero('civil' | 'policia')`; la pintura, las lunas y los rótulos son un lienzo (mitad de arriba, lado izquierdo). Los dos se crean al empezar para no compilar ni subir texturas en partida.
- Se dibuja a `ALTO + cota`: sin eso, el terreno dobla el fuselaje.
- **Trampa:** si los rótulos salen en espejo, las caras están del revés y se ve el lado contrario por dentro.
- Pruebas: `heli-test.mjs` (5190) y `heli-shot.mjs [--policia]` (modelo de cerca, 5185).

## Equipamientos y sitios singulares · 033 (25 de diciembre de 2026)

Detalle en [validación](specs/033-equipamientos-y-singulares/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- `build/equipamientos.ts`: todo colegio, hospital, mercado, biblioteca, templo, etc. de OSM (contorno o punto) marca sus volúmenes del Catastro: fachada sin balcones ni tiendas y, en el cuerpo principal, portada y rótulo (`build/rotulos.ts`, `render/rotulos.ts`). Un tipo nuevo va en `tipoDe`, `fachadaDe`, `portada` y `NOMBRE`. Tras tocarlo, `node scripts/equipamientos-audit.mjs --ver` (sin navegador) dice qué se queda sin tratamiento. La comprobación completa, sobre la ciudad construida y con fuentes y piezas singulares, es `node scripts/repaso-completo.mjs` (unos 6 min). Estaciones, terminales y centros comerciales llevan portada ancha y rótulo grande (`grande` en `portada`); los singulares, además, coronación propia (`remate`). Lo que tiene nombre pero no edificio lleva cartel de pie (`carteles`).
- `landmarks/singulares.ts` + `public/malaga/singulares.json` (`node scripts/fetch-singulares.mjs`): acueductos, torres, cruces, silos, norias, chimeneas, aviones.
- `landmarks/obras-grandes.ts`: Tabacalera, Miramar, Rectorado, Nadales. Una obra sobre una huella de OSM sustituye a los volúmenes: pasa `suelo-test.mjs`, que puede pisar una calle.
- Piezas nuevas en cuesta: solo se suben en bloque los vértices con y > 0,06; la base sigue el terreno (`relieve.test.ts`).
- `node scripts/lugares-shot.mjs --lista=fichero.json` saca una captura delante de cada sitio.

## Sonidos de efectos · 034 (25 de diciembre de 2026)

- `audio/fxSynth.ts` (puro, se calcula en `synth.worker.ts`): rotor y turbina del helicóptero (bucles), disparos por arma, explosiones, claxon, cambio de marcha, petardeo y válvula del turbo. Un efecto nuevo va ahí, en el worker y en `tests/audio.test.ts`. Si aún no ha llegado, suena el anterior.
- La policía lleva sirena de aullido; ambulancia y bomberos, dos tonos. Los choques fuertes tienen segundo contacto y tapacubos girando.

### Repaso visual (26-12-2026)
- Silos y depósitos van en su huella de OSM y sustituyen a los volúmenes del Catastro (`enDeposito`); los decantadores de la depuradora son `BALSAS`.
- `volumes.ts` descarta las «cintas» del Catastro (acequias): en ladera eran muros gigantes.
- `node scripts/repaso-visual.mjs --lista=… --out=…`: una captura por elemento, reanudable. Con `lado=640` una zona sin calles no arranca (no pasa en el juego).

## Costa y lugares de los barrios · 034 (26 de diciembre de 2026)

Detalle en [validación](specs/034-costa-y-lugares/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- `plazas/litoral.ts` y `plazas/equipos-calle.ts` se llaman desde `buildCity` después de los sitios, sobre la misma `Obra` (origen 0, 0) y con la rejilla de superficie como filtro: nada en calzada, edificio ni agua.
- Todo lo que choque debe quedar a más de 3,5 m de los ejes de las calles, **incluidas las de servicio**: los surtidores sobre ellas subían `suelo-test` de 591 a 698 puntos malos.
- `Obra.mancha()` pinta un cuadrilátero sobre el suelo (arena mojada, espuma, tablas) sin subir a nadie.
- Un `Landmark` puede llevar `rotulos(outer)`. Solo valen ids con contorno de edificio: con un recinto `landuse` convertiría toda la parcela en un bloque.
- Para buscar más lugares, mira en las teselas de `public/malaga/osm` las etiquetas `amenity`, `shop`, `leisure` y `man_made`.

## Puerto, recintos y aeropuerto · 035 (26 de diciembre de 2026)

Detalle en [validación](specs/035-puerto-y-recintos/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- `landmarks/conjuntos.ts`: recintos sin contorno de edificio (centros comerciales, Clínico, Justicia, cementera). Cada volumen del Catastro dentro del contorno toma la fachada del recinto (clave `k:…`), y el mayor lleva el rótulo. `vacio`: aparcamientos cubiertos que el Catastro da por construidos. Los volúmenes `k:` sí abren pasajes.
- `plazas/gran-puerto.ts` (puerto y Candado), `industria.ts` (cementera, pérgolas, carpas, helipuerto) y `aeropuerto.ts` (un sitio por avión). `foto()` mide en recortes de `ortofoto.py`.
- Lo que la vegetación LiDAR da por árboles en el puerto y la cementera son grúas y contenedores: se limpia con `Obra.limpia`.
- Una pieza grande sobre una calle no debe chocar (`Obra.calle`, `Obra.tope`). Tras añadir sitios: `plazas.test.ts` (el radio debe abarcar todo lo dibujado) y `suelo-test.mjs` (referencia: 591 puntos en 178 sitios).

## Costa y paseos · 036 (26 de diciembre de 2026)

Detalle en [validación](specs/036-costa-y-paseos/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- `build/costa.ts`: playas, paseo marítimo por tramos (rosa, crema o claro según la zona), distancia a la orilla en el canal B de `surface.field` (`cjOrilla`) y lámina de agua que sube hasta la arena. Arena mojada y espuma en el material de arena (`playa`) y en `waterMaterial`: si cambias la espuma, en los dos igual o se ve la costura.
- El Peñón del Cuervo (`plazas/penon.ts`) es una malla en el material de paredes con el acabado 205 (roca).
- **Trampa:** una cara horizontal en la malla de paredes necesita la normal un poco inclinada: el shader normaliza su dirección en planta y con (0, 0) sale NaN, que el bloom extiende a **toda la pantalla en negro**, sin errores de consola.

## Arroyos y ríos secos · 037 (26 de diciembre de 2026)

Detalle en [validación](specs/037-arroyos/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- `build/arroyos.ts`: todo `waterway` abierto y las superficies de agua de arroyo van **hundidos** (`HONDO` 2,6 m): muros y pretil donde hay barrio (45 esquinas de edificio en 3 × 3 celdas de 40 m), taludes en el campo, y matorral, cañas y arbolillos en el lecho. Las calles (y pasarelas con `bridge`) se restan del cauce y pasan por arriba.
- Aparte quedan el Guadalmedina (`cauce.ts`) y el Guadalhorce, el único con agua.
- El borde de un cauce colisiona como una orilla. `fantasmas.test.ts` admite muros y taludes que bajan bajo el suelo.

## Montes · 038 (26 de diciembre de 2026)

Detalle en [validación](specs/038-montes/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- Matorral, bosque y secano de OSM (`areaRings.monte`) van en la capa `scrub` con `groundMaterial({ monte: true })`. El césped queda para parques y jardines.
- `build/monte.ts`: matas junto a las carreteras de monte, en la malla de obra, sin colisión.
- Campo o barrio: `barrio()` en `buildCity.ts` (90 esquinas de edificio en 120 × 120 m). En el campo la franja de la calle se **pinta** de monte (`campoT`), pero la rejilla de superficie sigue siendo acera: si cambiara, dos zonas vecinas pondrían farolas distintas (`relevo.test.ts`).
- Al partir una capa en dos, pasa las piezas por `sinMigas`: sin eso, `triangulation.test.ts` falla por huecos sin asignar.

## Pasajes a pie · 039 (26 de diciembre de 2026)

Primera fase de `plandesa.md`. Detalle en [validación](specs/039-pasajes/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- `build/pasajes.ts`: `pasosPeatonales` (OSM `tunnel=building_passage` o `covered`) → se abren las huellas que los tapan y, donde el Catastro deja el hueco a cielo abierto (Chinitas, Heredia), `techa` tiende las plantas de arriba (`cubierto`: faroles y dintel en `bocas`, `buildings.ts`; placa con el nombre en `buildCity.ts`). Sin jambas: en los cruces quedaban sueltas.
- Ni farolas, ni muebles, ni troncos a menos del ancho del paso (`enPaso` en `buildCity.ts`).
- «Altura construida en una celda que no es edificio» = techo sobre algo que se pisa (`Game.bajoPasaje`): la cámara de calle lo trata como techo y el recorte cenital baja 1 m.
- Tras tocar pasajes o mobiliario: `node scripts/pasajes-test.mjs` (≈ 2 min) y `suelo-test.mjs`.
- **Trampa:** las capturas finales de `smoke.mjs` con la cámara a pie pueden salir pegadas al jugador; congela con `game.stop()` al final del `--script`.
- **Helicóptero:** Q es turbo (punta de 330 km/h desde 045, `MAX_TURBO` en `vuelo.ts`) y se baja con Mayús (decisión del usuario); mando (L3) y táctil siguen bajando con su botón (`controls.baja`). No uses `controls.nitro` para bajar.

## Relevos sin paradas · 040 (26 de diciembre de 2026)

Detalle en [validación](specs/040-relevos-sin-paradas/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- El tiempo de `buildCity` manda en que el coche no se pare: tras añadir algo a la construcción, pasa `node scripts/continue-test.mjs malaga-huelin --from=3 --legs=4` y exige **0 s parado** (se cumple desde 057). No unas con Clipper cosas de toda la zona si solo importa lo que toca otra (así costaban 30 s los arroyos).
- `buildCityInWorker` reutiliza workers (cuántos, en 057): `buildCity` no puede dejar estado de módulo de una zona a otra (`reiniciaVidrios`).
- `Continuation.plan()` decide qué zonas se tienen construidas (`KEEP_BUILT` = 3); `g.jobBudget` sube a 14 ms con el borde cerca.

## Aeropuerto y Baños del Carmen · 041 (26 de diciembre de 2026)

Detalle en [validación](specs/041-aeropuerto-y-banos/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- `plazas/aeropuerto.ts`: la Terminal 3 es un sitio propio (`T3_SUSTITUYE`), abierta donde pasan calles; `PLATAFORMA` amplía la plataforma y `pintaPlataforma` (lo llama `buildCity`, no `levantaSitios`) pone rayas y pasarelas.
- `Obra.techo(contorno, alto)`: cubierta en alto bajo la que se pasa. No uses `Obra.edificio` sobre calles: convierte la calzada en edificio.
- `plazas/banos.ts`: los Baños del Carmen enteros, medidos en la ortofoto.

## Carga de zonas y edificios del centro - 043

Detalle y mediciones en specs/043-carga-zonas/validation.md.

- map/loadZone.ts contiene la carga independiente del navegador. buildCityInWorker acepta una zona o una peticion. Continuation manda la peticion completa al worker con URL base de la pagina.
- Evitar duplicar la carga OSM en el hilo principal. Conservar trabajos pendientes y preparacion actual al recortar la cache.
- sidePathsJob devuelve grafo y obstaculos. TrafficLights.prepare prepara semaforos sin cambiar la partida actual.
- Precargar tambien alturas, cielo y calles del anillo exterior. Presupuesto urgente de 8 ms.
- Vuelo con relieve exterior precargado y celdas de llegada anticipadas. Aterrizar requiere detalle. Conservar limites seguros para coches y peatones.
- roadPreview.ts comparte calles entre radar y terreno exterior.
- centro-viejo.ts incorpora El Pimpi y Tribuna. Escalinata fuera de calzada y rutas peatonales.
- Publicar web compilada desde .cache/github-pages-publish conservando historial remoto.

## Lugares reconocibles - 044

Detalle en specs/044-lugares-reconocibles/validation.md y referencias en research.md.

- La Farola, La Malagueta y Atarazanas revisadas con sus huellas OSM y capturas en partida.
- La altura de LANDMARKS debe cubrir el m?ximo geom?trico del modelo. Alimenta la rejilla de cubiertas usada por el helic?ptero. Alturas conservadoras de esta tanda: 40, 15.3 y 17.4 m, respectivamente.
- Las ventanas deben apoyarse en la superficie exterior. Los anillos inscritos pueden enterrar las ventanas de torres o las vidrieras de una fachada.
- Atarazanas tiene gran vidrio posterior hacia Sagasta. Panelado abstracto original. Conservar protagonismo de la puerta nazar? en el frente.
- tests/lugares-reconocibles.test.ts verifica mallas, alturas, determinismo y visibilidad geom?trica del vidrio.
- scripts/lugares-reconocibles-test.mjs captura los tres lugares. --built comprueba la compilaci?n, --market restringe a las dos fachadas del mercado.
- Publicaci?n compilada y fuente local seg?n las decisiones de publicaci?n vigentes.

## Aeropuerto y vuelo - 045

Detalle en specs/045-aeropuerto-y-vuelo/validation.md y fuentes en research.md.

- Q permite 330 km/h sostenidos en recta; `MAX_TURBO = 330 / 3.6` y `TURBO` deriva de `CRUCERO`. Conservar frenada gradual y control de altura. `tests/vuelo.test.ts` prueba pasos a 30/60/120 Hz.
- T1 y T2, estación Cercanías, P1/P2 y torre tienen modelos sobre huellas OSM. T1 lleva `layer=-1` por accesos subterráneos: `extractFootprints` admite ese landmark explícito. `pasajes` opt-in conserva aperturas de vías en terminales y aparcamientos.
- T3 representa 117 pirámides truncadas; altura de techo incluye lucernarios. Torre tiene altura de colisión de 55 m coherente con geometría. Mantener túneles OSM de García Morato y pasarelas.
- `scripts/aeropuerto-test.mjs` captura edificio T3 y plataforma compilados; `tests/aeropuerto.test.ts` comprueba huellas, techo y túneles. No afirmar réplica arquitectónica exacta ni altura real de torre sin levantamiento.

## Preparación de edificios durante el vuelo (27-12-2026)

`Game.prepareWorld` sube por adelantado geometría de la zona siguiente a la GPU. El radio es 1100 m cuando el jugador vuela y 650 m en tierra; `uploadJob` procesa primero las mallas cercanas. Conserva el límite de 3 MiB por fotograma. Esto evita que fachadas visibles desde el helicóptero aparezcan de golpe al aproximarse. Verificado con `npm run build`.

Los edificios lejanos mantienen todas las instancias de cada celda visible: reducir su cantidad con la distancia provocaba apariciones bruscas durante el vuelo. Esto aumenta el trabajo de GPU en escenas lejanas.

## Museo Loringiano · 047

- `landmarks/botanico.ts` modela el Museo Loringiano sobre `w191480224`: podio, cella, pórtico tetrástilo y cubierta a dos aguas. Altura declarada 5,8 m.
- `plazas/concepcion.ts` despeja las copas solo en el claro de 22 × 18 m inmediato al edificio. Mantener el arbolado denso restante del Jardín Botánico-Histórico.
- Referencias y captura: `specs/047-jardin-concepcion/validation.md`. No afirmar réplica medida; captura elevada confirma huella y silueta.

## Precarga de texturas · 048

- `core/assets.ts` exporta `uploadCachedTextures(renderer)`: espera solicitudes compartidas pendientes e inicializa imágenes listas con `WebGLRenderer.initTexture()` antes de `Game.warmup()` y del primer fotograma jugable.
- Las texturas con fallo de carga no bloquean el inicio. Mantener la selección por calidad y las texturas compartidas durante relevos.
- Verificación y límites en `specs/048-texturas-sin-saltos/validation.md`; la captura de humo no registra cada fotograma previo a `gameReady`.

## Arranque rápido y fachadas con foto - 049

Detalle, comparación con el juego de Manhattan y mediciones en specs/049-arranque-y-fachadas/validation.md. **Manda sobre lo anterior** cuando se contradigan.

- `game/motor.ts` (`Motor`): renderizador, escena, luces, montes, efectos y habitáculo se crean al pulsar «Jugar» y compilan los shaders **mientras** el worker construye la ciudad, con una ciudad de mentira (`map/ciudadMinima.ts`). Una capa o un mueble nuevos van también ahí: si faltan no se rompe nada, pero se compilan al final. Lo dice `window.motorLog.faltaban` (hoy, 14 de 98) y `arranque.mjs --faltan` los nombra.
- El worker lee también el callejero (`buildCityInWorker(zona, progress)`): el hilo principal está ocupado compilando y lo retrasaba.
- `map/worker/almacen.ts`: las zonas de salida ya construidas se guardan en Cache API (`malaga-road-zonas`, cuatro como mucho). La clave lleva `__VERSION__`, que cambia en cada compilación; en desarrollo no se guarda nada. Solo con 8 GB de memoria o más.
- En la carga solo se sube a la GPU la geometría a menos de `CERCA` (260 m); el resto, por fotogramas al empezar (`uploadJob`).
- `cj_noise` lee la textura `uRuido` en vez de calcular el ruido: los suelos compilan en la mitad de tiempo.
- `textures/piel.webp` (`uPiel`, tres capas): ladrillo, revoco viejo y arenisca de Poly Haven sobre las fachadas. El relieve del ladrillo va al final de `FACADE_GLSL` y solo donde sigue viéndose ladrillo; antes se colaba en puertas y ventanas.
- Los suelos se cargan en webp (1024 y 512); los jpg de 2K, solo asfalto y acera en calidad alta.

### Trampas
- **Una malla instanciada sin normales compila un programa más al subirla.** Three no recalcula el programa cuando solo cambian las normales, así que aparecía o no según el orden. Dale siempre normales (pasó con las luces de Navidad).
- Las medidas de carga bailan hasta el doble según lo que haga el equipo: mira antes si hay algo compilando y alterna siempre las dos versiones.
- Una altura construida sobre una celda que no es edificio es un techo bajo el que se pasa: `triangulation.test.ts` lo admite (la Catedral y el Sagrario).

## Juego de la pantalla de carga · 050 (29 de diciembre de 2026)

Detalle en [validación](specs/050-juego-de-carga/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- «¡Corre, Chiquito!» (`src/ui/minijuego/`), con el kit del usuario (`MalagaSprites.zip`, idéntico a `Malaga-Pixel-RPG.zip`). **Decisiones del usuario: la estética es la del menú (atardecer, azul noche, naranja, su logotipo y sus letras) y no puede haber parones.** **El protagonista es el Chiquito de `Chiquito-Original.png`** (decisión del usuario, sustituye al boquerón): suelta una frase al salir y cada 250 m, y su retrato cuenta los consejos.
- `kit.png` es el atlas original y solo lo lee `python -I -X utf8 scripts/bake-minijuego.py`, que hornea `paseo.png` (mismos dibujos con los colores del menú) `chiquito.png` (41 de los 159 fotogramas de `chiquito-original.png`; si cambias `POSES` en el script, cambia `POSES` en `dibujo.ts`) y `horizonte.png` (la portada pixelada). No los retoques a mano. Las cajas de choque de los obstáculos salen de `paseo.json`; las de Chiquito están en `logica.ts`.
- **Sin parones** (`src/core/calma.ts`): en la carga, `await calma()` antes de cualquier paso que bloquee (espera si se está jugando), `respira()` entre pasos cortos y `vacia(gl)` en vez de `gl.finish()`. Los shaders se piden con `pideProgramas` (`src/render/programas.ts`), nunca todos de golpe.
- **Lienzos:** todo lienzo 2D que acabe en textura se crea con `getContext('2d', { willReadFrequently: true })`. Si lo pinta la GPU, espera a los shaders y para la página más de un segundo.
- `navigator.getGamepads()` cuesta 0,2 s la primera vez: en la carga, solo tras `gamepadconnected`.
- El mundo se pinta a un píxel por píxel del kit y se amplía por CSS un número entero de veces. Bocadillos y mandos usan las letras propias de `letras.ts` (solo mayúsculas; añade ahí el signo que falte): una fuente normal a ese tamaño sale rota. Marcador y cartel van en lienzos aparte, a resolución de pantalla, con las letras del menú incrustadas (`?inline`).
- El botón del panel (HTML) es también la barra de carga. Pulsado a media carga llama a `apura()` y la carga termina sin esperar. La clase `cargando` de `#ui` oculta el HUD hasta entrar.
- Corre en un worker con `OffscreenCanvas`. Récord en `callejero.paseo.v1`.
- `screens.listo()` (lo espera `main.ts` antes de `game.start`) solo detiene la entrada si el jugador ha saltado. Espacio y la A del mando saltan: no los uses para salir de la carga (solo Intro, toque o Start).
- Si cambias velocidad, salto u obstáculos, `tests/minijuego.test.ts` exige que un jugador automático siga pasando.
- Tras tocar la carga: `npm run build` y `node scripts/minijuego-test.mjs [escritorio|corto|movil|tumbado|pequeno|sin-jugar]`. `escritorio` mide los parones (falla con más de 100 ms): lánzala sola.

## Sin armas · 051 (30 de diciembre de 2026)

Decisión del usuario: fuera disparos y armas; el juego es conducción libre y trabajos al volante. Detalle en [validación](specs/051-sin-armas/validation.md). **Manda sobre lo anterior** cuando se contradigan: las secciones antiguas que hablan de armas, policía armada, coberturas, emergencias o golpes describen código que ya no existe.

- Borrados: `Weapons.ts`, `ballistics.ts`, `Enemies.ts`, `Emergencias.ts` (ambulancias y bomberos de ambiente), `guns.ts` y `cobertura.ts`.
- `Jobs.ts` conserva solo `DueloJob`; `StreetEvents` solo ofrece duelos. Sin atracos ni golpe.
- El jugador no tiene salud: solo el coche se daña (a 0 queda averiado y sale un aviso). No existen los eventos `shot`, `explosion`, `ammo`, `wasted`, `pedKilled` ni `hit`, ni los controles de apuntar y disparar.
- Siguen: policía (persecución, controles, agentes a pie que detienen), robo de coches, negocios, garaje, duelos y carreras.
- `motions.glb` aún trae los clips de apuntar y morir, sin usar: `bake-motions.mjs` no se ha tocado.
- Los trabajos nuevos (autobús, VTC) implementan `Mission` y arrancan con `missions.begin()`, como el taxi.

## Autobús y VTC · 052 (30 de diciembre de 2026)

Detalle en [validación](specs/052-autobus-y-vtc/validation.md).

- `gameplay/Pasajeros.ts`: `AutobusMission` (6 paradas sobre `city.busStops`; se arranca en el encargo `autobus` o con V dentro de un autobús) y `VtcMission` (turismos y SUV de hasta 2000 kg, `sirveVtc`; V o el teléfono; viajes sin fin hasta abandonar).
- `gameplay/comodidad.ts` (puro): confort 0-100 por aceleraciones de más de 7 m/s², golpes y estrellas de policía; de él salen la valoración y la propina.
- Los detalles (viajeros, confort) van en `status.extra`: el HUD discreto no lo pinta, se ve en el mapa.
- El encargo `autobus` se coloca el último en `placeGivers` para no mover los demás.
- Prueba: `node scripts/trabajos-test.mjs` (línea entera y dos viajes; puerto 5188).

## Vista por defecto y carga (30 de diciembre de 2026)

- **Decisión del usuario:** la cámara por defecto va detrás del coche (`CameraRig.mode` 2; `settings.look` 4 la aplica una vez a las partidas antiguas). Sustituye a la cenital. En scripts que necesiten la cenital, `game.rig.mode = 1`.
- En la carga, el botón lleva un aro girando (`.enter .gira`, `ui/carga.css`); el play solo sale cuando ya se puede entrar.

## Nada sobre la calzada · 053 (30 de diciembre de 2026)

Detalle en [validación](specs/053-nada-sobre-la-calzada/validation.md).

- La losa de un túnel (`tapas`) se recorta contra los tableros (`puentesDe` en `tuneles.ts`). Las calles de tierra que pisan un tablero a su altura son calzada en él, sin acera, bordillo ni barandilla (`aRas` en `tableros.ts`). La calzada de un puente que descansa en tierra no es talud (`rasPuente` en `buildCity.ts`). Pistas y parques no se dibujan sobre asfalto (`campos.ts`).
- `suelo-test.mjs` mira además todo lo que quede entre 6 cm y 2 m sobre cualquier calzada, puentes incluidos (`asoma`). Referencia: 578 puntos en 191 sitios; no debe subir.
- Muros de tableros y zanjas no cruzan calles de tierra (`enCarril`); un monumento o tapia que roza un carril se aparta (`apartador` en `pasajes.ts`), no se parte.
- **Diagnóstico en `suelo-test`:** construye en workers y `process.exit` se come sus `console.log`; para depurar, escribe a fichero.

## Coches y volver a la calle · 054 (30 de diciembre de 2026)

Detalle en [validación](specs/054-coches-calzada-y-recuperar/validation.md).

- **Sin tapas de alcantarilla** en el asfalto (petición del usuario: no estaban en sitios reales). No volver a ponerlas al azar.
- Tecla X (mando, botón X): `Game.recolocaCoche()` deja el coche parado en el carril más cercano.
- Intermitentes: tira ahumada bajo el piloto (`indicator` en `bodywork.ts`).

## Relieve, túneles y muros · 055 (30 de diciembre de 2026)

Detalle en [validación](specs/055-relieve-y-tuneles/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- `scripts/nivelado.py` (lo llama `bake-relieve.py` al final): repaso de la pendiente de los carriles cada 2 m. No mueve estribos, bocas ni terreno sobre túneles, ni sube el suelo hacia un puente (`tableros`); cada sitio se cambia solo si mejora un 30 %.
- Referencia de `suelo-test.mjs`: **321 puntos en 142 sitios**; no debe subir. 100 son paredes de obra en el carril, que antes la prueba no miraba; el resto, 221 (antes 578).
- **Un muro de cauce no puede pasar por encima de un puente:** usa `topeMuro` (`puentes.ts`) y no pongas pretil donde `P.en` diga que hay tablero. En Tetuán y en los arroyos cruzaban la calzada. 17 son un falso aviso: la marquesina del aeropuerto en 36.67651, −4.48994.
- **La losa de un túnel no tiene altura fija:** `Puentes.grueso` la baja hasta 2,6 m donde hay poca tierra. No uses `LIBRE_TUNEL` para saber dónde está el techo: usa `Puentes.techo`.
- `tuneles.py`: `gemelas` iguala las rampas de las dos calzadas de una avenida, y la calle que se separa dentro de una zanja sale por su propia rampa (`orden` 2).
- `puentes.py`, `sitio`: la rampa de un puente se estrecha si pisa los carriles de la calle de al lado.
- **Dos túneles que se cruzan chocan en la misma planta física:** `ajeno` (`tuneles.ts`) quita el choque de los muros del otro. Sin eso había muros invisibles en el túnel de la Alcazaba.
- Un `tunnel=building_passage` se abre en el edificio por largo que sea (`pasajes.ts`).
- Tras cambiar el relieve, siempre `node scripts/bake-lejos.mjs`.

## Optimización y mejoras · 056 (30 de diciembre de 2026)

Detalle en [validación](specs/056-optimizacion/validation.md). Desarrolla `optimiza.md` por fases.

- Pintura (`car-body-v9`): la luz por encima de 0,85 se comprime; sin eso el capó blanco se quemaba.
- `aforoSitio` (`ai/caracter.ts`): ocupación de terrazas, bancos y paradas por hora y lluvia.
- VTC: `viajeDe` elige el tipo de viaje (normal, prisa, delicado, recado). En las pruebas, `m.proximo` lo fija.
- Sin cumplir: p99 del Centro (50 ms a resolución fija). Los relevos ya no paran el coche (057). Lo siguiente: agrupar los 741 grupos instanciados pequeños del Centro.
- **Antes de medir rendimiento, mira que no haya otra cosa usando la CPU:** con otro proyecto compilando, una zona tarda cinco veces más, caducan las pruebas y el relevo no llega a tiempo.

## Relevos sin frenazo y pausa · 057 (30 de diciembre de 2026)

Petición del usuario: que el coche no se frene nunca al cargar la zona siguiente y que no se note. Detalle en [validación](specs/057-relevos-sin-frenazo/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- **Construcción repartida:** una zona la hacen un worker principal (edificios y lo demás) y dos ayudantes (`AYUDANTES` en `zoneLoader.ts`) que pavimentan filas de teselas (`pavimenta` y `buildCityRepartida` en `buildCity.ts`). El resultado es **idéntico** al de `buildCity`: tras tocar la construcción, `construccion.mjs --ayudantes=2` debe dar la misma huella. Lo que haga `pavimentaFila` no puede depender de otra fila ni de los edificios.
- `clipperFix.ts` cambia además la lista de líneas de barrido de Clipper por un montículo: mismo resultado, más rápido.
- **Qué zona se pide** (`game/previsto.ts`): la que toca siguiendo el GPS o la calle por la que se va (`plano.adelante`, 2,6 km), no la recta.
- **El borde no frena ni choca** por los lados donde sigue Málaga (`ladosAbiertos`, `limitesCalle` en `borde.ts`): si la zona no ha llegado, se rueda por el terreno de fuera (hasta 812 m; `MARGEN` 892 en `relieve.ts`, que solo se cambia de 16 en 16 m, `B1` 384 en `montes.ts`). Ahí hay menos detalle: es la red de seguridad, no lo normal. No vuelvas a poner la pared ni un aviso de carga.
- **El fotograma del relevo no sube nada a la GPU:** `Game.prepareWorld` pide los shaders (`pideShaders`), sube texturas propias (`texturasPropias`) y toda la geometría; `PreparedWorld.entera` dice si ha terminado y `Continuation` la espera mientras queden más de `ESPERA` (180 m). Una capa nueva cuyas texturas no cuelguen de un material de `CityRenderer.materials` daría un tirón ahí.
- Lo que solo existe en un sitio (vidrios del cubo, luces de Larios) lleva una muestra en `muestrario` (`motor.ts`) para que su shader se compile en la carga.
- **Trabajo por fotogramas:** `pumpJobs` solo puede cortar en un `yield`. Un paso no debe pasar de unos 15 ms: nada de bucles sobre toda la zona sin ceder. Descartar una zona preparada también va por fotogramas (`discardWorld`).
- La pausa no cambia de modo (decisión del usuario): «Volver al juego» y nada de conducción libre; ese modo se elige en el menú principal.

## Echeverría, relevo sin salto y fin de la precarga · 058 (31 de diciembre de 2026)

Detalle en [validación](specs/058-echeverria-y-relevo-fino/validation.md). **Manda sobre lo anterior** cuando se contradigan.

- **Echeverría de El Palo:** `build/echeverria.ts` decide qué cuerpos son del barrio y su color; estilo de fachada 13 (variante 0, petos verdes; 1, ocres) en `relief.ts` y `materials.ts`: el color del peto está en los dos (`petoDe` y `peto` del GLSL). `plazas/echeverria.ts` levanta los niveles: acera, parterres en talud con rampas y peldaños, y explanada a la cota de los portales.
- Un paño ciego de Echeverría va con `bays = 0`: el shader no pinta huecos y conserva el ladrillo. Acabado de monumento 206: ladrillo crema.
- `Obra.tarima` admite `cotas` absolutas (arriba y abajo). Lo que se ponga en una esquina no puede cortar la red peatonal: `SITIO=Nombre npx vitest run plazas` lo dice en 7 s.
- **Relevo:** `Game.estrena` dibuja un triángulo de cada malla nueva fuera de la vista. Three crea un estado de dibujo por malla y shader, y hacerlo de golpe para unas 600 era el salto que quedaba. Lo que `swapWorld` necesite calcular se hace antes, en un generador (`arma`, `rejillas`, `prepara`, `calienta`).
- **Pasos cortos:** al añadir trabajo a la preparación, cede (`yield`) entre piezas. No uses `Object3D.clear()` con miles de hijos ni `samplePolyline` en bucle sobre una línea larga (vuelve a empezar en cada punto: usa `recorre` de `walkGraph.ts`).
- Una malla pesada de una zona se parte por celdas (`trocea` en `CityRenderer.ts`): la de los puentes subía 28 MB en un fotograma.
- Un pase que dibuje mallas propias, y no un rectángulo de pantalla, se compila aparte en `Renderer.compileScene`: la variante del shader depende de la geometría.
- **Carga:** «Salir a la calle» solo sale con todo cargado (`screens.listo`). A media carga, si se está jugando, el botón dice «Terminar la carga». Lo vigila `minijuego-test.mjs` (`--dist=` permite comparar con otra web compilada).
