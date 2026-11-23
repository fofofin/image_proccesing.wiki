

# Aplicación de Escritorio en Python (Interfaz Gráfica)

La interfaz gráfica permite interactuar con el motor de procesamiento paralelo en **C + OpenMP** sin necesidad de utilizar la terminal, facilitando la selección dinámica de lotes de imágenes, filtros y parámetros de concurrencia.

---

## 1. Arquitectura de Integración (`Python` $\leftrightarrow$ `C`)

Para mantener el rendimiento nativo del código en C y evitar el cuello de botella del *Global Interpreter Lock* (GIL) de Python, la aplicación utiliza una arquitectura de librería compartida:

1. **Librería Dinámica (`libtransformaciones.dylib` / `.so`):** El código fuente en C expone la función puente `procesar_lote()`.
2. **Enlace mediante `ctypes`:** Python envía de una sola vez el arreglo de rutas de las imágenes (de 1 a 10), una **máscara de bits** (`mascara_filtros`) con las transformaciones seleccionadas, el tamaño del *kernel* ($k$) y el número de hilos (`num_threads`).
3. **Ejecución Paralela:** C abre la región `#pragma omp parallel for` para procesar las imágenes de manera concurrente, escribe los resultados en disco y devuelve el control a la interfaz junto con el tiempo total de ejecución.

---

## 2. Requisitos y Ejecución

### Dependencias
* **Python 3.x** con soporte para `tkinter` (`brew install python-tk` en macOS).
* **Pillow (`PIL`):** Utilizada para renderizar las vistas previas en formato `.bmp` dentro de la ventana.

```bash
pip3 install pillow
```

### Ejecutar la Aplicación
Una vez compilada la librería compartida en el mismo directorio, se ejecuta:

```bash
python3 interfaz.py
```

---

## 3. Funcionalidades de la Interfaz

| Módulo | Descripción |
| :--- | :--- |
| **Carga por lotes** | Selector de archivos que permite cargar entre **1 y 10 imágenes `.bmp`** simultáneamente. |
| **Selector múltiple de filtros** | Casillas de verificación (*Checkboxes*) combinables mediante máscara de bits para aplicar de 1 hasta las 6 transformaciones en una sola corrida. |
| **Control de hilos en vivo** | Selector numérico (`1` a `10`) para ajustar `num_threads` en OpenMP y comparar tiempos en tiempo real. |
| **Configuración de Kernel** | Ajuste del tamaño del filtro *Box Blur* (valores impares desde `3` hasta `201`). |
| **Visor de resultados** | Lista interactiva de los archivos generados en `salidas_bmp/` con vista previa inmediata al hacer clic. |

---

## 4. Captura de la Interfaz

<img width="1014" height="692" alt="Captura de pantalla 2026-11-22 a la(s) 11 28 19 p m" src="https://github.com/user-attachments/assets/054e5138-2e0f-42e3-8cfe-a6ee1de3fb17" />
---

[← Anterior: Instalación y Compilación](Instalacion-y-Compilacion) | [Volver al Home](Home)