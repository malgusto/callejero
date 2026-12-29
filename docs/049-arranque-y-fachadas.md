# 049 · Arranque y fachadas · validación (29 de diciembre de 2026)

Petición: comparar Málaga Road con un proyecto parecido de Manhattan (bikenyc.netlify.app) y, con lo aprendido, mejorar la carga, el aspecto de los edificios y el rendimiento. No se ha copiado código ni arte de ese proyecto (no publica licencia).

## Qué hace la referencia

- Su mundo ya viene construido en teselas binarias de 128 m: el navegador no construye nada. El nuestro construye la ciudad en el ordenador del jugador, y eso es lo que más pesa en la primera visita.
- Caché propia en Cache API, descodificación en workers y texturas comprimidas para la GPU, con versión reducida para móvil.
- WebGPU con vuelta a WebGL2, sombras en tres cascadas y varios niveles de calidad.
- Fachadas con materiales fotográficos e interiores de tienda modelados.
- Medido: 53 MB y unos 18 s hasta poder jugar.

## Qué se ha cambiado

- Shaders compilados mientras se construye la ciudad (`game/motor.ts`, `map/ciudadMinima.ts`): 84 de 98 se adelantan.
- Las zonas de salida ya construidas se guardan en el navegador (`map/worker/almacen.ts`).
- El worker lee también los mapas; en la carga solo se sube a la GPU lo que queda a menos de 260 m.
- Ruido de los suelos por textura: sus shaders compilan en la mitad de tiempo.
- Suelos y portada en webp.
- Fachadas con ladrillo, revoco viejo y arenisca fotográficos (`textures/piel.webp`, Poly Haven, CC0).

## Mediciones

Centro, web compilada, 100 Mbps, tres pasadas de cada versión alternadas y con el equipo libre (`scripts/arranque.mjs`):

| | Antes | Después |
|---|---|---|
| Primera visita | 26,2-27,2 s | 20,9-21,7 s |
| Visitas siguientes | 17,8-18,3 s | 8,0-8,8 s |
| Descarga | 57,3 MB | 43,3 MB |

Fluidez (`perf.mjs malaga-centro --vsync`, tres pasadas de cada versión): 20,3 ms de media antes y 20,0 después, p50 16,7 en ambas. **No hay mejora apreciable de fotogramas por segundo**; la diferencia queda dentro del ruido.

## Comprobado

- `tsc --noEmit` y compilación, limpios. Pruebas unitarias: 601 superadas.
- `smoke` (Centro y Huelin), `menu-test` y `mobile-test`: sin errores.
- `repaso` de día, noche, lluvia y cabina: sin errores de consola.
- `continue-test` de La Malagueta a El Palo: 0 s parado, sin errores. En un recorrido con otra prueba de navegador a la vez se paró 7,9 s; repetido junto a la versión anterior, 0 s frente a 0,4 s.
- Ningún shader compilado en partida. Se corrigió uno intermitente al subir las luces de Navidad.
- `cabina-test`: cuatro comprobaciones (vuelta de cámaras y regreso a la cabina) fallan de forma intermitente, igual que en la versión anterior; en la pasada en que salen bien, todas pasan salvo la del shader ya corregido.
- `triangulation.test.ts` contaba como sueltos 27 vértices de la cubierta que une la Catedral con el Sagrario, sobre un paso a pie: ahora admite techos sobre algo que se pisa.

## Pendiente

- Primera visita: la domina construir la ciudad. Lo que más ayudaría es publicarla ya construida, como la referencia, o empezar por una zona pequeña.
- Partir el shader de fachadas, el más lento de compilar, y adelantar los 14 programas que faltan.
- Texturas comprimidas para la GPU y sombras en cascada.
- La intermitencia de `cabina-test`.
- Sin probar en otros equipos ni en un móvil real.
