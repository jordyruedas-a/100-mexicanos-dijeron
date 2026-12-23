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

<!-- instalador -->
## Instalación en una PC nueva (sin Claude ni nada previo)

1. Descarga el repositorio (`Code` → `Download ZIP`, descomprime) o clónalo con `git clone`.
2. Haz doble clic en **`Instalar.bat`**.
3. Espera a que termine: prepara el entorno (Python/Node y librerías si hacen falta) y deja el proyecto listo para usarse.

Si algo falla, el instalador copia solo un **diagnóstico** al portapapeles (versión, sistema y registro de la instalación, sin datos personales). Pégalo en el chat para que te ayuden. El registro completo queda en `instalacion.log`.

Requisitos: Windows 10/11 con internet. Todo lo demás lo instala el propio `Instalar.bat` (usa `winget`).

<!-- readme-completo -->

## Requisitos

- Windows 10 u 11 con conexión a internet (para la primera instalación).

## Uso

Abre `index.html` (o el acceso directo creado por `Instalar.bat`). Arma 2 equipos, importa tus preguntas con el formato `Pregunta ; respuesta:puntos ; ...` y juega.

## Cómo funciona (diagrama)

```mermaid
flowchart LR
  A[Inicio: equipos y reglas] --> B[Banco de preguntas]
  B --> C[Ronda: tablero de respuestas]
  C -->|acierto| D[Suma al pozo]
  C -->|error x3| E[Robo del otro equipo]
  D --> F[Fin de ronda]
  E --> F
  F -->|quedan rondas| C
  F -->|ultima| G[Podio final]
```

## Estructura del repositorio

```text
├── .gitignore
├── index.html
├── Instalar.bat
├── LICENSE
└── README.md
```

## Pruebas

Probado con Playwright en PC y celular: importación de preguntas, ronda completa con robo, podio final y consola sin errores.

## Solución de problemas

- Si `Instalar.bat` falla, pega en el chat el diagnóstico que quedó en el portapapeles (o abre `instalacion.log`).
- Vuelve a ejecutar `Instalar.bat`: es seguro repetirlo, no duplica nada.
- Si no suena, revisa que el botón 🔊 no esté en silencio y que el navegador permita audio.

## Diagnóstico

El instalador guarda un registro en `instalacion.log` (versión de Windows, pasos y errores) y, si algo falla, lo copia al portapapeles listo para pegar. No incluye contraseñas ni datos personales.
