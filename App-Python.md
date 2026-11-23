# Aplicación de Escritorio en Python (Interfaz Gráfica)

La interfaz gráfica permite interactuar con el motor de procesamiento paralelo en **C + OpenMP** sin necesidad de utilizar la terminal, facilitando la selección dinámica de lotes de imágenes, filtros y parámetros de concurrencia.

---

## 1. Arquitectura de Integración (`Python` $\leftrightarrow$ `C`)

Para mantener el rendimiento nativo del código en C y evitar el cuello de botella del *Global Interpreter Lock* (GIL) de Python, la aplicación utiliza una arquitectura de librería compartida:

1. **Librería Dinámica (`libtransformaciones.dylib` / `.so`):** El código fuente en C se compila con las banderas `-shared -fPIC` exponiendo la función puente `procesar_lote()`.
2. **Enlace mediante `ctypes`:** Python envía de una sola vez el arreglo de rutas de las imágenes (de 1 a 10), una **máscara de bits** con las transformaciones seleccionadas, el tamaño del *kernel* y el número de hilos (`num_threads`).
3. **Ejecución Paralela:** C abre la región `#pragma omp parallel for` para procesar las imágenes de manera concurrente, escribe los resultados en disco y devuelve el control a la interfaz junto con el tiempo total de ejecución.

---

## 2. Requisitos y Ejecución

### Dependencias
* **Python 3.x** con soporte para `tkinter` (`brew install python-tk` en macOS).
* **Pillow (`PIL`):** Utilizada para renderizar las vistas previas en formato `.bmp` dentro de la ventana.

```bash
pip3 install pillow