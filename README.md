# Análisis de Retención de Clientes 

Este proyecto utiliza técnicas de **Machine Learning** para identificar a los clientes con mayor probabilidad de cancelar sus servicios de telecomunicaciones. El objetivo es proporcionar al equipo de marketing y fidelización una herramienta proactiva para reducir la tasa de evasión.



## Resumen del Proyecto

La retención de clientes es vital para la sostenibilidad de cualquier empresa de servicios. En este análisis:
1. **Limpiamos y procesamos** datos estructurados de clientes.
2. Realizamos un **Análisis Exploratorio de Datos (EDA)** para hallar los disparadores de cancelación.
3. Aplicamos **ingeniería de variables** (Encoding, Escalado, Balanceo con SMOTE).
4. Evaluamos modelos de **Regresión Logística** y **Random Forest**.

## Tecnologías Utilizadas

* **Lenguaje:** Python 3.x
* **Librerías:** * `Pandas` y `NumPy` para manipulación de datos.
  * `Scikit-learn` para el modelado predictivo.
  * `Seaborn` y `Matplotlib` para visualización.
  * `Imbalanced-learn` (SMOTE) para el balanceo de clases.

## Hallazgos Principales (Insights)

De acuerdo con el modelo de **Regresión Logística** (nuestro modelo con mejor Recall):

* **Contratos Mensuales:** Son el principal factor de riesgo de fuga.
* **Antigüedad (Tenure):** Los clientes son más propensos a irse durante los primeros 6-12 meses.
* **Fibra Óptica:** Presenta una tasa de cancelación superior al promedio, sugiriendo una oportunidad de mejora en la oferta de valor de este servicio.



## Desempeño del Modelo

| Modelo | Exactitud (Accuracy) | Recall (Detección de Fuga) | F1-Score |
| :--- | :---: | :---: | :---: |
| **Regresión Logística** | 73% | **81%** | **0.62** |
| **Random Forest** | 76% | 52% | 0.53 |

*Se seleccionó la **Regresión Logística** debido a su alta capacidad para identificar clientes en riesgo (Recall), minimizando los casos de clientes que se van sin ser detectados.*

## Estructura del Repositorio

* `Análisis_Evasión.ipynb`: Notebook principal con todo el flujo de trabajo.
* `datos_tratados.csv`: Dataset procesado utilizado para el entrenamiento.
* `modelo_prediccion_evasion.pkl`: Modelo entrenado listo para producción (opcional).

## Conclusiones y Estrategias

1. **Migración de Contratos:** Incentivar el paso de contratos mensuales a anuales.
2. **Atención Temprana:** Implementar programas de beneficios para clientes nuevos (menores a 1 año).
3. **Optimización de Pagos:** Promover el uso de cargos automáticos para reducir la fricción.

---

