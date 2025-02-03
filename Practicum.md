# Documentación del Proyecto Practicum 1.1

Este documento proporciona una visión técnica y conceptual del Proyecto Practicum 1.1, cuyo propósito es mejorar la integridad y fiabilidad de una base de datos de películas mediante técnicas avanzadas de limpieza y optimización. Para ello, se emplean herramientas como *Scala* y *MySQL*, garantizando una estructura de datos precisa y apta para el análisis.

## 📂 Índice
- [Propósito del Proyecto](#prop%C3%B3sito-del-proyecto)
- [Estructura de la Base de Datos](#estructura-de-la-base-de-datos)
- [Procesamiento de Datos desde CSV](#procesamiento-de-datos-desde-csv)
- [Métodos de Inserción en la Base de Datos](#m%C3%A9todos-de-inserci%C3%B3n-en-la-base-de-datos)
- [Análisis Exploratorio de Datos (EDA)](#an%C3%A1lisis-exploratorio-de-datos)
- [Herramientas Utilizadas](#herramientas-utilizadas)

## Propósito del Proyecto

El objetivo principal de esta iniciativa es asegurar la precisión y consistencia de una base de datos cinematográfica, eliminando errores e inconsistencias. Para lograrlo, se aplican técnicas de procesamiento de datos mediante *Scala* y consultas avanzadas en *MySQL*. Algunas de las estrategias clave incluyen:

- Uso de bibliotecas especializadas para la manipulación y limpieza de datos.
- Creación de modelos lógicos, conceptuales y físicos para un manejo eficiente de la información.

## Estructura de la Base de Datos

El dataset utilizado contiene múltiples columnas que describen detalladamente cada película. A continuación, se presenta su estructura:

| Columna                  | Tipo de Dato | Descripción                                                                            |
|--------------------------|-------------|----------------------------------------------------------------------------------------|
| *adult*                  | boolean     | Especifica si la película es para adultos                                            |
| *belongs_to_collection*  | JSON        | Contiene información sobre la colección de la película                               |
| *budget*                 | double      | Indica el presupuesto destinado a la producción                                      |
| *genres*                 | JSON        | Lista de géneros asociados a la película                                              |
| *homepage*               | string      | URL del sitio web oficial                                                             |
| *id*                     | int         | Identificador único de la película                                                    |
| *imdb_id*                | string      | Código de identificación en IMDb                                                      |
| *original_language*      | string      | Idioma original de la película                                                        |
| *original_title*         | string      | Título original del filme                                                             |
| *overview*               | string      | Resumen de la película                                                               |
| *popularity*             | double      | Índice de popularidad basado en métricas diversas                                    |
| *poster_path*            | string      | Ruta de la imagen promocional                                                         |
| *production_companies*   | JSON        | Información sobre las productoras                                                    |
| *release_date*           | date        | Fecha de estreno                                                                     |
| *revenue*                | double      | Ingresos generados                                                                   |
| *runtime*                | double      | Duración en minutos                                                                  |
| *status*                 | string      | Estado de la producción (Ej: "Released", "Post-Production")                      |
| *vote_average*           | double      | Calificación promedio otorgada por los usuarios                                      |
| *vote_count*             | int         | Número de votos recibidos                                                           |

## Procesamiento de Datos desde CSV

Para la lectura y carga del archivo CSV, se utiliza la librería *Tototoshi CSV* en Scala. A continuación, se muestra un fragmento de código que realiza la apertura y procesamiento del archivo:

```scala
import com.github.tototoshi.csv._

val rutaCsv = "data/peliculas_completas.csv"

// Lectura del archivo CSV
implicit val csvFormat: DefaultCSVFormat = new DefaultCSVFormat {
  override val delimiter = ';' // Define el separador de los datos
}

val lector = CSVReader.open(new File(rutaCsv))
val datos = lector.allWithHeaders()
```

## Métodos de Inserción en la Base de Datos

Para la inserción de datos en la base de datos, se emplean procedimientos optimizados con *MySQL* y *Scala*. Se utilizan consultas parametrizadas para evitar problemas de seguridad y mejorar el rendimiento. Un ejemplo de inserción es:

```sql
INSERT INTO pelicula (id, titulo, anio, genero) VALUES (?, ?, ?, ?);
```

En Scala, esta inserción se gestiona mediante un *batch processing* para mejorar la eficiencia:

```scala
val conexion = DriverManager.getConnection(url, usuario, contraseña)
val consulta = "INSERT INTO pelicula (id, titulo, anio, genero) VALUES (?, ?, ?, ?)"
val preparedStatement = conexion.prepareStatement(consulta)

datos.foreach { fila =>
  preparedStatement.setInt(1, fila("id").toInt)
  preparedStatement.setString(2, fila("titulo"))
  preparedStatement.setInt(3, fila("anio").toInt)
  preparedStatement.setString(4, fila("genero"))
  preparedStatement.addBatch()
}

preparedStatement.executeBatch()
```

## Análisis Exploratorio de Datos (EDA)

El *Exploratory Data Analysis (EDA)* permite comprender la distribución y tendencias de los datos. Se utilizan herramientas como *Python (Pandas, Matplotlib)* para generar visualizaciones y detectar valores atípicos.

Ejemplo de análisis de valores nulos:

```python
import pandas as pd

# Carga del dataset
df = pd.read_csv('peliculas_completas.csv', delimiter=';')

# Conteo de valores nulos
print(df.isnull().sum())
```

Gráficos de distribución de ingresos:

```python
import matplotlib.pyplot as plt

df['revenue'].hist(bins=50)
plt.title("Distribución de Ingresos")
plt.xlabel("Ingresos")
plt.ylabel("Frecuencia")
plt.show()
```

## Herramientas Utilizadas

A lo largo del desarrollo del proyecto, se han utilizado diversas tecnologías que facilitan el procesamiento y la gestión de los datos:

<div style="display: flex; flex-wrap: wrap; justify-content: center;">
 <img src="https://upload.wikimedia.org/wikipedia/commons/7/74/Kotlin_Icon.png" width="100" height="100">
 <img src="https://upload.wikimedia.org/wikipedia/commons/0/0a/MySQL_textlogo.svg" width="100">
 <img src="https://upload.wikimedia.org/wikipedia/commons/e/e0/Git-logo.svg" width="100">
 <img src="https://upload.wikimedia.org/wikipedia/commons/3/33/Figma-logo.svg" width="100">
 <img src="https://upload.wikimedia.org/wikipedia/commons/6/6a/JavaScript-logo.png" width="100">
</div>
