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


