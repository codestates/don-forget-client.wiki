## URI
||Method|URI|Feat|
|----|----|----|----|
|1|GET|/schedule/:id|경조사 리스트 가져오기|
|2|DELETE|/schedule/:id?{event_id}|경조사 삭제하기|
|3|PUT|/schedule/:id?{event_id}|경조사 수정하기|
|4|POST|/schedule/:id|경조사 추가하기|
|5|GET|/schedule/statistics/:id|경조사 지출 통계|
|6|GET|/schedule/expectNextCost/:id|다음달 경조사 지출 알림|
----
<br>

### 1. 경조사 리스트 가져오기
+ **URI**
```
GET /schedule/:id
```

+ **시나리오**
  + 해당 유저의 모든 경조사 기록 가져오기

+ **Request**
```
{ id }
```

+ **Response**
```
200:OK
[
    {
        "id" : "schedule pk"
        "date" : "date",
        "type": "type",
        "event_target": "event_target",
        "gift": "gift",
        "giveandtake" : "giveandtake"
    },
    
    {
        "id" : "schedule pk"
        "date" : "date",
        "type": "type",
        "event_target": "event_target",
        "gift": "gift",
        "giveandtake" : "giveandtake"
    }
]
```
----
<br>

### 2. 경조사 삭제하기
+ **URI**
```
DELETE /schedule/:id?{event_id}
```

+ **시나리오**
  + 해당 유저의 삭제를 원하는 경조사 DB에서 제거

+ **Request**
```
{ id, event_id }
```

+ **Response**
```
200:OK
{ "message" : "successfully deleted" }
```
----
<br>

### 3. 경조사 수정하기
+ **URI**
```
PUT /schedule/:id?{event_id}
```

+ **시나리오**
  + 해당 유저의 수정을 원하는 경조사 정보 수정

+ **Request**
```
{ id, event_id, date, type, event_target, gift, giveandtake }
```

+ **Response**
```
200:OK
{ "message" : "successfully updated" }
```
----
<br>

### 4. 경조사 추가하기
+ **URI**
```
POST /schedule/:id
```

+ **시나리오**
  + 해당 유저의 경조사 추가

+ **Request**
```
{ id, date, type, event_target, gift, giveandtake }
```

+ **Response**
```
200:OK
{ "message" : "successfully added" }
```
----
<br>

### 5. 경조사 지출 통계
+ **URI**
```
GET /schedule/statistics/:id
```

+ **시나리오**
  + 현재 시점 연도를 기준으로 1년 단위로 통계
  + 지출한 Gift를 선물/현금으로 나누어 제공

+ **Request**
```
{ id }
```

+ **Response**
```
200:OK
{
    "10": {
        "money": 100000,
        "gift": 1
    },
    "11": {
        "money": 400000,
        "gift": 3
    }
}
```
----
<br>

### 6. 다음달 경조사 지출 알림
+ **URI**
```
GET /schedule/expectNextCost/:id
```

+ **시나리오**
  + 현재 시점 달을 기준으로 다음달의 지출 예정 내역 알림
  + 선물/현금으로 나누어 제공

+ **Request**
```
{ id }
```

+ **Response**
```
200:OK
[
    7,
    400000,
    3
]
```
