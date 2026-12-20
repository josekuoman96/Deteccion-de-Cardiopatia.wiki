# Descripción del Problema

← [[Home]] · Siguiente: [[Limpieza y Preprocesamiento]]

## Objetivo

Construir tres modelos de **ensambles secuenciales** que determinen si una persona padece o no una cardiopatía, a partir de sus datos clínicos, y recomendar el más adecuado.

## Origen de los datos

La base se compone de tres archivos del repositorio **UCI Heart Disease**, cada uno con muestras de una clínica distinta:

| Archivo | Clínica | Filas |
|---|---|---|
| `processed.cleveland.data` | Cleveland | 303 |
| `processed.hungarian.data` | Hungarian | 294 |
| `processed.switzerland.data` | Switzerland | 123 |
| **Total** | | **720** |

Los archivos no traen encabezados, por lo que se asignan manualmente 14 nombres de columna. Los valores ausentes vienen representados con `?`.

## Diccionario de variables

| Variable | Tipo | Descripción |
|---|---|---|
| `age` | Continua | Edad en años |
| `sex` | Categórica | 1 = hombre, 0 = mujer |
| `cp` | Categórica | Tipo de dolor torácico: 1 angina típica, 2 angina atípica, 3 dolor no anginoso, 4 asintomático |
| `trestbps` | Continua | Presión arterial en reposo (mm Hg) al ingreso |
| `chol` | Continua | Colesterol sérico (mg/dl) |
| `fbs` | Categórica | Glucemia en ayunas > 120 mg/dl (1 = verdadero, 0 = falso) |
| `restecg` | Categórica | Electrocardiograma en reposo: 0 normal, 1 anomalía onda ST-T, 2 hipertrofia ventricular izquierda |
| `thalach` | Continua | Frecuencia cardíaca máxima alcanzada |
| `exang` | Categórica | Angina inducida por ejercicio (1 = sí, 0 = no) |
| `oldpeak` | Continua | Depresión del ST inducida por ejercicio respecto al reposo |
| `slope` | Categórica | Pendiente del segmento ST en ejercicio máximo |
| `ca` | Categórica | Nº de vasos mayores (0–3) coloreados por fluoroscopia |
| `thal` | Categórica | 3 normal, 6 defecto fijo, 7 defecto reversible |
| `num` | **Objetivo** | Diagnóstico de cardiopatía |

## Variable objetivo

`num` originalmente indica el grado de la enfermedad. Se **binariza**: 0 si no hay enfermedad y 1 en cualquier otro caso.

El resultado son **360 pacientes sanos y 360 enfermos**: las clases están perfectamente balanceadas, por lo que *accuracy* y *F1* son métricas apropiadas y no hace falta remuestrear.

## Flujo del proyecto

1. Cargar y unir los tres archivos
2. Limpiar y preparar los datos → [[Limpieza y Preprocesamiento]]
3. Explorar → [[Analisis Exploratorio]]
4. Entrenar AdaBoost, Gradient Boosting y XGBoost → [[Modelos de Boosting]]
5. Optimizar el mejor → [[Busqueda de Hiperparametros]]
6. Comparar con ROC/AUC → [[Curvas ROC y AUC]]
7. Interpretar → [[Importancia de Variables]]
