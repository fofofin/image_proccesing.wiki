# Instalación y Compilación

Esta guía detalla los requisitos y comandos necesarios para compilar el motor de procesamiento paralelo (`C` + `OpenMP`) en diferentes sistemas operativos, tanto como binario ejecutable como librería dinámica compartida.

---

## Requisitos Previos

* Compilador de C con soporte para **OpenMP** (`clang` + `libomp` en macOS, o `gcc` en Linux/Windows).
* Archivos fuente del proyecto en el mismo directorio:
  * `main.c` (para consola) o `interfaz.py` (para GUI)
  * `transformaciones.c`
  * `transformaciones.h`
* Lote de imágenes de entrada en formato `.bmp` (24 bits sin compresión).

---

## 1. macOS (Apple Silicon / Intel)

El compilador por defecto de macOS (`Apple Clang`) no incluye el entorno de ejecución de OpenMP, por lo que debe instalarse mediante **Homebrew**:

### Instalar `libomp` y dependencia de Python
```bash
brew install libomp python-tk
```

### Compilar Ejecutable de Consola
```bash
clang -O2 -Xpreprocessor -fopenmp \
  -I"$(brew --prefix libomp)/include" \
  -L"$(brew --prefix libomp)/lib" \
  -lomp main.c transformaciones.c -o procesador_bmp
```

### Compilar Librería Compartida (`.dylib`) para Python
```bash
clang -O2 -shared -fPIC -Xpreprocessor -fopenmp \
  -I"$(brew --prefix libomp)/include" \
  -L"$(brew --prefix libomp)/lib" \
  -lomp transformaciones.c -o libtransformaciones.dylib
```

---

## 2. Linux (Ubuntu / Debian / Fedora)

En distribuciones Linux, `gcc` incluye soporte nativo para OpenMP mediante `libgomp`.

### Instalar Herramientas
```bash
sudo apt update && sudo apt install build-essential python3-tk
```

### Compilar Librería Compartida (`.so`) para Python
```bash
gcc -O2 -shared -fPIC -fopenmp transformaciones.c -o libtransformaciones.so
```

---

## 3. Windows (MinGW-w64 / MSYS2)

Utilizando el entorno **MSYS2 (MinGW64)** con `gcc`:

### Compilar Librería Compartida (`.dll`)
```bash
gcc -O2 -shared -fPIC -fopenmp transformaciones.c -o libtransformaciones.dll
```

---

## Banderas de Compilación Explicadas

| Bandera | Función |
| :--- | :--- |
| `-O2` | Activa optimizaciones de velocidad del compilador (vectorización y desenrollado de bucles), reduciendo drásticamente el tiempo del filtro *Box Blur*. |
| `-fopenmp` | Habilita las directivas `#pragma omp` y enlaza la librería de hilos paralelos. |
| `-shared -fPIC` | Genera código independiente de posición para construir una librería dinámica (`.dylib` / `.so` / `.dll`). |

---

[← Anterior: Benchmarks](Benchmarks) | [Volver al Home](Home)