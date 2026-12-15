# Análisis de clientes ConnectaTel

Proyecto de análisis de datos sobre el comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, con información registrada hasta el año 2024.

## 1. Objetivo del proyecto

Evaluar el comportamiento de los clientes para:

- Construir un **perfil estadístico** de los usuarios.
- Detectar **comportamientos atípicos** (outliers).
- Crear **segmentos de clientes** por uso y por edad.
- Identificar patrones de consumo y aportar conclusiones útiles para **estrategias de retención** y **mejoras en los planes** ofrecidos.

## 2. Datasets utilizados

| Archivo | Filas | Descripción |
|---|---|---|
| `plans.csv` | 2 | Planes actuales (Básico y Premium): mensajes, GB y minutos incluidos, pago mensual en USD y costo por extra (GB, mensaje y minuto). |
| `users_latam.csv` | 4,000 | Clientes: `user_id`, nombre, apellido, `age`, `city`, `reg_date`, `plan` y `churn_date`. |
| `usage.csv` | 40,000 | Uso real de los servicios: `id`, `user_id`, `type` (llamada o mensaje), `date`, `duration` (llamadas) y `length` (mensajes). |

## 3. Etapas del análisis

1. **Cargar y explorar:** carga de los tres datasets, revisión de dimensiones (`.shape`), tipos de datos y estructura (`.info()`).
2. **Identificación de problemas de calidad:**
   - Valores nulos por columna y su proporción.
   - Valores centinela: `-999` en `age` y `"?"` en `city`.
   - Fechas fuera de rango: 40 registros con año 2026 en `reg_date`.
3. **Limpieza básica:**
   - `age`: `-999` reemplazado por la mediana.
   - `city`: `"?"` reemplazado por nulo.
   - `reg_date`: fechas posteriores a 2024 marcadas como nulas.
   - `duration` y `length`: nulos conservados, porque dependen del tipo de evento (MAR).
4. **Estadísticas de uso por usuario:** agregación de `usage` por `user_id` (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`) y combinación con `users` en el DataFrame `user_profile`.
5. **Visualización de distribuciones y outliers:** histogramas por plan y boxplots de `age`, `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada`, con límites por el método IQR.
6. **Segmentación de clientes:**
   - `grupo_uso`: Bajo uso, Uso medio y Alto uso, según llamadas y mensajes.
   - `grupo_edad`: Joven (menor de 30), Adulto (menor de 60) y Adulto Mayor.
7. **Insight ejecutivo para stakeholders:** conclusiones y recomendaciones basadas en los hallazgos.

## 4. Hallazgos principales

- **Calidad de datos:** `city` tiene 469 nulos (11.725%) y 96 valores `"?"`; `reg_date` tiene 40 fechas de 2026 (1.00%); `usage.date` tiene 50 nulos (0.125%).
- **Churn:** 466 de 4,000 clientes tienen `churn_date` (11.65%).
- **Planes:** 64.875% Básico y 35.125% Premium.
- **Uso típico por usuario (mediana):** 5 mensajes, 4 llamadas y 19.78 minutos.
- **Outliers (IQR, solo hacia arriba):** mensajes (máximo 17, límite 11.5), llamadas (máximo 15, límite 10.5) y minutos (máximo 155.69, límite 61.86).
- **Edad y uso:** la distribución de edades es similar entre planes y entre niveles de uso.
- **Planes frente a uso:** Básico incluye 100 minutos y 100 mensajes, y Premium incluye 600 minutos y 500 mensajes, muy por encima del uso observado. El dataset de uso no incluye consumo de GB.

## 5. Cómo ejecutar el notebook

### Requisitos

- Python 3 con las librerías: `pandas`, `numpy`, `seaborn` y `matplotlib`.

### Opción A: Google Colab

1. Abre [Google Colab](https://colab.research.google.com/) y selecciona **Archivo → Subir cuaderno**.
2. Sube el archivo `S7_Version-Estudiante-Project-ConnectaTel__2_.ipynb`.
3. Sube los tres archivos CSV al entorno de Colab (panel de archivos de la izquierda).
4. Ajusta las rutas de carga (ver sección 6) y ejecuta todas las celdas con **Entorno de ejecución → Ejecutar todo**.

### Opción B: Jupyter local

```bash
pip install pandas numpy seaborn matplotlib jupyter
jupyter notebook
```

Abre el notebook, coloca los CSV en la ruta que uses al cargarlos y ejecuta las celdas en orden.

## 6. Guía breve de reproducción

1. Reúne los tres archivos: `plans.csv`, `users_latam.csv` y `usage.csv`.
2. El notebook los carga desde la carpeta `/datasets/`:

   ```python
   plans = pd.read_csv('/datasets/plans.csv')
   users = pd.read_csv('/datasets/users_latam.csv')
   usage = pd.read_csv('/datasets/usage.csv')
   ```

   Si los archivos están en otra ubicación (por ejemplo, `/content/` en Colab), cambia esas rutas.
3. Ejecuta las celdas **en orden**, del Paso 1 al Paso 7, porque cada etapa depende de las anteriores (por ejemplo, `user_profile` se crea en el Paso 4 y se usa en los pasos 5 y 6).
4. Verifica que los resultados clave coincidan con los de la sección 4, por ejemplo `users.shape = (4000, 8)`, `usage.shape = (40000, 6)` y la distribución de planes (64.875% Básico / 35.125% Premium).

## 7. Estructura sugerida del repositorio

```
├── README.md
├── notebooks/
│   └── S7_Version-Estudiante-Project-ConnectaTel__2_.ipynb
└── datasets/        # opcional: plans.csv, users_latam.csv, usage.csv
```

## 8. Librerías utilizadas

`pandas`, `numpy`, `seaborn`, `matplotlib`.
