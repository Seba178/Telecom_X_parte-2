# Telecom X - Predicción de Churn (Parte 2)

Descripción
Este proyecto desarrolla modelos de machine learning para predecir la cancelación de clientes (churn) en una empresa de telecomunicaciones, utilizando Python y técnicas de clasificación.

Cómo usar

pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter


Ejecución
1. Asegúrate de tener el archivo `datos_tratados.csv` en la misma carpeta
2. Abre `TelecomX_Parte2.ipynb` en Jupyter Notebook o Google Colab
3. Ejecuta todas las celdas en orden

Archivos
- `TelecomX_Parte2.ipynb` - Notebook principal con todo el modelado
- `datos_tratados.csv` - Datos limpios de la Parte 1

Modelos evaluados
- **Regresión Logística** - Modelo lineal base
- **KNN (K-Nearest Neighbors)** - Basado en proximidad
- **Random Forest** - Ensemble de árboles

Mejor resultado
- **Modelo:** Random Forest con balanceo SMOTE
- **Precisión:** 81%
- **F1-score (churn):** 0.80

rincipales factores de churn
- Contratos mensuales
- Pago con cheque electrónico
- Fibra óptica sin soporte técnico
- Clientes nuevos (< 12 meses)

Recomendaciones clave
1. Incentivar contratos largos
2. Promover pagos automáticos
3. Incluir soporte técnico en fibra óptica
4. Programa especial para clientes nuevos
