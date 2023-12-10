# Continuous Integration : 지속적인 통합

### 1. 목표


현재 각자 Spark 로 쿼리 변환 코드를 작성하고 파일을 디스코드에 업로드하여 작업 중인데,
github.action을 통한 CI 파이프라인을 만들어서, 프로젝트의 완성도를 높이는 것에 목표를 두었다.


### 2. 설정

팀 repo setting 에서 secret -> action 에 새로운 repo를 만들어서 다음과 같은 설정값들을 추가 
![gitaction_Secrets](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/aa9bd8c9-3d50-44c9-bbe0-52a17fbae1e0)


### 3.yaml 작성
 CI 기능을 추가 할 Branch의 .github/workflows 경로에 .yaml 파일을 만들면, yaml 파일의 설정값으로 githubaction이 실행된다.

yaml file
```
name: Sync to S3
on:
  push:
    branches:
      - feature/CI

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@master
    - uses: jakejarvis/s3-sync-action@master
      with:
        args: --follow-symlinks --delete --exclude '.git*/*'
      env:
        AWS_S3_BUCKET: ${{ secrets.AWS_S3_BUCKET }}
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_REGION: 'ap-northeast-2'
        DEST_DIR: 'scripts'

```
s3-sync-action 을 사용하여 sparkjob을 제출하는 script 가 있는 S3 버킷과, feature/CI 레포지토리를 연동하였고
테스트가 끝난 .py or .ipynb 코드를 해당 레포지토리에 Push 하게 되면, S3 버킷에 자동으로 파일이 올라가서 sparkjob 과 연동할 수 있다.

### 4. 사용 예시

```
git clone {team repo}

git checkout -b feature/CI

ls 명령어 입력 시 , 현재 S3와 연동된 스크립트 목록이 나온다.

(path = 테스트가 끝나서 올리려는 파일 경로)
cp path/test.py .

git add .

git commit -m ".."

git push origin feature/CI
```

push 를 감지하면, githubaction이 자동으로 실행된다.

![gitaction_UI](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/81b6fc14-1bf9-43e6-8a97-20fb6a29b9fa)



S3 버킷으로 들어가보면 branch 의 파일들과 동기화 된 걸 확인할 수 있다. ( S3 접근은 저만 됩니다 )
![gitaction_s3](https://github.com/yd-startup-team03/aws_EMR/assets/113021892/aa70ecf3-03b0-4eb5-86ec-728f116944bf)


