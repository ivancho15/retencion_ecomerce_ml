# De Clics a Retención: Análisis del Comportamiento Digital y Abandono de Clientes en E-Commerce (2020–2026)

Este repositorio combina un **Análisis Exploratorio de Datos (EDA)**—univariado, bivariado, multivariado y de series temporales—con un flujo completo de **Machine Learning supervisado** para diagnosticar y predecir el abandono de clientes (*churn*) en comercio electrónico. El proyecto integra datos transaccionales de Kaggle con información geográfica enriquecida mediante la API externa `REST Countries`, construye variables de comportamiento y frecuencia, entrena y optimiza modelos de ensamble, e interpreta los factores clave de fuga con **SHAP**.

## 📊 Resumen del Proyecto

* **Problema Principal de ML (Clasificación Binaria):** Predecir la probabilidad de abandono (`churned`: `0` Activo vs. `1` Churn) en una base con desbalanceo marcado (**91.1% Activos vs. 8.9% Churn**), empleando validación cruzada estratificada (`StratifiedKFold`), ponderación de clases y métricas sensibles a la clase minoritaria (`ROC-AUC`, `PR-AUC`, `Precision`, `Recall` y `F1-Score`).
* **Hipótesis Exploratorias de Negocio:**
  1. **H1 - Fidelización y Churn:** Evaluar si el nivel de membresía y la suscripción al *newsletter* reducen el abandono.
  2. **H2 - Navegación Web vs. Monetización:** Determinar si la duración de sesión y las páginas vistas previa a la compra impulsan el monto del pedido o el *Ticket Promedio* (*AOV*).
  3. **H3 - Geo-Segmentación y Mercado:** Analizar el comportamiento de compra, el tamaño de mercado (`market_size`) y el *churn* por región geográfica.
  4. **H4 - Serie Temporal de Ingresos:** Evaluar la evolución, estabilidad y estacionalidad de la facturación mensual (2020–2026).

## 🔍 Principales Hallazgos

### Exploración y Validación de Hipótesis (EDA)
* **H1 (Refutada):** Ni la suscripción al *newsletter* ni los niveles de membresía reducen el *churn* por sí solos; los niveles superiores (`Gold` y `Platinum`) presentan tasas de abandono comparables o superiores a las del nivel base.
* **H2 (Refutada):** La relación lineal entre métricas de navegación (duración de sesión y páginas vistas) y el valor de compra / *AOV* es prácticamente nula ($r \approx 0.00$ a nivel de cliente).
* **H3 (Parcialmente Validada):** *Américas* y *Asia* concentran los mayores volúmenes acumulados, mientras que *África* registra menor facturación acumulada y una tasa de *churn* elevada (~12.8%) pese a un gasto comparable.
* **H4 (Parcialmente Validada):** La facturación anual muestra madurez y estabilidad en torno a **$483K–$521K USD**, con estacionalidad en Q1 y cierre de año, además de un repunte reciente entre 2025 e inicios de 2026.

### Machine Learning, Optimización e Interpretabilidad (SHAP)
* **Ingeniería de Atributos y Preprocesamiento:** Se agregaron métricas de órdenes, sesión y páginas vistas por cliente, junto con variables derivadas (`account_age_days`, `active_lifespan_days`, `purchase_frequency_monthly`, `order_value_range_usd` y `pages_per_minute`), integradas en un `Pipeline` con `SimpleImputer`, `StandardScaler` y `OneHotEncoder` libre de fuga de datos[.
* **Comparativa en Validación Cruzada (5-Fold Stratified):**
  * **Random Forest (Bagging):** Mayor `ROC-AUC` promedio (**0.6941**, std `0.0129`) y `PR-AUC` de **0.2461**.
  * **XGBoost (Boosting):** `ROC-AUC` de **0.6924** (std `0.0323`), mejor `PR-AUC` en CV (**0.2539**) y mejor `F1-Score` inicial (**0.335**, `Recall` de `0.3968` y `Precision` de `0.2906`).
  * **Logistic Regression (Baseline):** `ROC-AUC` de **0.6314** y `PR-AUC` de **0.1924** (`F1-Score` de **0.212**).
* **Optimización (`RandomizedSearchCV`) y Evaluación en Test (1,600 registros):** La búsqueda aleatoria elevó el `ROC-AUC` en validación cruzada a **0.7139** (`n_estimators=150`, `max_depth=6`, `learning_rate=0.03`, `subsample=0.8`, `colsample_bytree=0.6`, `min_child_weight=7`, `scale_pos_weight ≈ 5.0944`)[cite: 11]. En el conjunto de prueba (`umbral = 0.50`), el modelo alcanzó **ROC-AUC = 0.7437**, **PR-AUC = 0.3089** y, para la clase `Churn (1)`, **Precision = 0.33**, **Recall = 0.37** y **F1-Score = 0.35** (53 TP, 1,350 TN, 90 FN, 107 FP).
* **Explicabilidad con SHAP:** `days_since_last_purchase` es el factor con mayor impacto sobre la predicción de *churn* (valores altos aumentan fuertemente el riesgo), seguido por `total_orders` (menor volumen de compras eleva la propensión al abandono), `reviews_given` y `active_lifespan_days`.

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Python 3.10+
* **Manipulación y Análisis de Datos:** `pandas`, `numpy`, `requests`, `kagglehub`.
* **Visualización e Interpretabilidad:** `matplotlib`, `seaborn`, `shap`.
* **Machine Learning:** `scikit-learn` (`Pipeline`, `ColumnTransformer`, `StratifiedKFold`, `RandomizedSearchCV`, `LogisticRegression`, `RandomForestClassifier`), `xgboost` (`XGBClassifier`).
* **Entorno de Desarrollo:** Google Colab.

## 📁 Estructura del Flujo en el Notebook

1. **Definición del Problema e Hipótesis:** Encuadre de clasificación binaria para *churn* y cuatro hipótesis exploratorias de negocio.
2. **Ingesta de Datos:** Descarga del dataset de e-commerce desde Kaggle y enriquecimiento geográfico vía API externa (`REST Countries`).
3. **Limpieza y Transformación:** Tipado de fechas, tratamiento de nulos/duplicados y creación de `market_size` y `churn_label`.
4. **Análisis Exploratorio de Datos (EDA):** Distribuciones univariadas, análisis bivariado/multivariado (H1–H3) y series temporales (H4).
5. **Ingeniería de Atributos y Preprocesamiento:** Variables agregadas y de ratio, división estratificada (`80/20`) y `ColumnTransformer`.
6. **Entrenamiento, Validación Cruzada y Optimización:** Comparación de modelos con `StratifiedKFold` y ajuste de hiperparámetros de `XGBoost` con `RandomizedSearchCV`.
7. **Evaluación e Interpretabilidad:** Métricas en `test`, matriz de confusión, curvas ROC y Precision-Recall, análisis con `SHAP` y conclusiones de negocio.
