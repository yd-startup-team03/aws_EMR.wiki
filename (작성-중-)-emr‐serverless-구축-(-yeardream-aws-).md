### 참고자료

github : https://github.com/johnny-chivers/emr-serverless

youtube : https://www.youtube.com/watch?v=grfSNj2EMwo


## 1. Iam Notebook role setting


1.iam -> role -> Create role 선택

2.Custom trust policy 선택

3.다음 정책 복붙
```


{
    "Version": "2008-10-17",
    "Statement": [
        {
            "Sid": "",
            "Effect": "Allow",
            "Principal": {
                "Service": "elasticmapreduce.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}

```
권한 문제로 보류 중
