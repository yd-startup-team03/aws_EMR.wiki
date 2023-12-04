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

2. 폴더의 prefix는, Airflow 변수에 defalut 값을 넣고, DAG 가 실행될 때마다 24시간 (밀리초단위)을 더한 값으로 변경해서, 매일 매일 변하는 파티셔닝에 적용되도록 해보기


## 4. 진행

1) airflow docker-compose file



2) airflow -> Admin -> Connections 
![스크린샷 2023-12-04 오후 8 16 16](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/547a19d6-2c7f-4699-93bb-7a0c808aed32)

aws access_key_id , secret~ 입력 , host는 로컬 도커이므로 host.docker.internal:9000 입력 -> aws_conn_id="minio_conn_2"로 설정 시
Airflow에서 S3 스토리지 접근 가능


3) airflow -> Admin -> Variables 
![스크린샷 2023-12-04 오후 8 35 17](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/09d2ddf3-991a-47eb-a873-bcf0cb474c7f)
현재 날짜의 파티셔닝 폴더명을 변수로 지정

4) Dag 작성

```
import datetime
import logging
import pytz
from airflow import DAG
from airflow.models import Variable
from airflow.operators.python_operator import PythonOperator
from airflow.providers.amazon.aws.hooks.s3 import S3Hook
from datetime import datetime, timedelta
from airflow.operators.python_operator import BranchPythonOperator
from airflow.operators.slack_operator import SlackAPIPostOperator
from airflow.models import XCom
day_time = 86400000
def list_keys(**context):
    hook = S3Hook(aws_conn_id=‘minio_conn_2’)
    bucket =‘segement-logs’
    current_folder = Variable.get(‘current_date_folder’)
    prefix = f’{current_folder}/'
    # [logging.info](http://logging.info/)(f”Listing Keys from {bucket}/{prefix}“)
    keys = hook.list_keys(bucket_name=bucket, prefix=prefix)
    # for key in keys:
        # [logging.info](http://logging.info/)(f”- s3://{bucket}/{key}“)
    len_keys = len(keys)
    [logging.info](http://logging.info/)(f”len_key chk {len_keys}, {keys}“)
    context[‘task_instance’].xcom_push(key=‘key_val’, value=len_keys)
    context[‘task_instance’].xcom_push(key=‘prefix_val’, value=prefix)
    new_current_folder = int(current_folder) + day_time
    Variable.set(‘current_date_folder’, new_current_folder)
    if len_keys == 0:
      return ‘send_slack_fail’
    else:
      return ‘send_slack_success’
    # Update current_folder for the next run
default_args = {
    ‘owner’: ‘team02’,
    ‘retries’: 1,
    ‘retry_delay’: timedelta(minutes=10)
}
with DAG(
    ‘1205dag-21’,
    default_args=default_args,
    start_date=datetime(2023, 11, 29, tzinfo=pytz.timezone(‘Asia/Seoul’))
) as dag:
    check_task = BranchPythonOperator(
      task_id=‘list_keys’,
      python_callable=list_keys,
    )
    send_slack_fail = SlackAPIPostOperator(
      task_id=‘send_slack_fail’,
      token = ‘xoxb-5145150980385-6291679596660-EsnrP6YdRA2NyrC21XhoUDuA’,
      channel = ‘#일반‘,
      text = ‘적재된 로그 파일이 없습니다.’,
    )
    send_slack_success = SlackAPIPostOperator(
      task_id=‘send_slack_success’,
      token = ‘xoxb-5145150980385-6291679596660-EsnrP6YdRA2NyrC21XhoUDuA’,
      channel = ‘#일반’,
      text = “”"
        Prefix: {{ task_instance.xcom_pull(task_ids=‘list_keys’, key=‘prefix_val’) }}
        파일 개수: {{ task_instance.xcom_pull(task_ids=‘list_keys’, key=‘key_val’) }}개의 파일이 적재되었습니다.
    “”",
    )
check_task >> [send_slack_fail, send_slack_success]

```

