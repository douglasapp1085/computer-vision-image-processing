# Computer Vision and Image Processing

**Proyecto académico desarrollado en la Universidad CESMAG, como parte del programa de Ingeniería de Sistemas (2020), Pasto, Colombia.**

## Descripción

Colección de ejercicios independientes en Python orientados a la visión artificial clásica, el procesamiento digital de imágenes (PDI) y los fundamentos de programación. Utiliza OpenCV, NumPy, Matplotlib y SciPy para explorar técnicas de análisis, filtrado, segmentación y extracción de características de imágenes.

## Funcionalidades y técnicas estudiadas

- Conversión de imágenes BGR a HSV y escala de grises.
- Estadísticas de píxeles e histogramas.
- Umbralización de Otsu y máscaras binarias.
- Filtros de promedio y gaussianos.
- Detección de bordes mediante Canny y cálculo de gradientes con Sobel.
- Componentes conectados, contornos y relleno de huecos.
- Cálculo de área, perímetro, envolvente convexa y rectángulos delimitadores.
- Segmentación de objetos y operaciones entre imágenes.
- Ejercicios de aritmética, funciones, ciclos, números aleatorios y carrera de dados.

## Tecnologías

| Tecnología | Propósito |
|---|---|
| Python 3 | Lenguaje de programación |
| OpenCV | Procesamiento de imágenes |
| NumPy | Operaciones matriciales y estadísticas |
| Matplotlib | Histogramas |
| SciPy | Relleno de huecos en máscaras |
| random / os | Ejercicios de programación |

## Estructura del repositorio

| Archivo o grupo | Descripción |
|---|---|
| `imgSegm1.py` | Segmentación, contornos y características geométricas |
| `filter_Kernel.py` | Filtros espaciales y gaussianos |
| `vector_gradiente_discreto.py` | Gradientes y magnitud mediante Sobel |
| `examGrader.py` | Procesamiento de una imagen de examen mediante bordes y contornos; no implementa calificación automática |
| `arvis_cancer_piel.py` | Ejercicio de análisis de imágenes de piel; no realiza diagnóstico médico |
| `parcial2.py`, `corte2.py`, `respuestaTallerPDI.py` | Talleres y evaluaciones de procesamiento de imágenes |
| `basic_cal1.py`, `basic_cal2.py`, `basic_cal3.py` | Ejercicios de operaciones aritméticas |
| `CarreraFinal.py`, `reto.py`, `challenge1.py`, `random1.py` | Ejercicios de números aleatorios y juegos |
| `myAge.py`, `examen final.py` | Ejercicios de lógica básica |
| `image/` | 12 imágenes de ejemplo |

El repositorio contiene 17 scripts de Python que se ejecutan de manera independiente.

## Instalación y ejecución

1. Descargar o clonar el repositorio.
2. Abrir una terminal en la carpeta raíz del proyecto.
3. Crear un entorno virtual (opcional).
4. Instalar las dependencias:

```bash
python -m pip install opencv-python numpy matplotlib scipy
```

5. Ejecutar un ejercicio, por ejemplo:

```bash
python basic_cal3.py
python CarreraFinal.py
```

Los ejercicios gráficos requieren un entorno de escritorio compatible con las ventanas de OpenCV. Las versiones originales de las dependencias no están especificadas. Algunos scripts requieren corregir las rutas de imágenes y adaptar llamadas a las bibliotecas antes de ejecutarlos.

## Contexto académico

- **Tipo de proyecto:** Académico.
- **Universidad:** Universidad CESMAG.
- **Programa:** Ingeniería de Sistemas.
- **Año:** 2020.
- **Área:** Visión artificial y procesamiento digital de imágenes.

## Estado y mejoras futuras

Código académico histórico, con ejercicios completos y otros experimentales o pendientes de corrección. No constituye una aplicación integrada ni un sistema de diagnóstico médico o de calificación automática. No utiliza modelos entrenados de aprendizaje automático.

- Unificar las rutas de imágenes con la carpeta `image/`.
- Corregir la sintaxis de `myAge.py` y revisar los bucles de `examen final.py`.
- Revisar la umbralización, los tipos de datos y las llamadas a componentes conectados.
- Adaptar las dependencias a versiones actuales y añadir pruebas.
- Revisar la autoría y los permisos de redistribución de los ejemplos e imágenes.

Se conserva el código original como evidencia del aprendizaje universitario. El análisis se realizó mediante lectura del código y comprobación estática de sintaxis, sin ejecutar los algoritmos.
