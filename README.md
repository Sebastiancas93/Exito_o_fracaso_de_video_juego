ANALISIS VENTAS DE VIDEOJUEGOS – Ice Online Store

DESCRIPCION DEL PROYECTO
Este proyecto analiza datos históricos de ventas de videojuegos de la tienda online Ice, con el objetivo de identificar patrones que determinen si un videojuego tiene éxito o no.
El análisis considera factores como:
- Plataforma (Xbox, PlayStation, PC, etc.)
- Género del juego
- Reseñas de usuarios y críticos
- Clasificación ESRB
- Ventas por región
El contexto simula que estamos en diciembre de 2016, planificando campañas publicitarias para 2017, utilizando datos históricos disponibles hasta 2016.


OBJETIVOS
- Identificar plataformas y géneros más rentables
- Analizar el ciclo de vida de las plataformas
- Evaluar la relación entre reseñas y ventas
- Comparar el comportamiento del mercado por región geográfica
- Validar hipótesis estadísticas sobre calificaciones de usuarios


TECNOLOGIAS Y HERRAMIENTAS UTILIZADAS
- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- SciPy (pruebas estadísticas)
- Jupyter Notebook

CONJUNTO DE DATOS
- Fuente: dataset proporcionado por el proyecto
- Ruta: /datasets/games.csv

VARIABLES PRINCIPALES
- name — Nombre del videojuego
- platform — Plataforma
- year_of_release — Año de lanzamiento
- genre — Género
- na_sales — Ventas en Norteamérica (millones USD)
- eu_sales — Ventas en Europa (millones USD)
- jp_sales — Ventas en Japón (millones USD)
- other_sales — Ventas en otras regiones (millones USD)
- critic_score — Puntuación de críticos (0–100)
- user_score — Puntuación de usuarios (0–10)
- rating — Clasificación ESRB
Nota: Los datos correspondientes a 2016 pueden estar incompletos.


PREPARACION DE LOS DATOS
Durante la fase de limpieza y preparación se realizaron las siguientes acciones:
- Normalización de nombres de columnas (minúsculas)
- Conversión de tipos de datos
- Tratamiento de valores ausentes
- Análisis del significado de valores faltantes y del marcador TBD
- Creación de una nueva variable:
- ventas_globales = suma de ventas en todas las regiones


METODOLOGIA DE ANALISIS
1. Análisis exploratorio (EDA)

- Cantidad de juegos lanzados por año
- Distribución de ventas por plataforma
- Ciclo de vida de plataformas

2. Selección de periodo relevante

- Identificación de años útiles para modelar 2017
- Exclusión de datos obsoletos

3. Análisis por plataforma

- Plataformas líderes
- Tendencias de crecimiento y declive
- Diagramas de caja para comparar ventas globales

4. Impacto de reseñas

- Correlación entre calificaciones y ventas
- Análisis por plataforma popular

5. Análisis por género

- Distribución general
- Identificación de géneros más y menos rentables


ANALISIS REGIONAL

Se construyó un perfil de usuario por región (NA, UE, JP), analizando:
- Top 5 plataformas por región
- Top 5 géneros por región
- Impacto de la clasificación ESRB en las ventas


PRUEBAS DE HIPOTESIS

Se evaluaron las siguientes hipótesis estadísticas:
- Las calificaciones promedio de los usuarios para Xbox One y PC son iguales.
- Las calificaciones promedio de los usuarios para los géneros Acción y Deportes son diferentes.

Para cada prueba se definió:
- Hipótesis nula (H₀)
- Hipótesis alternativa (H₁)
- Nivel de significancia (α)
- Tipo de prueba estadística y justificación


RESULTADOS Y CONCLUSIONES

- Se identificaron plataformas con alto potencial comercial para campañas futuras.
- Las ventas presentan diferencias significativas entre plataformas y géneros.
- Las reseñas de críticos muestran una relación más consistente con las ventas que las reseñas de usuarios.
- Existen preferencias regionales claras, especialmente en Japón.
- Las pruebas estadísticas permitieron validar diferencias reales entre grupos analizados.
