# Helicóptero, IA, choques, motos y últimos restos (25-12-2026)

## Pedido
Acabar `docs/continuar.md` (sin pedales), mejorar la IA de los personajes, que plazas como la de Uncibay se parezcan, un
modo de vuelo en helicóptero, la iglesia grande de El Palo, los colores del Pompidou y los choques «contra nada» yendo
rápido.

## Hecho
- **Choques invisibles:** barandillas que cruzaban carriles de otro puente (también en quiebros y juntas: el golpe de la
  vía 42431333) y el borde de la zona, que ahora frena suave hasta que llega la siguiente (`src/game/borde.ts`).
- **Pompidou:** los colores del cubo, centrados en cualquier zona.
- **Iglesia de las Angustias (El Palo)** y **plaza de Uncibay**, comparadas con la realidad. Las fuentes ya muestran el
  vaso por dentro.
- **Helicóptero:** tecla K (o desde el teléfono). Llega, se sube, vuela con WASD, Espacio y Shift, y E aterriza en un
  sitio libre.
- **IA:** los conductores huyen de tiros y explosiones, frenan y pitan tras un golpe leve y adelantan en calles de varios
  carriles; la policía solo sabe dónde estás si te ve y, si no, registra la zona; los enemigos rodean paredes.
- **Motos y bicis** (`src/gameplay/Motoristas.ts`): circulan por los carriles, paran en rojo y se caen si las golpeas.
  Los coches las respetan.
- **Puerta** que se abre al subir a un coche.
- **Cabina:** grano en relieve en plástico, cuero y tela.
- **Teatro Romano:** la taquilla y las puertas de la Alcazaba ya no salen como torres de pisos.

## Medido
- 276 pruebas unitarias superadas y typecheck limpio.
- `heli-test`: despegue, 700 m con relevo de zona, aterrizaje fuera de edificios y ningún shader en partida.
- `ia-test` (240 s): Centro 0,1 % fuera de la calzada, 1 choque entre coches, 3 con paredes, 0 atascos.
- Motos y bicis: 0 % fuera del asfalto en 90 s; cuestan 0,14 ms por fotograma.
- Fluidez del Centro igual que antes (mediana 16,7 ms, p95 33 ms) y carga sin cambios (23-25 s).

## Pendiente
- Cambio de zona sin relevo (carga continua por losas): no se ha hecho.
- Las balas no dan a quien va en moto o bici (solo aceleran al oír el tiro) y las motos no se pueden conducir.
- Guimbarda: una lengüeta de acera en la esquina del puente (estética).
- Sin probar a mano: el tacto del helicóptero con mando y una partida larga.

## Repaso por zonas

- El Palo: playa con jábegas, espetos, sombrillas y chiringuitos, fuentes con agua y el colegio San Estanislao.
- Palmeras en el Paseo del Parque, los paseos marítimos y la avenida de Ciudad Jardín.
- Carpas de Muelle Uno, playas de Huelin y La Malagueta y escolleras de roca en los espigones.
- Pistas deportivas según su deporte (fútbol, baloncesto, tenis, pádel…) y parques infantiles en toda la ciudad.

## Calle viva y helicóptero realista

- Conductores con carácter: aparcan y se bajan, dejan paso a las sirenas y discuten tras un choque.
- Peatones que huyen buscando camino, suben al autobús y llaman a la policía si ven un delito.
- Policía que solo sabe lo que ve, corta calles, se baja del coche y detiene a pie; bandas que se cubren y rodean.
- Ambulancias y bomberos, con sanitarios y bomberos de uniforme.
- La gente va mejor por las aceras y los coches ya no retroceden solos.
- Helicóptero con nuevo modelo y vuelo más natural: se inclina para avanzar, frena levantando el morro y llega volando.

## Edificios característicos y sonido

- Colegios, mercados, hospitales, bibliotecas, templos y demás equipamientos de toda Málaga, con rótulo y portada propios; carteles donde no hay edificio.
- Tabacalera, Gran Hotel Miramar, Rectorado, palacio de Nadales, acueductos, torres y otras piezas.
- Terminales del aeropuerto, estación María Zambrano, Larios Centro y Hospital Civil reconocibles.
- Sonidos nuevos: helicóptero, disparos, explosiones, claxon, sirena, cambios de marcha y choques.
- Completado el repaso: también piezas menudas y arreglados dos puntos del mapa donde la zona no terminaba de cargar.

## Repaso visual de toda la ciudad

- Silos y depósitos en su sitio real y con su forma.
- El acueducto de San Telmo se ve con sus arcos (antes, muros gigantes).
- La depuradora del Guadalhorce tiene sus balsas abiertas.
