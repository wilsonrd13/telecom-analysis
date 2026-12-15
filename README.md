# telecom-analysis
Análisis de clientes ConnectaTel

Proyecto de análisis de datos sobre el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, con información registrada hasta el año 2024.

1. Objetivo del proyecto

Evaluar el comportamiento de los clientes para:

Construir un perfil estadístico de los usuarios.
Detectar comportamientos atípicos (outliers).
Crear segmentos de clientes por uso y por edad.
Identificar patrones de consumo y aportar conclusiones útiles para estrategias de retención y mejoras en los planes ofrecidos.
2. Datasets utilizados
Archivo	Filas	Descripción
plans.csv	2	Planes actuales (Básico y Premium): mensajes, GB y minutos incluidos, pago mensual en USD y costo por extra (GB, mensaje y minuto).
users_latam.csv	4,000	Clientes: user_id, nombre, apellido, age, city, reg_date, plan y churn_date.
usage.csv	40,000	Uso real de los servicios: id, user_id, type (llamada o mensaje), date, duration (llamadas) y length (mensajes).
3. Etapas del análisis
Cargar y explorar: carga de los tres datasets, revisión de dimensiones (.shape), tipos de datos y estructura (.info()).
Identificación de problemas de calidad:
Valores nulos por columna y su proporción.
Valores centinela: -999 en age y "?" en city.
Fechas fuera de rango: 40 registros con año 2026 en reg_date.
Limpieza básica:
age: -999 reemplazado por la mediana.
city: "?" reemplazado por nulo.
reg_date: fechas posteriores a 2024 marcadas como nulas.
duration y length: nulos conservados, porque dependen del tipo de evento (MAR).
Estadísticas de uso por usuario: agregación de usage por user_id (cant_mensajes, cant_llamadas, cant_minutos_llamada) y combinación con users en el DataFrame user_profile.
Visualización de distribuciones y outliers: histogramas por plan y boxplots de age, cant_mensajes, cant_llamadas y cant_minutos_llamada, con límites por el método IQR.
Segmentación de clientes:
grupo_uso: Bajo uso, Uso medio y Alto uso, según llamadas y mensajes.
grupo_edad: Joven (menor de 30), Adulto (menor de 60) y Adulto Mayor.
Insight ejecutivo para stakeholders: conclusiones y recomendaciones basadas en los hallazgos.
4. Hallazgos principales
Calidad de datos: city tiene 469 nulos (11.725%) y 96 valores "?"; reg_date tiene 40 fechas de 2026 (1.00%); usage.date tiene 50 nulos (0.125%).
Churn: 466 de 4,000 clientes tienen churn_date (11.65%).
Planes: 64.875% Básico y 35.125% Premium.
Uso típico por usuario (mediana): 5 mensajes, 4 llamadas y 19.78 minutos.
Outliers (IQR, solo hacia arriba): mensajes (máximo 17, límite 11.5), llamadas (máximo 15, límite 10.5) y minutos (máximo 155.69, límite 61.86).
Edad y uso: la distribución de edades es similar entre planes y entre niveles de uso.
Planes frente a uso: Básico incluye 100 minutos y 100 mensajes, y Premium incluye 600 minutos y 500 mensajes, muy por encima del uso observado. El dataset de uso no incluye consumo de GB.
