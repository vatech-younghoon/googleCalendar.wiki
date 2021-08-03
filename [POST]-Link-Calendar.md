## [POST] 캘린더 연동

| 메소드 | 엔드포인트            | 기능 요약                 |
| ------ | -------------------- | ------------------------- |
| post    | /calendars/link | 캘린더 연동 |

### 요청 헤더
| key | type           | Nullable          | description |
| ----| -------------------- | ------------------------- | --- |
|  Content-Type   | String | false| |
|gtoken| String | false | oauth access token|
|authorization| String | false | clever jwt|
```json
Content-Type: application/json
gtoken: ya29.a0ARrdaM_jSa3lVXLCb1jfvW0SHM_XJJ64OaQ31JVtIJFgrY9F9ISBcNS-B7NL2LbfatD-TIxTqRECF7mvtOXr0ciVwOmlf3ES1mAyAxo4iz1f3BwPJbnIqOJNPwDVNQxBt7OQXC4VysZjl3tqJHGiVek0a-Uw
authorization: : Bearer eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6IjBhMXhBUzRoVWNqaWtMaDJQRV9Bc3NweC1uSkNDX2Iyaktucm16c3h2TkUifQ.eyJob3NwaXRhbElkIjoidmF0ZWNoIiwibG9naW5JZCI6InVzZXIwMCIsIm5hbWUiOiJDbGV2ZXIiLCJqdGkiOiJIcVVLQmUwNERFSUNKaFJCZEpLUWgiLCJpYXQiOjE2Mjc5NTM2MzcsImV4cCI6MTYyNzk5NjgzNywic2NvcGUiOiJvcGVuaWQiLCJpc3MiOiJodHRwczovL2N2YXV0aC5kZXZlbG9wLnZzbWFydDAwLmNvbSIsImF1ZCI6ImNsZXZlciIsImlzc3VlcklkIjoiQ2xldmVyIn0.uvEV-M5VRXPAfmCU40w2tdK7YzEAnqVD_Tfvt-n38lef80r8Acg0VXFqUfe7B1umd-IBXhMxM2Xvqz20JeBMww
```

### 요청 바디
| key | type           | Nullable          | description |
| ----| -------------------- | ------------------------- | --- |
|  timeZone   | String | false| timeZone [DatabaseName](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)으로 적어주세요.|
|email| String | false | link시 link정보에 저장되는 구글 이메일을 전달해 주세요. |

```json
{
    "timeZone":"Asia/Ho_Chi_Minh",
    "email":"test@google.com"
}
```


## 성공
**status code: 200**
```json
{
    "kind": "calendar#aclRule",
    "etag": "\"00001627954360393000\"",
    "id": "user:clever@vtplatform-319901.iam.gserviceaccount.com",
    "scope": {
        "type": "user",
        "value": "clever@vtplatform-319901.iam.gserviceaccount.com"
    },
    "role": "writer"
}
```

## 실패

* oAuth access token기간이 만료됨
```json
{
    "message": "ErrorCode: OAUTH02\n Message: Invalid Credentials "
}
```

* 헤더에 oAuth 토큰이 없는 경우
**status code: 401**
```json
{
    "message": "ErrorCode: OAUTH01\n Message: oAuth Token not found "
}
```


* 이미 연결이 되어 있다면.
**status code: 400**
```json
{
    "message": "ErrorCode: LINK01\n Message: already linked googleAccount"
}
```


* ServerError
**status code: 500**

```json
{
    "message": "Internal Server Error"
}
```



