# modal_para_jscpp

Intérprete de C++ en el navegador basado en **JSCPP 2.0.6** (`JSCPP.es5.js` local, con referencia al paquete desde <a href="https://cdn.jsdelivr.net/npm/JSCPP@2.0.6/dist/JSCPP.es5.js" target="_blank" rel="noopener noreferrer">https://cdn.jsdelivr.net/npm/JSCPP@2.0.6/dist/JSCPP.es5.js</a>) que detecta entradas (`cin` / `cin.getline`) y solicita los valores al usuario mediante un modal HTML personalizado (`#stdin-modal`), mostrando el texto previo impreso con `cout` antes de cada entrada, resolviendo límites aleatorios en bucles y mostrando la salida estándar (`stdout` / `stderr`).

## Características

- Ejecución de código C++ directamente en el navegador usando una copia local de `JSCPP.es5.js` (sin depender de CDN en tiempo de ejecución).
- Resolución dinámica de la cantidad de iteraciones a partir de variables con expresiones aleatorias (como `rand() % N + M`) en bucles `for` y declaración de arreglos con la variable aleatoria.
- Detección automática de puntos de entrada `cin` / `cin.getline` y extracción del mensaje `cout` previo (evaluando expresiones como `(i + 1)`) para mostrarlo en el modal HTML con soporte para `Enter` y `Escape`.
- Desenrollado e inyección de entradas en el código C++ antes de ejecutarlo en JSCPP para conservar cada respuesta por iteración y mostrar la salida (`stdout` / `stderr`).
- Interfaz oscura con editor de código a la izquierda y panel de salida a la derecha.

## Estructura del proyecto

```text
modal_para_jscpp/
├── interprete_cpp.html
├── JSCPP.es5.js
└── README.md
