## URI
||Method|URI|Feat|
|----|----|----|----|
|1|POST|/gift/find?query=선물|추천선물 검색|
|2|GET|/gift/imoticonList|카카오 이모티콘 top10 리스트|
|3|POST|/gift/clickProduct|상품 조회수 증가|
|4|GET|/gift/recommandGift|조회수 기반 상품 추천|
----
<br>

### 1. 추천선물 검색
+ **URI**
```
POST /gift/find?query=선물
```

+ **시나리오**
  + 네이버 쇼핑 검색 API 사용
  + 유저들에게 선물 아이디어 제공

+ **Request**
```
{ query }
```

+ **Response**
```
200:OK
[
    {
        "title": "나이키 <b>undefined</b> 후디 클럽 남성 Club Pullover Hoodie Mens V2654245 21588006",
        "link": "https://search.shopping.naver.com/gate.nhn?id=23922943283",
        "image": "https://shopping-phinf.pstatic.net/main_2392294/23922943283.20200827165718.jpg",
        "lprice": "38400",
        "hprice": "113000",
        "mallName": "네이버",
        "productId": "23922943283",
        "productType": "1",
        "brand": "나이키",
        "maker": "",
        "category1": "패션의류",
        "category2": "남성의류",
        "category3": "티셔츠",
        "category4": ""
    },
    {
        "title": "오프화이트 19FW 남성 반팔티셔츠 <b>undefined</b>",
        "link": "https://search.shopping.naver.com/gate.nhn?id=23813181138",
        "image": "https://shopping-phinf.pstatic.net/main_2381318/23813181138.20200818182256.jpg",
        "lprice": "262900",
        "hprice": "283000",
        "mallName": "네이버",
        "productId": "23813181138",
        "productType": "1",
        "brand": "오프화이트",
        "maker": "",
        "category1": "패션의류",
        "category2": "남성의류",
        "category3": "티셔츠",
        "category4": ""
    }
]
```
----
<br>

### 2. 카카오 이모티콘 top10 리스트
+ **URI**
```
GET /gift/imoticonList
```

+ **시나리오**
  + 카카오의 상위 10개의 이모티콘 리스트 가져오기

+ **Response**
```
200:OK
{
    "items":[
        {
            "artist":"철새",
            "badge":"new",
            "encoded":"8147949844",
            "icon":{"type":["anicon"],"name":["움직이는 이모티콘"],"motion":true,"sound":false},
            "isFavorite":false,
            "isNew":true,
            "title":"늬에시 패밀리2",
            "titleDetailUrl":"https://item.kakaocdn.net/do/03b0f547a0e39f92c8096f5009b72019f43ad912ad8dd55b04db6a64cddaf76d",
            "titleImgUrl":"https://item.kakaocdn.net/do/03b0f547a0e39f92c8096f5009b72019617ea012db208c18f6e83b1a90a7baa7",
            "titleUrl":"the-eunuch-family-ver-2","isPackage":false,"isBigEmo":false},
        {
            "artist":"디듀",
            "badge":"new",
            "encoded":"3147757444",
            "icon":{"type":["anicon"],
            "name":["움직이는이모티콘"],
            "motion":true,"sound":false},
            "isFavorite":false,"isNew":true,
            "title":"엥~",
            "titleDetailUrl":"https://item.kakaocdn.net/do/4ab940eec558df08c5c76dcec1b82f7cf43ad912ad8dd55b04db6a64cddaf76d",
            "titleImgUrl":"https://item.kakaocdn.net/do/4ab940eec558df08c5c76dcec1b82f7c617ea012db208c18f6e83b1a90a7baa7",
            "titleUrl":"what-_3",
            "isPackage":false,
            "isBigEmo":false
        },....
    ]
}
```
----
<br>

### 3. 상품 조회수 증가
+ **URI**
```
POST /gift/clickProduct
```

+ **시나리오**
  + 유저가 상품 클릭할 때마다 조회수 증가

+ **Request**
```
{ title, link, image, lprice, hprice, mallName, productId, productType, brand, maker, category1, category2, category3, category4 }
```

+ **Response**
```
200:OK
{ "message" : `increased click count : ${productId}` }
```
----
<br>

### 4. 조회수 기반 상품 추천
+ **URI**
```
GET /gift/recommandGift
```

+ **시나리오**
  + 조회순으로 상품 나열하기

+ **Response**
```
200:OK
[
    {
        "title": "나이키 <b>undefined</b> 후디 클럽 남성 Club Pullover Hoodie Mens V2654245 21588006",
        "link": "https://search.shopping.naver.com/gate.nhn?id=23922943283",
        "image": "https://shopping-phinf.pstatic.net/main_2392294/23922943283.20200827165718.jpg",
        "lprice": "38400",
        "hprice": "113000",
        "mallName": "네이버",
        "productId": "23922943283",
        "productType": "1",
        "brand": "나이키",
        "maker": "",
        "category1": "패션의류",
        "category2": "남성의류",
        "category3": "티셔츠",
        "category4": ""
    },
    {
        "title": "오프화이트 19FW 남성 반팔티셔츠 <b>undefined</b>",
        "link": "https://search.shopping.naver.com/gate.nhn?id=23813181138",
        "image": "https://shopping-phinf.pstatic.net/main_2381318/23813181138.20200818182256.jpg",
        "lprice": "262900",
        "hprice": "283000",
        "mallName": "네이버",
        "productId": "23813181138",
        "productType": "1",
        "brand": "오프화이트",
        "maker": "",
        "category1": "패션의류",
        "category2": "남성의류",
        "category3": "티셔츠",
        "category4": ""
    }
]
```