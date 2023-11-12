- Spark Docker로 설치
    
    [[Spark 설치](https://www.notion.so/Spark-884632c2ff634faca732bd540b541f40?pvs=21)](https://www.notion.so/Spark-884632c2ff634faca732bd540b541f40?pvs=21)
    
- Spark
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
            
            ![스크린샷 2023-11-12 오후 8.33.30.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ec4b0f50-06a6-450e-9bc3-47d401d246e4/4624342d-bad8-432f-b516-bf598d27c533/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-11-12_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_8.33.30.png)
            
    - partition
        
        병렬로 작업을 수행 → 파티션이라는 청크로 데이터를 분할
        
        파티션 : 클러스터의 물리적 머신에 존재하는 로우의 집합
        
    - explain
        
        DataFrame의 계보나 스파크의 쿼리 실행 계획을 확인할 수 있음
        
        실행 계획은 위에서 아래 방향으로 읽어야함
        
        최종 결과는 가장위, 데이터 소스는 가장아래에 존재
        
        ![스크린샷 2023-11-12 오후 9.53.53.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ec4b0f50-06a6-450e-9bc3-47d401d246e4/4aa8dd28-9a88-4cfd-bb65-eaf301e3b2a0/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-11-12_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.53.53.png)
        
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
        
        ![스크린샷 2023-11-12 오후 10.15.57.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ec4b0f50-06a6-450e-9bc3-47d401d246e4/0bbbdfb9-684d-4d30-b93f-8093daf931e2/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-11-12_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.15.57.png)