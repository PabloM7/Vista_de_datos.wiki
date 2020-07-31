### Introducción &#x1F534;
Proyecto de análisis y visualización de Programación Avanzada de la carrera de Ciencias de la Computación de la UTPL.
El principal objetivo del proyecto es el análisis exploratorio de datos (EDA) en base a datos coleccionados referentes a una encuesta del empleo en el Ecuador.
Dentro del mismo realizamos el análisis mediante herramientas tales como Apache [Spark](https://spark.apache.org/downloads.html), Apache [Scala](https://docs.scala-lang.org/es/tour/tour-of-scala.html), [Zepellin](https://zeppelin.apache.org/) y [Databricks](https://community.cloud.databricks.com/).

Realizaremos el análisis exploratorio mediante sentencias en lenguaje Scala que nos permitirán adentrarnos dentro del [dataset](http://aplicaciones3.ecuadorencifras.gob.ec/BIINEC-war/index.xhtml;jsessionid=z3VoCRLGAjTpKeMEWrt0aAdI.undefined)y obtener resultados interesantes, Los resultados esperados se crearan a partir del análisis tanto las columnas con datos categóricos y datos numéricos para posteriormente crear [visualizaciones](https://infogram.com/page/choose-the-right-chart-data-visualization) que muestren de mejor manero los resultados de nuestro análisis al dataset.
### Carga del Dataset. &#x1F534;
**val data = spark** -
Creación de una variable para comenzar la carga del dataset

**.read** - 
Se utiliza el método *read* para leer el archivo.
 
**.option("InferSchema","true")** -
Se procede a enviar varias opciones para la lectura del archivo, en este caso se procede a inferir el esquema.

**.option("header","true")** -
Mediante esta linea aparecerán los títulos de cada columna en la carga del archivo.

**.option("delimiter","\t")** - 
Especificamos como se encuentra delimitado el archivo para evitar errores en la carga del archivo ya sea una ',' , ';' o un espacio(\t).

**.csv("/FileStore/tables/Datos_ENEMDU_PEA_v2.csv")** -
Finalmente colocamos la dirección donde se encuentra almacenado el archivo

### Definir el esquema. &#x1F534;

***import org.apache.spark.sql.types._***

***val myDataSchema = StructType(Array(***

***StructField("id", IntegerType, true),***

### Combinar el esquema &#x1F534;

.schema(myDataSchema)

### Sentencias. &#x1F534;
***data.show*** - 
Mediante esta sentencia podemos mostrar todos los datos del dataset de manera general.

***data.select("nombre de la columna").show*** - Sentencia para seleccionar y mostrar una columna del especifica del dataset.

***data.select("nombre de la columna").distinct().show*** - Sentencia para seleccionar y mostrar todos los datos de una columna especifica del dataset.

***data.select("nombre de la columna").groupBy("nombre de la columna").count().show(false)*** - Sentencia para seleccionar, agrupar las filas que tienen los mismos valores, mostrar una columna o varias y contar cada unos de los datos del dataset.

***data.select("nombre de la columna").groupBy("nombre de la columna").count().sort($"count".desc).show(false)*** - Sentencia para seleccionar, agrupar las filas que tienen los mismos valores y mostrar una columna o varias del dataset ordenadas en base al contador que se muestra al final en orden descendente.

***data.groupBy("nombre de la columna").count*** - Agrupar las filas que tienen los mismos valores y contar todos los datos de la columna.

***data.groupBy("nombre de la columna").count().sort(desc("nombre de la columna")).show(false)*** - Sentencia para agrupar las filas que tienen los mismos valores, contar cada unos de los datos  y ordenarlos de manera descendente en base a la columna seleccionada del dataset.

***val dfIngresoLaboral = data.select("nombre columna").where($"nombre columna".isNotNull)*** - Crear una variable para formar un nuevo Dataset.



