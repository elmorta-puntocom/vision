# VISION: detección de somnolencia al volante

Prototipo que detecta ojos cerrados y cabeceo con una cámara, activa una alarma física (ESP32 con buzzer y motor vibrador) y registra cada evento en una plataforma web privada.

*Driver drowsiness detection prototype: Python, MediaPipe, TensorFlow, Flask and ESP32.*

## Tecnologías

- **Visión e IA:** Python, OpenCV, MediaPipe, TensorFlow/Keras, scikit-learn
- **Web:** Flask (MVC), SQLAlchemy, MySQL con respaldo en SQLite, Mercado Pago (compra simulada)
- **Hardware:** ESP32 (Arduino IDE, WiFiManager), conexión por USB con respaldo por WiFi

## Estructura

- `app/`: aplicación web (modelos, controladores, vistas)
- `deteccion_tiempo_real.py`: detección y entrenamiento del modelo
- `model/`: datos numéricos de entrenamiento y cálculo de métricas faciales
- `esp32_alerta_wifi/`: firmware del dispositivo
- `scripts/`: alta de dispositivos

## Cómo ejecutarlo

Requiere Python 3.11.9 (obligatorio) y MySQL o MariaDB. Antes de arrancar, creá la base: `CREATE DATABASE vision_db;` (las tablas se crean solas).

1. `python -m venv .venv` y activá el entorno.
2. `pip install -r Dependencias.txt --find-links=wheels`. MediaPipe 0.10.9 ya no está en PyPI: poné su archivo `.whl` en una carpeta `wheels`. Opcional: `pyserial` habilita la conexión por USB y `zeroconf` el descubrimiento automático en la red.
3. Copiá `.env.example` como `.env` y completalo.
4. `python run.py` y abrí `http://localhost:5050`.
5. Descargá `config.json` desde "Mis dispositivos" y dejalo en la raíz del proyecto.
6. `python deteccion_tiempo_real.py`

Para el ESP32: instalá la librería WiFiManager, ejecutá `python scripts/create_device.py`, copiá `config_dispositivo.example.h` como `config_dispositivo.h` y completá los datos.

## Autores

Dylan Kiyama y Juan Cruz Menzio. Proyecto final de Técnico en Informática, Instituto Técnico Río Tercero, 2026.

## Créditos

La recolección de datos (`model/data_collection.py`) parte de [Drowzee](https://github.com/timtulang/Drowzee), de timtulang, y fue adaptada para este proyecto.

Es un prototipo educativo: no reemplaza el descanso ni es un dispositivo de seguridad certificado.
