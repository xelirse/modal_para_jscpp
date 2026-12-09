# modal_para_jscpp

Intérprete de C++ en el navegador basado en **JSCPP 2.0.6** (`JSCPP.es5.js` local, con referencia al paquete desde [https://cdn.jsdelivr.net/npm/JSCPP@2.0.6/dist/JSCPP.es5.js](https://cdn.jsdelivr.net/npm/JSCPP@2.0.6/dist/JSCPP.es5.js)) que detecta entradas (`cin` / `cin.getline`) y solicita los valores al usuario mediante un modal HTML personalizado (`#stdin-modal`), mostrando el texto previo impreso con `cout` antes de cada entrada, resolviendo límites aleatorios en bucles y mostrando la salida estándar (`stdout` / `stderr`).

# Repositorio de GitHub del creador de la dependencia

 - https://github.com/felixhao28/JSCPP

## Características

- Ejecución de código C++ directamente en el navegador usando una copia local de `JSCPP.es5.js` (sin depender de CDN en tiempo de ejecución).
- Resolución dinámica de la cantidad de iteraciones a partir de variables con expresiones aleatorias (como `rand() % N + M`) en bucles `for` y declaración de arreglos con la variable aleatoria. El valor aleatorio se fija una sola vez y se reutiliza tanto en los mensajes del modal como en el código inyectado, de modo que ambos coinciden.
- Detección automática de puntos de entrada `cin` / `cin.getline` y extracción del mensaje `cout` previo (evaluando expresiones como `(i + 1)` y variables como el límite del bucle `totalQuestions`) para mostrarlo en el modal HTML con soporte para `Enter` y `Escape`.
- La sustitución de expresiones del bucle se realiza fuera de los literales de cadena, de modo que textos como `" de "` o `" para responder."` permanecen intactos.
- Desenrollado e inyección de entradas en el código C++ antes de ejecutarlo en JSCPP, conservando cada respuesta por iteración y preservando literalmente las líneas `cout` originales del cuerpo del bucle.
- El modal se compone solo de una cabecera fija (`Entrada estándar (stdin)`), el texto del `cout` previo y el campo de entrada; el contexto de iteración (`Entrada 1 de N…`) lo aporta el propio texto reconstruido del `cout`.
- Soporte en el fallback de inyección tanto para `cin.getline(var, n);` como para `cin >> var;` cuando el programa no sigue el patrón de bucle desenrollable.
- Interfaz oscura con editor de código a la izquierda y panel de salida a la derecha.

## Comportamiento de `cin >>` y `cin.getline`

El motor no depende de la variante de lectura usada: el camino principal (`buildUnrolledSource`) **omite la línea del `cin`** y la reemplaza por un `strcpy(answers[k], "…")` con el valor capturado en el modal, así que tanto `cin.getline(answers[i], 50);` como `cin >> answers[i];` funcionan dentro del bucle sin cambios adicionales.

Diferencias a tener en cuenta:

- **`cin >> answers[i];` en un compilador real** corta en el primer espacio en blanco: escribir `hola mundo` guardaría solo `hola` en un `char[]`. En este intérprete, el valor del modal se inyecta con `strcpy`, por lo que se conserva **la cadena completa** tal como se escribió (incluyendo espacios). Es decir, el modal se comporta como una captura de línea completa, aunque el código fuente use `cin >>`.
- **`cin.getline(answers[i], 50);`** en un compilador real lee hasta el salto de línea o hasta `n-1` caracteres. Aquí también se captura la línea completa desde el modal; si el valor supera `49` caracteres se recorta antes del `strcpy` en el camino desenrollado.
- Si el programa **no sigue el patrón de bucle desenrollable** (por ejemplo, sin un `for` con un `cin` interno), se aplica el *fallback* de parcheo directo del código:
  - `cin.getline(var, n);` → `strcpy(var, "valor");` (recortando a `n-1` caracteres si aplica).
  - `cin >> var;` → `strcpy(var, "valor");` (sin recorte por ancho, ya que no hay límite declarado).
- En ambos casos se añade `#include <cstring>` si el código parcheado usa `strcpy` y no lo incluía.

## Estructura del proyecto

```text
modal_para_jscpp/
├── interprete_cpp.html
├── JSCPP.es5.js
└── README.md
