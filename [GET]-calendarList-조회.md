## [Post] 캘린더 리스트 조회

| 메소드 | 엔드포인트            | 기능 요약                 |
| ------ | -------------------- | ------------------------- |
| GET    | /calendars | 캘린더 리스트 조회 |

### 요청 헤더
```json
Content-Type: application/json
token: `구글 accessToken`
```

### 요청 바디
| key | type           | Nullable          | description |
| ----| -------------------- | ------------------------- | --- |
|  calendarId   | String | true | defaultValue: "primary" |


#### 성공
**status code: 200**
```json
{
    "kind": "calendar#calendarList",
    "etag": "\"p330d3i7akjdf00g\"",
    "nextSyncToken": "CMDRyOqk2vACEhZ5ZW9uZ2h1bjAzMjdAZ21haWwuY29t",
    "items": [
        {
            "kind": "calendar#calendarListEntry",
            "etag": "\"1620613975782000\"",
            "id": "yeonghun0327@gmail.com",
            "summary": "yeonghun0327@gmail.com",
            "timeZone": "Asia/Seoul",
            "colorId": "17",
            "backgroundColor": "#9a9cff",
            "foregroundColor": "#000000",
            "selected": true,
            "accessRole": "owner",
            "defaultReminders": [
                {
                    "method": "popup",
                    "minutes": 10
                }
            ],
            "notificationSettings": {
                "notifications": [
                    {
                        "type": "eventCreation",
                        "method": "email"
                    },
                    {
                        "type": "eventChange",
                        "method": "email"
                    },
                    {
                        "type": "eventCancellation",
                        "method": "email"
                    },
                    {
                        "type": "eventResponse",
                        "method": "email"
                    }
                ]
            },
            "primary": true,
            "conferenceProperties": {
                "allowedConferenceSolutionTypes": [
                    "hangoutsMeet"
                ]
            }
        },
        {
            "kind": "calendar#calendarListEntry",
            "etag": "\"1620613981692000\"",
            "id": "ko.south_korea#holiday@group.v.calendar.google.com",
            "summary": "대한민국의 휴일",
            "description": "대한민국의 공휴일",
            "timeZone": "Asia/Seoul",
            "colorId": "8",
            "backgroundColor": "#16a765",
            "foregroundColor": "#000000",
            "selected": true,
            "accessRole": "reader",
            "defaultReminders": [],
            "conferenceProperties": {
                "allowedConferenceSolutionTypes": [
                    "hangoutsMeet"
                ]
            }
        },
        {
            "kind": "calendar#calendarListEntry",
            "etag": "\"1621317480777000\"",
            "id": "javqkau5ag4q7pp31vq84m62qs@group.calendar.google.com",
            "summary": "테스트용",
            "description": "ㅁㄴㅇㅁㄴ",
            "timeZone": "Asia/Seoul",
            "colorId": "17",
            "backgroundColor": "#9a9cff",
            "foregroundColor": "#000000",
            "selected": true,
            "accessRole": "owner",
            "defaultReminders": [],
            "conferenceProperties": {
                "allowedConferenceSolutionTypes": [
                    "hangoutsMeet"
                ]
            }
        },
        {
            "kind": "calendar#calendarListEntry",
            "etag": "\"1621322650153000\"",
            "id": "95obhsp12vmj1bab10lbrl15d0@group.calendar.google.com",
            "summary": "동기화 테스트",
            "timeZone": "Asia/Seoul",
            "colorId": "21",
            "backgroundColor": "#cca6ac",
            "foregroundColor": "#000000",
            "selected": true,
            "accessRole": "owner",
            "defaultReminders": [],
            "conferenceProperties": {
                "allowedConferenceSolutionTypes": [
                    "hangoutsMeet"
                ]
            }
        }
    ]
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



