# Proyecto Telecom-X - Parte II

Este proyecto analiza la **cancelación de clientes** en una compañía de telecomunicaciones, aplicando técnicas de **Ciencia de Datos con Python** y modelos de **Machine Learning** para predecir el churn.

---

## 1. Exploración de Datos

Se analizaron las variables numéricas y categóricas del dataset para identificar patrones y relaciones importantes.

### Matriz de Correlación
Se calculó la correlación entre variables numéricas y la cancelación de clientes:

![Matriz de Correlación](images/matriz_correlacion.png)

> Observamos que variables como el **gasto total**, **tiempo de contrato** y **tipo de servicio de internet** tienen correlación significativa con la cancelación.

---

## 2. Modelos Predictivos

Se construyeron varios modelos para predecir la cancelación:

- **Regresión Logística** (requiere normalización)
- **Random Forest** (no requiere normalización)

### Evaluación de los Modelos
Se utilizaron métricas de rendimiento como:

- Exactitud (Accuracy)  
- Precisión (Precision)  
- Recall  
- F1-score  
- Matriz de confusión

![Evaluación de Modelos](images/evaluacion_modelos.png)

> La evaluación muestra que **Random Forest** tuvo mejor desempeño general, mientras que la Regresión Logística mostró cierta sensibilidad a la escala de los datos. No se detectó overfitting significativo gracias al balanceo con SMOTE y la validación cruzada.

---

## 3. Análisis de Variables Relevantes

Se identificaron las variables más importantes para la predicción del churn:

### Top 10 Variables - Regresión Logística
![Top 10 Variables - Logística](images/top10_logistica.png)

### Top 10 Variables - Random Forest
![Top 10 Variables - Random Forest](images/top10_rf.png)

> Variables como **tiempo de contrato**, **gasto mensual**, **uso de soporte técnico** y **tipo de pago** influyen significativamente en la probabilidad de cancelación.

---

## 4. Estrategias de Retención

Basado en los resultados obtenidos, se proponen estrategias como:

- Incentivos para clientes con **contratos cortos** para evitar churn.  
- Programas de fidelización para clientes con **alto gasto mensual**.  
- Mejora en el **soporte técnico y servicios de internet**, ya que impactan en la cancelación.  
- Ofrecer **opciones de pago más convenientes** según la preferencia del cliente.

---

## 5. Detalles del Código

- Se utilizó **Google Colab** para la limpieza, codificación y modelado.  
- Se aplicó **SMOTE** para balancear la clase de cancelación.  
- Variables categóricas fueron transformadas con **One-Hot Encoding**.  
- Los modelos fueron entrenados y evaluados usando **pipelines** y normalización cuando fue necesario.  

---

## 6. Contacto

LinkedIn: [Eros Diaz](https://www.linkedin.com/in/eros-diaz)  
Repositorio del proyecto: [GitHub - PROYECTO-Telecom-X-parte-II](https://github.com/ErosAlexander/PROYECTO-Telecom-X-parte-II-)
