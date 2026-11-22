# Procesador Paralelo de Imágenes BMP

Bienvenido a la documentación oficial del proyecto. Este sistema está diseñado para aplicar transformaciones y filtros de procesamiento digital sobre imágenes en formato **BMP** de alta resolución, aprovechando el cómputo paralelo multinúcleo mediante **C y OpenMP**, junto con una interfaz interactiva en **Python**.

---

## Arquitectura del Proyecto

El desarrollo se divide en dos componentes principales que trabajan en conjunto:

1. **Motor de Procesamiento (`C` + `OpenMP`):**
   * Manipulación binaria directa de cabeceras BMP (54 bytes) y arreglos de píxeles en formato BGR sin depender de librerías gráficas externas.
   * Implementación de filtros geométricos, conversión perceptual a escala de grises y desenfoque separable ($O(N \cdot k)$).
   * Paralelismo de tareas y datos con **OpenMP** para procesar lotes de imágenes de gran tamaño (~70 MB por archivo) de forma concurrente.

2. **Aplicación de Usuario (`Python`):** *(En desarrollo)*
   * Interfaz gráfica/interactiva para cargar imágenes desde el equipo local.
   * Selector de transformaciones y parámetros (como el radio del kernel de desenfoque) conectados al motor de procesamiento.

---

## Transformaciones Soportadas

| Función | Descripción | Complejidad |
| :--- | :--- | :---: |
| [`inv_hor_color`](#inv_hor_color) / [`inv_hor_bn`](#inv_hor_bn) | Reflexión horizontal (espejo) a color y en escala de grises. | $O(N)$ |
| [`inv_ver_color`](#inv_ver_color) / [`inv_ver_bn`](#inv_ver_bn) | Reflexión vertical a color y en escala de grises. | $O(N)$ |
| [`blur_color`](#blur_color) / [`blur_bn`](#blur_bn) | Desenfoque de caja (*Box Blur*) implementado en dos pasadas (horizontal + vertical) con kernel configurable. | $O(N \cdot k)$ |
| [`border_dx`](#border_dx) / [`border_dy`](#border_dy) | Detección de bordes mediante cambios de intensidad en los ejes X y Y, respectivamente. | $O(N)$ |

> **Nota técnica:** La conversión a blanco y negro utiliza la fórmula de luminancia perceptual:
> $$Y = 0.21R + 0.72G + 0.07B$$

---

## inv_hor_color

Esta función realiza la inversión horizontal de la imagen, es decir, cambia la posición de los píxeles de izquierda a derecha. Para ello, utilizamos dos ciclos for que recorren las filas y columnas de la imagen. La operación más importante es ancho - 1 - k, que nos permite obtener la posición contraria de cada columna. De esta manera, el primer píxel de una fila pasa a ocupar la última posición y viceversa. Como queremos conservar la imagen a color, copiamos los tres canales de cada píxel (BGR) sin modificar sus valores. Finalmente, los píxeles se escriben en un nuevo archivo BMP.

## inv_hor_bn

Esta función opera de manera muy similar a inv_hor_color, ya que realiza una inversión horizontal de la imagen. La principal diferencia es que también convierte los píxeles a escala de grises. Para ello, recorremos las filas y columnas, obteniendo la posición contraria de cada píxel mediante ancho - 1 - k. Posteriormente, leemos sus tres canales de color y aplicamos la operación 0.21R + 0.72G + 0.07B, que permite obtener un único valor de intensidad de gris. Finalmente, ese mismo valor se escribe en los tres canales del píxel, generando una imagen invertida horizontalmente y en escala de grises.

## inv_ver_color

Esta función es bastante similar a inv_hor_color, ya que también realiza una inversión de la imagen. Sin embargo, en este caso buscamos invertirla de arriba hacia abajo. Para ello, utilizamos dos ciclos for, pero la principal diferencia se encuentra en cómo recorremos las filas. Comenzamos desde alto - 1 y vamos disminuyendo su valor hasta llegar a cero. De esta manera, la última fila de la imagen original pasa a ser la primera en el archivo de salida. Los valores de los tres canales de color se conservan, por lo que obtenemos una imagen invertida verticalmente sin modificar sus colores originales.

## inv_ver_bn

Aplicamos la misma lógica que utilizamos en inv_ver_color, pero agregamos la conversión a escala de grises. Primero, recorremos la imagen comenzando desde la última fila hasta llegar a la primera, permitiendo invertir su posición vertical. Posteriormente, obtenemos los tres canales de color de cada píxel y utilizamos la operación 0.21R + 0.72G + 0.07B para calcular su intensidad de gris. Este valor se guarda en los tres canales del píxel, de manera que todos tengan la misma intensidad. Como resultado, obtenemos una imagen invertida verticalmente y en escala de grises.

## blur_color

Para esta función, utilizamos el concepto de kernel para generar un efecto de desenfoque. A diferencia de la actividad anterior, donde trabajamos con una matriz fija de 3×3, ahora podemos definir el tamaño del kernel mediante el parámetro kernel_size. El procedimiento se divide en dos etapas: primero realizamos un desenfoque horizontal, calculando el promedio de los píxeles vecinos de cada fila, y posteriormente aplicamos un desenfoque vertical sobre el resultado anterior. En ambos casos, todos los píxeles considerados tienen la misma importancia dentro del promedio. También verificamos que las posiciones de los vecinos se encuentren dentro de los límites de la imagen. Al finalizar, se genera una nueva imagen desenfocada que conserva sus colores originales.

## blur_bn

Esta función utiliza el mismo procedimiento de desenfoque que blur_color, pero el resultado se convierte a escala de grises. Primero, aplicamos un promedio horizontal utilizando los píxeles vecinos definidos por el tamaño del kernel. Posteriormente, realizamos un segundo promedio en sentido vertical, obteniendo así el efecto de desenfoque. Una vez calculados los valores de los tres canales de color, utilizamos la operación 0.21R + 0.72G + 0.07B para obtener la intensidad de gris correspondiente. Finalmente, este valor se guarda en los tres canales del píxel, generando una imagen desenfocada en escala de grises.

## border_dx

Esta función permite detectar los bordes verticales de una imagen utilizando el operador Sobel en la dirección X. Para ello, empleamos un kernel de 3×3 que compara los valores de intensidad de los píxeles ubicados a la izquierda y derecha de cada posición. Primero, convertimos los valores RGB de los píxeles vecinos a escala de grises utilizando la operación 0.21R + 0.72G + 0.07B. Posteriormente, multiplicamos estos valores por los elementos correspondientes del kernel Gx y sumamos los resultados. Calculamos el valor absoluto de esta suma para obtener la magnitud del cambio de intensidad. Finalmente, limitamos el resultado a un máximo de 255 y lo guardamos en los tres canales del píxel. Los bordes exteriores se colocan en negro para evitar acceder a posiciones fuera de la imagen.

## border_dy

Esta función funciona de manera muy similar a border_dx, pero ahora buscamos detectar los bordes horizontales de la imagen. Para ello, utilizamos el operador Sobel en la dirección Y, representado mediante un kernel de 3×3 que permite identificar los cambios de intensidad entre los píxeles superiores e inferiores. Primero, convertimos los píxeles vecinos a escala de grises y multiplicamos sus intensidades por los valores correspondientes del kernel Gy. Posteriormente, sumamos los resultados y calculamos su valor absoluto para obtener la magnitud del cambio. Al igual que en la función anterior, limitamos el resultado a 255, lo guardamos en los tres canales del píxel y colocamos los bordes exteriores de la imagen en negro.

---

## Índice de la Wiki

* **[Home](Home)** — Visión general y arquitectura del proyecto.
* **[Instalación y Compilación](Instalacion-y-Compilacion)** — Guía de compilación con `clang` / `gcc` y `libomp` en macOS, Linux y Windows.
* **[Benchmarks de Rendimiento](Benchmarks)** — Comparativa de tiempos de ejecución, *Speedup* y escalabilidad entre distintas computadoras y número de hilos.
* **[Aplicación en Python](App-Python)** — Documentación de uso de la interfaz gráfica *(próximamente)*.

---

## Equipo de Desarrollo

* **[Juliana López Carbonell - A01739515]** — Desarrollo de la APP en python.
* **[Santiago Alejandro Muradáz Ramírez - A01739610]** — Desarrollo del benchmark e implementación de paralización con OpenMP
* **[Adolfo Rodríguez Rodriguez - A01739189]** — Desarrollo de la librería de transformaciones.

**Materia:** [Implementación de Sistemas Embebidos Avanzados]  
**Repositorio:** `https://github.com/fofofin/image_proccesing`
