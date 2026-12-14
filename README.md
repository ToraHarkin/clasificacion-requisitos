# Clasificación Automática de Requisitos de Software mediante Aprendizaje Automático

**Autora:** Isa Gabriela Torres García  
**Institución:** Facultad de Estadística e Informática, Universidad Veracruzana  

## Descripción del proyecto
Este repositorio contiene la implementación, experimentación y prototipo interactivo de un clasificador automático multiclase de requisitos de software expresados en lenguaje natural. El modelo clasifica requisitos en cuatro categorías principales: **Funcional**, **Usabilidad**, **Seguridad** y **Rendimiento**.

Se compararon dos técnicas de aprendizaje automático supervisado (**Naive Bayes Multinomial** y **Random Forest**) utilizando representación **Bag of Words** (`CountVectorizer`) encapsulada en `Pipeline` de Scikit-learn para evitar fuga de información, evaluando seis configuraciones experimentales (E1–E6) mediante validación cruzada estratificada de 5 pliegues.

## Acceso al conjunto de datos
Se utilizó el **Software Requirements Dataset** disponible públicamente en Kaggle:
- Enlace: https://www.kaggle.com/datasets/iamsouvik/software-requirements-dataset

El conjunto original consta de 626 registros repartidos en dos archivos sin encabezados (formato `Categoria:Requisito`). Tras unir ambos archivos, eliminar 1 registro duplicado y filtrar las cuatro categorías objetivo, el dataset final quedó conformado por **441 requisitos únicos**:
- **Funcional:** 254 (57.60 %)
- **Usabilidad:** 67 (15.19 %)
- **Seguridad:** 66 (14.97 %)
- **Rendimiento:** 54 (12.24 %)

## Resumen de resultados
- **Configuración ganadora (E2):** `MultinomialNB(alpha=1.0)` + `CountVectorizer(stop_words='english')`
- **Validación cruzada (5 pliegues, 352 registros):** Accuracy promedio de **81.26 %** | F1-Macro promedio de **76.42 %**
- **Conjunto de prueba independiente (89 registros):** Accuracy de **77.53 %** | F1-Macro de **68.06 %**

## Estructura del repositorio
- `notebook/Proyecto_Clasificacion_Requisitos.ipynb`: Cuaderno de Google Colab con limpieza de datos, análisis exploratorio, validación cruzada (E1–E6), evaluación final (matriz de confusión y métricas por clase) y prototipo en Gradio.
- `data/`: Archivos del conjunto de datos original.
- `docs/`: Artículo académico (PDF y Word).
- `requirements.txt`: Dependencias necesarias para ejecutar el proyecto.

## Instrucciones de ejecución

### Opción A: Ejecutar en Google Colab (Recomendado)
1. Abre el archivo `notebook/Proyecto_Clasificacion_Requisitos.ipynb` en [Google Colaboratory]([https://colab.research.google.com/](https://colab.research.google.com/drive/1vMh4SBjtfG9Q15mK_WxKGAFgNEhpC6eW?usp=sharing).
2. En el panel izquierdo de Colab (**Archivos**), sube los dos archivos del dataset ubicados en la carpeta `data/`.
3. Verifica en la celda de carga que los nombres de archivo coincidan con los que subiste.
4. En el menú superior selecciona **Entorno de ejecución → Ejecutar todas**.
5. Al finalizar la última celda se desplegará la interfaz web interactiva en **Gradio** para probar nuevos requisitos y visualizar sus probabilidades por categoría.

### Opción B: Ejecutar en local (Jupyter / Python 3)
1. Clona este repositorio y abre la carpeta del proyecto.
2. Instala las dependencias listadas en `requirements.txt` (`pip install -r requirements.txt`).
3. Abre `notebook/Proyecto_Clasificacion_Requisitos.ipynb` en Jupyter Notebook o VS Code, ajusta la ruta a los archivos dentro de `data/` y ejecuta todas las celdas en orden.
