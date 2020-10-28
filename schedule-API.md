## UR1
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
POST /schedule/:id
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
POST /schedule/:id?{event_id}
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
