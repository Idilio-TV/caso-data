# 📊 Caso Técnico — Head of Data & AI · Idilio TV

Bienvenido/a al caso técnico para la posición de **Head of Data & AI** en **Idilio TV**.  
Este caso busca evaluar tu capacidad para **limpiar, explorar, modelar y generar insights accionables** a partir de datos reales simulados.

---

## 🎯 Objetivo general

A partir de dos fuentes de datos, deberás construir un análisis que responda a las siguientes preguntas clave:

1. ¿Cómo se comportan los usuarios dentro de la aplicación?  
2. ¿Qué patrones de uso y consumo se pueden identificar por país, dispositivo, suscripción o tipo de contenido?  
3. ¿Qué segmentos de usuarios existen y qué características los definen?  
4. ¿Podemos predecir qué usuarios están más propensos a abandonar o a comprar?  
5. ¿Qué acciones de negocio (notificaciones, promociones, ajustes de producto) se desprenden de estos hallazgos?

---

## 📂 Archivos incluidos

| Archivo | Descripción |
|----------|-------------|
| `idilio_user_data.csv` | Datos a nivel usuario: demografía, dispositivo, suscripción, engagement, show favorito, etc. |
| `idilio_analytics_events.csv` | Eventos in-app: apertura/cierre de app, reproducción/pausa, siguiente episodio, clics en pósters, etc. |
| `Caso_Head_of_Data_TODO_Notebook.ipynb` | Notebook con estructura e instrucciones (`# TODO:`) para que completes tu análisis. |
| `README.md` | Este documento de guía. |

---

## 🧠 Estructura del caso (sugerida)

### 0️⃣ Setup
Configura tu entorno e importa las librerías necesarias (`pandas`, `numpy`, `matplotlib`, `sklearn`, etc.).

---

### 1️⃣ Ingesta y validación de datos
- Carga ambos datasets (`users` y `events`).  
- Verifica tipos de datos, fechas, nulos, duplicados y consistencia de llaves (`user_id`, `event_uuid`).  
- Asegura rangos temporales coherentes (`signup_date`, `last_active_date`, `event_timestamp`).  
- Analiza los tipos de eventos presentes y su frecuencia.

**Objetivo:** dejar los datos listos para análisis.

---

### 2️⃣ Feature engineering (desde eventos)
Construye *features* útiles por usuario a partir del dataset de eventos.  
Algunas sugerencias:

| Categoría | Features sugeridas |
|------------|--------------------|
| Actividad general | `app_opens`, `app_closes`, `unique_active_days` |
| Player | `plays`, `pauses`, `nexts`, `exit_player`, `plays_per_session`, `pauses_per_play`, `next_rate`, `exit_rate` |
| Sesiones | `sessions`, `avg_session_duration_sec`, `p95_session_duration_sec`, `events_per_session` |
| Monetización | `credits_purchased`, `credits_spent`, `episodes_completed` |
| Derivadas | `plays_per_session`, `next_rate`, `exit_rate`, ratios de interacción |

**Objetivo:** crear un dataset consolidado a nivel usuario (`users_ev`).

---

### 3️⃣ EDA (Exploratory Data Analysis)
Realiza un análisis exploratorio visual y descriptivo.

**Sugerencias:**
- Distribución de usuarios por país, dispositivo, idioma, tipo de suscripción.
- Relación entre `engagement` y `churned_30d`.
- Detección de patrones de uso: usuarios más activos, países con mayor retención.
- Identificación de *outliers* o segmentos atípicos.

Incluye al menos 3–5 **insights preliminares** derivados del EDA.

---

### 4️⃣ Cohortes de retención (opcional pero recomendado)
Crea cohortes mensuales basadas en `signup_date` y mide retención por mes (M0 → M1 → M2).  
Visualiza los resultados en una tabla o gráfico tipo *retention curve*.

**Objetivo:** entender la dinámica de retención y su variación por cohortes.

---

### 5️⃣ Segmentación de usuarios
Aplica una técnica de **clustering** (p. ej., **KMeans**, **GMM**, **DBSCAN**, o similar).

1. Elige *features* relevantes (actividad, engagement, monetización, etc.).  
2. Escala y normaliza si es necesario.  
3. Prueba distintos valores de `k` y justifica la elección (silhouette, elbow, etc.).  
4. Analiza los clusters obtenidos (tamaño, perfil, país, suscripción, etc.).  
5. Propón **acciones o estrategias** por segmento.

**Entrega esperada:** perfiles de segmentos y hallazgos accionables.

---

### 6️⃣ Modelado predictivo
Crea y compara al menos **dos modelos de clasificación**, por ejemplo:

| Tipo de predicción | Variable objetivo sugerida |
|--------------------|----------------------------|
| Churn | `churned_30d` |
| Propensión a compra | `will_purchase` = (compró créditos o tiene suscripción activa) |

**Requisitos mínimos:**
- Separación de entrenamiento y prueba (80/20 o k-fold).
- Preprocesamiento de variables (One-Hot Encoding, normalización).
- Evaluación con **ROC-AUC**, **Precision**, **Recall**, y **Confusion Matrix**.
- Discusión de resultados: ventajas, limitaciones, interpretabilidad.

**Opcional:** incluir un tercer modelo (e.g., **XGBoost**, **Neural Network**) y comparar desempeño.

---

### 7️⃣ Insights, KPIs y recomendaciones finales
Presenta tus principales hallazgos de negocio y métricas clave.  
Incluye entre 3 y 5 **insights accionables**, como:

- Usuarios con alta tasa de `exit_player` → revisar UX o tiempos de carga.  
- Segmento de México-Android tiene alta propensión a compra → activar promoción temprana.  
- Países con baja retención pero alto LTV → aumentar inversión de adquisición.  

**KPIs recomendados:**
- DAU / WAU / MAU  
- Retención D1 / D7 / D30  
- Churn 30d  
- Plays por sesión, Next-episode rate, Exit rate  
- ARPU / ARPPU  
- % de usuarios con compra o suscripción  
- Top shows por país o segmento

---

## 🧾 Criterios de evaluación (rúbrica)

| Criterio | Descripción | Peso |
|-----------|-------------|------|
| **Calidad de análisis** | Claridad, estructura, limpieza y profundidad de la exploración | 25% |
| **Feature engineering** | Creatividad, relevancia y solidez de las variables construidas | 20% |
| **Modelado predictivo** | Correcta aplicación de técnicas, comparación y justificación de modelos | 20% |
| **Segmentación e insights** | Relevancia y accionabilidad de los clusters e interpretaciones | 20% |
| **Comunicación y visualización** | Claridad en los gráficos, storytelling y conclusiones finales | 15% |

**Total:** 100 puntos

---

## 🕒 Duración estimada

> Tiempo sugerido: **6–8 horas efectivas**  
> (Puedes hacerlo en partes o modular tu profundidad según tiempo disponible)

---

## 💡 Entregables

1. `Caso_Head_of_Data_TODO_Notebook.ipynb` completado con tu análisis.  
2. Cualquier archivo auxiliar generado (`.csv`, `.png`, `.html`, etc.).  
3. Un resumen ejecutivo (1–2 páginas o sección final del notebook) con:
   - Principales hallazgos
   - Recomendaciones accionables
   - KPIs sugeridos

---

## 🚀 Bonus (opcional)

- Implementar un modelo avanzado (XGBoost, Neural Network, o AutoML).  
- Incorporar *interpretabilidad* (SHAP, permutation importance).  
- Prototipo de dashboard en Looker Studio o Power BI.

---

## 📫 Entrega

Envía tu notebook y archivos en un `.zip` o enlace a repositorio (GitHub/Drive) a tu contacto de Idilio TV.  
Incluye instrucciones claras para ejecutar tu código.

---

**¡Buena suerte y disfruta el reto!**  
El objetivo no es solo predecir, sino **entender y proponer**.
