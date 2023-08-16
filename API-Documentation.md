1. [술 등록](#술-등록)

2. [술 조회](#술-조회)
   1. [술 상세 조회](#술-상세-조회)
   2. [술 목록 조회](#술-목록-조회)
3. [술 수정](#술-수정)
4. [술 삭제](#술-삭제)

5. [장바구니 상품 등록](#장바구니-상품-등록)
6. [장바구니 전체 조회](#장바구니-전체-조회)
7. [장바구니 상품 수량 수정](#장바구니-상품-수량-수정)
8. [장바구니 삭제](#장바구니-삭제)
   1. [장바구니 상품 삭제](#장바구니-상품-삭제)
   2. [장바구니 목록 삭제](#장바구니-목록-삭제)


2. [API 명세 템플릿](#api-명세-템플릿)


# 술 등록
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
# 술 조회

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

## 술 목록 조회

* Authentication

Access Token 필요 ❌

- `page = 0, size = 10` 을 기본값으로 한다.
- region, type 이 없을 때 전체 검색한다.

<br>

* URL

`GET /liquors?page=&size=&region=&type=`

<br>

* Request Param Data

| Parameter |  Type   | Description | Requirement Type |
|:---------:|:-------:|:-----------:|:----------------:|
|   page    | Integer |     페이지     |     Optional     |
|   size    | Integer |   페이지 크기    |     Optional     |
|  region   | String  |     지역명     |     Optional     |
|   type    | String  |    제조 방식    |     Optional     |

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
|    id     | Integer |    술 Id     |    
|   name    | Integer |    술 이름     |  
|   price   | String  |    술 가격     |    
| imageUrl  | String  |    술 이미지    |   
|   stock   | Integer |    술 재고량    | 

<br>

* Example Response

```json
{
  "status": 200,
  "code": "L101",
  "message": "술 목록 조회가 완료되었습니다.",
  "data": [
    {
      "liquorId" : 1,
      "name": "안동소주",
      "brand": "일품",
      "price": 4500,
      "imageUrl": "soolsool.png",
      "stock": 100,
      "alcohol": 25,
      "volume": 1
    },
    {
      "liquorId": 2,,,
    }
  ]
}
```

<br>


# 술 수정

* Authentication

Access Token 필요 ✅

- 판매자만 술 정보 수정이 가능하다.

<br>

* URL

`PUT /liquors/{liquorId}`

<br>

* Request Param Data

| Parameter | Type | Description | Requirement Type |
|:---------:|:----:|:-----------:|:----------------:|

<br>

* Request Form Data

| Parameter |  Type   | Description | Requirement Type |
|:---------:|:-------:|:-----------:|:----------------:|
|   name    | String  |    술 이름     |     Required     |
|   price   | String  |    술 가격     |     Required     |
|   brand   | String  |    술 브랜드    |     Required     |
| imageUrl  | String  |  술 이미지 url  |     Optional     |
|   stock   | Integer |    술 재고량    |     Required     |
|  alcohol  | Double  |    술 도수     |     Required     |
|  volume   | Integer |    술 용량     |     Required     |

<br>

* Example Request

```json
{
    "name": "안동소주",
    "brand": "일품",
    "price": 4500,
    "imageUrl": "soolsool.png",
    "stock": 100,
    "alcohol": 25,
    "volume": 1
}
```

<br>

* Response Parameters

| Parameter | Type | Description |
|:---------:|:----:|:-----------:|

<br>

* Example Response

```json
{
  "status": 200,
  "code": "L101",
  "message": "술 정보 수정이 완료되었습니다.",
  "data": null
}
```

<br>

# 술 삭제

Access Token 필요 ✅

- 술 정보 삭제는 판매자만 가능하다.
  <br>

* URL

`DELETE /liquors/{liquorId}`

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

```json
```

<br>

* Response Parameters

| Parameter | Type | Description |
|:---------:|:----:|:-----------:|

<br>

* Example Response

```json
{
  "status": 204,
  "code": "L101",
  "message": "술 정보 삭제가 완료되었습니다.",
  "data": null
}
```

<br>



# 장바구니 상품 등록

* Authentication

Access Token 필요 ✅

- 구매자만 장바구니 상품 등록이 가능하다.
  <br>

* URL

`POST /cart-items`

<br>

* Request Param Data

| Parameter | Type | Description | Requirement Type |
|:---------:|:----:|:-----------:|:----------------:|

<br>

* Request Form Data

| Parameter | Type | Description | Requirement Type |
|:---------:|:----:|:-----------:|:----------------:|
| liquorId  | Long |   주문번호 id   |     Required     |
| quantity  | Long |   상품 수량  |     Required     |

<br>

* Example Request

```json
{
  "liquorId": 1,
  "quantity": 3
}
```

<br>

* Response Parameters

| Parameter | Type | Description |
|:---------:|:----:|:-----------:|

<br>

* Example Response

```json
{
  "status": 201,
  "code": "C101",
  "message": "장바구니 상품 등록이 완료되었습니다.",
  "data": null
}
```

<br>

# 장바구니 상품 수량 수정

* Authentication

Access Token 필요 ✅

<br>

* URL

`PATCH /cart-items/{cartItemId}`

<br>

* Request Param Data

| Parameter | Type | Description | Requirement Type |
|:---------:|:----:|:-----------:|:----------------:|

<br>

* Request Form Data

|   Parameter    |  Type   | Description | Requirement Type |
|:--------------:|:-------:|:-----------:|:----------------:|
| liquorQuantity | Integer |   장바구니 수량   |     Required     |

<br>

* Example Request

```json
{
  "liquorQuantity": 3
}
```

<br>

* Response Parameters

| Parameter | Type | Description |
|:---------:|:----:|:-----------:|

<br>

* Example Response

```json
{
  "status": 200,
  "code": "C101",
  "message": "장바구니 아이템의 수량이 변경되었습니다.",
  "data": null
}
```

<br>


# 장바구니 전체 조회

* Authentication

Access Token 필요 ✅

<br>

* URL

`GET /cart-items`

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

```json
{
}
```

<br>

* Response Parameters

|   Parameter    |  Type   |  Description  |
|:--------------:|:-------:|:-------------:|
|       id       | Integer |  장바구니 아이템 Id  |    
|   liquorName   | Integer | 장바구니 아이템  이름  |  
|  liquorPrice   | String  | 장바구니 아이템  가격  |    
|    imageUrl    | String  | 장바구니 아이템  이미지 |   
| liquorQuantity | Integer | 장바구니 아이템  수량  | 

<br>

* Example Response

```json
{
  "status": 200,
  "code": "C101",
  "message": "장바구니 조회가 완료되었습니다.",
  "data": [
    {
      "id": 1,
      "liquorName": 1,
      "liquorPrice": 1,
      "imageUrl": 1,
      "liquorQuantity": 1
    },
    {
    }
  ]
}
```

<br>

# 장바구니 삭제

## 장바구니 상품 삭제

* Authentication

Access Token 필요 ✅

<br>

* URL

`DELETE /cart-items/{cartItemId}`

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

```json
```

<br>

* Response Parameters

| Parameter | Type | Description |
|:---------:|:----:|:-----------:|

<br>

* Example Response

```json
{
  "status": 204,
  "code": "C101",
  "message": "장바구니 삭제가 완료되었습니다.",
  "data": null
}
```

## 장바구니 목록 삭제

* Authentication

Access Token 필요 ✅

<br>

* URL

`DELETE /cart-items`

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

```json
{
}
```

<br>

* Response Parameters

| Parameter | Type | Description |
|:---------:|:----:|:-----------:|

<br>

* Example Response

```json
{
  "status": 204,
  "code": "C101",
  "message": "장바구니의 모든 품목이 삭제되었습니다.",
  "data": null
}
```

-----------------------------------------------------------------------------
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


