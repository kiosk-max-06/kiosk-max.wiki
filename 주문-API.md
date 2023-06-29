## 주문 API(POST /order)

### 기능

- 주문을 저장하고 영수증을 반환합니다

### request body

```json
{
    "menus" : [
	{
            "name" : "아메리카노",
            "count" : 1 ,
            "options" : ["Small", "Ice"]
	},
        {
            "name" : "카페라떼",
            "count" : 1 ,
            "options" : ["Large", "Hot"]
	}
    ],
            "paymentType" : "Card",
            "receivedAmount": 8000,
	    "totalAmount": 8000
}
```

### response body

```json
{
    "orderId": "Int",
    "menuList": [
	{
	    "name": "String",
	    "count": "Int",
	    "Options": []
	},...
    ]
    "paymentType": "String",
    "paymentAmount": "Int",
    "totalAmount": "Int",
    "change": "Int"
}
```