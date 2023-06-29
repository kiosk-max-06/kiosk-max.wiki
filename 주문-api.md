## 주문 저장 및 영수증 출력 (POST /order)

### 기능

- 주문을 저장하고 영수증을 반환합니다

#### Request body

```json
{
    "menus" : [
	{
            "name" : "String",
            "count" : "Int",
            "options" : [] // 옵션 목록 ice, hot 중 하나와 large, small 중 하나
	}, // 주문한 메뉴마다 반복
    ],
            "paymentType" : "String", // card, cash 중 하나
            "receivedAmount": "Int",
	    "totalAmount": "Int"
}
```

#### Response body

```json
{
    "orderId": "Int",
    "menuList": [
	{
	    "name": "String",
	    "count": "Int",
	    "Options": [] // 각 메뉴별 옵션
	}, // 주문한 메뉴마다 반복
    ]
    "paymentType": "String",
    "paymentAmount": "Int",
    "totalAmount": "Int",
    "change": "Int"
}
```