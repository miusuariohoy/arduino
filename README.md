# Arduino · Electrónica y Robótica

Sitio de Arduino Uno con guía de Teoría, esquemas de conexión en cada tema,
19 actividades con capturas de Tinkercad y diagramas SVG, guía paso a paso
para armar cada circuito, cuestionario con envío cifrado y evaluaciones con
envío cifrado al repo privado `inform`.

## Estructura

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | Portada: 19 actividades con esquema o captura de conexión, cuestionario y entrega. |
| `guia/index.html` | Guía de Teoría por temas, con esquemas de conexión de cada componente. |
| `tinkercad.html` | Guía paso a paso de las 19 actividades: materiales, conexión, sketch, resultado y errores comunes. |
| `evaluacion.html` | Evaluación general y práctica, sin corrección visible. |
| `estilos.css` | Estilos compartidos. |
| `app.js` | Navegación activa. |
| `imagenes/` | Capturas `tink-*.png` para 11 actividades. |
| `diagramas/*.svg` | Esquemas vectoriales de conexión usados en la guía y en Tinkercad. |
| `diagramas/generar.py` | Generador de los SVG; ejecutar con `python diagramas/generar.py`. |
| `ejercicios.js` | Actividades, cuestionario y entrega; no contiene editor ni corrector de sketch. |
| `scripts/evaluacion.js` | Correctores internos de las evaluaciones. |
| `scripts/entrega.js` | Cifrado RSA-OAEP + AES-GCM y POST a `ntfy.sh`. |

Las capturas `tink-*.png` de `imagenes/` corresponden a las actividades
1.1, 1.2, 1.3, 2.1, 3.1, 3.2, 3.3, 5.1, 5.3, 6.1 y 6.4. El resto usa los
esquemas vectoriales de `diagramas/` (`pwm.svg`, `umbral.svg`, `matriz.svg`,
`dht.svg`, `motor.svg` y `robot.svg`), que muestran la conexión exacta y
mantienen el mismo estilo visual. El crédito visible del sitio es el pie:
`Diseñado por la profesora Alejandra Moreira`.

## Temario

1. Sketch: `setup()`, `loop()`, tipos, `pinMode`, `delay`, Monitor Serie.
2. Digital: LED, botón, `INPUT_PULLUP`, semáforo.
3. Analógico: `analogRead`, `map`, `constrain`, PWM con `analogWrite`.
4. LCD 16x2: `begin`, `setCursor`, `print`, `clear`.
5. Matriz 8x8: coordenadas, puntos, frames y animación con `for`.
6. Sensores: LDR, temperatura, ultrasónido, umbrales y promedio.
7. Robótica: servo, motor con driver, motor DC y máquina de estados.
8. Componentes: teoría y conexión de Arduino Uno, LED, botón, potenciómetro, LDR, LCD, matriz MAX7219, DHT11, HC-SR04, servo y L293D.

La página `tinkercad.html` recorre las 19 actividades en orden. Cada una incluye materiales, conexión pin a pin, sketch completo, resultado esperado y fallas típicas. La matriz 8x8 y el DHT11 se explican con su conexión real y su alternativa en Tinkercad (74HC595 y TMP36).

## Simulación

La simulación se hace en **Tinkercad Circuits** para las actividades
compatibles. La matriz 8x8 con MAX7219 no está disponible: se trabaja con
hardware real o con la alternativa de 8 LEDs y 74HC595. El DHT11 se reemplaza
por un TMP36 en A2; el DHT11 real se usa en hardware. Los esquemas y los dos
programas se muestran en `tinkercad.html`.

## IDs de envío

| ID | Origen | Corrección visible |
| --- | --- | --- |
| `arduino-portada` | `index.html` | Solo del cuestionario, antes de enviar |
| `arduino-general` | `evaluacion.html#general` | No |
| `arduino-practica` | `evaluacion.html#practica` | No |

Claves de bloqueo en `localStorage`: `<id>-enviada-v1`. Después de enviar, la
página queda bloqueada.

Los tres IDs están registrados en `inform/scripts/guardar.js` dentro de
`ORDEN_EXAMENES` y en el README de `inform`.

## Publicación

El repo se publica con GitHub Pages desde la rama principal. La URL prevista es:

- `https://miusuariohoy.github.io/arduino/`
- `https://miusuariohoy.github.io/arduino/guia/`
- `https://miusuariohoy.github.io/arduino/evaluacion.html`
- `https://miusuariohoy.github.io/arduino/tinkercad.html`

El canal de entrega, la clave pública y la materia están en
`scripts/entrega.js`. La clave privada sigue solamente en `inform/claves/`.

## Crédito

Diseñado por la profesora Alejandra Moreira
