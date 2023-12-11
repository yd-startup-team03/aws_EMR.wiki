# 1. 목적

EMR Serverless 에 spark job을 scala로 제출하려면, 
.jar 로 compile한 파일이 필요하다.




### 1. 인텔리제이 사용

Scala 설치 / EMR env와 세팅을 맞춰줌
![emr-serverless-scala-1](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/139e3e5b-cb6e-416e-aa04-e84571bb3e8f)


### 2. jar compile

다음과 같이 sbt 파일을 작성 

![스크린샷 2023-12-11 오후 6 35 54](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/f5f65884-1865-4684-93a3-edb31929d96d)
![스크린샷 2023-12-11 오후 6 36 17](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/aa597a1e-cba8-4a01-8f1b-33b2416ce5c7)


### 3. src -> main -> scala / spark.scala 작성

```
import org.apache.spark.sql.{SparkSession, functions => F}
import org.apache.spark.sql.types._
import spark.implicits._


object MainApp {

  def main(args: Array[String]): Unit = {

    val parser = new scopt.OptionParser[Config]("ChasagoLog") {
      head("ChasagoLog", "1.0")
      opt[String]("path").action((x, c) => c.copy(path = x)).text("파일 경로의 추가 부분")
      opt[String]("token").action((x, c) => c.copy(token = x)).text("slack token")
    }

    parser.parse(args, Config()) match {
      case Some(config) =>

        val basePath = "s3://taehun-s3-bucket-230717/"
        val s3Path = basePath + config.path + "/*"
        val token = config.token

        val spark = SparkSession.builder.appName(s"${config.path}/chasago_log_app").getOrCreate()
        

        val contextPageSchema = StructType(Array(StructField("url", StringType, true)))

        val contextSchema = StructType(Array(
          StructField("userAgent", StringType, true),
          StructField("ip", StringType, true),
          StructField("locale", StringType, true),
          StructField("page", contextPageSchema, true)
        ))

        val propertiesButtonSchema = StructType(Array(
          StructField("name", StringType, true),
          StructField("hospital", ArrayType(StringType), true)
        ))

        val propertiesActionSchema = StructType(Array(
          StructField("name", StringType, true),
          StructField("hospital", ArrayType(StringType), true)
        ))

        val propertiesPropertiesSchema = StructType(Array(
          StructField("hospitalId", StringType, true),
          StructField("pageName", StringType, true),
          StructField("routeName", StringType, true),
          StructField("to", StringType, true)
        ))

        val propertiesSchema = StructType(Array(
          StructField("path", StringType, true),
          StructField("page", StringType, true),
          StructField("button", propertiesButtonSchema, true),
          StructField("action", propertiesActionSchema, true),
          StructField("properties", propertiesPropertiesSchema, true)
        ))

        val overallSchema = StructType(Array(
          StructField("anonymousId", StringType, true),
          StructField("context", contextSchema, true),
          StructField("messageId", StringType, true),
          StructField("hospitalId", StringType, true),
          StructField("properties", propertiesSchema, true),
          StructField("event", StringType, true),
          StructField("timestamp", StringType, true),
          StructField("type", StringType, true),
          StructField("userId", StringType, true)
          // StructField("partition_0", StringType, true) // 임시
        ))

        var df = spark.read.option("mergeSchema", "true").schema(overallSchema).json(s3Path)
        df = df.cache()

        df = df.withColumn("timestamp_cov", col("timestamp").cast("timestamp"))
          .withColumn("utc_timestamp", F.to_utc_timestamp(col("timestamp_cov"), "UTC"))
          .withColumn("kst_timestamp", F.from_utc_timestamp(col("utc_timestamp"), "Asia/Seoul"))
          .withColumn("add_kst_timestamp", F.date_add(col("kst_timestamp"), 1))
          .withColumn("ywd", F.date_sub(F.date_trunc("week", col("add_kst_timestamp")), 1))
          .withColumn("yw", F.concat(F.year(col("add_kst_timestamp")), F.lit("-"), F.weekofyear(col("add_kst_timestamp")).cast("string")))
          .withColumn("ym", F.date_format(col("timestamp"), "yyyy-MM").cast("string"))
          .withColumn("ymd", F.date_format(col("timestamp"), "yyyy-MM-dd").cast("string"))
        df = df.selectExpr(
               "anonymousId",
               "context.userAgent AS context_useragent",
               "context.ip AS context_ip",
               "context.locale AS context_locale",
               "context.page.url AS context_page_url",
               "context",
               "messageId",
               "properties.path AS properties_path",
               "properties.page AS properties_page",
               "properties.button.name AS properties_button_name",
               "properties.action.name AS properties_action_name",
               "properties.action.hospital[0] AS properties_action_hospital_id",
               "properties.action.hospital[1] AS properties_action_hospital_name",
               "properties.button.hospital[0] AS properties_button_hospital_num",
               "properties.button.hospital[1] AS properties_button_hospital_name",
               "properties.properties.hospitalid AS properties_properties_hospitalid", 
               "properties.properties.pagename AS properties_properties_pagename",
               "properties.properties.routename AS properties_properties_routename",
               "properties.properties.to AS properties_properties_to",
               "properties",
               "event",
               "kst_timestamp AS timestamp",
               "yw",
               "ywd",
               "ym",
               "ymd",
               "type",
               "userId"
          // "partition_0"
        )

        val savePath = s"s3://taehun-s3-bucket-230717/csv/${config.path}"

        df.write.mode("overwrite").json(savePath)

      case None =>
    }

  }
}

case class Config(path: String = "", token: String = "")

```

터미널에서 명령어 실행

```
sbt compile

sbt run

sbt assembly

```

project 폴더 하위에 .jar 파일이 컴파일 된 걸 확인.

### 4. Job submit

기존 .py 파일만 .jar 파일로 변경 후 동일한 데이터 처리 작업 실행
![scala](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/4f22d2ce-749f-44c7-9599-2d94bfdc1e7a)
![pyspark_UI](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/29e1b9b2-18fe-4e7d-86e5-2b3c5943e28c)

다음과 같이 pyspark 와 scala의 성능을 비교가 가능하다.






