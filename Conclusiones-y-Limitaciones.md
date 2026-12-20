# Conclusiones y Limitaciones

← [[Importancia de Variables]] · Siguiente: [[Como Ejecutar el Proyecto]]

## Conclusiones

1. **Los tres modelos de boosting funcionan bien**: accuracy entre 0.81 y 0.84 y AUC entre 0.878 y 0.912.
2. **Gradient Boosting** fue el mejor por F1 con parámetros por defecto (0.8305) y tras la búsqueda (0.8340, AUC 0.912).
3. **La optimización de hiperparámetros aportó muy poco** (+0.0035 de F1) con un costo computacional alto.
4. **Recomendación práctica:** XGBoost por defecto ofrece un desempeño casi equivalente con menor esfuerzo.
5. Las variables más influyentes son el **tipo de dolor torácico asintomático**, el **colesterol**, la **depresión del ST** y la **angina inducida por ejercicio**.
6. La limpieza fue clave: sin detectar el colesterol = 0 se habrían entrenado modelos con datos imposibles.

## Limitaciones y advertencias

Estos puntos no invalidan el ejercicio, pero conviene tenerlos presentes si se quisiera llevar a un caso real.

### 1. Imputación antes de dividir en train/test (fuga de datos)
Los promedios por clase se calcularon sobre **todo el DataFrame**, antes de separar el test. Así, el conjunto de test influyó en los valores imputados. Lo correcto es calcular los estadísticos solo con el entrenamiento y aplicarlos al test (por ejemplo, con `SimpleImputer` dentro de un `Pipeline`).

### 2. La imputación usa la variable objetivo
Rellenar `chol` con el promedio de la clase `num` introduce información del resultado en una variable predictora. Como ~20 % de `chol` se imputó así, su alta importancia (0.238) **podría estar inflada**. Es una hipótesis razonable que no se verificó en el proyecto.

### 3. Mezcla de clínicas
Los 123 ceros de colesterol coinciden en número con las 123 filas de Switzerland, lo que sugiere (sin comprobarse) que provienen de la práctica de registro de esa clínica. Los tres centros pueden diferir en criterios y población, y el modelo no distingue el origen.

### 4. Una sola partición
Las métricas dependen de un único `train_test_split` con `random_state=42`. Con 238 pacientes de test, diferencias de 0.004 en F1 equivalen a un solo paciente y no son estadísticamente concluyentes. Una validación cruzada repetida daría una comparación más sólida.

### 5. Variables descartadas
`ca` y `thal`, descartadas por ausentes, suelen ser muy informativas en este dataset. Eliminarlas simplifica el modelo pero probablemente limita su techo de desempeño.

### 6. Uso clínico
Es un ejercicio académico. Con ~18 falsos negativos sobre 116 enfermos, **no debe usarse para diagnosticar**.

## Mejoras posibles

- Pipeline de scikit-learn con imputación dentro de la validación cruzada.
- Imputación sin usar la variable objetivo (mediana global, KNN o `IterativeImputer`).
- Probar los modelos con `ca` y `thal` incluidos mediante imputación.
- Validación cruzada repetida e intervalos de confianza para el AUC.
- Ajustar el umbral de decisión para priorizar el *recall* de la clase enferma.
- Interpretabilidad con valores SHAP.
