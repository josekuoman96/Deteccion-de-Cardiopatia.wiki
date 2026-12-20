# Limpieza y Preprocesamiento

← [[Descripcion del Problema]] · Siguiente: [[Analisis Exploratorio]]

Esta etapa transforma los datos crudos en una tabla lista para modelar. Se trabaja sobre copias (`df` → `df2` → `df3`) para no perder nunca el original.

## 1. Valores ausentes: de `?` a `NaN`

Los archivos usan `?` para marcar datos faltantes, lo que hace que pandas lea las columnas como texto (`object`). Se reemplaza por `NaN`:

```python
df.replace('?', np.nan, inplace=True)
```

Porcentaje de ausentes por atributo (antes de limpiar):

| Atributo | Ausentes | % |
|---|---|---|
| `slope` | 207 | 28,75 % |
| `ca` | 413 | 57,36 % |
| `thal` | 320 | 44,44 % |
| `fbs` | 83 | 11,53 % |
| `chol` | 23 | 3,19 % |
| `oldpeak` | 6 | 0,83 % |
| `trestbps` | 3 | 0,42 % |
| `restecg`, `thalach`, `exang` | 2 c/u | 0,28 % |
| `age`, `sex`, `cp`, `num` | 0 | 0 % |

## 2. Criterio i: descartar atributos con más de 25 % de ausentes

`slope`, `ca` y `thal` superan el 25 %, por lo que se **eliminan**. Imputar más de un cuarto de una columna inventaría demasiada información.

```python
df2 = df2.loc[:, df2.isnull().mean() <= 0.25]
```

Quedan 11 columnas: 5 continuas (`age`, `trestbps`, `chol`, `thalach`, `oldpeak`) y 6 categóricas (`sex`, `cp`, `fbs`, `restecg`, `exang`, `num`).

## 3. Conversión a tipo numérico

Varias columnas seguían como texto. Se convierten con:

```python
df2['chol'] = pd.to_numeric(df2['chol'], errors='coerce')
```

`errors='coerce'` convierte cualquier valor no numérico en `NaN`, así que un dato mal digitado no rompe el proceso. Se aplica a `trestbps`, `chol`, `thalach`, `oldpeak`, `fbs`, `restecg` y `exang`. Luego se recalcula el porcentaje de ausentes para confirmar que la conversión no empujó ninguna columna sobre el 25 %.

## 4. Error humano: colesterol igual a 0

Al revisar `chol` aparecieron **123 registros con valor 0**, algo fisiológicamente imposible (el rango saludable ronda 125–200 mg/dl). Se tratan como datos mal ingresados y se reemplazan por `NaN`:

```python
df2['chol'] = df2['chol'].replace(0, np.nan)
```

Efecto: los ausentes de `chol` suben del **3,19 % al 20,28 %**. Sigue bajo el 25 %, así que la columna se conserva.

## 5. Criterio ii: imputar continuas con el promedio **por clase**

Para `trestbps`, `chol`, `thalach` y `oldpeak`, cada ausente se rellena con el promedio de su propia clase (`num`): un paciente sano recibe el promedio de los sanos, y uno enfermo el de los enfermos.

```python
for col in var_cont25:
    df2.loc[(df2['num'] == 0) & (df2[col].isnull()), col] = df2[df2['num'] == 0][col].mean()
    df2.loc[(df2['num'] == 1) & (df2[col].isnull()), col] = df2[df2['num'] == 1][col].mean()
```

> ⚠️ Esta técnica usa la variable objetivo para rellenar. Ver la advertencia en [[Conclusiones y Limitaciones]].

## 6. Criterio iii: imputar categóricas con el entero más cercano

Para `fbs`, `restecg` y `exang` se usa el promedio **redondeado al entero**, de modo que el valor imputado sea una categoría válida (no un 0,37):

```python
mean = round(df2[col].mean())
df2.loc[df2[col].isnull(), col] = mean
```

Tras este paso, **ninguna columna tiene valores ausentes**.

## 7. Variables dummies

Las categóricas con 3 o más categorías (`cp` y `restecg`) no pueden usarse como números ordinales sin introducir un orden falso. Se convierten a *dummies* (columnas 0/1):

```python
df3_dummy = pd.get_dummies(df3[var_cat3], dtype=int, drop_first=True)
```

`drop_first=True` elimina una categoría de referencia por variable para evitar redundancia. Se generan `cp_2.0`, `cp_3.0`, `cp_4.0`, `restecg_1.0` y `restecg_2.0`.

Resultado final: **`df3_concat`**, con 13 predictores + la variable objetivo, listo para entrenar.

## Resumen de decisiones

| Problema | Decisión |
|---|---|
| `?` como marcador de ausente | Reemplazo por `NaN` |
| > 25 % de ausentes (`slope`, `ca`, `thal`) | Se descartan |
| Texto en columnas numéricas | `to_numeric(errors='coerce')` |
| Colesterol = 0 | Se trata como `NaN` |
| Ausentes en continuas | Promedio por clase |
| Ausentes en categóricas | Promedio redondeado |
| Categóricas con ≥ 3 niveles | Dummies |
