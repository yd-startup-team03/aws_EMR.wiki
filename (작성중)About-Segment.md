> 참고 링크 : https://segment.com/docs/guides/intro-impl/


# 세그먼트란?
모바일 앱 / 웹사이트 / 서버 등 에서 고객의 활동 내역을 아래와 같은 대상에게 전송하는 메세지 컨텐츠이다.



# Sources & Destinations
Source(출발지)의 종류 : Web(Analytics.js), Mobile, Server, CloudApp, [UserCreatedSourceFunctions](https://segment.com/docs/connections/functions/source-functions/) 등<br>
Destination(도착지)의 종류 : 광고송출, 이메일 전송, 등의 데이터 푸시메시지, 분석 툴, 웹훅, DW 등


# 세그먼트 기초 구조
1. `userID` 또는 `anonymousID`둘 중 한가지만 필수사항으로 만족되면 나머지 필드(field)는 선택사항(Optional)이다.
    1. `Required`, `Optional`, `Implicit` 각 필수사항, 선택사항, ?????
1. Data type에는 다음과 같은 종류들이 있다. `String`, `Object`, `Date`, `Number`, `Boolean`, `Array[String]` 등
1. Timestamp에는 다음과 같은 종류들이 있다.
    1. `originalTimestamp` : 클라이언트 디바이스에서 콜을 호출했을 때의 장치 시간 (클럭에 의한 오차가 있음)
    1. `setnAt` : 클라이언트 디바이스에서 콜을 전송했을 때의 장치 시간 (유저의 시계 오차로 인해 오차가 있음)
    1. `receivedAt` : 서버 사이드에서 콜을 전달 받았을 떄의 장치 시간 (이벤트의 시간 순서가 보장되지 않음)
    1. `timestamp` : 다음 식으로 계산됨. `receivedAt` - (`sentAt` - `originalTimestamp`)
1. 세그먼트는 크게 [세 부분](https://segment.com/docs/guides/intro-impl/#anatomy-of-a-segment-message)으로 나뉜다.
    1. [common fields](https://segment.com/docs/connections/spec/common/)
    1. ["context" object](https://segment.com/docs/connections/spec/common#context)
    1. 이벤트의 경우 = [properties](https://segment.com/docs/connections/spec/track#properties) / Object의 경우 = [traits](https://segment.com/docs/connections/spec/identify#traits)


---


참고자료
- https://segment.com/docs/guides/intro-impl/
- https://thetales.co/2017/05/14/%EC%9D%B4%EC%95%BC%EA%B8%B0-21-%EC%84%B8%EA%B7%B8%EB%A8%BC%ED%8A%B8segment%EC%99%80-%ED%8E%98%EB%A5%B4%EC%86%8C%EB%82%98persona/