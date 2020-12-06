## [GET] 상품 리스트 조회 (윤가영)

> 가영 - `Issue #1`

| 메소드 | 경로         | 짧은 설명                      |
| ------ | ------------ | ------------------------------ |
| GET    | /productList | 상품 리스트 정보를 가져옵니다. |

## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "상품 리스트 조회 완료",
    "data": [
        {
            "idx": 1,
            "productName": "아이폰 11 pro",
            "price": 40000,
            "likeNum": 1,
            "commentNum": 0,
            "createdAt": "2020-12-06T05:20:10.000Z",
            "local": "성수동 3가",
            "imgLink": "https://sopt-27-ky.s3.ap-northeast-2.amazonaws.com/ddangeun/1.jpg"
        },
        {
            "idx": 2,
            "productName": "아이맥",
            "price": 100000,
            "likeNum": 2,
            "commentNum": 3,
            "createdAt": "2020-12-06T04:30:30.000Z",
            "local": "성수동 4가",
            "imgLink": "https://sopt-27-ky.s3.ap-northeast-2.amazonaws.com/ddangeun/2.jpg"
        }
    ]
}
```

### 실패

```json
{
    "status": 500,
    "success": false,
    "message": "상품 리스트 조회 오류"
}
```

