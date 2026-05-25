# 🧠 Minería de Datos - Alzheimer

Este proyecto corresponde a un análisis exploratorio y predictivo utilizando un **dataset de Alzheimer** disponible en [Kaggle](https://www.kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset).  
El objetivo es aplicar técnicas de **minería de datos**, **visualización estadística** y **modelos de clasificación** para identificar patrones asociados al diagnóstico de la enfermedad.

---

## 📂 Contenido del Proyecto

- **Carga y limpieza de datos**:  
  - Eliminación de columnas irrelevantes (`PatientID`, `DoctorInCharge`).  
  - Selección de variables relevantes como edad, género, etnia, nivel educativo, historial familiar, MMSE, ADL, etc.

- **Análisis descriptivo y visualización**:  
  - Histogramas de distribución de variables (Edad, Género, Etnia, Educación, BMI, Consumo de Alcohol, Actividad Física, etc.).  
  - Boxplots para detección de outliers.  
  - Swarmplots para comparar variables con el diagnóstico.  
  - Heatmap de correlaciones.

- **Reducción de dimensionalidad (PCA)**:  
  - Estandarización de datos.  
  - Análisis de componentes principales (PC1, PC2, PC3).  
  - Visualización de *loadings* y varianza explicada.

- **Modelos de clasificación**:  
  - Árbol de Decisión.  
  - Random Forest (criterios `gini` y `entropy`).  
  - Evaluación con métricas: Accuracy, Precision, Recall, F1-Score.  
  - Matriz de confusión para interpretación de resultados.

---

## ⚙️ Tecnologías Utilizadas

- **Python**  
- **Pandas** para manipulación de datos  
- **Matplotlib / Seaborn / Plotly** para visualización  
- **Scikit-learn** para modelado y métricas  
- **Google Colab** como entorno de ejecución  

---

## 🚀 Ejecución

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/usuario/mineriadatos-alzheimer.git
