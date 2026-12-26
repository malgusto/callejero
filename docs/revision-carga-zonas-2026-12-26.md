# Carga de zonas y edificios del centro

## Cambios

- Descarga, descompresion y preparacion OSM de zonas contiguas en el worker reutilizable. Las rutas parten de la pagina tambien en produccion.
- Eliminada descarga redundante del hilo principal. Conservadas construcciones en curso y zona preparada al renovar el plan.
- Semaforos e indice de obstaculos peatonales preparados antes del relevo.
- Alturas, cielo y calles del terreno exterior precargados en GPU, una textura por fotograma. Presupuesto urgente reducido de 14 a 8 ms.
- Radar con calles de fondo fuera de la zona detallada. Terreno exterior con las mismas calles.
- Vuelo con anticipacion de celdas de llegada, terreno exterior precargado y altura de seguridad. Aterrizaje requiere detalle cargado.
- Completados cambios existentes de Claude para El Pimpi, Tribuna de los Pobres, Museo Picasso, Carmen Thyssen y Rectorado. Tribuna recolocada fuera de calzada y rutas peatonales.

## Mediciones iniciales

- Coche Huelin-Centro a 28 m/s, 2,7 km, cuatro relevos, 0,0 s detenido por carga. Sin errores de consola.
- Helicoptero con turbo desde Cruz de Humilladero, tres relevos, velocidad minima tras 400 m de 65,10 m/s. Sin errores de consola. Ultimo relevo de 22,9 ms antes de adelantar tambien indice peatonal y semaforos.
- El Pimpi y Tribuna, diez pruebas superadas tras corregir dos fallos de Tribuna.
- TypeScript y compilacion de produccion correctos.

## Alcance

La preparacion depende de CPU, GPU y carga de datos. Se mantiene el limite seguro del mundo detallado para coches y peatones. Se conserva el freno al agotar el terreno exterior disponible en vuelo o llegar al limite del mapa. Las pruebas no garantizan ausencia absoluta de tirones en todos los equipos ni con red arbitrariamente lenta. El recorrido inicial registro fotogramas largos con GPU compartida.

## Verificacion adicional

Version compilada, vuelo de 2,3 km con turbo y un relevo durante carga elevada de CPU. Velocidad minima 65,11 m/s, relevo de 26,1 ms, sin errores de consola. Semaforos 0 ms e indice peatonal 0,1 ms durante el cambio.

Prueba de coche a 45 m/s con la suite completa en paralelo: 21,7 s detenido. Esta carga artificial sigue pudiendo agotar la anticipacion. No presentar esa prueba como transicion garantizada sin pausas.

Repeticion del coche a 45 m/s con carga reducida: 2,7 km, cuatro relevos, 0,0 s detenido, sin errores de consola. Ultimo cambio 65,9 ms, 149 fotogramas superiores a 50 ms de 2313, maximo 484 ms. La ausencia de paradas esta comprobada en ese recorrido, pero persisten tirones de imagen.

La suite completa se interrumpio por su coste mientras competia con las mediciones del navegador. Se ejecutaron comprobaciones dirigidas en su lugar.

Pruebas dirigidas finales: borde, relevo, vuelo e IA, 21 superadas. El Pimpi y Tribuna, 10 superadas.
