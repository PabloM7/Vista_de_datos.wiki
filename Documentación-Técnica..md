## Introducción &#x1F539;
Proyecto de análisis y visualización de Programación Avanzada de la carrera de Ciencias de la Computación de la UTPL.
El principal objetivo del proyecto es el análisis exploratorio de datos (EDA) en base a datos coleccionados referentes a una encuesta del empleo en el Ecuador.
Dentro del mismo realizamos el análisis mediante herramientas tales como Apache [Spark](https://spark.apache.org/downloads.html), Apache [Scala](https://docs.scala-lang.org/es/tour/tour-of-scala.html), [Zepellin](https://zeppelin.apache.org/) y [Databricks](https://community.cloud.databricks.com/).

Realizaremos el análisis exploratorio mediante sentencias en lenguaje Scala que nos permitirán adentrarnos dentro del [dataset](http://aplicaciones3.ecuadorencifras.gob.ec/BIINEC-war/index.xhtml;jsessionid=z3VoCRLGAjTpKeMEWrt0aAdI.undefined)y obtener resultados interesantes, Los resultados esperados se crearan a partir del análisis tanto las columnas con datos categóricos y datos numéricos para posteriormente crear [visualizaciones](https://infogram.com/page/choose-the-right-chart-data-visualization) que muestren de mejor manero los resultados de nuestro análisis al dataset.

## Nota &#x1F538;

El presente proyecto fue realizado en Databricks community, el cual tienen mucha semejanza con Apache Zepellin variando en algunas sentencias las cuales se indicaran a continuacion.

## Carga del Dataset. &#x1F539;

**val data = spark** //Todo el dataset se almacena en una variable. 
  
**.read //read** para la lectura del archivo.
 
**.option("InferSchema","true")** // Este linea nos permite inferir el esquema.
 
**.option("header","true")** //Esta opcion permite aparecer las cabeceras de columna.
  
**.option("delimiter","\t")** //Aqui debemos colocar el delimitador de nuestro archivo.
  
**.csv("/FileStore/tables/Datos_ENEMDU_PEA_v2.csv")** //En caso de ser databricks se debe colocar la ruta del archivo almacenado -
Caso contrario colocar la dirección del archivo del directorio.

## Definir el esquema. &#x1F539;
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

## Combinar el esquema &#x1F539;

**val data = spark** //Todo el dataset se almacena en una variable. 
  
**.read //read** para la lectura del archivo.
 
**.schema(myDataSchema)** // Colocamos esta opción para juntar el dataset y el esquema creado por el usuario.
 
**.option("header","true")** //Esta opción permite aparecer las cabeceras de columna.
  
**.option("delimiter","\t")** //Aquí debemos colocar el delimitador de nuestro archivo.
  

## Sentencias. &#x1F539;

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

## Reemplazar Provincias y Cantones &#x1F539;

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
 
## Consultas para la exposición (archivo: Exposicion_final) &#x1F539; 

### Cuantas personas que trabajan para las Fuerzas armadas tienen un  titulo de bachiller?

//Seleccionos la columnas con las que trabajaremos para crear un nuevo dataframe

**val fuerzas = data.select("grupo_ocupacion","nivel_de_instruccion")**

//Aplicamos un condicional where para seleccionar las Fuerzas Armadas y su nivel de Instruccion

//Agrupamos por grupo_ocupacion y realizamos un count para obtener el resultado.

**fuerzas.where($"grupo_ocupacion" === "10 - Fuerzas Armadas" && $"nivel_de_instruccion" ==="06 - Secundaria").groupBy("grupo_ocupacion").count.show(false)**

### Cuantas personas dedicadas a la Agricultura, ganadería caza y silvicultura y pesca tienen ingresos mayores al salario básico?

//Seleccionos la columnas con las que trabajaremos para crear un nuevo dataframe

**val ramas = data.select("rama_actividad","ingreso_laboral")**

//Aplicamos un condicional where para seleccionar la agricultura y el nivel de ingreso

//Agrupamos por rama_actividad y realizamos un count para obtener el resultado.

**ramas.where($"rama_actividad" === "01 - A. Agricultura, ganadería caza y silvicultura y pesca"&& $"ingreso_laboral" >= 400).groupBy("rama_actividad").count.show(false)**

### Cuantas personas dedicadas a la Agricultura, ganadería caza y silvicultura y pesca no tienen ingreso laboral fijo?

//Seleccionos la columnas con las que trabajaremos para crear un nuevo dataframe

**val ramas = data.select("rama_actividad","ingreso_laboral")**

//Aplicamos un condicional where para seleccionar la agricultura y el nivel de ingreso, en este caso nulo

//Agrupamos por rama_actividad y realizamos un count para obtener el resultado.

**ramas.where($"rama_actividad" === "01 - A. Agricultura, ganadería caza y silvicultura y pesca"&& 
$"ingreso_laboral".isNull).groupBy("rama_actividad").count.show(false)**

### Cual es la provincia con más participantes dentro de la encuesta?

////Seleccionos la columnas con las que trabajaremos para crear un nuevo dataframe

**val encuesta = dataf.select("id","nombreprov")**

//Agrupamos el dataframe con nombreprovincia y realizamos un count junto al numero de id

**encuesta.groupBy("nombreprov").count.orderBy(desc("count")).show(1)** // Con el show(1) mostraremos el resultado más alto al estar en orden descendente.

### Cual es el porcentaje de trabajadores menores a 18 años?
**val trabajadores = dataf.select("edad").where($"edad"<18)** //Seleccionamos la columna para el dataframe y realizamos un condicional 

**val por_trabajdores = (trabajadores.count/dataf.count.toDouble)*100** // Realizamos un count de la columna y los dividimos para un count completo del dataset, tambien se debe trasnformar el resultado en double ya que trabajamos con porcentajes.

## Sentencias SQL &#x1F539;

Mediante la sentencia **spark.sql** podemos acceder a realizar consultas SQL dentro de una tabla plana que estará formada por el Dataset.

//Creamos una vista temporal

**data.createOrReplaceTempView("SQL_TABLE")** // El nombre puede ser de la elección del usuario.

Y de esa manera podremos acceder a las consultas SQL

//Emplear SQL y métodos spark/dataframe

**spark.sql("""**
    
      **SELECT estado_civil, sum(ingreso_laboral)**
   
      **FROM SQL_TABLE**
   
      **GROUP BY condicion_actividad**

**""")**
    **.where ("condicion_actividad like '%e%'")**

    **.where("`sum(ingreso_laboral)` < 4500000")**

    **.show(false)**


