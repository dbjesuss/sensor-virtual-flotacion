# Sensor virtual de calidad en planta de flotación

Piloto de predicción de calidad en línea para un proceso industrial continuo, con una capa de agente construida sobre la API de Claude.

## Problema

En una planta de flotación la calidad del producto (**% de sílice en el concentrado**) se mide en laboratorio y el resultado tarda al menos una hora en llegar a los ingenieros de proceso. Durante esa hora la planta puede estar operando fuera de especificación sin que nadie lo sepa.

## Enfoque

1. **Modelo predictivo** — estima la calidad en tiempo real a partir de variables de proceso, con validación temporal y comparación contra un baseline de persistencia.
2. **Agente** — consume las predicciones y sus atribuciones para generar reportes de turno: qué se está desviando, por qué y qué ajustar.

## Datos

Dataset público *Quality Prediction in a Mining Process* (Kaggle). No se incluye en el repositorio por tamaño; descargar y ubicar en `data/`.

## Instalación

Crear el entorno virtual, activarlo con `.venv\Scripts\activate` e instalar con `pip install -r requirements.txt`.

## Estado

**En desarrollo.**
