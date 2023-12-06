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

docker-compose.yaml 과 .env 파일을 같은 폴더에 두고
docker-compose up -d airflow db init 실행, 

<detail>
<summary>.env</summary>
AIRFLOW_UID=501
AIRFLOW_GID=0

</details>



<detail>
<summary>docker-compose.yaml</summary>
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
#

# Basic Airflow cluster configuration for CeleryExecutor with Redis and PostgreSQL.
#
# WARNING: This configuration is for local development. Do not use it in a production deployment.
#
# This configuration supports basic configuration using environment variables or an .env file
# The following variables are supported:
#
# AIRFLOW_IMAGE_NAME         - Docker image name used to run Airflow.
#                              Default: apache/airflow:master-python3.8
# AIRFLOW_UID                - User ID in Airflow containers
#                              Default: 50000
# AIRFLOW_GID                - Group ID in Airflow containers
#                              Default: 50000
# _AIRFLOW_WWW_USER_USERNAME - Username for the administrator account.
#                              Default: airflow
# _AIRFLOW_WWW_USER_PASSWORD - Password for the administrator account.
#                              Default: airflow
#
# Feel free to modify this file to suit your needs.
---
version: '3'
x-airflow-common:
  &airflow-common
  image: ${AIRFLOW_IMAGE_NAME:-apache/airflow:latest}
  environment: 
    &airflow-common-env
    AIRFLOW__CORE__EXECUTOR: LocalExecutor
    AIRFLOW__CORE__SQL_ALCHEMY_CONN: postgresql+psycopg2://airflow:airflow@postgres/airflow
    # AIRFLOW__CELERY__RESULT_BACKEND: db+postgresql://airflow:airflow@postgres/airflow
    # AIRFLOW__CELERY__BROKER_URL: redis://:@redis:6379/0
    AIRFLOW__CORE__FERNET_KEY: ''
    AIRFLOW__CORE__DAGS_ARE_PAUSED_AT_CREATION: 'true'
    AIRFLOW__CORE__LOAD_EXAMPLES: 'true'
  volumes:
    - ./dags:/opt/airflow/dags
    - ./logs:/opt/airflow/logs
    - ./plugins:/opt/airflow/plugins
  user: "${AIRFLOW_UID:-50000}:${AIRFLOW_GID:-50000}"
  depends_on:
    # redis:
      # condition: service_healthy
    postgres:
      condition: service_healthy

services:
  postgres:
    image: postgres:13
    environment:
      POSTGRES_USER: airflow
      POSTGRES_PASSWORD: airflow
      POSTGRES_DB: airflow
    volumes:
      - postgres-db-volume:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "airflow"]
      interval: 5s
      retries: 5
    restart: always

  # redis:
  #   image: redis:latest
  #   ports:
  #     - 6379:6379
  #   healthcheck:
  #     test: ["CMD", "redis-cli", "ping"]
  #     interval: 5s
  #     timeout: 30s
  #     retries: 50
  #   restart: always

  airflow-webserver:
    <<: *airflow-common
    command: webserver
    ports:
      - 8080:8080
    healthcheck:
      test: ["CMD", "curl", "--fail", "http://localhost:8080/health"]
      interval: 10s
      timeout: 10s
      retries: 5
    restart: always

  airflow-scheduler:
    <<: *airflow-common
    command: scheduler
    restart: always

  # airflow-worker:
  #   <<: *airflow-common
  #   command: celery worker
  #   restart: always

  airflow-init:
    <<: *airflow-common
    command: version
    environment:
      <<: *airflow-common-env
      _AIRFLOW_DB_UPGRADE: 'true'
      _AIRFLOW_WWW_USER_CREATE: 'true'
      _AIRFLOW_WWW_USER_USERNAME: ${_AIRFLOW_WWW_USER_USERNAME:-airflow}
      _AIRFLOW_WWW_USER_PASSWORD: ${_AIRFLOW_WWW_USER_PASSWORD:-airflow}

  # flower:
  #   <<: *airflow-common
  #   command: celery flower
  #   ports:
  #     - 5555:5555
  #   healthcheck:
  #     test: ["CMD", "curl", "--fail", "http://localhost:5555/"]
  #     interval: 10s
  #     timeout: 10s
  #     retries: 5
  #   restart: always

volumes:
  postgres-db-volume:


</details>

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


