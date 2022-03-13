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


Результат вызова метода 
`+--------------------+--------------------+--------------------+-------------------+--------------------+`
`|              userId|             eventId|           eventType|          eventTime|          attributes|`
`+--------------------+--------------------+--------------------+-------------------+--------------------+`
`|6774cb53-ee3d-404...|27a58b66-8e67-4ec...|            app_open|2020-12-24 02:19:15|{'campaign_id': 4...|`
`|6774cb53-ee3d-404...|53795b82-359a-480...|      search_product|2020-12-24 02:25:03|                null|`
`|6774cb53-ee3d-404...|90211b76-6a09-436...|view_product_details|2020-12-24 02:27:16|                null|`
`|6774cb53-ee3d-404...|ca43383e-e305-4e2...|            purchase|2020-12-24 02:31:42|{'purchase_id': '...|`
`|6774cb53-ee3d-404...|29732e99-11aa-4c5...|           app_close|2020-12-24 02:36:42|                null|`
`|e1345f75-afa0-4aa...|fa3d6fd5-1633-4ef...|            app_open|2020-12-06 00:58:46|{'campaign_id': 6...|`
`|e1345f75-afa0-4aa...|942415d7-1edd-4b5...|      search_product|2020-12-06 01:07:29|                null|`
`|e1345f75-afa0-4aa...|b8397003-84ea-488...|view_product_details|2020-12-06 01:11:07|                null|`
`|e1345f75-afa0-4aa...|69bbd4cf-a0d8-4ab...|            purchase|2020-12-06 01:13:14|{'purchase_id': '...|`
`|e1345f75-afa0-4aa...|0eb23229-f154-433...|           app_close|2020-12-06 01:17:14|                null|`
`|49662b95-6f8c-4b9...|3dfcb87e-f03a-44e...|            app_open|2020-11-20 06:24:00|{'campaign_id': 3...|`
`|49662b95-6f8c-4b9...|0debdc88-db53-4d1...|      search_product|2020-11-20 06:31:02|                null|`
`|49662b95-6f8c-4b9...|25b717e2-e1e5-446...|view_product_details|2020-11-20 06:34:13|                null|`
`|49662b95-6f8c-4b9...|cc6e5404-4e0d-487...|            purchase|2020-11-20 06:38:03|{'purchase_id': '...|`
`|49662b95-6f8c-4b9...|c781deff-ad48-464...|           app_close|2020-11-20 06:42:03|                null|`
`|13d75ae7-4ee1-4a0...|c0ff4f26-0db4-4ef...|            app_open|2020-11-15 07:48:47|{'campaign_id': 5...|`
`|13d75ae7-4ee1-4a0...|9ef0bb4d-d43e-4f4...|      search_product|2020-11-15 07:55:39|                null|`
`|13d75ae7-4ee1-4a0...|3fdf2c1b-30ae-480...|view_product_details|2020-11-15 07:58:43|                null|`
`|13d75ae7-4ee1-4a0...|61ebe590-7446-4f4...|            purchase|2020-11-15 08:02:43|{'purchase_id': '...|`
`|13d75ae7-4ee1-4a0...|58db86f6-0dbd-419...|           app_close|2020-11-15 08:03:43|                null|`
`+--------------------+--------------------+--------------------+-------------------+--------------------+`