# Reporte de Aprendizaje No Supervisado: Segmentación de Clientes

## 1. Técnica Utilizada
Se seleccionó **K-Means Clustering** con `k=3` clusters.
**Justificación:** Se busca identificar si existen segmentos de clientes con comportamientos de riesgo diferenciados que no son evidentes a simple vista, basándose en sus ingresos (`AMT_INCOME_TOTAL`) y monto del crédito (`AMT_CREDIT`).

## 2. Análisis de Resultados
El algoritmo identificó tres grupos claros:

* **Cluster 0 (Clientes Estándar):**
    * Característica: Solicitan montos menores (Promedio ~386k).
    * **Riesgo:** Alto (Tasa de defecto: **8.64%**).
* **Cluster 1 (Clientes de Alto Valor):**
    * Característica: Solicitan montos altos (Promedio ~1.04M) y tienen mayores ingresos.
    * **Riesgo:** Bajo (Tasa de defecto: **6.87%**).
* **Cluster 2 (Anomalías/Outliers):**
    * Se detectó un caso extremo con ingresos de 117 millones que incurrió en impago. Esto sugiere un posible error en la data o un caso de fraude.

## 3. Discusión y Conclusión
¿Debe incorporarse este método al proyecto final? **SÍ.**

**Razones:**
1.  **Ingeniería de Características:** La variable "Cluster" puede agregarse como una nueva columna (feature) al modelo supervisado, ya que demostró separar eficazmente grupos con distinto nivel de riesgo (8.6% vs 6.8%).
2.  **Limpieza de Datos:** Permitió detectar outliers extremos (Cluster 2) que podrían ensuciar el entrenamiento del modelo. Se recomienda revisar o eliminar estos casos antes del entrenamiento final.



## Instrucciones de Ejecución
Para replicar este análisis, se requiere un entorno de Python configurado con las siguientes librerías:

1. **Instalación de dependencias:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn pyarrow