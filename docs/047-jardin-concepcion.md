# 047 · Jardín Histórico La Concepción · validación

- El Museo Loringiano usa huella OSM `way 191480224`, con centro publicado en 36.76059, -4.4265.
- Modelo original ajustado a la huella: podio, cella, pórtico tetrástilo y cubierta a dos aguas. Altura declarada: 5,8 m.
- Claro local de 22 × 18 m quita copas superpuestas a la huella inmediata. Conserva el arbolado denso del jardín alrededor.
- Captura en partida: `smoke-output/loringiano-review/loringiano.png` (vista elevada para comprobar relación entre edificio y jardín).
- `npm run typecheck`: limpio. `npm run build`: correcto.

## Fuentes

- [Ayuntamiento de Málaga: Jardín Botánico-Histórico La Concepción](https://medioambiente.malaga.eu/parques-y-jardines/parques-y-jardines-de-malaga/detalle-del-parque/Jardin-Botanico-Historico-de-La-Concepcion/) documenta la ladera, el trazado, la colección botánica y las edificaciones del jardín.
- [Ayuntamiento de Málaga: Museo Loringiano](https://laconcepcion.malaga.eu/es/el-jardin/edificaciones/detalle-de-la-edificacion/El-Museo-Loringiano/) lo describe como templete dórico.
- [OpenStreetMap way 191480224](https://www.openstreetmap.org/way/191480224) aporta huella, ubicación y `building=yes`.

## Límite

La captura confirma ubicación y silueta desde arriba. No valida lectura desde todos los caminos; el arbolado monumental aún oculta parcialmente el templete desde ángulos bajos, coherente con la densidad del jardín.
