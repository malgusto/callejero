# Validaci?n de lugares reconocibles

## Cambios

- La Farola. Ventanas trasladadas del oct?gono interior a caras pr?ximas a la superficie del fuste. Aros y montantes de la linterna reforzados. Metadato de altura de 37 a 40 m para cubrir la geometr?a existente de 39,5 m. No es una nueva medici?n hist?rica del faro.
- La Malagueta. Fachada con pa?os claros, z?calo, arcos, cornisas y pilastras angulares de ladrillo. Conservada huella real, ruedo, grader?o y cubierta. Altura declarada de 14,5 a 15,3 m para cubrir el m?ximo geom?trico de 15,25 m.
- Atarazanas. Vidriera posterior diferenciada del frente de la puerta nazar?. Vidrio desplazado hasta el plano exterior de la fachada, pues estaba oculto tras el muro. Panelado abstracto original de colores y maineles visibles con luz diurna. Altura declarada de 14 a 17,4 m para cubrir la cumbrera.
- Se conserva el sistema de mallas agrupadas. Los nuevos detalles no crean objetos de escena ni materiales independientes.

## Referencias

Las fuentes y decisiones est?n en research.md. Se usaron descripciones municipales y cat?logo de protecci?n. El vidrio de Atarazanas utiliza composici?n abstracta original, sin copiar la obra de los hermanos Atienza.

## Comprobaciones

Pruebas sobre las tres huellas OSM reales. Geometr?a finita, determinismo, m?ximo de altura cubierto y menos de 150.000 v?rtices por lugar. La vidriera solo mira al norte y sus v?rtices est?n fuera del muro opaco.

Capturas reproducibles mediante scripts/lugares-reconocibles-test.mjs y su opci?n --built. Archivos locales en smoke-output/lugares-044. Incluyen La Farola, La Malagueta y las dos fachadas de Atarazanas.

TypeScript y compilaci?n de producci?n correctos. Se superaron nueve pruebas en tres ficheros, cubriendo geometr?a de los monumentos, relevos entre zonas y presupuesto gr?fico. Capturas de producci?n completadas para los tres lugares y ambas fachadas de Atarazanas, sin errores de consola.

## L?mites

Son modelos simplificados sobre huellas existentes. Se han revisado tres lugares, sin auditar todos los barrios. Los modelos gen?ricos vecinos conservan aproximaciones de materiales, r?tulos y mobiliario. El vidrio coloreado es una interpretaci?n abstracta. Las limitaciones del streaming documentadas en 043 siguen vigentes. No se repiti? el recorrido largo de conducci?n al no cambiar la arquitectura de carga ni la f?sica.
