Открываем новую сессию Apache Spark

> `val spark = SparkSession 
>       .builder
>       .appName("Apache Spark")
>       .master("local")
>       .getOrCreate()`

Загружаем файлы 
   > ` val df_app_clickstream = readFile(spark,"csv","src/resources/capstone-dataset/mobile_app_clickstream/*")`
>     `val df_user_purchases =readFile(spark,"csv","src/resources/capstone-dataset/user_purchases/*")`