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





## Métodos de Inserción en la Base de Datos
Para empeza utilizaremos la creación de nuestras tablas dependiendo de nuestro modelo ya analizado anteriormente 
```scala
val collection = tablaCollection(dm8).distinctBy(_._1)

val pelicula = tablaPelicula(dm8).distinctBy(_._1)

val genero = tablaGenero(dm8).distinctBy(_._1)
val pelicula_genero = tablaPeliculaGenero(dm8).distinctBy(x => (x._1, x._2))

val idioma = tablaLanguages(dm8).distinctBy(_._1)
val pelicula_idioma = tablaPeliculaIdioma(dm8).distinctBy(x => (x._1, x._2))

val pais = tablaCountries(dm8).distinctBy(_._1)
val pelicula_pais = tablaPeliculaPais(dm8).distinctBy(x => (x._1, x._2))

val productora = tablaCompanies(dm8).distinctBy(_._1)
val pelicula_productora = tablaPeliculaProductora(dm8).distinctBy(x => (x._1, x._2))

val empleado = tablaEmpleado(dm8).distinctBy(x => x._1)
val job_depart = tablaJobDepart(dm8).distinctBy(x => x._1)
val pelicula_empleado = tablaPeliculaEmpleado(dm8).distinctBy(x => (x._1, x._2))

val actor = tablaActor(dm8).distinctBy(x => x._1)
val pelicula_actor = tablaPeliculaCast(dm8).distinctBy(x => (x._1, x._2))

val keyword = tablaKeywords(dm8).distinctBy(x => x._1)
val pelicula_keyword = tablaPeliculaKeywords(dm8).distinctBy(x => (x._1, x._2))

val usuario = tablaUsuario(dm8).distinctBy(x => x._1)
```



Además ocuparemos tambíen imports importantes cómo la libreria de Tototoshi


```scala
import com.github.tototoshi.csv._
import java.io.File

object LectorCSV {
  def Lectura(): List[Map[String, String]] = {
    implicit object MiFormato extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    val pathMoviesBIG: String = "D:\\yeped\\Escritorio\\pi_movies_complete.csv"
    // val pathMoviesBIG: String = "D:\\yeped\\Escritorio\\pi_movies_small.csv"
    
    val reader = CSVReader.open(new File(pathMoviesBIG))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()
    
    // dataMap.foreach(println)
    
    dataMap
  }
}

```

## Análisis Exploratorio de Datos (EDA)

El *Exploratory Data Analysis (EDA)* permite comprender la distribución y tendencias de los datos. Se utilizan herramientas como *Python (Pandas, Matplotlib)* para generar visualizaciones y detectar valores atípicos.

Ejemplo de análisis de valores nulos:

## Funciones de Limpieza 

```scala
 def trimeador(dataMap: List[Map[String, String]]): List[Map[String, String]] = {
    val dataLimpia = dataMap.map { mapa =>
      mapa.map (
        (llave, valor) => (llave, valor.trim)
      )
    }
    dataLimpia
  }

  def nulleador(dataMap: List[Map[String, String]]): List[Map[String, String]] = {
    val dataLimpia = dataMap.map { mapa =>
      mapa.map(
        (llave, valor) =>  if (valor.isEmpty) (llave, "NULL") else (llave, valor)
      )
    }
    dataLimpia
  }


  def eliminarRepetidos( columna: String,dataMap: List[Map[String, String]]): List[Map[String, String]] = {

    val dataLimpia = dataMap.groupBy(_.get(columna)).values.map(_.head).toList
    dataLimpia
```

## Limpiador De Datos JSON


## Conexion Al DataBase

```scala
import PobladorFINAL.escapeSQL
import doobie.*
import doobie.implicits.{toSqlInterpolator, *}
import cats.*
import cats.effect.*
import cats.implicits.*
import cats.effect.unsafe.implicits.global

object ConstructorBD {
  def construir(): Unit = {
    val xa = Transactor.fromDriverManager[IO](
      driver = "com.mysql.cj.jdbc.Driver", // JDBC driver
      url = "jdbc:mysql://localhost:3306",//      /practicaprografunc", // URL de conexión
      user = "root", // Nombre de la base de datos
      password = "935475", // Password
      logHandler = None // Manejo de la información de Log
    )
    val x = crear().transact(xa).unsafeRunSync()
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
