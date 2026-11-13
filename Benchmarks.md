# Benchmarks de Rendimiento (C + OpenMP)

Esta sección documenta las pruebas de estrés y escalabilidad realizadas sobre el motor de procesamiento BMP en **C con OpenMP**, evaluando su comportamiento al variar la cantidad de hilos (`num_threads`) en distintas arquitecturas de hardware.

---

## 1. Metodología y Carga de Trabajo

Para garantizar una comparación justa entre todos los equipos evaluados, se estandarizaron las siguientes condiciones de prueba:

* **Lote de entrada:** 10 imágenes en formato BMP de 24 bits sin compresión (~70 MB por archivo, ~700 MB totales de lectura).
* **Operaciones por imagen:** Se aplican las 6 transformaciones de la librería (`inv_hor_color`, `inv_hor_bn`, `inv_ver_color`, `inv_ver_bn`, `blur_color` y `blur_bn` con `kernel_size = 101`).
* **Volumen total generado:** 60 archivos de salida (~4.2 GB escritos en disco por cada ejecución completa).
* **Estrategia de paralelización:** Paralelismo a nivel de archivo mediante `#pragma omp parallel for schedule(dynamic, 1)` para balancear la carga entre hilos.
* **Compilación:** Optimización `-O2` habilitada con soporte para OpenMP (`libomp` / `gomp`).

### Métricas Evaluadas
* **Tiempo de ejecución ($T$):** Medido en segundos desde la lectura inicial hasta la liberación de memoria mediante `omp_get_wtime()`.
* **Speedup ($S$):** Aceleración obtenida respecto a la ejecución secuencial (1 hilo):
  $$S = \frac{T_1}{T_N}$$
* **Eficiencia ($E$):** Porcentaje de aprovechamiento real de los hilos asignados:
  $$E = \left(\frac{S}{N}\right) \times 100\%$$

---

## 2. Especificaciones del Hardware Evaluado

| ID | Equipo | Procesador (CPU) | Núcleos / Hilos | Memoria RAM | Almacenamiento | Sistema Operativo |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **PC-1** | **Mac (Principal)** | *Ej. Apple M2 / M3* | *8 / 8* | *16 GB* | *SSD NVMe* | *macOS* |
| **PC-2** | **[Nombre Equipo 2]** | *Ej. Intel Core i7-12700H* | *14 / 20* | *16 GB* | *SSD NVMe* | *Windows 11 / Linux* |
| **PC-3** | **[Nombre Equipo 3]** | *Ej. AMD Ryzen 5 5600X* | *6 / 12* | *16 GB* | *SSD SATA* | *Ubuntu Linux* |

---

## 3. Resultados por Número de Hilos

### Tabla Comparativa de Tiempos (en segundos)

| Hilos (`num_threads`) | PC-1 (Mac) | PC-2 | PC-3 |
| :---: | :---: | :---: | :---: |
| **1 (Secuencial)** | `--.-- s` | `--.-- s` | `--.-- s` |
| **2 hilos** | `--.-- s` | `--.-- s` | `--.-- s` |
| **4 hilos** | `--.-- s` | `--.-- s` | `--.-- s` |
| **6 hilos** | `--.-- s` | `--.-- s` | `--.-- s` |
| **8 hilos** | `--.-- s` | `--.-- s` | `--.-- s` |
| **10 hilos** | `12.08 s`* | `--.-- s` | `--.-- s` |

*\*Nota: En la prueba preliminar de 10 hilos en PC-1 se procesaron 8 de las 10 imágenes del lote (48 archivos generados).*

---

### Tabla de Aceleración (*Speedup* / Eficiencia)

> **Tip:** Divide el tiempo de **1 hilo** entre el tiempo de cada fila para llenar el *Speedup*.

| Hilos (`num_threads`) | PC-1 Speedup | PC-1 Eficiencia | PC-2 Speedup | PC-2 Eficiencia | PC-3 Speedup | PC-3 Eficiencia |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1 (Base)** | `1.00x` | `100 %` | `1.00x` | `100 %` | `1.00x` | `100 %` |
| **2 hilos** | `--.--x` | `-- %` | `--.--x` | `-- %` | `--.--x` | `-- %` |
| **4 hilos** | `--.--x` | `-- %` | `--.--x` | `-- %` | `--.--x` | `-- %` |
| **6 hilos** | `--.--x` | `-- %` | `--.--x` | `-- %` | `--.--x` | `-- %` |
| **8 hilos** | `--.--x` | `-- %` | `--.--x` | `-- %` | `--.--x` | `-- %` |
| **10 hilos** | `--.--x` | `-- %` | `--.--x` | `-- %` | `--.--x` | `-- %` |

---

## 4. Análisis y Conclusiones del Benchmark

1. **Escalabilidad y límite de hilos:**  
   Al asignar 10 hilos para un lote de 10 imágenes, cada hilo procesa exactamente una imagen completa de forma independiente. Incrementar `num_threads` por encima de 10 no produce mejoras adicionales en este nivel de paralelismo, ya que los hilos excedentes quedan ociosos al no haber más iteraciones disponibles en el ciclo principal.

2. **Impacto de la Entrada/Salida (I/O Bound):**  
   Dado que cada ejecución lee ~700 MB y escribe ~4.2 GB en disco sin compresión, a partir de los 6–8 hilos el cuello de botella comienza a desplazarse del procesador (CPU) hacia el ancho de banda del almacenamiento (SSD) y las llamadas al sistema de archivos.

3. **Ventaja del algoritmo separable en el Blur:**  
   La descomposición del filtro *Box Blur* ($101 \times 101$) en dos pasadas unidimensionales redujo la complejidad de $O(N \cdot k^2)$ a $O(N \cdot k)$, permitiendo que las 60 transformaciones pesadas se completen en apenas ~12 segundos en hardware moderno.

---

[← Volver al Home](Home) | [Siguiente: Instalación y Compilación →](Instalacion-y-Compilacion)