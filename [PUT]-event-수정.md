## [Put]  event 수정

| 메소드 | 엔드포인트            | 기능 요약                 |
| ------ | -------------------- | ------------------------- |
| put    | /calendars | 이벤트 수정 |

### 요청 헤더
| key | type           | Nullable          | description |
| ----| -------------------- | ------------------------- | --- |
|  Content-Type   | String | false| |
|authorization| String | false | clever jwt|
```json
Content-Type: application/json
authorization: : Bearer eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6IjBhMXhBUzRoVWNqaWtMaDJQRV9Bc3NweC1uSkNDX2Iyaktucm16c3h2TkUifQ.eyJob3NwaXRhbElkIjoidmF0ZWNoIiwibG9naW5JZCI6InVzZXIwMCIsIm5hbWUiOiJDbGV2ZXIiLCJqdGkiOiJIcVVLQmUwNERFSUNKaFJCZEpLUWgiLCJpYXQiOjE2Mjc5NTM2MzcsImV4cCI6MTYyNzk5NjgzNywic2NvcGUiOiJvcGVuaWQiLCJpc3MiOiJodHRwczovL2N2YXV0aC5kZXZlbG9wLnZzbWFydDAwLmNvbSIsImF1ZCI6ImNsZXZlciIsImlzc3VlcklkIjoiQ2xldmVyIn0.uvEV-M5VRXPAfmCU40w2tdK7YzEAnqVD_Tfvt-n38lef80r8Acg0VXFqUfe7B1umd-IBXhMxM2Xvqz20JeBMww
```

### 요청 바디
| key | type           | Nullable          | description |
| ----| -------------------- | ------------------------- | --- |
|  reservation   | Object | false | DynamoDB 또는 MongoDB 상관없이 구글 캘린더에 동기화 시키고싶은 Reservation item. |
|params.summary| String | false | Google Calendar상에서 캘린더 이름 ```CLEVER[사용자이름]``` 형식으로 항상 보내주세요. |

요청 바디에 reservation item이 [Post](https://github.com/vatech-younghoon/cvcalendar/wiki/%5BPost%5D--Event-%EC%83%9D%EC%84%B1)와 다른 점이 있다면 **Google attriubute** 가 추가되어있습니다. 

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
        "google": {
            "created": "2021-06-09T08:17:11.000Z",
            "etag": "\"3246453262782000\"",
            "eventId": "vfsaklhbeo4luh2gb68g3gd428",
            "status": "confirmed",
            "sync": true,
            "updated": "2021-06-09T08:17:11.391Z"
        },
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



