# Predicción de Emisiones de CO2 en Vehículos

Este proyecto tiene como objetivo predecir las **emisiones de CO2 (g/km)** de vehículos utilizando un dataset que contiene especificaciones técnicas y datos de consumo de combustible de diferentes modelos de coches. Se aplican **modelos de regresión lineal** para analizar cómo las características del vehículo influyen en las emisiones de CO2.  

## Dataset

Se utiliza el archivo `fuel_consumption_co2.csv`, que contiene las siguientes columnas:

| Columna                                   | Descripción                                                                                                           |
|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| **Model year**                            | Año del modelo del vehículo.                                                                                           |
| **Make**                                  | Marca del fabricante.                                                                                                  |
| **Model**                                 | Modelo del vehículo.                                                                                                   |
| **Vehicle class**                         | Clasificación del vehículo según el volumen interior (coches) o peso bruto (camionetas ligeras).                      |
| **Engine size (L)**                       | Tamaño del motor en litros.                                                                                            |
| **Cylinders**                             | Número de cilindros del motor.                                                                                         |
| **Transmission**                          | Tipo de transmisión y número de marchas.                                                                              |
| **Fuel type**                             | Tipo de combustible utilizado.                                                                                         |
| **Fuel Consumption City (L/100 km)**      | Consumo de combustible en ciudad (litros por 100 km).                                                                 |
| **Fuel Consumption Highway (L/100 km)**   | Consumo de combustible en carretera (litros por 100 km).                                                              |
| **Fuel Consumption Combined (L/100 km)**  | Consumo combinado (55% ciudad + 45% carretera).                                                                       |
| **Fuel Consumption Combined (mpg)**       | Consumo combinado en millas por galón.                                                                                |
| **CO2 emissions (g/km)**                  | Emisiones de CO2 por kilómetro (**variable objetivo**).                                                               |

## Pasos del Proyecto

1. **Análisis Exploratorio de Datos (EDA)**  
   - Histogramas, gráficos de dispersión, boxplots y matrices de correlación para comprender la información.  

2. **Procesamiento de Datos**  
   - Tratamiento de valores faltantes (NaN) y outliers.  
   - Codificación de variables categóricas.  
   - Ingeniería de variables y escalado de datos.  

3. **Modelado de Regresión**  
   - División en conjuntos de entrenamiento y prueba.  
   - Escalado de variables predictoras y objetivo.  
   - Modelos de regresión lineal usando todas las variables y seleccionando solo algunas.  
   - Evaluación mediante **MAE**, **MSE** y **R² score**.  

4. **Agrupación por Tipo de Combustible**  
   - Análisis de patrones según el tipo de combustible.  
   - Entrenamiento de modelos por tipo de combustible y comparación de resultados.  

## Librerías Utilizadas

- `pandas`, `numpy` – Manipulación de datos  
- `matplotlib`, `seaborn` – Visualización  
- `scikit-learn` – Preprocesamiento, entrenamiento de modelos y evaluación  

## Cómo usar el proyecto

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/tu_usuario/CO2_Emissions_Linear_Regression.git
