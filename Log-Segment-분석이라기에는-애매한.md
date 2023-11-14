# 1697177111484

> `json`에서의 comment는 더블 슬래시 (`//`) 입니다.
> 아래는 `Log Segment`에서 각 `Key`, `value`가 어떤 의미를 가지게 되는지에 대한 설명입니다.
> 참고 링크 : https://segment.com/docs/guides/intro-impl/

세그먼트 기초
1. `userID` 또는 `anonymousID`둘 중 한가지만 필수사항으로 만족되면 나머지 필드(field)는 선택사항(Optional)이다.
2. Data type에는 다음과 같은 종류들이 있다. `String`, `Object`, `Date`, `Number`, `Boolean`, `Array[String]` 등
3. Timestamp에는 다음과 같은 종류들이 있다. `originalTimestamp`, `sentAt`, `receivedAt`, `timestamp`
  3-1. `originalTimestamp` : 
  3-2. `setnAt` : 
  3-3. `receivedAt` : 
  3-4. `timestamp` : 
```json
{
	"_metadata": {
		"bundled": [
			""
		],
		"bundledIds": [],
		"unbundled": []
	},
	//
	"anonymousId": "", 
	"channel": "",
	"context": {
		"campaign": {},
		"ip": "",
		"library": {
			"name": "",
			"version": ""
		},
		"locale": "",
		"page": {
			"path": "",
			"referrer": "",
			"search": "",
			"title": "",
			"url": ""
		},
		"userAgent": "",
		"userAgentData": {
			"brands": [
				{
					"brand": "",
					"version": ""
				}
			],
			"mobile": ,
			"platform": ""
		}
	},
	"integrations": {},
	"messageId": "",
	"originalTimestamp": "",
	"projectId": "",
	"properties": {
		"path": "",
		"properties": {
			"pageName": "",
			"routeName": "",
			"to": ""
		},
		"referrer": "",
		"search": "",
		"title": "",
		"url": ""
	},
	"receivedAt": "",
	"sentAt": "",
	"timestamp": "",
	"type": "",
	"userId": ,
	"version": 
}
```