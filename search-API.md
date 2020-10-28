## URI
||Method|URI|Feat|
|----|----|----|----|
|1|POST|/search/:id|경조사 검색하기|
----
<br>

### 1. 경조사 검색하기
+ **URI**
```
POST /search/:id
```

+ **시나리오**
  + 사람 이름 또는 경조사 종류로 검색
  + 사람 이름은 한글자부터 검색 가능

+ **Request**
```
{ id, data }
```

+ **Response**
```
200:OK
[
    {
        "id" : "schedule table pk"
        "event_target": "event_target",
        "type": "type",
        "date": "date",
        "gift": "gift",
        "giveandtake": "giveandtake"
    },
    {
        "id" : "schedule table pk"
        "event_target": "event_target",
        "type": "type",
        "date": "date",
        "gift": "gift",
        "giveandtake": "giveandtake"
    }
]
```