# Airflow DAG 를 이용하여 S3 -> Spark Pipeline 구축

참고자료 : [youtube/airflow](https://www.youtube.com/watch?v=sVNvAtIZWdQ&list=PLwFJcsJ61o[youtube/airflow](https://www.youtube.com/watch?v=sVNvAtIZWdQ&list=PLwFJcsJ61oujAqYpMp1kdUBcPG0sE0QMT&index=17)ujAqYpMp1kdUBcPG0sE0QMT&index=17)
, Airflow 공식문서

***

## 1. 목표

S3에 실시간으로 적재되는 세그먼트 데이터는, KST 기준 전일 오전 09시~ KST 기준 당일 오전 10시까지 25시간의 데이터로 일 단위 파티셔닝 돼서 저장된다.
기업측에서도 이를 통해 오전 10시 30분에 Airflow 배치 작업을 진행 중이다.

위 정보를 바탕으로 S3 -> Spark -> Redshift 의 Pipeline 의 자동화를 팀에서 진행해보고, Endpoint 마다 모니터링 또는 알림을 통해 진행 상황을 파악하고, 장애에 대응할 수 있는 시스템을 구현하는 것을 목표로 하였다.


## 2. 테스트 환경

테스트는 로컬에서 진행하였고,  Minio(S3 대체 ) , airflow , Spark 를 모두 Docker 컨테이너를 통해 띄워놓고 진행하였다.
추후에 실제 S3, EMR Spark , Redshift 에 적용하기위해 알아야 할 정보들을 공부하여 추가 할 계획이다.


## 3. Airflow.aws.S3hook 

먼저 S3 에서 Spark 로 데이터를 가져올 때, 어떻게하면 자동화를 할 수 있을 지 고민하던 중
다음과 같은 생각을 하게 되었다.
1. S3 의 버킷 중 Segment-log가 적재되는 폴더의 prefix를 이용하여 해당 폴더의 .gz 파일명들을 Spark 로 전달하고,
boto3 를 통해 Path 값을 갖도록 해보기

2. 폴더의 prefix는, Airflow 변수에 defalut 값을 넣고, DAG 가 실행될 때마다 24시간 (밀리초단위)을 더한 값으로 변경해서,  매일 변하는 파티션에 적용되도록 해보기


## 4. 진행

1) airflow docker로 띄우기(mac)

폴더 생성 -> 폴더에서 터미널 실행

yaml 다운 ( airflow 공식 문서) 및 Local 환경적용
```
yaml 파일 내에 Executor 를 LocalExecutor로 변경, SeleyExecutor 관련 내용 삭제(61,62번줄)
redis 관련 내용 삭제 (78~87) airflow-worker: flower: 모두 삭제 후 진행
```

버전 호환성 문제로 airflow 2.6.0버전 사용 -> Emr operator가 올해 추가됐기때문에.
```
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/2.6.0/docker-compose.yaml'
```
mkdir
```
mkdir ./dags ./logs ./plu
gins
```

.env 파일 생성
```

echo -e “AIRFLOW_UID=$(id
 -u)\nAIRFLOW_GID=0” > .env

```

실행

```
docker-compose up airflow init

docker-compose up -d

```

2) airflow -> Admin -> Connections 
![스크린샷 2023-12-04 오후 8 16 16](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/547a19d6-2c7f-4699-93bb-7a0c808aed32)

aws access_key_id , secret~ 입력 , host는 로컬 도커이므로 host.docker.internal:9000 입력 -> aws_conn_id="minio_conn"로 설정 시
Airflow에서 S3 스토리지 접근 가능


3) airflow -> Admin -> Variables 
![스크린샷 2023-12-04 오후 8 35 17](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/09d2ddf3-991a-47eb-a873-bcf0cb474c7f)
현재 날짜의 파티셔닝 폴더명을 변수로 지정

4) Dag 
![day](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/eae5d4bc-25b0-4bb6-a5f8-48a20de345cc)

s3 hook의 list_keys를 통해, 버킷 폴더의 파일을 파악한 뒤,
파일이 존재한다면 send_slack_success 를 통해 성공 여부와 함께 prefix, 파일 개수를 보내고.
파일이 없다면 실패 메세지를 보내도록 설정.

---기존---
![스크린샷 2023-12-05 오전 8 14 21](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/e99cdd97-b042-449f-b3a7-83820e74a55f)

---멘토링 후 파일 크기와 날짜 출력 추가---
![스크린샷 2023-12-06 오전 7 05 55](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/c49dfc16-087f-400d-b3db-45f4210c1a84)





***
## EMR Serverless Operator 를 통한 Spark job 자동화 과정

### 1. aws IAM 권한

필요한 것 : Access key ID,Secret access key 

발급 방법 : [블로그](https://docs.genians.com/nac/6.0/rc/ko/install/aws/access-key-setting.html)


### 2. 역할, 정책 부여하기
![emr-role](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/e4417670-1775-48e6-a77a-67569d2e06d9)
![policy](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/f5cb969f-20e6-4a00-822e-1ae7a6bdc0e0)

위와 같이 emr 및 s3 에 관한 역할 및 정책을 줘야 airflow 에서 arn 사용 가능, role에 arn 복사하여 Dag 에 쓸 예정

[방법이 잘 나와있는 github 입니다.](https://github.com/johnny-chivers/emr-serverless)

### 3. AWS 콘솔에서 EMR 접근
![emr-studio](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/5f697141-adb5-448e-9164-3c4ddcf8ffaa)

Studio 생성  ( Studio 가 있어야 애플리케이션 생성이 가능함 )
![emr-studio2](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/8bc31e0a-a3e7-4e7d-a662-afd366b4c183)
스튜디오 접근

### 4.Studio 를 통해 ,애플리케이션 관리로 이동
![emr-serverless-ui-1](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/cd589e2d-3f85-45b4-83f0-3e9226a52560)


### 5.App 생성 UI 

 ![emr-app](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/87711ae1-4dab-4969-814a-e9024f444091)

실제 airflow에선, 이곳에서 app을 생성하고 , job을 제출하고 지우는 과정을 진행

### 6.Submit job
![emr-submit-job](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/7c479c6e-3e5a-462c-8e4c-547232b1d754)

Job 을 UI 로 제출하게 되면 위와 같이 진행된다, 스크립트 경로를 통하여 팀에서 완료한 spark.py 폴더를 제출 경로로 지정할 수 있고 
아까 만든 역할을 통해 airflow 및 studio 에서 emr 사용이 가능.


### 7. Dag 수정 ( 기존 S3 hook DAG 에 emrserverless operator 추가 )

[Dag_Code](https://github.com/yd-startup-team03/aws_EMR/blob/feature/airflow/pipeline.py)


### 추가 작업

1) 팀에서 완료한 pyspark 코드에, 파라미터로 prefix를 줘서. 매일 매일 바뀐 path로 spark job이 제출되도록 하기
--> 12.08 완료
2) submit job 에 코드를 추가하여, 필요한 라이브러리들을 app 생성 시 적용시키기

3)
![스크린샷 2023-12-07 오후 7 19 57](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/9b6f6d90-5e87-4d1a-8902-1152fd8f2a63)

spark_success task에서 spark 의 성공 여부를 slack 메세지로 받게 되는데, 이 때 데이터 정합성체크를 하기 위해 어떤 log들을 추가할지 구상


### 8. Spark Job slack 

실패 시 
![fail_emr](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/29bb5c41-f0c8-4fe2-aacf-8d51e9c9af0d)

성공 시 
![success_airflow](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/0cee4d3b-ad2f-45fb-8d92-d0cfdbc5303e)

### 9. Spark Scripts

```
from pyspark.sql import SparkSession
import pyspark
from pyspark.sql.functions import col
from pyspark.sql.functions import from_utc_timestamp, date_format
import argparse

parser = argparse.ArgumentParser()
parser.add_argument("--path", help="파일 경로의 추가 부분")
args = parser.parse_args()

spark = SparkSession.builder.appName("Test for airflow").getOrCreate()


base_path = "s3://taehun-s3-bucket-230717/"
file_path = base_path + args.path + "/*"
df = spark.read.option("multiline","true").json(file_path)


df.write.json("s3://taehun-s3-bucket-230717/csv/output.json",mode="overwrite")
```

## 변경 예정 사항

* 현재 Emroperator 를 통해, App 생성 , Job 제출 , App 삭제 과정을 자동화하였으나, App 을 삭제하게된다면 SparkUI를 통해 사용된 리소스, 로그들을 볼 수  없고 배치 작업에서 매일 app을 새로 생성하는 게 시간적으로 낭비라고 생각하여( EmrServerless 는 app생성 비용이 부과되지않음) 기존에 생성된 App을 통해, Job 제출 후 App을 중지하는 아키텍처로 변경 계획 

### 변경 내용
![emr_app_ui_1](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/1cd487cf-c3b6-4c74-98bf-466663b53716)

app 생성 후 airflow에서 이 app 을 실행하여 Job 제출 -> App 중지 로 변경


![스크린샷 2023-12-09 오후 3 22 18 (1)](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/740c442e-e1da-4761-a6fe-1984521db807)
![Spark_web_ui](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/0ec129db-266d-47e4-a1bf-13aa10bd822a)


기존 앱 생성, 삭제 단계가 사라져서 Dag 완료 속도가 훨씬 빨라지고 ( 기존 3~4분 ->2분 ) , App이 계속 emr studio 에 남아있어, 로그를 Spark Web UI 로 쉽게 볼 수 있음( 기존엔 S3 에 설정해뒀던 Log 폴더로 들어가서, 직접 Log 를 확인해야했음 )   

### 10. 데이터 정합성 체크 추가

chasago.py 코드를 통해 적재되는 파일과, 원천 데이터에서 message ID 의 중복값 , row 수를 체크하는 새로운 pyspark 스크립트를 추가해서
slack으로 알람받기 구현.

![slack_message_1211](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/7d90936f-d2b7-4bc5-9728-b7c39f053593)



### 11.최종 정리
![스크린샷 2023-12-11 오전 7 33 50](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/d321985b-6490-4367-99b0-c42079607834)

1. S3에 매일 오전 10시에 로그 데이터 적재 
2. 매일 오전 10시 30분에 맞춰진 airflow DAG 가 실행
3. list_keys task에서 S3hook을 이용하여 ETL 을 진행 할 데이터가 있는 prefix 폴더를 접근, 데이터가 있다면 데이터의 크기, prefix, 날짜, 개수 등의 정보를 send_slack_success task에서 운영자에게 slack message를 보낸 뒤 다음 task 진행, 데이터가 존재하지않다면 실패 메세지를 보낸 뒤 task 종료 

4. start_job_1 을 통해서 emr_serverless 에 생성해뒀던 app에 데이터 처리 spark 코드를 전달하여 job 실행
5. 성공 시 slack 으로 spark 작업 완료 메세지 전송 , 실패 시 실패 메세지 전송
6. 데이터 정합성 체크를 위하여 check_data task 실행 -> 원본 데이터와, redshift에 적재한 데이터의 pk값,전체 row의 count값 정보를 가져옴
7. check_data_slack 에서 가져온 정보를 slack 메세지로 전송, airflow 작업 종료 메세지 전송


### 12. Scala 코드 테스트 / Redshift 적재 완료
![스크린샷 2023-12-12 오후 4 27 24](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/3164c668-f1b9-4bba-8fd3-11ef939aa423)

![table_success](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/52baa531-1a9d-4634-a773-6cf3b2084e97)

![sessiontable](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/00668435-e32b-4980-905b-85094fe7a956)

