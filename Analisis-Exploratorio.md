# Análisis Exploratorio

← [[Limpieza y Preprocesamiento]] · Siguiente: [[Modelos de Boosting]]

Con los datos limpios (`df2`) se estudia cada variable y la relación entre las continuas.

## Distribución de cada variable

Se define una función que elige el gráfico según la variable:

```python
def representacion_de_las_variables(df):
    plt.figure(figsize=(13, 9))
    for idx, col in enumerate(df.columns):
        plt.subplot(4, 3, idx+1)
        plt.title(col)
        if len(df[col].unique()) > 4:
            sns.histplot(x=col, kde=True, data=df)      # continuas
        else:
            sns.countplot(y=df[col], hue=df[col], palette='viridis', dodge=False)  # categóricas
```

- Más de 4 valores distintos → **histograma con curva KDE**.
- 4 o menos → **gráfico de barras** (conteo por categoría).

![Distribución de las variables](images/eda-distribuciones.png)

## Matriz de correlación (variables continuas)

```python
df2_var_cont = df2[['age', 'trestbps', 'chol', 'thalach', 'oldpeak']]
sns.heatmap(df2_var_cont.corr(), annot=True, cmap='coolwarm', fmt=".3f")
```

![Heatmap de correlación](images/heatmap-correlacion.png)

## Observaciones

- En general, **las variables continuas tienen poca correlación entre sí**, lo que es bueno: no aportan información redundante.
- Se destacan dos relaciones con la edad:
  - **`thalach` ↔ `age`**: la edad influye bastante en la frecuencia cardíaca máxima alcanzada.
  - **`trestbps` ↔ `age`**: la edad también influye en la presión arterial en reposo.

Estas relaciones son coherentes con la fisiología: con los años baja la frecuencia máxima y sube la presión en reposo.

Siguiente paso: entrenar modelos → [[Modelos de Boosting]].
