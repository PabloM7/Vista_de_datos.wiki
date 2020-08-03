## Introducción
Proyecto de análisis y visualización de Programación Avanzada de la carrera de Ciencias de la Computación de la UTPL.
El principal objetivo del proyecto es el análisis exploratorio de datos (EDA) en base a datos coleccionados referentes a una encuesta del empleo en el Ecuador.
Dentro del mismo realizamos el análisis mediante herramientas tales como Apache [Spark](https://spark.apache.org/downloads.html), Apache [Scala](https://docs.scala-lang.org/es/tour/tour-of-scala.html), [Zepellin](https://zeppelin.apache.org/) y [Databricks](https://community.cloud.databricks.com/).

Realizaremos el análisis exploratorio mediante sentencias en lenguaje Scala que nos permitirán adentrarnos dentro del [dataset](http://aplicaciones3.ecuadorencifras.gob.ec/BIINEC-war/index.xhtml;jsessionid=z3VoCRLGAjTpKeMEWrt0aAdI.undefined)y obtener resultados interesantes, Los resultados esperados se crearan a partir del análisis tanto las columnas con datos categóricos y datos numéricos para posteriormente crear [visualizaciones](https://infogram.com/page/choose-the-right-chart-data-visualization) que muestren de mejor manero los resultados de nuestro análisis al dataset.

## Nota 

El presente proyecto fue realizado en Databricks community, el cual tienen mucha semejanza con Apache Zepellin variando en algunas sentencias las cuales se indicaran a continuacion.

## Carga del Dataset. 

**val data = spark** //Todo el dataset se almacena en una variable. 
  
**.read //read** para la lectura del archivo.
 
**.option("InferSchema","true")** // Este linea nos permite inferir el esquema.
 
**.option("header","true")** //Esta opcion permite aparecer las cabeceras de columna.
  
**.option("delimiter","\t")** //Aqui debemos colocar el delimitador de nuestro archivo.
  
**.csv("/FileStore/tables/Datos_ENEMDU_PEA_v2.csv")** //En caso de ser databricks se debe colocar la ruta del archivo almacenado -
Caso contrario colocar la dirección del archivo del directorio.

## Definir el esquema. 
//Importacion de la libreria types

import org.apache.spark.sql.types._

// El esquema se alamcena en una variable

**val myDataSchema = StructType(**

  **Array(** // Se defienen los nombres de la columna y su tipo de dato acompañado de la palabra True  

        **StructField("id", IntegerType, true),** //IntegerType para datos enteros.

        **StructField("anio", IntegerType, true),**

        **StructField("mes", IntegerType, true),**

        **StructField("provincia", IntegerType, true),**

        **StructField("canton", IntegerType, true),**

        **StructField("area", StringType, true),** // StringType para datos tipo cadena

        **StructField("genero", StringType, true),**

        **StructField("edad", IntegerType, true),**

        **StructField("estado", StringType, true),**

        **StructField("nivel_de_instruccion", StringType, true),**

        **StructField("etnia", StringType, true),**

        **StructField("ingreso_laboral", IntegerType, true),**

        **StructField("condicion_actividad", StringType, true),**

        **StructField("sectorizacion", StringType, true),**

        **StructField("grupo_ocupacion", StringType, true),**

        **StructField("rama_actividad", StringType, true),**

        **StructField("factor_expansion", DoubleType, true)** // DoubleType para datos decimales.

      **));**

## Combinar el esquema 

**val data = spark** //Todo el dataset se almacena en una variable. 
  
**.read //read** para la lectura del archivo.
 
**.schema(myDataSchema)** // Colocamos esta opción para juntar el dataset y el esquema creado por el usuario.
 
**.option("header","true")** //Esta opción permite aparecer las cabeceras de columna.
  
**.option("delimiter","\t")** //Aquí debemos colocar el delimitador de nuestro archivo.
  

## Sentencias. 
**val** - Nos permite crear una variable

**show()** - Se coloca al final de cada sentencia para mostrar los datos

**show(false)** - Muestra todo la longitud de los datos

**show("insertar numero")** - Nos permitirá visualizar un numero exacto de filas

**count()** - Nos permite realizar un conteo

**avg()** - Promedio de una columna(Numérica)

**max()** - Resultado máximo.

**min()** - Resultado mínimo.

**toDouble** - Convertir Integer a Double 

**where($"condición" '===' o '<=' o '>=)** - Nos permite realizar condicionales.

**isNull** - Nos permite seleccionar datos nulos. 

**groupBy("")** - Nos permite agrupar filas comunes

**orderBy("")** - Nos permite ordenar las filas en base a una columna

**orderBy("count")** - Nos permite ordenar las filas en base al numero de conteo de una fila.  

**orderBy(desc("nombre de la columna"))** - Nos permite ordenar las filas de manera descendente en base a la columna seleccionada

**import org.apache.spark.sql.functions._** -- En caso de error con el comando desc, importar esta librería en Databricks

**stat.crosstab** - Nos permite combinar dos tablas del dataset (únicamente 2)

**pivot** - Función similar al crosstab pero nos permite combinar más de dos columnas. 

**agg** - Función de agregación

**stddev** - Función para calcular la desviación estándar. 

//En caso de error en la desviación estándar, importar las siguientes librerías

**import org.apache.spark.mllib.stat.{MultivariateStatisticalSummary, Statistics}** 

**import org.apache.spark.sql.functions.{stddev_samp, stddev_pop}** 

***data.show*** - Mediante esta sentencia podemos mostrar todos los datos del dataset de manera general.(Generalmente se muestran únicamente 20 filas)

***data.select("nombre de la columna").show*** - Sentencia para seleccionar y mostrar una columna del especifica del dataset.

***data.select("nombre de la columna").distinct().show*** - Sentencia para seleccionar y mostrar todos los datos de una columna especifica del dataset.

***data.select("nombre de la columna").groupBy("nombre de la columna").count().show(false)*** - Sentencia para seleccionar, agrupar las filas que tienen los mismos valores, mostrar una columna o varias y contar cada unos de los datos del dataset.

***data.select("nombre de la columna").groupBy("nombre de la columna").count().sort($"count".desc).show(false)*** - Sentencia para seleccionar, agrupar las filas que tienen los mismos valores y mostrar una columna o varias del dataset ordenadas en base al contador que se muestra al final en orden descendente.

***data.groupBy("nombre de la columna").count*** - Agrupar las filas que tienen los mismos valores y contar todos los datos de la columna.

***data.groupBy("nombre de la columna").count().sort(desc("nombre de la columna")).show(false)*** - Sentencia para agrupar las filas que tienen los mismos valores, contar cada unos de los datos  y ordenarlos de manera descendente en base a la columna seleccionada del dataset.

***val dfIngresoLaboral = data.select("nombre columna").where($"nombre columna".isNotNull)*** - Crear una variable para formar un nuevo Dataset.

**data.stat.crosstab("nombre columna","nombre columna").orderBy("nombre columna").show(false)** - Junta dos columnas del dataset, las ordena en base a una columna y muestra toda la longitud de los datos

**data.groupBy("nombre columna").pivot("nombre columna").max("nombre columna").orderBy("nombre columna").show(false)** - Se agrupa una parte del dataset y se realiza un pivot para combinarlos, se muestra la columna con el valor más alto y se ordena en base a una columna 

## Reemplazar Provincias y Cantones 

Dentro del dataset nos encontramos con las columnas cantón y provincia las cuales se encuentra únicamente como códigos, esto nos representara un problema a la hora de realizar consultas y visualizaciones, por lo tanto la mejor opción sera reemplazarlos por sus respectivos nombres.

**1- Realizamos los mismos paso desde lectura hasta la carga del Dataset.**

Como no disponemos informacion sobre los codigos y sus nombres deberemos encontralos [aqui](http://web.educacion.gob.ec/CNIE/pdf/Anexo%20con%20Codificacion.pdf) y deberemos exportar esos datos a un excel(los archivos también se encuentran dentro del proyecto en git-hub) referente a los nombres y códigos.

**2- Cargamos los archivos en el entorno**

Provincias

val provinces = spark

  .read

  .option("InferSchema","true")

  .option("header","true")

  .option("delimiter","\t")

  .csv("/FileStore/tables/provincias.csv") 

Cantones

val cantones = spark

  .read

  .option("InferSchema","true")

  .option("header","true")

  .option("delimiter","\t")

  .csv("/FileStore/tables/cantones.csv")

**3- Utilizamos la funciones inner para combinar las columnas**

val Innerprovinces = data.join(provinces, datas("provincia") === provinces("codigoprov"), "inner")

val Innercantones = data.join(cantones, data("canton") === cantones("idcanton"), "inner")

**4- Eliminamos las columnas que se encuentran de sobra.**

val dataf = Innerprovinces.drop("provincia")

val dataf = Innercantones.drop("idcanton")  

Finalmente se añadirán estas nuevas columnas al Dataset.

## Visualizaciones

Similar a la función (z.show) de Apache Zeppelin en Databricks tenemos la opción (display) la cual nos permitirá insertar las tablas dinámicas y gráficas.

**display(sentencia)** 
 
## Consultas para la exposición (archivo:Final)

### Cuantas personas que trabajan para las Fuerzas armadas tienen un  titulo de bachiller?  

//Seleccionos la columnas con las que trabajaremos para crear un nuevo dataframe

**val fuerzas = data.select("grupo_ocupacion","nivel_de_instruccion")**

//Aplicamos un condicional where para seleccionar las Fuerzas Armadas y su nivel de Instruccion

//Agrupamos por grupo_ocupacion y realizamos un count para obtener el resultado.

**fuerzas.where($"grupo_ocupacion" === "10 - Fuerzas Armadas" && $"nivel_de_instruccion" ==="06 - Secundaria").groupBy("grupo_ocupacion").count.show(false)**

### Visualización 

val fuerzas2 = data.select("grupo_ocupacion","nivel_de_instruccion").where($"grupo_ocupacion" === "10 - Fuerzas Armadas")**//Seleccion del nuevo Dataframe

**fuerzas2.groupBy("nivel_de_instruccion").count.sort(desc("count")).show(false) //Se agrupa por el nivel de instruccion y se realiza el conteno para ordenarlo de manera descendente

**display(fuerzas2.groupBy("nivel_de_instruccion").pivot("grupo_ocupacion").count.orderBy("nivel_de_instruccion"))//Uso de la funcion display para crear las visualizaciones**

### ¿Los trabajadores agrícolas y ganaderos tienen una buena remuneración por su trabajo?

//Ingreso laboral de trabajadores mayor al salario basico

//Seleccionos la columnas con las que trabajaremos para crear un nuevo dataframe

**val ramas = data.select("rama_actividad","ingreso_laboral")**

//Aplicamos un condicional where para seleccionar la agricultura y el nivel de ingreso

//Agrupamos por rama_actividad y realizamos un count para obtener el resultado.

**ramas.where($"rama_actividad" === "01 - A. Agricultura, ganadería caza y silvicultura y pesca"&& $"ingreso_laboral" >= 400).groupBy("rama_actividad").count.show(false)**

### Ingreso laboral de trabajadores menor al salario básico

//Seleccionos la columnas con las que trabajaremos para crear un nuevo dataframe

**val ramas = data.select("rama_actividad","ingreso_laboral")**

//Aplicamos un condicional where para seleccionar la agricultura y el nivel de ingreso

//Agrupamos por rama_actividad y realizamos un count para obtener el resultado.

**ramas.where($"rama_actividad" === "01 - A. Agricultura, ganadería caza y silvicultura y pesca"&& $"ingreso_laboral" < 400).groupBy("rama_actividad").count.show(false)**

### Trabajadores sin ingreso laboral fijo

//Seleccionamos la columnas con las que trabajaremos para crear un nuevo dataframe

**val ramas = data.select("rama_actividad","ingreso_laboral")**

//Aplicamos un condicional where para seleccionar la agricultura y el nivel de ingreso, en este caso nulo

//Agrupamos por rama_actividad y realizamos un count para obtener el resultado.

**ramas.where($"rama_actividad" === "01 - A. Agricultura, ganadería caza y silvicultura y pesca"&& 
$"ingreso_laboral".isNull).groupBy("rama_actividad").count.show(false)**

### Visualización 

//Se requieren dos variables porque es necesario colocar varios condicionales

**val empleados = dataf.select("rama_actividad","anio","ingreso_laboral").where($"rama_actividad"==="01 - A. Agricultura, ganadería caza y silvicultura y pesca")**

**val empleados2 = empleados.where($"ingreso_laboral".isNull)**//Condicion para mostrar los datos que no tienen sueldo fijo

**display(empleados2.groupBy("anio").pivot("rama_actividad").count.orderBy("anio"))**//Uso de display para crear la visualizacion 

### ¿Cuál es la provincia con más participantes dentro de la encuesta?

**val encuesta = dataf.select("nombreprov")//Seleccion de las columnas para el nuevo Dataset**

**encuesta.groupBy("nombreprov").count.orderBy(desc("count"))**.show(1)// Mediante el show(1) solo se nos mostrara la fila más alta

### Visualización

//Seleccionos la columnas con las que trabajaremos para crear un nuevo dataframe

**val encuesta = dataf.select("nombreprov").where($"nombreprov"==="Guayas" || $"nombreprov"==="Pichincha" || $"nombreprov"==="Tungurahua" || 
$"nombreprov"==="Manabí"|| $"nombreprov"==="Cotopaxi"|| $"nombreprov"==="El Oro" || $"nombreprov"==="Azuay")**

//Agrupamos el dataframe con nombreprovincia, realizamos y ordenamos mediante  un count 

**display(encuesta.groupBy("nombreprov").count.orderBy(desc("count")))** //En este caso se mostraran las 7 provincias que más aportan a la encuesta. 

### ¿Cuantos trabajadores menores de 18 existen en la encuesta y a que se dedican?

**val encuestados = dataf.select("edad").where($"edad"<18)**// Seleccion del nuevo Dataset junto al condicional en la columna edad

**val por_trabajos = (encuestados.count)**//Count para mostrar el total de la consulta

### Visualización 

**val trabajadores = dataf.select("edad","condicion_actividad").where($"edad"<18)**//Seleccionamos la columna para el dataframe y realizamos un condicional 

**display(trabajadores.groupBy("condicion_actividad").pivot("edad").count)**

## Sentencias SQL 

Mediante la sentencia **spark.sql** podemos acceder a realizar consultas SQL dentro de una tabla plana que estará formada por el Dataset.

//Creamos una vista temporal

**data.createOrReplaceTempView("SQL_TABLE")** // El nombre puede ser de la elección del usuario.

Y de esa manera podremos acceder a las consultas SQL

//Emplear SQL y métodos spark/dataframe

**spark.sql("""**
    
    **SELECT nombreprov as Provincia, count(*)** 
   
    **FROM SQL_TABLE**
    
    **GROUP BY nombreprov**

**""")**
    
    **.where ("nombreprov like '%Guayas%'")**
   
    **.show(1)**

//Emplear SQL y métodos spark/dataframe

**spark.sql("""**
    
    **SELECT rama_actividad, Count(*)**
    
   **FROM SQL_TABLE**
    
   **GROUP BY rama_actividad**

**""")**
    
     **.where ("rama_actividad like '%01 - A. Agricultura, ganadería caza y silvicultura y pesca%'")**
    
     **.show(false)**

//Emplear SQL y métodos spark/dataframe

**spark.sql("""**
    
    **SELECT edad, Count(*)**
   
    **FROM SQL_TABLE**
   
    **GROUP BY edad**

**""")**
    
     **.where("`edad` < 18")**
    
     **.show(false)**


