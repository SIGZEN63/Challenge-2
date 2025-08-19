Análisis de Evasión de Clientes – Telecom X Challenge Python - SZENTENO

Objetivo: Analizar los datos de clientes de Telecom X con el fin de identificar factores que influyen en la evasión (Churn) y proponer estrategias de retención.

El análisis considera variables clave:
- Gasto mensual (Charges.Monthly / Cuentas_Diarias)
- Número de servicios contratados
- Tipo de contrato
- Métodos de pago
- Servicios adicionales (OnlineSecurity, TechSupport, etc.)
- (Extra) Correlación entre variables

Estructura del repositorio:
- Challenge2.ipynb → Notebook principal en Google Colab con el desarrollo por secciones (1 a 4).
- README.md → Este archivo, con instrucciones y descripción del proyecto.

Ejecución:
1. Abrir el archivo Challenge2.ipynb en Google Colab.  
2. Ejecutar las secciones en orden: Extracción → Transformación → Análisis → Informe Final.  
3. Visualizar resultados en gráficos y en el informe integrado.

Resultados principales:
- Mayor gasto mensual se asocia con mayor probabilidad de churn.  
- Clientes con contrato *Month-to-month presentan mayor riesgo de abandono.  
- A mayor número de servicios contratados, menor probabilidad de churn. 
 
- Modelos predictivos:  
  - Regresión Logística → 78.48% accuracy  
  - Random Forest → 74.11% accuracy  

Recomendación: Priorizar retención en clientes de contrato mensual y alto gasto, incentivando contratos de mayor plazo y la contratación de servicios adicionales.
