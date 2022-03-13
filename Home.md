Открываем новую сессию Apache Spark

> `val spark = SparkSession 
>       .builder
>       .appName("Apache Spark")
>       .master("local")
>       .getOrCreate()`

Загружаем файлы 
> ` val df_app_clickstream = readFile(spark,"csv","src/resources/capstone-dataset/mobile_app_clickstream/*")`
> `val df_user_purchases =readFile(spark,"csv","src/resources/capstone-dataset/user_purchases/*")`

Для этого вызываем метод readFile который находится в объекте DataFrames  передаем  в параметры открытую сессию spark, тип файлов ,  путь до файлов

 > `def readFile(spark: SparkSession, format: String, path: String): DataFrame = {`
>     `val df = spark.read.format(format).options(Map("inferSchema" -> "true", "sep" -> ",", "header" -> "true")).csv(path)`
>     `df`
>   `}`