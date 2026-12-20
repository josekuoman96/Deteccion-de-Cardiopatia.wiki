# Modelos de Boosting

← [[Analisis Exploratorio]] · Siguiente: [[Busqueda de Hiperparametros]]

## ¿Qué es un ensamble secuencial?

Un modelo individual simple (un árbol pequeño) acierta poco. El *boosting* entrena muchos modelos simples **uno tras otro**, y cada nuevo modelo se concentra en corregir los errores del anterior. La suma de todos produce una predicción mucho más precisa.

| Modelo | Idea clave |
|---|---|
| **AdaBoost** | Aumenta el peso de los pacientes mal clasificados para que el siguiente modelo les preste más atención |
| **Gradient Boosting** | Cada árbol nuevo aprende el *error residual* del conjunto, siguiendo el gradiente de una función de pérdida |
| **XGBoost** | Gradient Boosting optimizado: regularización incorporada, más rápido y con manejo eficiente de memoria |

## Preparación

Se usa `df3_concat` (con dummies) y se separa 33 % para test:

```python
X = df3_concat.drop(columns=['num'])
y = df3_concat['num']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.33, random_state=42)
```

El test contiene **238 pacientes** (122 sanos, 116 enfermos). `random_state=42` garantiza resultados reproducibles. Los tres modelos se entrenan con **hiperparámetros por defecto**.

## Resultados en test

### AdaBoost

```python
adabc_model = AdaBoostClassifier(random_state=42)
```

Accuracy **0.8067** · F1 **0.8067**

| | Pred. 0 | Pred. 1 |
|---|---|---|
| **Real 0** | 96 | 26 |
| **Real 1** | 20 | 96 |

### Gradient Boosting

```python
gbc_model = GradientBoostingClassifier(random_state=42)
```

Accuracy **0.8319** · F1 **0.8305**

| | Pred. 0 | Pred. 1 |
|---|---|---|
| **Real 0** | 100 | 22 |
| **Real 1** | 18 | 98 |

### XGBoost

```python
xgb_model = XGBClassifier(random_state=42)
```

Accuracy **0.8277** · F1 **0.8270**

| | Pred. 0 | Pred. 1 |
|---|---|---|
| **Real 0** | 99 | 23 |
| **Real 1** | 18 | 98 |

## Cómo leer la matriz de confusión

Filas = realidad, columnas = predicción. En este problema los **falsos negativos** (enfermo clasificado como sano, esquina inferior izquierda) son el error más grave: son 18–20 pacientes según el modelo.

## Comparación

| Modelo | Accuracy | F1 | Recall clase 1 |
|---|---|---|---|
| AdaBoost | 0.8067 | 0.8067 | 0.83 |
| **Gradient Boosting** | **0.8319** | **0.8305** | 0.84 |
| XGBoost | 0.8277 | 0.8270 | 0.84 |

**Conclusión:** con parámetros por defecto, **Gradient Boosting** es el mejor por F1 (0.8305), aunque XGBoost queda muy cerca. AdaBoost es el más débil.

Se elige **F1** como criterio porque equilibra *precision* y *recall*; aquí, además, las clases están balanceadas.

Siguiente paso: afinar Gradient Boosting → [[Busqueda de Hiperparametros]].
