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

## Qué dicen los datos

Cuatro variables concentran el **74 %** de la importancia total: `cp_4.0` (30,1 %), `chol` (23,8 %), `oldpeak` (10,7 %) y `exang` (9,8 %). Las otras nueve se reparten el 26 % restante, y las últimas cinco aportan menos del 2 % cada una.

### Variables con una lectura clínica coherente

- **`oldpeak` y `exang`**: ambas vienen de la **prueba de esfuerzo**. Que el modelo las use es coherente con la práctica médica, donde un cambio en el ST o un dolor provocado por el ejercicio son señales de que el corazón no recibe suficiente riego.
- **`thalach`, `age` y `sex`**: aportan de forma moderada (5–7 % cada una). La edad y la frecuencia cardíaca máxima están relacionadas entre sí (ver [[Analisis Exploratorio]]), por lo que parte de su información se comparte.
- **`restecg` y `fbs`**: casi no aportan. El ECG en reposo y la glucemia en ayunas no distinguen bien a los pacientes en esta muestra.

### Variables que hay que leer con cautela

**`cp_4.0` (dolor torácico asintomático), 1.ª posición.** Es el resultado más llamativo: que *no sentir dolor* sea la señal más fuerte parece contradictorio. Una explicación posible es que, entre quienes llegan a una evaluación cardiológica, los pacientes sin síntomas típicos y con otros hallazgos alterados son los que tienen la enfermedad más avanzada. Es una **interpretación razonable, pero no probada** con este análisis. Además, el predictor puede estar capturando diferencias entre clínicas, no solo fisiología (ver más abajo).

**`chol` (colesterol), 2.ª posición.** Esta es la que más cuidado requiere, por tres motivos:

1. **Mucho dato imputado.** Más del 20 % de los valores de `chol` no existían: eran 123 ceros mal ingresados más los ausentes originales. Se rellenaron artificialmente.
2. **La imputación usó la variable objetivo.** Cada ausente se llenó con el promedio de *su misma clase* (`num`). Como resultado, todos los pacientes enfermos con `chol` faltante recibieron un mismo valor, y todos los sanos recibieron otro. Así, para esas filas, `chol` pasa a ser un reflejo del diagnóstico y no una medición real.
3. **Un modelo basado en árboles puede aprovechar eso.** Si los dos valores imputados son distintos entre sí, el modelo puede aprender "este valor exacto = esta clase" y, por tanto, su importancia puede estar **inflada**.

> **Hipótesis (no verificada en este proyecto):** parte del 23,8 % de importancia de `chol` proviene de la imputación y no de una relación real entre colesterol y enfermedad.

## Otros factores que afectan la interpretación

| Factor | Efecto sobre las importancias |
|---|---|
| **Imputación antes de dividir train/test** | Los promedios se calcularon con todos los datos, incluido el test. Las métricas pueden ser algo optimistas. |
| **Tres clínicas mezcladas** | Los 123 ceros de colesterol coinciden en número con las 123 filas de Switzerland, lo que sugiere (sin comprobarse) que provienen de la forma de registrar de una sola clínica. Variables como `cp_4.0` o `chol` pueden estar reflejando *de dónde viene el paciente* y no solo su salud. |
| **`ca` y `thal` descartadas** | Se eliminaron por tener demasiados ausentes. Al faltar variables potentes, el modelo reparte su importancia entre las que quedan, y pueden parecer más importantes de lo que serían. |
| **Importancia por reducción de impureza** | Este método tiende a favorecer variables continuas con muchos valores distintos (como `chol`) frente a variables binarias. |
| **Variables correlacionadas** | Cuando dos variables comparten información, la importancia se reparte de forma arbitraria entre ellas. |
| **Una sola partición** | Con 238 pacientes de test, el orden de las variables intermedias puede cambiar con otra semilla. |

## Conclusiones

1. **Lo más confiable:** `oldpeak` y `exang` son relevantes, y su relevancia tiene sentido médico. Son los hallazgos mejor respaldados de esta página.
2. **Lo prometedor, pero a validar:** `cp_4.0` es el predictor más fuerte, pero conviene confirmar que no refleja sesgos entre clínicas.
3. **Lo dudoso:** la importancia de `chol` **no debe tomarse al pie de la letra**, porque más de una quinta parte de sus datos fue imputada con información del diagnóstico.
4. **Lo irrelevante:** `restecg`, `fbs` y las categorías 2 y 3 de `cp` aportan muy poco y podrían eliminarse para simplificar el modelo.
5. **Alcance:** el ranking describe qué variables usa *este modelo*, no relaciones causales. Que `chol` sea importante para el modelo no demuestra que el colesterol cause cardiopatía.

## Qué se podría hacer para mejorar el modelo

Ordenado de mayor a menor impacto esperado:

### Corregir la preparación de datos
1. **Imputar sin usar la variable objetivo.** Usar la mediana global, `KNNImputer` o `IterativeImputer`. Así `chol` no filtra información del diagnóstico.
2. **Imputar dentro de un `Pipeline`.** Calcular los estadísticos solo con el entrenamiento y aplicarlos al test, para evitar la fuga de datos.
3. **Añadir un indicador de "dato faltante"** (por ejemplo, `chol_imputado` = 1/0). Permite al modelo saber qué valores son reales y cuáles no.
4. **Recuperar `ca` y `thal`** mediante imputación, o probar el modelo con y sin ellas, ya que suelen ser muy informativas en este dataset.

### Validar mejor los resultados
5. **Validación cruzada repetida** en lugar de una sola partición, y reportar el promedio con su desviación.
6. **Validación por clínica:** entrenar con dos clínicas y probar en la tercera, para comprobar si el modelo generaliza o solo reconoce de dónde viene el paciente.
7. **Comparar contra un modelo sin `chol`** y ver cuánto cae el F1. Si casi no cae, la variable no estaba aportando.

### Interpretar con métodos más robustos
8. **Importancia por permutación**, que se calcula sobre datos de test y no favorece a las variables continuas.
9. **Valores SHAP**, que muestran el efecto de cada variable en cada paciente y distinguen si aumenta o disminuye el riesgo.

### Mejorar el modelo en sí
10. **Ajustar el umbral de decisión** para priorizar el *recall* de los enfermos, reduciendo los falsos negativos, que son el error más grave.
11. **Eliminar variables de baja importancia** (`restecg`, `fbs`, `cp_2.0`, `cp_3.0`) y verificar que el desempeño se mantiene.
12. **Probar otros modelos** como LightGBM, CatBoost o regresión logística regularizada, esta última como línea base interpretable.

Con estas mejoras se podría saber cuánto del desempeño actual es **real** y cuánto es producto de la preparación de datos. Consulta también [[Conclusiones y Limitaciones]].
