# Plataforma Inteligente Híbrida de Triaje Clínico

Proyecto Integrador Final — Unidad 4: Aprendizaje Automático y Profundo + Sistemas Basados en Conocimiento.

## Estructura del Repositorio
* `reglas_experto.json`: Base de conocimiento externa con 8 reglas clínicas IF-THEN y niveles de confianza [0.0, 1.0].
* `dataset_clean.csv`: Dataset clínico tabulado (300 registros y 7 variables predictoras).
* `Triaje_Clinico_Hibrido.ipynb`: Notebook reproducible con los 4 módulos integrados (Experto, Supervisado, No Supervisado/RL y CNN).
* `requirements.txt`: Dependencias de Python necesarias.

## Ejecución
1. Instalar librerías: `pip install -r requirements.txt`
2. Abrir `Triaje_Clinico_Hibrido.ipynb` en Google Colab (con GPU T4 recomendada para el Módulo 4) y ejecutar todas las celdas en orden.
