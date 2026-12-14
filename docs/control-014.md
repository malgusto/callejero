# Movimiento a pie

Usa WASD o las flechas para trotar. Mantén Z para caminar con precisión o Shift para esprintar. En mando y móvil la inclinación de la palanca regula la marcha.

## Prueba de desplazamiento a 60 Hz

| Medición con el personaje en carrera | Antes | Ahora |
|---|---:|---:|
| Tiempo hasta empezar a avanzar en sentido contrario | 133 ms | 67 ms |
| Giro de 90° hasta recuperar velocidad | 233 ms | 83 ms |
| Avance tras soltar | 37 cm | 16 cm |
| Velocidad paralela conservada al rozar una pared en diagonal | 60 % | 100 % |

La prueba usa el controlador del juego y una pared recta en una simulación aislada. Los tiempos miden pasos de física y excluyen la latencia del dispositivo y la pantalla.

En la compilación de producción se probó en Málaga la salida del coche, andar a 1,65 m/s, trotar a 4,45 m/s, correr a 7,2 m/s, cambiar de dirección y parar. Pasaron 133 pruebas automatizadas. La prueba móvil se hizo con emulación en navegador.
