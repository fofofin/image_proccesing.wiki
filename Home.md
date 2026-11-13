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
| `inv_hor_color` / `inv_hor_bn` | Reflexión horizontal (espejo) a color y en escala de grises. | $O(N)$ |
| `inv_ver_color` / `inv_ver_bn` | Reflexión vertical a color y en escala de grises. | $O(N)$ |
| `blur_color` / `blur_bn` | Desenfoque de caja (*Box Blur*) implementado en dos pasadas (horizontal + vertical) con kernel configurable. | $O(N \cdot k)$ |

> **Nota técnica:** La conversión a blanco y negro utiliza la fórmula estándar de luminancia perceptual:  
> $$Y = 0.21R + 0.72G + 0.07B$$

---

## Índice de la Wiki

* **[Home](Home)** — Visión general y arquitectura del proyecto.
* **[Instalación y Compilación](Instalacion-y-Compilacion)** — Guía de compilación con `clang` / `gcc` y `libomp` en macOS, Linux y Windows.
* **[Benchmarks de Rendimiento](Benchmarks)** — Comparativa de tiempos de ejecución, *Speedup* y escalabilidad entre distintas computadoras y número de hilos.
* **[Aplicación en Python](App-Python)** — Documentación de uso de la interfaz gráfica *(próximamente)*.

---

## Equipo de Desarrollo

* **[Tu Nombre]** — Desarrollo del motor en C, paralelización con OpenMP y pruebas de rendimiento.
* **[Nombre de compañero(a) si aplica]** — *[Rol]*

**Materia:** [Nombre de tu materia, ej. Programación Paralela / Sistemas Operativos]  
**Repositorio:** `[URL de tu repositorio en GitHub/GitLab]`
