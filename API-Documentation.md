1. [상품 조회](#상품-조회)

    1. [최신순 조회](#최신순-조회)

    2. [카테고리 조회](#카테고리-조회)

2. [API 명세 템플릿](#api-명세-템플릿)


# 상품 조회

## 최신순 조회

## 카테고리 조회

# API 명세 템플릿

* Authentication

Access Token 필요 ✅ | ❌

<br>

* URL

`POST /examples?page=&size=`

<br>

* Request Param Data

|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|page|Integer|페이지|Optional|
|size|Integer|페이지 크기|Optional|

<br>

* Request Form Data

|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|orderId|Long|주문번호 id|Required|
|categoryId|Long|카테고리 id|Optional|

<br>

* Example Request

```json
{
    "orderId": 1,
    "categoryId": 23
}
```

<br>

* Response Parameters

|Parameter|Type|Description|
|:---:|:---:|:---:|
|orderId|Long|주문번호 id|
|totalPrice|Long|주문 금액|

<br>

* Example Response

```json
{
    "status": 200,
    "code": "M109",
    "message": "주문 성공",
    "data": {
        "orderId": 1,
        "totalPrice": 120000
    }
}
```

<br>
