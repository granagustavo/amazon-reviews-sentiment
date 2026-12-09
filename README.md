# Análisis de sentimientos en opiniones de productos de Amazon

## Descripción del proyecto

Este proyecto aplica técnicas de Procesamiento de Lenguaje Natural (PLN) para clasificar opiniones de productos escritas en español en tres categorías: **negativa, neutra y positiva**.

Se utiliza el corpus `SetFit/amazon_reviews_multi_es`, disponible en Hugging Face. Las valoraciones originales de cinco niveles se agrupan en tres categorías de sentimiento:

- Etiquetas 0 y 1: negativa.
- Etiqueta 2: neutra.
- Etiquetas 3 y 4: positiva.

El trabajo compara tres algoritmos de clasificación: Naïve Bayes, Regresión logística y SVM lineal. Los textos se representan mediante TF-IDF y los modelos se evalúan con accuracy, precisión, recall, F1-score y matrices de confusión.

## Estructura del repositorio

- `Trabajo_Final_Gustavo_Granada.ipynb`: notebook principal con el desarrollo, los resultados y su interpretación.
- `README.md`: descripción del proyecto e instrucciones de ejecución.
- `requirements.txt`: dependencias de Python.

## Corpus utilizado

**Nombre:** `SetFit/amazon_reviews_multi_es`  
**Repositorio:** https://huggingface.co/datasets/SetFit/amazon_reviews_multi_es

El conjunto se descarga desde el propio notebook mediante la biblioteca `datasets`. Por su tamaño, no es necesario subir los archivos del corpus al repositorio de GitHub.

## Cómo ejecutar el proyecto en Google Colab

1. Abrir Google Colab: https://colab.research.google.com/
2. Seleccionar **Archivo → Abrir cuaderno → GitHub**.
3. Pegar la dirección del repositorio de GitHub y seleccionar el notebook principal.
4. También se puede descargar el archivo `.ipynb` desde GitHub y abrirlo en Colab mediante **Archivo → Subir cuaderno**.
5. Ejecutar las celdas en orden desde **Entorno de ejecución → Ejecutar todas**.
6. Esperar a que se descarguen el corpus y los recursos de NLTK cuando corresponda.

## Metodología

1. Carga y exploración del corpus.
2. Conversión de las cinco valoraciones originales en tres categorías de sentimiento.
3. Revisión de textos vacíos, duplicados e inconsistencias.
4. Limpieza y tokenización, conservando negaciones relevantes como `no`, `ni` y `sin`.
5. Representación de los textos mediante TF-IDF.
6. División estratificada de los datos en entrenamiento (80 %) y prueba (20 %).
7. Entrenamiento y evaluación de Naïve Bayes, Regresión logística y SVM lineal.
8. Comparación de métricas, matrices de confusión y revisión de errores.

## Resultados principales

En la ejecución documentada en el notebook, la Regresión logística obtuvo el mejor F1 macro (0,6262), seguida por SVM lineal (0,6043) y Naïve Bayes (0,5550).

La categoría neutra presentó la mayor dificultad de clasificación. En el notebook se incluyen los reportes por categoría, las matrices de confusión y ejemplos de errores para respaldar esta interpretación.

Los valores corresponden a la ejecución registrada en el notebook y pueden variar si cambia la versión del corpus o la configuración del experimento.

## Herramientas utilizadas

- Python
- Google Colab
- Hugging Face Datasets
- pandas y NumPy
- NLTK
- scikit-learn
- Matplotlib y Seaborn

## Autor

**Gustavo Granada**  
Trabajo práctico final – Procesamiento de Lenguaje Natural

