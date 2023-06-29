## 카테고리 별 메뉴 목록 조회 (GET /)
### 기능
- 카테고리 별 메뉴 목록을 조회합니다.

#### Response Body
```json
[
	{
		"id": "Int",
		"name": "String"
		"menus": [
			{
				"id": "Int",
				"name": "String",
				"categoryId": "Int",
				"price": "Int",
				"image": "String"
			},
                  // 카테고리 별 메뉴 개수만큼 반복
		]
	},
	// 카테고리 개수만큼 반복
]
```

