## [Post]  캘린더 동기화

| 메소드 | 엔드포인트            | 기능 요약                 |
| ------ | -------------------- | ------------------------- |
| post    | /calendars/sync | 캘린더 동기화 |

### 요청 헤더
```json
Content-Type: application/json
token: `구글 accessToken`
authorization: : 'clever JWT'
```

### 요청 바디
| key | type           | Nullable          | description |
| ----| -------------------- | ------------------------- |-------------- |
|params.summary| String | false | Google Calendar상에서 캘린더 이름 ```CLEVER[사용자이름]``` 형식으로 항상 보내주세요. |




#### 성공

| key | type           | description |
| ----| -------------------- | ------------------------- |
|allReservations| Number | Doctor의 전체 Reservation수 |
|syncResults| Object | 동기화 결과 |
|syncResults.fullfilled| Number | 동기화 성공한 갯수 |
|syncResults.rejected| Number | 동기화 실패한 갯수 |

**status code: 200**
```json
{
    "allReservations": 55,
    "syncResults": {
        "fulfilled": 54,
        "rejected": 1
    }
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



