Открываем новую сессию Apache Spark

`
> val spark = SparkSession 
>       .builder
>       .appName("Apache Spark")
>       .master("local")
>       .getOrCreate()`