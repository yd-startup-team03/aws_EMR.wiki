
## 2 . lr Local Test  (lr 모델 및 서비스 변경 : 지연확률 -> ArrDelay 예측 모델 )

1) 필요 라이브러리 및 random_seed 설정
```
import os
import pandas as pd
import numpy as np

from pyspark.sql.functions import round

from pyspark.sql.functions import col
from pyspark.sql import SparkSession
from pyspark.sql.functions import lit
from pyspark.sql.functions import when
# from pyspark.ml.classification import LogisticRegression
from pyspark.ml.regression import LinearRegression
from pyspark.ml.feature import VectorAssembler
from pyspark.sql.functions import when
from pyspark.ml.evaluation import BinaryClassificationEvaluator
from pyspark.sql import Row
from pyspark.ml.regression import LinearRegression
from pyspark.ml.feature import VectorAssembler
from pyspark.ml import Pipeline
from pyspark.ml.feature import VectorAssembler, StandardScaler

from pyspark.ml.evaluation import RegressionEvaluator
from pyspark.mllib.evaluation import RegressionMetrics
rnd_seed = 23
np.random.seed = rnd_seed
np.random.set_state = rnd_seed
```

***
2) SparkSession ( Local ) , 데이터 불러오기
```
spark = SparkSession.builder \
    .master("local") \
    .appName("Airline EDA") \
    .config("spark.driver.bindAddress", "127.0.0.1") \
    .getOrCreate()

# 헤더와 스키마 자동 추론 옵션 추가
df = spark.read \
    .option("header", "true") \
    .option("inferSchema", "true") \
    .csv("./2008.csv")
```
***
3) 결측치 처리
```






# 결측치를 0으로 채우기
df = df.fillna(0)

# "CarrierDelay" 컬럼의 "NA" 값을 0으로 대체
df = df.withColumn("CarrierDelay", when(df["CarrierDelay"] == "NA", 0).otherwise(df["CarrierDelay"]))

# "WeatherDelay" 컬럼의 "NA" 값을 0으로 대체
df = df.withColumn("WeatherDelay", when(df["WeatherDelay"] == "NA", 0).otherwise(df["WeatherDelay"]))

# "NASDelay" 컬럼의 "NA" 값을 0으로 대체
df = df.withColumn("NASDelay", when(df["NASDelay"] == "NA", 0).otherwise(df["NASDelay"]))

# "SecurityDelay" 컬럼의 "NA" 값을 0으로 대체
df = df.withColumn("SecurityDelay", when(df["SecurityDelay"] == "NA", 0).otherwise(df["SecurityDelay"]))

# "LateAircraftDelay" 컬럼의 "NA" 값을 0으로 대체
df = df.withColumn("LateAircraftDelay", when(df["LateAircraftDelay"] == "NA", 0).otherwise(df["LateAircraftDelay"]))

# CancellationCode 컬럼의 None 값을 0 으로 대체

df = df.withColumn("CancellationCode", when(df["CancellationCode"] == "None", 0 ).otherwise(df["CancellationCode"]))

df = df.withColumn("ArrDelay", when(df["ArrDelay"] == "NA", 0).otherwise(df["ArrDelay"]))
# "Distance 결측치 처리"
df = df.withColumn("Distance", when(df["Distance"] == "NA", 0).otherwise(df["Distance"]))

# ArrDelay 열을 정수로 변환
# df = df.withColumn("ArrDelay", col("ArrDelay").cast("int"))
df = df.withColumn("ArrDelay", df["ArrDelay"].cast("int"))
df = df.withColumn("Distance", df["Distance"].cast("int"))
# 스키마 확인
df.printSchema()
```

***
추가작업 ( Origin, Dest One-Hot-encoding 하여 Feature 포함) 

```
# origin (출발지) , Dest (도착지) 도 ML feature로 포함하기 위해 , onehotencoding 사용 -> 스파키에선 StringIndexer 로 원핫인코딩
from pyspark.ml.feature import StringIndexer

# Origin 컬럼을 숫자로 변환
origin_indexer = StringIndexer(inputCol="Origin", outputCol="OriginIndex")
df = origin_indexer.fit(df).transform(df)

# Dest 컬럼을 숫자로 변환
dest_indexer = StringIndexer(inputCol="Dest", outputCol="DestIndex")
df = dest_indexer.fit(df).transform(df)

carrier_indexer = StringIndexer(inputCol="UniqueCarrier", outputCol="CarrierIndex")
df = carrier_indexer.fit(df).transform(df)



# 결과 확인
df.select("Origin", "OriginIndex", "Dest", "DestIndex", "UniqueCarrier", "CarrierIndex").show(5)




```
***


4)Scaling 및 assembler 작업

```
housing_df = df.select( "Month", "DayofMonth", "DayOfWeek", "CRSDepTime", "CRSArrTime",  "Distance","OriginIndex","DestIndex","ArrDelay","CarrierIndex")
featureCols = ["Month", "DayofMonth", "DayOfWeek", "CRSDepTime", "CRSArrTime", "Distance","OriginIndex","DestIndex","CarrierIndex"]


assembler = VectorAssembler(inputCols=featureCols, outputCol="features")
assembler_df = assembler.transform(housing_df)
assembler_df.show(10, truncate=True)

standardScaler = StandardScaler(inputCol='features',
                                outputCol='features_scaled')
scaled_df = standardScaler.fit(assembler_df).transform(assembler_df)

scaled_df.select('features', 'features_scaled').show(10,truncate=True)
```

***

5) 모델 학습

```
train_data , test_data = scaled_df.randomSplit([0.8,0.2], seed=rnd_seed)

lr = LinearRegression(labelCol="ArrDelay",
                      predictionCol='predArrDelay')


linearModel = lr.fit(train_data)

predictions = linearModel.transform(test_data)

print(type(predictions))

pred_labels = predictions.select('predArrDelay','ArrDelay')
pred_labels.show()

```

*** 
6) 성능 평가

```
print(f"RMSE:{linearModel.summary.rootMeanSquaredError}")
print(f"MAE:{linearModel.summary.meanAbsoluteError}")


```
***

7) 사용자 입력 받기

```
user_input = { "Month": 1, "DayofMonth": 3, "DayOfWeek": 4,
              "CRSDepTime": 1520, "CRSArrTime": 1620,
               "Distance": 303,"OriginIndex":33, "DestIndex":30,"CarrierIndex":1}



user_df = spark.createDataFrame([user_input])

# 학습 과정과 똑같이 스케일링
# VectorAssembler를 사용하여 'features' 컬럼 생성
# assembler = VectorAssembler(inputCols=featureCols, outputCol="features")
user_df = assembler.transform(user_df)

# StandardScaler를 사용하여 'features_scaled' 컬럼 생성
# standardScaler = StandardScaler(inputCol='features', outputCol='features_scaled')
user_df = standardScaler.fit(user_df).transform(user_df)

# 예측 수행
prediction = linearModel.transform(user_df)

# 예측 결과 출력
prediction.select('predArrDelay').show()

# 예측 결과를 정수형태로 반올림
prediction = prediction.withColumn("predArrDelay_round", round(prediction["predArrDelay"]).cast('integer'))

# 예측 결과 출력
predArrDelay = prediction.select('predArrDelay_round').first()[0]
print(f"예측 지연 시간은 {predArrDelay}분 입니다.")

```