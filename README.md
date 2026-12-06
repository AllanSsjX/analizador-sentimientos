# 💬 Servicio Web de Análisis de Sentimientos (NLP)

**Estudiante:** Allan David Avila Perez  
**Asignatura:** Computación en La Nube  
**Docente:** Ing. Asalia Zavala  

---

## 📌 Descripción del Servicio

Aplicación web de Procesamiento de Lenguaje Natural (NLP) desarrollada con **Python**, **Scikit-Learn** y **Streamlit**, capaz de analizar reseñas de productos en inglés y clasificar automáticamente su sentimiento en **Positivo**, **Negativo** o **Neutral**, mostrando además el porcentaje de confianza de la predicción.

El modelo fue entrenado en Google Colab utilizando un pipeline de **TF-IDF (`TfidfVectorizer`) + Regresión Logística (`LogisticRegression`)** sobre una muestra balanceada de **15,000 reseñas** (5,000 por clase) del dataset *Amazon Fine Food Reviews*, con una división de 80% entrenamiento y 20% prueba.

---

## 🔗 Enlaces del Proyecto

- **Aplicación en Producción (Streamlit):** [PENDIENTE — Pegar aquí tu URL de Streamlit](https://tu-proyecto.streamlit.app)
- **Notebook de Entrenamiento (Google Colab):** [Ver notebook en Google Colab](https://colab.research.google.com/drive/1pin2hZFWW598g7IAHuweRYct6g7rEmFG?usp=sharing)
- **Dataset Utilizado (Kaggle):** [Amazon Fine Food Reviews](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews)

---

## 📁 Estructura del Repositorio

```text
analizador-sentimientos/
├── app.py                        # Aplicación web en Streamlit (interfaz e inferencia)
├── requirements.txt              # Dependencias de Python para el despliegue
├── modelo_sentimientos.joblib    # Pipeline TF-IDF + LogisticRegression entrenado
├── entrenamiento.ipynb           # Copia del notebook ejecutado en Google Colab
├── capturas/                     # Capturas de pantalla de evidencia
│   ├── colab_evaluacion.jpg      # Métricas y matriz de confusión en Google Colab
│   └── streamlit_app.png         # Clasificador funcionando en Streamlit Cloud
└── README.md                     # Documentación técnica y enlaces obligatorios
```

---

## 📊 Resultados de Evaluación del Modelo

Sobre el conjunto de prueba (3,000 reseñas balanceadas):

- **Exactitud (Accuracy):** `71.47%` (`0.7147`)

| Clase | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| **Negativo** (1–2 estrellas) | 0.72 | 0.74 | 0.73 | 1000 |
| **Neutral** (3 estrellas) | 0.64 | 0.64 | 0.64 | 1000 |
| **Positivo** (4–5 estrellas) | 0.79 | 0.77 | 0.78 | 1000 |
| **Promedio Macro / Ponderado** | **0.72** | **0.71** | **0.71** | **3000** |

---

## 📸 Evidencia de Pruebas

### 1. Métricas de Evaluación en Google Colab
![Métricas de evaluación en Google Colab](capturas/colab_evaluacion.jpg)

### 2. Clasificador Funcionando en Streamlit
![Clasificador funcionando en Streamlit](capturas/streamlit_app.png)

---

## 🚀 Ejecución Local

```bash
pip install -r requirements.txt
streamlit run app.py
```
