# sentiment-analysis-reviews
Analisis de sentimientos, proyecto usando Python, SQL y tecnicas basicas de IA

## Descripción del Proyecto

Este proyecto desarrolla un modelo de Machine Learning capaz de clasificar reseñas de películas como positivas o negativas utilizando técnicas de Procesamiento de Lenguaje Natural (NLP).

El dataset contiene 50.000 reseñas etiquetadas provenientes de IMDB.

## metodología

Vectorización del texto mediante TF-IDF

División del dataset en entrenamiento y prueba (80/20)

Entrenamiento con Logistic Regression

Comparación con Multinomial Naive Bayes

Evaluación del modelo utilizando accuracy, precision, recall y F1-score

Análisis de importancia de palabras (interpretabilidad del modelo)

## Resultados

Logistic Regression alcanzó aproximadamente 89% de accuracy

Naive Bayes alcanzó aproximadamente 85% de accuracy

Se seleccionó Logistic Regression como modelo final por su mejor rendimiento

## Principales Conclusiones

El modelo identificó correctamente palabras asociadas al sentimiento, como "amazing" y "terrible", lo que demuestra que aprendió patrones lingüísticos significativos relacionados con la polaridad de las reseñas.