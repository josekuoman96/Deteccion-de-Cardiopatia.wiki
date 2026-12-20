# Cómo Ejecutar el Proyecto

← [[Conclusiones y Limitaciones]] · Siguiente: [[Glosario]]

## Requisitos

- Python 3.9 o superior
- Git

## Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/josekuoman96/Deteccion-de-Cardiopatia.git
cd Deteccion-de-Cardiopatia

# 2. (Opcional) crear un entorno virtual
python -m venv venv
source venv/bin/activate        # En Windows: venv\Scripts\activate

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Abrir el notebook
jupyter notebook notebooks/Deteccion_de_cardiopatia.ipynb
```

Ejecuta las celdas en orden (**Kernel → Restart & Run All**).

## Estructura del repositorio

```
Deteccion-de-Cardiopatia/
├── data/
│   ├── processed.cleveland.data
│   ├── processed.hungarian.data
│   └── processed.switzerland.data
├── notebooks/
│   └── Deteccion_de_cardiopatia.ipynb
├── requirements.txt
└── README.md
```

## Tiempos y consejos

- La búsqueda con `GridSearchCV` (10 800 combinaciones × 5 pliegues) es la celda más lenta: puede tardar varios minutos según el procesador. Para una prueba rápida, reduce el número de valores en `param_grid`.
- Los datos se leen con rutas relativas (`../data/...`), por lo que el notebook debe abrirse desde la carpeta `notebooks/`.
- Si `xgboost` falla al instalarse, actualiza pip: `python -m pip install --upgrade pip`.

## Librerías usadas

| Librería | Uso |
|---|---|
| `pandas`, `numpy` | Manejo y limpieza de datos |
| `matplotlib`, `seaborn` | Gráficos |
| `scikit-learn` | AdaBoost, Gradient Boosting, GridSearchCV, métricas |
| `xgboost` | XGBClassifier |
