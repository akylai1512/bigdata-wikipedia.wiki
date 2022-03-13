Открываем новую сессию Apache Spark

`val spark = SparkSession \n
      .builder\n
      .appName("Apache Spark")\n
      .master("local")\n
      .getOrCreate()`