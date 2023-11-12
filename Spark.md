## 1. Spark Docker로 설치
    
[[Apache Spark(아파치 스파크) 학습을 위한 도커 환경 셋업하기 (feat. Zeppelin)](https://kadensungbincho.tistory.com/91)](https://kadensungbincho.tistory.com/91)

[[GitHub - big-data-europe/docker-spark: Apache Spark docker image](https://github.com/big-data-europe/docker-spark)](https://github.com/big-data-europe/docker-spark)

[[GitHub - kadensungbincho/de-hands-on](https://github.com/kadensungbincho/de-hands-on)](https://github.com/kadensungbincho/de-hands-on)
    
## 2. Spark

    - Spark 대화형 콘솔 실행하기 → SparkSession
        
        ```bash
        # python
        ./bin/pyspark
        
        # scala
        ./bin/spark-shell
        ```
        
    - SparkSession
        
        Spark 애플리케이션은 SparkSession에 의해 드라이버 프로세스로 제어
        
        - zeppelin에서 SparkSession 구동
            
            가져오려는 cvs파일은 zepplin에 존재해야 한다
            
            ```python
            %pyspark
            flightData2015 = spark.read.option("inferSchema", "true").option("header", "true").csv("/practice-data/data/flight-data/csv/2015-summary.csv")
            ```
            
           <img width="1100" alt="스크린샷 2023-11-12 오후 8 33 30" src="https://github.com/yd-startup-team03/aws_EMR/assets/145730125/692f7ef1-a904-4e07-9bcd-6214d42b84c7">

            
    - partition
        
        병렬로 작업을 수행 → 파티션이라는 청크로 데이터를 분할
        
        파티션 : 클러스터의 물리적 머신에 존재하는 로우의 집합
        
    - explain
        
        DataFrame의 계보나 스파크의 쿼리 실행 계획을 확인할 수 있음
        
        실행 계획은 위에서 아래 방향으로 읽어야함
        
        최종 결과는 가장위, 데이터 소스는 가장아래에 존재
        
        
        <img width="1102" alt="스크린샷 2023-11-12 오후 9 53 53" src="https://github.com/yd-startup-team03/aws_EMR/assets/145730125/61bc06df-3627-44c4-a683-5bc0a1f2f7e6">

        
    - DataFrame vs SQL
        
        Spark는 DataFrame과 SQL query문 두 가지 방법을 통해 데이터를 조회 할 수 있다
        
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
