# Proyecto Telecom-X Parte II - Análisis de Cancelación de Clientes

## Introducción

Este proyecto tiene como objetivo analizar la **cancelación de clientes (churn)** en una empresa de telecomunicaciones utilizando técnicas de **Ciencia de Datos con Python**. Se trabajó sobre un conjunto de datos que contiene información sobre clientes, contratos, servicios contratados y cargos mensuales y totales.

El análisis busca identificar los **factores que más influyen en la cancelación** y proponer estrategias para **retención de clientes** basadas en los resultados obtenidos.

---

## Contenido del Proyecto

1. **Exploración de Datos**  
   - Se examinaron las primeras filas del dataset, se eliminaron columnas irrelevantes y se transformaron variables categóricas a formato numérico mediante **One-Hot Encoding**.
   - Se manejaron valores faltantes con un **imputador de medias** para variables numéricas.
   - Se verificó el balance de clases (clientes que cancelaron vs. clientes activos) y se aplicó **SMOTE** para balancear la clase minoritaria en el conjunto de entrenamiento.

2. **Visualización de Datos**  
   - Se creó una **matriz de correlación** de las variables numéricas para identificar relaciones importantes.
   
   ![Matriz de Correlación](/imagenes/Matriz%20de%20Correlación%20(nombres%20simplificados).png)

   - Se analizaron variables clave frente a la cancelación:
     - **Tiempo de contrato vs. Cancelación**  
     - **Gasto total vs. Cancelación**  

   Se utilizaron **boxplots y scatter plots mejorados** para observar patrones y tendencias.

---

## Modelos Predictivos

Se construyeron **modelos de clasificación** para predecir la cancelación de clientes:

| Modelo | Normalización | Descripción |
|--------|---------------|-------------|
| Regresión Logística | Sí | Sensible a la escala de datos, útil para interpretar coeficientes. |
| KNN | Sí | Modelo basado en distancias, requiere escalado. |
| Árbol de Decisión | No | No depende de la escala, captura relaciones complejas. |
| Random Forest | No | Ensamble de árboles que mejora estabilidad y reduce overfitting. |

### Evaluación de Modelos

Se dividió el conjunto de datos en **80% entrenamiento y 20% prueba**, aplicando SMOTE en el entrenamiento para balancear las clases. Se evaluó cada modelo utilizando:

- Exactitud (Accuracy)
- Precisión
- Recall
- F1-score
- Matriz de confusión

![Evaluación de Modelos](/imagenes/grafico%20de%20Evaluacion%20de%20los%20Modelos.png)

**Análisis crítico:**  
- El modelo con **mejor desempeño** fue **Random Forest**, mostrando buena capacidad de generalización.  
- Los modelos sensibles a la escala (Regresión Logística y KNN) mejoraron significativamente tras aplicar **StandardScaler**.  
- No se detectó overfitting grave, pero ajustar la profundidad de los árboles o el número de vecinos puede optimizar resultados.

---

## Análisis de Variables Relevantes

Se analizaron las variables que más influyen en la predicción de cancelación:

### Regresión Logística

Se examinaron los **coeficientes de las variables**, donde los valores positivos indican mayor probabilidad de cancelación.

![Top 10 Variables más Relevantes - Regresión Logística](/imagenes/Top%2010%20Variables%20más%20Relevantes%20-%20Regresión%20Logística.png)

### Random Forest

Se evaluó la **importancia de las variables** basada en cómo contribuyen a la reducción de la impureza en los árboles.

![Top 10 Variables más Relevantes - Random Forest](/imagenes/Top%2010%20Variables%20más%20Relevantes%20-%20Random%20Forest.png)

**Observaciones:**

- Variables como **tipo de contrato, cargos totales y soporte técnico** son determinantes en la predicción de cancelación.
- Los clientes con **contratos a corto plazo y pagos electrónicos** muestran mayor propensión a cancelar.
- Estas conclusiones permiten diseñar **estrategias de retención**, como ofrecer descuentos en renovaciones, incentivos para contratos más largos o mejorar la atención al cliente.

---

## Conclusiones y Recomendaciones

1. Los factores más influyentes en la cancelación de clientes fueron:
   - Tipo de contrato (Month-to-month vs. One/Two year)
   - Cargos totales y mensuales
   - Servicios adicionales (como Tech Support y Device Protection)

2. Estrategias de retención sugeridas:
   - Incentivar contratos de más larga duración con beneficios adicionales.
   - Implementar programas de fidelización para clientes de alto valor.
   - Mejorar soporte técnico y servicios opcionales que aumenten la satisfacción.

3. Sobre los modelos:
   - Random Forest mostró la mejor capacidad predictiva y estabilidad.
   - Modelos lineales como la Regresión Logística permiten interpretar fácilmente la influencia de cada variable.
   - Modelos basados en distancia requieren normalización para rendir adecuadamente.

---

## Detalles Técnicos y Recursos

- El proyecto fue desarrollado en **Python** usando **Google Colab**.
- Librerías principales: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `imblearn`, `xgboost`.
- Se manejaron valores faltantes con **SimpleImputer**, y el balance de clases se logró con **SMOTE**.
- Se implementaron pipelines para combinar escalado y entrenamiento de modelos de manera eficiente.

---

## Contacto

Eros Díaz  
[LinkedIn](https://www.linkedin.com/in/eros-diaz)  

---

**Repositorio del proyecto:**  
[PROYECTO-Telecom-X-parte-II](https://github.com/ErosAlexander/PROYECTO-Telecom-X-parte-II-)
