[참고 자료](https://www.youtube.com/watch?v=TZHnLhCqdNg)






# AWS CLI 

### App 생성

```
aws emr-serverless create-application
--name "spark-app"
--type "SPARK"
--release-label "emr-6.6.0"

```

### App status

```
CREATING - App 준비 단계
CREATED - App 생성은 됐지만, 아직 용량 프로비저닝 X - 비용 안나가는 중
STARTING - 용량 프로비저닝 하는 중
STARTED - 새 JOP 수락 준비 완료 / 이 상태일 때만 작업을 실행할 수 있음
STOPPING - 모든 작업 완료, APP이 용량을 해제함 
STOPPED - App 중지 / 리소스 X -> 이 때 App 수정하여 초기 용량 구성 변경 가능
TERMINATED - App 종료 / 생성 실패 시 App을 이 상태로 이동 가능

```

### Config

```
초기 용량 / 최대 용량 지정 옵션

initial-capacity
maximum-capacity

```

### Job 실행

```
aws emr-containers start-job-run \
    --virtual-cluster-id MyVirtualClusterId \
    --name MyJobName \
    --execution-role-arn MyExecutionRoleArn \
    --release-label emr-6.3.0-latest \
    --job-driver '{
        "sparkSubmitJobDriver": {
            "entryPoint": "s3://mybucket/mysparkjob.py",
            "sparkSubmitParameters": "--conf spark.executor.instances=2 --conf spark.executor.memory=2G --conf spark.executor.cores=2 --conf spark.driver.cores=1"
        }
    }' \
    --configuration-overrides '{
        "applicationConfiguration": [
            {
                "classification": "spark-defaults",
                "properties": {
                    "spark.executor.instances": "2",
                    "spark.executor.memory": "2G",
                    "spark.executor.cores": "2",
                    "spark.driver.cores": "1"
                }
            }
        ],
        "monitoringConfiguration": {
            "cloudWatchMonitoringConfiguration": {
                "logGroupName": "/aws/emr-eks/spark",
                "logStreamNamePrefix": "MyJobName"
            },
            "s3MonitoringConfiguration": {
                "logUri": "s3://mybucket/logs/"
            }
        }
    }'


```

# EMR Studio 

참고 자료 영상 12:44부터





# EMR Serverless Operator

app 생성
```
emr_serverless_app = EmrServerlessCreateApplicationOperator(
    task_id="create_emr_serverless_task",
    release_label="emr-6.6.0",
    job_type="SPARK",
    config={"name": "new_application"},
)
```

작업 시작

```
start_job = EmrServerlessStartJobOperator(
    task_id="start_emr_serverless_job",
    application_id=emr_serverless_app_id,
    execution_role_arn=role_arn,
    job_driver=SPARK_JOB_DRIVER,
    configuration_overrides=SPARK_CONFIGURATION_OVERRIDES,
)
```

중지
```
stop_app = EmrServerlessStopApplicationOperator(
    task_id="stop_application",
    application_id=emr_serverless_app_id,
    force_stop=True,
)
```

삭제

```
delete_app = EmrServerlessDeleteApplicationOperator(
    task_id="delete_application",
    application_id=emr_serverless_app_id,
)
```

작업 상태 대기
```
wait_for_job = EmrServerlessJobSensor(
    task_id="wait_for_job",
    application_id=emr_serverless_app_id,
    job_run_id=start_job.output,
    # the default is to wait for job completion, here we just wait for the job to be running.
    target_states={"RUNNING"},
)
```


```
wait_for_app_creation = EmrServerlessApplicationSensor(
    task_id="wait_for_app_creation",
    application_id=emr_serverless_app_id,
)
```




