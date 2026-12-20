# Detección de cardiopatía con Boosting

Bienvenido/a a la documentación del proyecto. Aquí se explica **paso a paso** cómo se construyó un clasificador que predice si un paciente tiene o no una cardiopatía, y por qué se tomó cada decisión.

## ¿De qué trata?

Con datos clínicos de 720 pacientes (tres clínicas distintas) se entrenan tres ensambles secuenciales (**AdaBoost**, **Gradient Boosting** y **XGBoost**), se optimiza el mejor y se compara con curvas ROC.

## Mapa de la Wiki

| # | Página | Qué encontrarás |
|---|---|---|
| 1 | [[Descripcion del Problema]] | Objetivo, origen de los datos y diccionario de variables |
| 2 | [[Limpieza y Preprocesamiento]] | Valores ausentes, errores de ingreso, imputación y dummies |
| 3 | [[Analisis Exploratorio]] | Distribuciones y correlaciones |
| 4 | [[Modelos de Boosting]] | Cómo funcionan AdaBoost, Gradient Boosting y XGBoost, y sus resultados |
| 5 | [[Busqueda de Hiperparametros]] | GridSearchCV sobre Gradient Boosting |
| 6 | [[Curvas ROC y AUC]] | Comparación final de los modelos |
| 7 | [[Importancia de Variables]] | Qué variables pesan más en el diagnóstico |
| 8 | [[Conclusiones y Limitaciones]] | Hallazgos, advertencias y mejoras posibles |
| 9 | [[Como Ejecutar el Proyecto]] | Instalación y ejecución |
| 10 | [[Glosario]] | Términos técnicos explicados |

## Resultado principal

| Modelo | Accuracy | F1 | AUC |
|---|---|---|---|
| AdaBoost | 0.8067 | 0.8067 | 0.878 |
| Gradient Boosting | 0.8319 | 0.8305 | – |
| **Gradient Boosting + GridSearchCV** | **0.8361** | **0.8340** | **0.912** |
| XGBoost | 0.8277 | 0.8270 | 0.898 |

> Si es tu primera vez, sigue las páginas en orden: cada una continúa donde terminó la anterior.

**Autor:** Jose Ignacio Kuoman Jimenez · Desafío Latam, Módulo 6
