# Glosario

← [[Como Ejecutar el Proyecto]] · [[Home]]

| Término | Explicación |
|---|---|
| **Accuracy** | Proporción de predicciones correctas sobre el total |
| **AdaBoost** | Boosting que aumenta el peso de las observaciones mal clasificadas |
| **AUC** | Área bajo la curva ROC. 0.5 = azar, 1.0 = perfecto |
| **Boosting** | Técnica que entrena modelos en secuencia, cada uno corrigiendo al anterior |
| **Cardiopatía** | Enfermedad del corazón; aquí, la clase positiva (`num = 1`) |
| **Dummy** | Columna 0/1 que representa una categoría de una variable categórica |
| **Ensamble** | Combinación de varios modelos para obtener una mejor predicción |
| **F1 Score** | Media armónica entre *precision* y *recall* |
| **Falso negativo** | Paciente enfermo clasificado como sano |
| **Falso positivo** | Paciente sano clasificado como enfermo |
| **Fuga de datos** | Cuando información del conjunto de test influye en el entrenamiento |
| **GridSearchCV** | Búsqueda exhaustiva de hiperparámetros con validación cruzada |
| **Gradient Boosting** | Boosting donde cada árbol aprende el error residual del conjunto |
| **Hiperparámetro** | Parámetro que se fija antes de entrenar (p. ej. `learning_rate`) |
| **Imputación** | Rellenar valores ausentes con un valor estimado |
| **KDE** | Estimación de densidad: curva suave sobre un histograma |
| **Learning rate** | Cuánto aporta cada árbol nuevo al modelo |
| **Matriz de confusión** | Tabla de aciertos y errores por clase |
| **NaN** | Marcador de valor ausente en pandas |
| **Overfitting** | Sobreajuste: el modelo memoriza el entrenamiento y generaliza mal |
| **Precision** | De los predichos como enfermos, cuántos lo estaban realmente |
| **Recall** | De los realmente enfermos, cuántos detectó el modelo |
| **ROC** | Curva que relaciona TPR y FPR para todos los umbrales |
| **Subsample** | Fracción de datos que usa cada árbol |
| **Validación cruzada** | Dividir el entrenamiento en k pliegues y rotar cuál se usa para validar |
| **XGBoost** | Implementación optimizada y regularizada de Gradient Boosting |

## Variables clínicas

| Término | Explicación |
|---|---|
| **Angina** | Dolor torácico por falta de riego sanguíneo al corazón |
| **Colesterol sérico** | Nivel de colesterol en sangre (mg/dl) |
| **Depresión del ST (oldpeak)** | Cambio en el electrocardiograma durante el esfuerzo, asociado a isquemia |
| **Fluoroscopia** | Imagen de rayos X en tiempo real usada para ver los vasos coronarios |
| **Isquemia** | Riego sanguíneo insuficiente en un tejido |
