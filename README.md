# Análisis de Cancelación de Clientes (Churn Analysis)

## 1. Objetivo

El objetivo de este proyecto es identificar los factores que más influyen en la cancelación de clientes y construir modelos predictivos que permitan anticipar la probabilidad de churn. Con estos resultados, se buscan estrategias para mejorar la retención de clientes.

---

## 2. Preparación de Datos

- Se eliminaron columnas irrelevantes como `CustomerID` y `phone.MultipleLines`.
- Las variables categóricas se codificaron mediante **One-Hot Encoding**.
- Se imputaron valores faltantes utilizando la **media** para variables numéricas.
- Se balanceó el set de entrenamiento usando **SMOTE**, abordando el desbalance de clases.
- Se estandarizaron las variables numéricas para modelos sensibles a la escala (Regresión Logística y KNN).

**Detalle interesante:** La imputación y el balanceo se realizaron únicamente sobre el set de entrenamiento, evitando data leakage y garantizando una evaluación más realista.

---

## 3. Análisis Exploratorio

- La proporción de clientes que cancelan mostró un leve desbalance, justificando el uso de técnicas de SMOTE.
- Se calcularon matrices de correlación sobre variables numéricas y se visualizó en un **heatmap**:

![Matriz de Correlación (nombres simplificados)](C:\Users\erosd\Desktop\PROYECTOS\PROYECTO-Telecom-X-parte-II-\matriz_correlacion.png)

> También disponible en el repositorio: [Matriz de Correlación](https://github.com/ErosAlexander/PROYECTO-Telecom-X-parte-II-/matriz_correlacion.png)

- Boxplots revelaron tendencias importantes:
  - Clientes con menor tiempo de contrato tienden a cancelar más.
  - Clientes con cargos totales altos tienen mayor probabilidad de churn.

---

## 4. Modelos Predictivos

Se entrenaron los siguientes modelos:

1. **Regresión Logística** (requiere normalización)
2. **Random Forest** (no requiere normalización)

### Evaluación de Modelos

![Evaluación de los Modelos](C:\Users\erosd\Desktop\PROYECTOS\PROYECTO-Telecom-X-parte-II-\evaluacion_modelos.png)  
> También disponible en el repositorio: [Evaluación de los Modelos](https://github.com/ErosAlexander/PROYECTO-Telecom-X-parte-II-/evaluacion_modelos.png)

- Random Forest obtuvo el mejor desempeño general y capturó mejor los casos de churn.
- Regresión Logística presentó ligero underfitting, principalmente por la naturaleza no lineal de algunas relaciones.

---

## 5. Variables más Relevantes

### Regresión Logística (Top 10 variables)

![Top 10 Variables más Relevantes - Regresión Logística](C:\Users\erosd\Desktop\PROYECTOS\PROYECTO-Telecom-X-parte-II-\top10_logistica.png)  
> Repositorio: [Top 10 Variables - Logística](https://github.com/ErosAlexander/PROYECTO-Telecom-X-parte-II-/top10_logistica.png)

- Las variables con coeficientes positivos incrementan la probabilidad de churn, las negativas la disminuyen.

### Random Forest (Top 10 variables)

![Top 10 Variables más Relevantes - Random Forest](C:\Users\erosd\Desktop\PROYECTOS\PROYECTO-Telecom-X-parte-II-\top10_rf.png)  
> Repositorio: [Top 10 Variables - Random Forest](https://github.com/ErosAlexander/PROYECTO-Telecom-X-parte-II-/top10_rf.png)

- La importancia de las variables coincide en gran medida con la Regresión Logística, reforzando su relevancia.

---

## 6. Principales Factores de Cancelación

1. **Tipo de contrato:** Clientes con contratos cortos (month-to-month) tienen más riesgo de churn.  
2. **Método de pago:** Pagos electrónicos o sin automatización aumentan la probabilidad de cancelación.  
3. **Soporte técnico:** La ausencia de soporte reduce la fidelidad del cliente.  
4. **Tipo de internet:** Fibra Óptica se asocia ligeramente con mayor churn.  
5. **Gasto y uso diario:** Clientes con cargos totales altos y mayor actividad diaria muestran tendencia a cancelar.

---

## 7. Estrategias de Retención

- Incentivar contratos de mayor duración (descuentos o beneficios).  
- Automatizar métodos de pago.  
- Mejorar el soporte técnico para clientes de alto riesgo.  
- Promociones personalizadas según consumo y tipo de servicio.  
- Programas de fidelización para clientes con mayor antigüedad y actividad.

---

## 8. Conclusión

- **Random Forest** fue el modelo con mejor desempeño y mejor Recall, capturando relaciones complejas.  
- El análisis combinado con Regresión Logística permitió identificar los factores críticos de churn.  
- Las estrategias propuestas están directamente basadas en los insights obtenidos.

---

## 9. Detalles del Código

- Se utilizó **pipeline** para combinar escalado y modelos, evitando errores de normalización.  
- Se aplicó **SMOTE** solo sobre los datos de entrenamiento para evitar data leakage.  
- La imputación y selección de variables se hizo de manera coherente con las necesidades de cada modelo.  

---

## 10. Contacto

- **LinkedIn:** [www.linkedin.com/in/eros-diaz](https://www.linkedin.com/in/eros-diaz)  
- **Repositorio del proyecto:** [GitHub](https://github.com/ErosAlexander/PROYECTO-Telecom-X-parte-II-)

---

**Autor:** Eros Díaz  
**Fecha:** 2025-08-17
