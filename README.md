# 100 Mexicanos Dijeron

Juego de preguntas estilo concurso para dos equipos, en **un solo archivo** (`index.html`). Sin instalar nada.

## Funciones
- Tablero con casillas que giran, pozo "En juego", errores con X gigante, **robo** y ronda final doble.
- Configurable: nombres y número de jugadores por equipo, preguntas por partida, segundos por turno (0 = sin reloj), errores para el robo.
- **Saltar pregunta**, mostrar todas las respuestas, pausar el reloj.
- Sonidos y efectos (WebAudio y confeti, sin archivos externos) y ayuda "Cómo jugar".
- **Banco de preguntas tipo Anki**: una pregunta por línea.
  `Pregunta ; Respuesta:puntos ; Respuesta:puntos ; ...` (de 2 a 8 respuestas; también acepta tabuladores).
  Pega, importa un `.txt`/`.csv`/`.tsv` o exporta tu banco con un clic.
- Botón **Copiar diagnóstico** con un registro ligero de fallas.

Atajos en juego: `1-8` revelar, `X` error, `N` siguiente.

## Licencia
MIT

## Diseño
Estilo arcade pixel (fuente Press Start 2P, licencia SIL OFL, incrustada en el HTML).
