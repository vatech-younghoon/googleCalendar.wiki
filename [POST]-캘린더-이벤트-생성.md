## [Post] 캘린더 event 생성

| 메소드 | 엔드포인트            | 기능 요약                 |
| ------ | -------------------- | ------------------------- |
| POST    | /calendars | 구글 캘린더에 이벤트 추가. |

### 요청 헤더
```json
Content-Type: application/json
token: `구글 accessToken`
authorization: clever accssToken
```

### 요청 바디
| key | type           | Nullable          | description |
| ----| -------------------- | ------------------------- | --- |
|  reservation   | Object | false | DynamoDB 또는 MongoDB 상관없이 구글 캘린더에 동기화 시키고싶은 Reservation item.|
|params.summary| String | false | Google Calendar상에서 캘린더 이름 ```CLEVER[사용자이름]``` 형식으로 항상 보내주세요. |


```json
{
    "reservation": {
        "content": {
            "patient": {
                "doctor": "7d4bfeae-e871-4833-a66c-0fc3e22ed6c9",
                "newOrExistingPatient": false,
                "next": [
                    {
                        "cc": "C/I",
                        "selectedTeeth": [
                            13,
                            12,
                            43,
                            42
                        ]
                    }
                ],
                "patient": "3d7c7211-2c10-4693-b74f-07a96ddc5905",
                "staff": "",
                "timeSpent": 10
            }
        },
        "createTime": 1623226145,
        "dateBegin": 1623224400,
        "dateEnd": 1623225000,
        "hospitalId": "vatech",
        "id": "104d338a-b9af-46fa-a4af-deab2305dead",
        "lastModifiedStaff": "user00",
        "lastModifiedTime": 1623226145,
        "note": "너무너무 건강",
        "patient": "3d7c7211-2c10-4693-b74f-07a96ddc5905",
        "phoneNumber": "",
        "status": "3",
        "type": "0"
    },
    "params": {
        "summary": "clever [yh]"
    }
}
```


#### 성공
**status code: 200**
```json
{
    "kind": "api#channel",
    "id": "54e6e71a-2aa3-4cc4-b9a6-0d22d672f5a2",
    "resourceId": "Xo9hTRXVzAwtvwzEm6BvScHdNrw",
    "resourceUri": "https://www.googleapis.com/calendar/v3/calendars/primary/events?alt=json",
    "expiration": "1622438365000"
}
```

#### 실패

* 헤더에 토큰이 없는 경우
**status code: 400**

```json
{
    "message": "null value"
}
```

* 유효하지 않은 api token
**status code: 500**

```json
{
    "message": "Invalid Credentials"
}
```

* 서버 내부 에러
**status code: 500**

```json
{
    "message": "Internal Server Error"
}
```



