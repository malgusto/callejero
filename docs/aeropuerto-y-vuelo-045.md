# Validación 045

## Vuelo

- 10 pruebas de `tests/vuelo.test.ts` pasan. Turbo alcanza 330 km/h; pruebas a 30, 60 y 120 pasos/s. Se comprueba frenada progresiva al soltar turbo y parada al soltar avance.
- Partida real con `scripts/flight-stream-test.mjs --port=5281`: recorrido superior a 2,2 km hacia el oeste, dos relevos, velocidad final 91,66666666666644 m/s. Mínima tras primeros 400 m: 91,553269049441 m/s (329,59 km/h). Sin errores de consola.
- Captura `smoke-output/heli/turbo.png`: HUD a 330 km/h.
- Último relevo: construcción 8703 ms en worker, preparación 3198 ms, intercambio 28,9 ms. Esto prueba continuidad de movimiento en ese recorrido; no demuestra ausencia universal de tirones en cualquier equipo.

## Aeropuerto

- T1, T2, estación Cercanías, P1/P2 y torre usan huellas OSM. T1 se recupera aunque su etiqueta `layer=-1` codifique pasos inferiores.
- Torre modernizada con fuste y fanal; altura de geometría y colisión 55 m. T3 tiene 117 módulos de cubierta con lucernarios y altura de colisión que cubre su coronación. Pasarelas tienen techo navegable.
- Túneles de García Morato existentes en OSM y en el horneado local. Los edificios de aeropuerto permiten apertura de pasos reales; no se añadieron túneles artificiales.
- `npm run build` pasa. 17 pruebas de `tests/vuelo.test.ts`, `tests/aeropuerto.test.ts` y `tests/tuneles.test.ts` pasan.
- Captura de producción `smoke-output/aeropuerto-045/terminales.png`: T3, diques, aeronaves y torre visibles, sin errores de consola.

## Límites

Modelos exteriores simplificados basados en huellas reales; ventanas, rótulos, alturas aproximadas de terminales y aparcamientos e interiores no equivalen a planos arquitectónicos. La torre se ha ajustado para coherencia visual y de colisión; las fuentes públicas no resuelven de modo inequívoco su altura relativa al terreno.
