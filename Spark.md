## 1. Spark Docker로 설치
    
* [Apache Spark(아파치 스파크) 학습을 위한 도커 환경 셋업하기 (feat. Zeppelin)](https://kadensungbincho.tistory.com/91)

* [GitHub - big-data-europe/docker-spark: Apache Spark docker](https://github.com/big-data-europe/docker-spark)

* [GitHub - kadensungbincho/de-hands-on](https://github.com/kadensungbincho/de-hands-on)
    
## 2. Spark
1) Spark 대화형 콘솔 실행하기 → SparkSession
        
        bash
        # python
        ./bin/pyspark

        # scala
        ./bin/spark-shell
        

2) SparkSession
        
    * Spark 애플리케이션은 SparkSession에 의해 드라이버 프로세스로 제어

    * zeppelin에서 SparkSession 구동 (가져오려는 cvs파일은 zepplin에 존재해야 한다)
            
        ```python
        %pyspark
        flightData2015 = spark.read.option("inferSchema", "true").option("header", "true").csv("/practice-data/data/flight-data/csv/2015-summary.csv")
        ```
       
            
        <img width="1100" alt="스크린샷 2023-11-12 오후 8 33 30" src="https://github.com/yd-startup-team03/aws_EMR/assets/145730125/692f7ef1-a904-4e07-9bcd-6214d42b84c7">

            
3) partition
        
    - 병렬로 작업을 수행 → 파티션이라는 청크로 데이터를 분할
        
    - 파티션 : 클러스터의 물리적 머신에 존재하는 로우의 집합
        

4) explain
        
    - DataFrame의 계보나 스파크의 쿼리 실행 계획을 확인할 수 있음
        
    - 실행 계획은 위에서 아래 방향으로 읽어야함
        
    - 최종 결과는 가장위, 데이터 소스는 가장아래에 존재
        
        
      <img width="1102" alt="스크린샷 2023-11-12 오후 9 53 53" src="https://github.com/yd-startup-team03/aws_EMR/assets/145730125/61bc06df-3627-44c4-a683-5bc0a1f2f7e6">

        

5) DataFrame vs SQL
        
    - Spark는 DataFrame과 SQL query문 두 가지 방법을 통해 데이터를 조회 할 수 있다
        
        ```python
        %spark.pyspark
        
        # DataFrame을 사용하는 경우
        flightData2015\
            .groupBy("DEST_COUNTRY_NAME")\
            .sum("count")\
            .withColumnRenamed("sum(count)", "destination_total")\
            .sort(desc("destination_total"))\
            .limit(5)\
            .show()
        
        # SQL을 사용하는 경우
        maxSql = spark.sql("""
        SELECT DEST_COUNTRY_NAME, sum(count) as destination_total
        FROM flight_data_2015
        GROUP BY DEST_COUNTRY_NAME
        ORDER BY sum(count) DESC
        LIMIT 5
        """)
        
        maxSql.show()
        ```
        
        
        <img width="1108" alt="스크린샷 2023-11-12 오후 10 15 57" src="https://github.com/yd-startup-team03/aws_EMR/assets/145730125/2523b270-48be-4170-90bf-dade01a249e4">

6) 스키마 정의하기
    
    ![스크린샷 2023-11-15 오후 9.32.23.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ec4b0f50-06a6-450e-9bc3-47d401d246e4/7687c67f-df61-4e97-b5cb-147b98ef1dbb/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-11-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.32.23.png)
    
    - 여러 개의 StructField 타입 필드로 구성된  StructType
        
        ```python
        %spark.pyspark
        
        from pyspark.sql.type import StructField, StructType, StringType, LongType
        
        # columns의 Datatype을 정해줌
        myMannualSchema = StructType([
            StructField("DEST_COUNTRY_NAME", StringType(), True), # column명, Datatype, null값을 가질수 있는지
            StructField("DEST_COUNTRY_NAME", StringType(), True),
            StructField("count", LongType(), False, metadata={"hello":"world"}) # metadata는 해당 컬럼과 관련된 정보
        ])
        
        df = spark.read.format("json").schema(myManualSchema).load("/path/of/file.json")
        ```
        

7) 컬럼과 표현식
    - 표현식 : DataFrame 레코드의 여러 값에 대한 트랜스포메이션 집합, 표현식으로 DataFrame의 컬럼을 선택, 조작, 제거할 수 있다
    - 컬럼
        
        ```python
        %spark.pyspark
        
        from pyspark.sql.functions import col, column
        
        # 둘다 같은 표현
        col("somColumnName")
        column("somColumnName")
        
        # 표현식으로 컬럼 표현
        # 다음은 다 같은 표현
        expr("someCol - 5")
        col("someCol") - 5
        expr("someCol") - 5
        ```
        
8) DataFrame 컬럼에 접근
    
    ```python
    %spark.pyspark
    
    df = spark.read.format("json").load("/path/of/the/file.json")
    
    df.columns
    ```
    
    ![스크린샷 2023-11-15 오후 9.51.12.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ec4b0f50-06a6-450e-9bc3-47d401d246e4/f63a3956-6874-4507-8dee-17610b259e4a/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-11-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.51.12.png)
    
9) Row 생성
    
    ```python
    %spark.pyspark
    
    from pyspark.sql import Row
    
    myRow = Row("Hello". None, 1, False) # 아직 DataFrame 형태로 만들어지지 않아서 표 형태로 볼 수 없다
    ```
    
    - 마치 리스트 조회하는것 처럼 조회가 가능하다
        
        ![스크린샷 2023-11-15 오후 9.55.01.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ec4b0f50-06a6-450e-9bc3-47d401d246e4/be0cd39e-6d2f-4598-b58a-eed94a3ac22a/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-11-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.55.01.png)
        
    
10) DataFrame 생성하기
    
    ```python
    %spark.pyspark
    
    from pyspark.sql import Row
    from pyspark.sql.types import StructField, StructType, StringType, LongType
    
    myManualSchema = StructType([
        StructField("some", StringType(), True),
        StructField("col", StringType(), True),
        StructField("names", StringType(), False),
    ])
    
    # Row 만들기
    myRow = Row("Hello", None, 1)
    
    # 만든 Row를 DataFrame 형태로 만들어줌
    myDf = spark.createDataFrame([myRow], myManualSchema)
    
    myDF.show()
    ```
    
    ![스크린샷 2023-11-15 오후 10.05.15.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ec4b0f50-06a6-450e-9bc3-47d401d246e4/6e149773-26c1-42bf-a23b-4ccad6a400e9/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-11-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.05.15.png)
    
11) DataFrame에서 특정 컬럼 값들만 가져오기
    - select
        
        ```python
        %spark.pyspark
        
        df = spark.read.format("json").load("/path/of/the/file.json")
        df.createOrReplaceTempView("dfTable") # 읽어온 json 파일을 dfTable이라는 이름으로 테이블이 생성됨
        
        df.select("DEST_COUNTRY_NAME").show(2)
        df.select("DEST_COUNTRY_NAME", "ORIGIN_COUNTRY_NAME").show(2)
        
        # 다양한 column 참조 방법
        from pyspark.sql.functions import expr, col, column
        df.select(
            expr("DEST_COUNTRY_NAME"),
            col("DEST_COUNTRY_NAME"),
            column("DEST_COUNTRY_NAME")
        ).show(2)
        ```
        
        ![스크린샷 2023-11-15 오후 10.12.32.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ec4b0f50-06a6-450e-9bc3-47d401d246e4/ea1b1259-5816-45b5-9aea-5289ba0f312f/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-11-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.12.32.png)
        
    
    - expr : 단순 컬럼 참조나 문자열을 이용해 컬럼명을 참조할 수 있다
        
        ```python
        %spark.pyspark
        
        df.select(expr("DEST_COUNTRY_NAME AS destination")).show(2)
        
        # 위의 표현을 selectExpr 메서드 하나로 표현할 수 있다
        df.selectExpr("DEST_COUNTRY_NAME as destination").show(2)
        ```
        
        ![스크린샷 2023-11-15 오후 10.19.16.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ec4b0f50-06a6-450e-9bc3-47d401d246e4/b0c9101c-962b-497d-9518-1acf912012b5/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-11-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.19.16.png)
        
        ```python
        %spark.pyspark
        
        # 전체 DataFrame에서 DEST_COUNTRY_NAME과 ORIGIN_COUNTRY_NAME이 같은지 확인
        df.selectExpr(
            "*",
            "(DEST_COUNTRY_NAME = ORIGIN_COUNTRY_NAME) as withinCountry"
        ).show(2)
        
        # 컬럼에 대한 집계
        df.selectExpr("avg(count)", "count(distinct(DEST_COUNT_NAME))").show(2)
        
        ```
        
        ![스크린샷 2023-11-15 오후 10.24.29.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ec4b0f50-06a6-450e-9bc3-47d401d246e4/cc497501-022a-4ede-9a46-d571c3cec103/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-11-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.24.29.png)