
Proyecto de Machine Learning – Clasificación de Clientes Bancarios
1. Objetivo
El objetivo de este proyecto es desarrollar un modelo de MACHINE LEARNING capaz de predecir si un cliente aceptará un depósito a plazo fijo, utilizando el Dataset "Bank Marketing". Se busca comparar distintos modelos de clasificación y seleccionar el que presente mejor desempeño predictivo.

2. Dataset
Se utilizó el archivo bank-full.csv, el cual contiene información demográfica, financiera y de contacto de clientes bancarios.
La variable objetivo es y, que indica si el cliente suscribió o no el producto ofrecido.

3. Metodología
El proyecto se desarrolló siguiendo las siguientes etapas:
•	Análisis exploratorio de datos (EDA)
•	Limpieza y preparación de datos
•	Codificación de variables categóricas
•	Separación en conjunto de entrenamiento y prueba
•	Entrenamiento de modelos de clasificación
•	Evaluación mediante métricas
•	Optimización de hiperparámetros (Parameter Tuning)

4. Preparación de Datos
Se aplicó One-Hot Encoding a las variables categóricas mediante pd.get_dummies().
Posteriormente se separaron las variables independientes (X) y la variable objetivo (y).
El dataset se dividió en 80% entrenamiento y 20% prueba utilizando train_test_split con estratificación.

5. Modelos Utilizados
Se entrenaron los siguientes modelos:
•	Regresión Logística
•	Árbol de Decisión
•	Random Forest
La selección del modelo final se realizó con base en métricas de desempeño.

6. Evaluación del Modelo
Los modelos fueron evaluados utilizando las siguientes métricas:
•	Accuracy
•	Precision
•	Recall
•	F1-score
El modelo con mejor desempeño general fue Random Forest, obteniendo un accuracy de 0.905 en el conjunto de prueba.
Para la clase positiva (clientes que aceptan el producto), el modelo alcanzó un F1-score de 0.49 y un recall de 0.39.
Posteriormente se realizó optimización de hiperparámetros mediante GridSearchCV para mejorar el desempeño del modelo.

7. Resultados
El modelo final optimizado obtuvo los siguientes resultados:
•	Accuracy: 0.905
•	F1-score: 0.49
•	Recall: 0.39

Los resultados muestran un buen desempeño general del modelo. Sin embargo, debido al desbalance de clases en el dataset, el desempeño en la detección de clientes que aceptan el producto es menor en comparación con la clase negativa.

8. Conclusiones
Se concluye que el modelo Random Forest permite predecir adecuadamente la suscripción de clientes al producto bancario, alcanzando un 90.5% de precisión global.
No obstante, el análisis evidencia que el dataset presenta desbalance de clases, lo que afecta el desempeño en la identificación de la clase positiva.
Este tipo de modelos puede ser utilizado como herramienta de apoyo para optimizar campañas de marketing bancario y mejorar la toma de decisiones estratégicas.
