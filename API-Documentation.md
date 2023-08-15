1. [상품 조회](#상품-조회)

    1. [최신순 조회](#최신순-조회)

    2. [카테고리 조회](#카테고리-조회)

    3. [술 등록](#술-등록)

2. [API 명세 템플릿](#api-명세-템플릿)


# 상품 조회

## 최신순 조회

## 카테고리 조회

## 술 등록
- 술 등록은 판매자만 가능하다.

* Authentication

Access Token 필요 ✅

<br>

* URL

`POST /liquors`

<br>

<br>

* Request Form Data

|Parameter|  Type   |Description|Requirement Type|
|:---:|:-------:|:---:|:---:|
|name| String  |술 이름|Required|
|price| String  |술 가격|Required|
|brand| String  |술 브랜드|Required|
|imageUrl| String  |술 이미지 url|Optional|
|stock| Integer |술 재고량|Required|
|alcohol| Double  |술 도수|Required|
|volume| Integer |술 용량|Required|

<br>

* Example Request

```json
{
  "name" : "안동소주",
  "brand" : "일품",
  "price" : 4500,
  "imageUrl" : "soolsool.png",
  "stock" : 100,
  "alcohol" : 25,
  "volume" : 1
  
}
```

<br>

* Response Parameters

|Parameter|Type|Description|
|:---:|:---:|:---:|

<br>

* Example Response

```json
{
    "status": 201,
    "code": "L101",
    "message": "술 등록이 완료되었습니다.",
    "data": null
}
```



## 술 상세 조회

* Authentication

Access Token 필요 ❌

<br>

* URL

`GET /liquors/{liquorId}`

<br>

* Request Param Data

| Parameter | Type | Description | Requirement Type |
|:---------:|:----:|:-----------:|:----------------:|

<br>

* Request Form Data

| Parameter | Type | Description | Requirement Type |
|:---------:|:----:|:-----------:|:----------------:|

<br>

* Example Request

<br>

* Response Parameters

| Parameter |  Type   | Description |
|:---------:|:-------:|:-----------:|
|    id     |  Long   |    술 id     |
|   name    | String  |    술 이름     |
|   price   | String  |    술 가격     |
|   brand   | String  |    술 브랜드    |
| imageUrl  | String  |  술 이미지 url  |
|   stock   | Integer |    술 재고량    |
|  alcohol  | Double  |    술 도수     |
|  volume   | Integer |    술 용량     |

<br>

* Example Response

```json
{
  "status": 201,
  "code": "L101",
  "message": "술 상세 조회가 완료되었습니다.",
  "data": {
    "name": "안동소주",
    "brand": "일품",
    "price": 4500,
    "imageUrl": "soolsool.png",
    "stock": 100,
    "alcohol": 25,
    "volume": 1
  }
}
```

<br>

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


<br>

* Example Response

```json
{
    "status": 201,
    "code": "L101",
    "message": "술 등록이 완료되었습니다.",
    "data": null
}
```

<br>
