# Importancia de Variables

← [[Curvas ROC y AUC]] · Siguiente: [[Conclusiones y Limitaciones]]

Se analiza el mejor modelo tras la búsqueda (Gradient Boosting optimizado) para ver qué variables pesan más en la predicción.

```python
importances = best_model.feature_importances_
importance_df = pd.DataFrame({'Feature': X_train.columns, 'Importance': importances})
importance_df = importance_df.sort_values(by='Importance', ascending=False)
```

La importancia mide cuánto reduce cada variable el error del modelo, sumado a lo largo de todos los árboles. Las importancias suman 1.

![Importancia de variables](images/importancia-variables.png)

## Ranking

| # | Variable | Importancia | Significado |
|---|---|---|---|
| 1 | `cp_4.0` | 0.301 | Dolor torácico **asintomático** |
| 2 | `chol` | 0.238 | Colesterol sérico |
| 3 | `oldpeak` | 0.107 | Depresión del ST inducida por ejercicio |
| 4 | `exang` | 0.098 | Angina inducida por ejercicio |
| 5 | `thalach` | 0.073 | Frecuencia cardíaca máxima |
| 6 | `sex` | 0.060 | Sexo |
| 7 | `age` | 0.052 | Edad |
| 8 | `trestbps` | 0.046 | Presión en reposo |
| 9 | `restecg_1.0` | 0.009 | ECG con anomalía ST-T |
| 10 | `fbs` | 0.005 | Glucemia en ayunas |
| 11 | `restecg_2.0` | 0.004 | ECG con hipertrofia ventricular |
| 12 | `cp_3.0` | 0.002 | Dolor no anginoso |
| 13 | `cp_2.0` | 0.002 | Angina atípica |

## Comentarios

Cuatro variables concentran más del **74 %** de la importancia y aportan cerca de 10 % o más cada una: `cp_4.0`, `chol`, `oldpeak` y `exang`.

- **`cp_4.0`** es llamativa: que el dolor torácico *asintomático* sea el mejor predictor sugiere que muchos pacientes con cardiopatía no presentan síntomas típicos como angina.
- **`oldpeak` y `exang`** provienen de la prueba de esfuerzo, coherente con su uso clínico para detectar enfermedad coronaria.
- Las variables de ECG en reposo y glucemia aportan casi nada.

> ⚠️ Sobre `chol`: su segundo lugar debe leerse con cautela. Más de un 20 % de sus valores fueron imputados usando el promedio de la clase objetivo (ver [[Limpieza y Preprocesamiento]] y [[Conclusiones y Limitaciones]]).
