## [POST] 캘린더 연동

| 메소드 | 엔드포인트            | 기능 요약                 |
| ------ | -------------------- | ------------------------- |
| post    | /calendars/link | 캘린더 연동 |

### 요청 헤더
```json
Content-Type: application/json
token: `구글 accessToken`
authorization: : 'Bearer JWT'
```

### 요청 바디
| key | type           | Nullable          | description |
| ----| -------------------- | ------------------------- | --- |
|  timeZone   | String | true | timeZone [DatabaseName](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)으로 적어주세요.|
|params.summary| String | false | Google Calendar상에서 캘린더 이름 ```CLEVER[사용자이름]``` 형식으로 항상 보내주세요. |

요청 바디에 reservation item이 [Post](https://github.com/vatech-younghoon/cvcalendar/wiki/%5BPost%5D--Event-%EC%83%9D%EC%84%B1)와 다른 점이 있다면 **Google attriubute** 가 추가되어있습니다. 

```json
{
    "timeZone":"Asia/Ho_Chi_Minh"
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



