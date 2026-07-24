# Proyecto Final - Detección y Seguimiento del Balón en Partidos de Fútbol
# Preparación del Dataset SoccerNet Tracking a Formato YOLO

Este repositorio contiene un pipeline de procesamiento de datos diseñado para convertir el dataset oficial de **SoccerNet Tracking (2023)** a un **formato YOLO estándar** para tareas de detección y seguimiento de objetos (enfocado específicamente en la detección de la pelota y análisis deportivo por visión artificial).

## 🚀 Descripción General

El pipeline automatiza el flujo completo de preparación:
1. **Configuración del Entorno y Dependencias:** Instalación de los paquetes requeridos (`ultralytics`, `SoccerNet`, `opencv-python`, etc.).
2. **Descarga y Extracción del Dataset:** Descarga programática del dataset de seguimiento de SoccerNet y gestión de extracciones ZIP.
3. **Procesamiento y Normalización:** Conversión de los archivos de anotaciones (`gt.txt`) y metadatos de configuración (`gameinfo.ini`) al formato de cajas delimitadoras compatible con YOLO (`[class_id, x_center, y_center, width, height]` normalizados entre 0.0 y 1.0).
4. **División de Datos:** División automática de secuencias en conjuntos estratificados de **Entrenamiento (80%)**, **Validación (10%)** y **Prueba (10%)** sin fuga de datos.
5. **Generación de Configuración:** Generación del archivo correspondiente `data.yaml` requerido para entrenar modelos YOLO.
6. **Validación Visual:** Inclusión de scripts de verificación para renderizar las cajas delimitadoras e inspeccionar recortes alrededor de objetos pequeños (como la pelota de fútbol).

---

## 📦 Requisitos e Instalación

Ejecute el siguiente comando para instalar las librerías necesarias:

```bash
pip install ultralytics SoccerNet opencv-python scikit-video pycocoevalcap boto3 InquirerPy
```

---

## 📂 Estructura del Proyecto

```text
├── data/
│   ├── soccernet_tracking/       # Archivos descargados sin procesar de SoccerNet
│   └── datasets/
│       └── soccer/               # Estructura del dataset procesado para YOLO
│           ├── images/
│           │   ├── train/
│           │   ├── val/
│           │   └── test/
│           ├── labels/
│           │   ├── train/
│           │   ├── val/
│           │   └── test/
│           └── data.yaml         # Archivo de configuración del dataset YOLO
```

---

## ⚙️ Pipeline de Uso

### 1. Descargar y Extraer Datos
Inicialice el descargador de SoccerNet y extraiga las secuencias de seguimiento:
```python
from SoccerNet.Downloader import SoccerNetDownloader
import os

DATA_DIR = "soccernet_tracking"
myDownloader = SoccerNetDownloader(LocalDirectory=DATA_DIR)
myDownloader.downloadDataTask(task="tracking-2023", split=["train", "test"])
```

### 2. Convertir y Dividir al Formato YOLO
El script de conversión analiza `gameinfo.ini` para mapear los IDs de seguimiento (filtrando la clase de la pelota, `class: 0`), lee las cajas delimitadoras de verdad terreno (ground-truth), normaliza las coordenadas y las estructura en los conjuntos de entrenamiento YOLO:
- **Train (Entrenamiento):** 80% de las secuencias
- **Val (Validación):** 10% de las secuencias
- **Test (Prueba):** 10% de las secuencias

### 3. Configuración YOLO (`data.yaml`)
El archivo `data.yaml` generado configura las rutas y los nombres de las clases para el entrenamiento con Ultralytics YOLO:

```yaml
path: /path/to/data/datasets/soccer
train: images/train
val: images/val
test: images/test

names:
  0: ball
```

---

## 🔍 Verificación Visual

Puede validar las anotaciones generadas superponiendo las cajas delimitadoras en los fotogramas extraídos:

```python
import cv2
import matplotlib.pyplot as plt

# Cargar imagen de muestra y etiqueta para verificar la alineación
# Las cajas delimitadoras se desnormalizan automáticamente y se visualizan
```

---

## 🛠️ Stack Tecnológico

- **Python 3.x**
- **Ultralytics YOLO**
- **SoccerNet API**
- **OpenCV & Pandas**
