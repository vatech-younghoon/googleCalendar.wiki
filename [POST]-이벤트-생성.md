## [Post] 캘린더 event 생성

| 메소드 | 엔드포인트            | 기능 요약                 |
| ------ | -------------------- | ------------------------- |
| POST    | /event | 구글 캘린더에 이벤트 추가. |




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
|  reservation   | Object | false | CVGraph에서 reservation 생성후 리턴되는 객체 그대로 넘겨주세요.  ex) ```const ret = await context.models.reservation.insert(args, context)``` 일때 ```ret``` 객체를 넘겨주세요. |


### Request Body
```json
{
    "reservation": {
        "content": {
            "patient": {
                "doctor": "c3703eab-9557-41a3-b8ab-024fa18e9653",
                "newOrExistingPatient": false,
                "next": [
                    {
                        "selectedTeeth": [
                            13,
                            12,
                            11
                        ],
                        "_id": "6107aa2c441f893a3b148212",
                        "cc": "C/E, Inlay Prep, asdasd"
                    }
                ],
                "patient": "20f74010-8776-4d3b-83c0-aeaa1124a68f",
                "staff": "",
                "timeSpent": 10
            }
        },
        "hospitalId": "vatech",
        "id": "761d3e28-2f11-457f-9020-4d368ed5b343",
        "dateBegin": "1970-01-19T20:11:30.000Z",
        "dateEnd": "1970-01-19T20:11:30.600Z",
        "note": "",
        "phoneNumber": "",
        "status": "3",
        "patient": "20f74010-8776-4d3b-83c0-aeaa1124a68f",
        "type": "0",
        "createTime": "1970-01-19T20:11:32.268Z",
        "lastModifiedStaff": "user00",
        "lastModifiedTime": 1627892268
    }
}
```


#### 성공
**status code: 201**
```json
true
```

#### 실패

* 헤더에 토큰이 없는 경우
**status code: 400**

```json
{
    "message": "null value"
}
```

* 서비스 계정에 해당 캘린더의 권한이 없을경우
**status code: 400**
```json
{
    "message": "ErrorCode: AUTH02\n Message: Does not have authorization at service account "
}
```

* 서버 내부 에러
**status code: 500**
```json
{
    "message": "Internal Server Error"
}
```



