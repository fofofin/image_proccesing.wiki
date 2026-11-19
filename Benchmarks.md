# Benchmarks de Rendimiento (C + OpenMP)

En esta sección se documentan las pruebas de estrés y escalabilidad realizadas sobre el motor de procesamiento BMP en **C con OpenMP**, evaluando su comportamiento al variar la cantidad de hilos (`num_threads`) en distintas arquitecturas de hardware.

---

## 1. Metodología y Carga de Trabajo

Para garantizar una comparación justa entre todos los equipos evaluados, se estandarizaron las siguientes condiciones de prueba:

* **Lote de entrada:** 10 imágenes en formato BMP de 24 bits sin compresión (~70 MB por archivo, ~700 MB totales de lectura).
* **Operaciones por imagen:** Se aplican 8 transformaciones de la librería (`inv_hor_color`, `inv_hor_bn`, `inv_ver_color`, `inv_ver_bn`, `blur_color`, `blur_bn`, `bordes_dx`, `bordes_dy`).
* **Volumen total generado:** 40 archivos de salida (~2.8 GB escritos en disco por cada ejecución completa).
* **Estrategia de paralelización:** Paralelismo a nivel de archivo mediante `#pragma omp parallel`.
* **Compilación:** Optimización `-O2` habilitada con soporte para OpenMP (`libomp` / `gomp`).

### Métricas Evaluadas
* **Tiempo de ejecución ($T$):** Medido en segundos desde la lectura inicial hasta la liberación de memoria mediante `omp_get_wtime()`.
* **Speedup ($S$):** Aceleración obtenida respecto a la ejecución secuencial (1 hilo):
  $$S = \frac{T_1}{T_N}$$
* **Eficiencia ($E$):** Porcentaje de aprovechamiento real de los hilos asignados:
  $$E = \left(\frac{S}{N}\right) \times 100\%$$

---

## 2. Especificaciones del Hardware Evaluado

| ID | Equipo | Procesador (CPU) | Núcleos | Memoria RAM | Almacenamiento | Sistema Operativo |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **PC-1** | **MacBook Air M5** | *M5* | *10* | *16 GB* | *SSD NVMe* | *macOS* |
| **PC-2** | **HP** | *AMD Ryzen 7* | *8* | *16 GB* | *SSD NVMe* | *Windows 11* |
| **PC-3** | **[DELL]** | *AMD A9-9425 RADEON R5* | *5* | *8 GB* | *SSD SATA* | *Windows 10* |

---

## 3. Resultados por Número de Hilos

![Gráfica de rendimiento](imagenes/bench.png)

### Tabla Comparativa de Tiempos (en segundos)

| Hilos (`num_threads`) | PC-1 Speedup | PC-1 Eficiencia | PC-2 Speedup | PC-2 Eficiencia | PC-3 Speedup | PC-3 Eficiencia |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 (Base) | 1.00x | 100% | 1.00x | 100% | 1.00x | 100% |
| 2 hilos | 1.82x | 91% | 1.91x | 95% | 1.80x | 90% |
| 4 hilos | 1.99x | 50% | 2.49x | 62% | 1.26x | 31% |
| 6 hilos | 2.14x | 36% | 2.71x | 45% | 1.74x | 29% |
| 8 hilos | 2.44x | 31% | 3.47x | 43% | 1.65x | 21% |
| 10 hilos | 2.57x | 26% | 3.64x | 36% | 1.85x | 18% |

---

### Tabla de Aceleración (*Speedup* / Eficiencia)


| Hilos (`num_threads`) | PC-1 Speedup | PC-1 Eficiencia | PC-2 Speedup | PC-2 Eficiencia | PC-3 Speedup | PC-3 Eficiencia |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1 (Base)** | `1.00x` | `100 %` | `1.00x` | `100 %` | `1.00x` | `100 %` |
| **2 hilos** | `1.81x` | `90 %` | `1.9x` | `95 %` | `1.8x` | `90 %` |
| **4 hilos** | `1.98x` | `50 %` | `2.49x` | `62 %` | `1.25x` | `31 %` |
| **6 hilos** | `2.14x` | `35 %` | `2.71x` | `45 %` | `1.74x` | `29 %` |
| **8 hilos** | `2.44x` | `30 %` | `3.47x` | `43 %` | `1.64x` | `20 %` |
| **10 hilos** | `2.56x` | `26 %` | `3.64x` | `36 %` | `1.84x` | `18 %` |

---

## 4. Análisis y Conclusiones del Benchmark

1. **Escalabilidad y límite de hilos:**  
   Al asignar 10 hilos para un lote de 10 imágenes, cada hilo procesa exactamente una imagen completa de forma independiente. Incrementar `num_threads` por encima de 10 no produce mejoras adicionales en este nivel de paralelismo, ya que los hilos excedentes quedan ociosos al no haber más iteraciones disponibles en el ciclo principal.

2. **Impacto de la Entrada/Salida (I/O Bound):**  
   Dado que cada ejecución lee ~700 MB y escribe ~4.2 GB en disco sin compresión, a partir de los 6–8 hilos el cuello de botella comienza a desplazarse del procesador (CPU) hacia el ancho de banda del almacenamiento (SSD) y las llamadas al sistema de archivos.


---

## 5. Main.

```c
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>
#include "transformaciones.h"

int main() {
    const char* entradas[10] = {
        "imagen1.bmp", "imagen2.bmp", "imagen3.bmp", "imagen4.bmp", "imagen5.bmp",
        "imagen6.bmp", "imagen7.bmp", "imagen8.bmp", "imagen9.bmp", "imagen10.bmp"
    };

    double inicio = omp_get_wtime();

    #pragma omp parallel for num_threads(6)
    for (int i = 0; i < 10; i++) {
        long ancho, alto;
        unsigned char encabezado[54];
        char salida[100];

        unsigned char* pixeles = leer_imagen((char*)entradas[i], &ancho, &alto, encabezado);

        if (pixeles != NULL) {
            sprintf(salida, "hor_color_%d.bmp", i + 1);
            inv_hor_color(salida, pixeles, ancho, alto, encabezado);

            sprintf(salida, "hor_bn_%d.bmp", i + 1);
            inv_hor_bn(salida, pixeles, ancho, alto, encabezado);

            sprintf(salida, "ver_color_%d.bmp", i + 1);
            inv_ver_color(salida, pixeles, ancho, alto, encabezado);

            sprintf(salida, "ver_bn_%d.bmp", i + 1);
            inv_ver_bn(salida, pixeles, ancho, alto, encabezado);

            sprintf(salida, "border_dx_%d.bmp", i + 1);
            border_dx(salida, pixeles, ancho, alto, encabezado);

            sprintf(salida, "blur_color_%d.bmp", i + 1);
            blur_color(salida, pixeles, ancho, alto, encabezado, 9);
            
            sprintf(salida, "blur_bn_%d.bmp", i + 1);
            blur_bn(salida, pixeles, ancho, alto, encabezado, 9);

            sprintf(salida, "border_dy_%d.bmp", i + 1);
            border_dy(salida, pixeles, ancho, alto, encabezado);

            free(pixeles);
            printf("Hilo %d terminó con %s\n", omp_get_thread_num(), entradas[i]);
        }
    }

    double fin = omp_get_wtime();
    printf("Todas las imágenes terminaron en %.4f segundos.\n", fin - inicio);
    return 0;
}