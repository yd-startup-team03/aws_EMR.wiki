# RedShift

* 전통적인 클라우드 기반 대규모 DW (데이터 웨어하우스)
* 대용량의 정형 데이터를 저장, 분석하는 데 특화
* 기존의 온프레미스 DW  -> Cloud로 이전할 때 RedShift는 Migration을 쉽고 빠르게 해줌
* S3와 통합하여, 정형 데이터, 비정형 데이터를 같이 분석할 수 있게 해줌
* 대용량 병렬 처리 (MPP) 방식 사용
* Column 기반 데이터 스토리지
* 실시간 분석이 필요한 서비스에 유용 (EMR 대비) -> OLAP DW

### 참고 자료 
1. 블로그: https://blog.kico.co.kr/2022/06/09/aws-redshift%EB%9E%80/
2. 패캠강의 (Part4) :https://fastcampus.app/courses/206742/clips/537022?organizationProductId=19677&hasCodeEditor=false
3. 커뮤니티 : Reddit,Stackoverflow
4. OLAP, OLTP : https://aws.amazon.com/ko/compare/the-difference-between-olap-and-oltp/



Architecture 1
![RS-arch](https://github.com/je0nh/startup_project_team03/assets/113021892/98909d72-fab8-411e-b2bc-a5822c2420c8)





Architecture 2
![RS-arch2](https://github.com/je0nh/startup_project_team03/assets/113021892/6e441879-6ec3-47a4-888a-28410363458b)



## 문제점

모든 데이터를 RedShift에 저장, 쿼리 실행 분석 -> 데이터의 지속적인 증가 -> Redshift 저장 공간 부족 및 과부하로 성능 저하 , 비용 증가 (비용 임계값 초과 , Redshift는 쿼리 실행 시 비용 부과) 


## 대안


일부 데이터 처리 (이벤트 로그) 를 AWS EMR 로 이전 -> ETL 작업 ( Hadoop / Spark 를 통해 데이터를 더욱 효율적으로 처리) -> EMR 에서의 동적 스케일링으로 데이터 처리 비용도 감소  

***


# AWS EMR 

* Hadoop Echo System 프레임워크를 쉽게 설정, 실행, 관리할 수 있게 해줌
* 대규모의 데이터 빠르게 처리, 변환에 특화 -> ETL
* 동적 스케일링을 통해 리소스 관리 ( Spot 인스턴스를 이용하여 비용 크게 절감 가능)
* EMR Notebooks -> jupyter Notebook 지원 -> DS 가 데이터를 다루기 편해짐
* EMR on EKS or EMR Serverless 를 통해 서버 관리 부담 감소



### 참고 자료
1. 패캠강의(Part8): https://fastcampus.app/courses/209597/clips/1075398?position=371&organizationProductId=19677&hasCodeEditor=false
2. 공식문서 : https://aws.amazon.com/ko/emr/
3. 유튜브 (AWS ERM Serverless):https://www.youtube.com/watch?v=Xw_T-hlCrBw 



