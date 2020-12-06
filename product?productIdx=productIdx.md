## [GET] 상품 상세 조회 (김현기)

> 현기

| 메소드 | 경로         | 짧은 설명                      |
| ------ | ------------ | ------------------------------ |
| GET    | /product?productIdx=productIdx | 상품 상세 정보를 가져옵니다. |

## 요청 URL(로컬) : http://localhost:3000/product?productIdx=1
## 응답 바디

### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "상세 페이지 조회 완료",
    "data": [
        {
            "idx": 1,
            "price": 40000,
            "category": "IT 전자기기",
            "detail": "작년에 구매했는데 1년정도 사용했습니다. 자세한 건 사진 넘겨서 봐주세요. 애플 스토어에서 정품 구매했습니다.",
            "likeNum": 1,
            "commentNum": 0,
            "viewCnt": 102,
            "upAgain": "2020-12-05 05:12:10",
            "isNegoAble": 0,
            "user_idx": 1,
            "createdAt": "2020-12-06 02:12:10",
            "productName": "아이폰 11 pro",
            "manner": 39,
            "local": "성수동 3가",
            "nickName": "apple",
            "user_img": ""
        }
    ]
}
```
manner: 매너온도

upAgain: 마지막 끌올 시간

detail: 상세설명

isNegoAble: 가격제시가능여부 0:제시불가 1: 제시가능
