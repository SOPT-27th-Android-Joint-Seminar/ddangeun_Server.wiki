## [GET] 상품 이미지 상세 조회 (김현기)

> 현기

| 메소드 | 경로         | 짧은 설명                      |
| ------ | ------------ | ------------------------------ |
| GET    | /product/image?productIdx=productIdx | 상품 상세 이미지 정보를 가져옵니다. |

## 요청 URL(로컬) : http://localhost:3000/product/image?productIdx=1
## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "상세상품 이미지 조회 완료",
    "data": [
        {
            "idx": 1,
            "imgLink": "https://sopt-27-ky.s3.ap-northeast-2.amazonaws.com/ddangeun/1.jpg",
            "product_idx": 1
        },
        {
            "idx": 7,
            "imgLink": "https://sopt-27-ky.s3.ap-northeast-2.amazonaws.com/ddangeun/7.jpg",
            "product_idx": 1
        },
        {
            "idx": 8,
            "imgLink": "https://sopt-27-ky.s3.ap-northeast-2.amazonaws.com/ddangeun/8.jpg",
            "product_idx": 1
        }
    ]
}
```
