## API 응답 양식

### controller 예시

```java
@GetMapping("/hello")
public ResponseEntity<ApiResponse> get() {

    return ResponseEntity.ok(ApiResponse.of(DefaultResultCode.DEFAULT_RESULT_CODE,data));
}
```

### 정상 응답

```json
{
  "status": 200,
  "code": "M109",
  "message": "회원 이미지 변경에 성공하였습니다.",
  "data": {
    "status": "success",
    "imageUrl": "https://xxx.com/A.jpg"
  }
}
```

- message : 결과에 대한 message를 작성합니다.
- status : http status code를 작성합니다.
- data : 결과 객체를 JSON 형태로 나타냅니다.
- code : 결과에 할당되는 유니크한 코드 값입니다.

### 예외 응답

```json
{
  "message": "Invalid Input Value",
  "status": 400,
  "code": "C001"
}
```

- message : 에러에 대한 message를 작성합니다.
- status : http status code를 작성합니다.
- code : 에러에 할당되는 유니크한 코드 값입니다.

## 술 endpoint

### 술 등록

#### Constraints

| HTTP method | URL      | Authentication | Role   |
| ----------- | -------- | -------------- | ------ |
| POST        | /liquors | ✅             | 판매자 |

#### Request form data

| Parameter |  Type   |  Description  | Requirement type |
| :-------: | :-----: | :-----------: | :--------------: |
|   name    | string  |    술 이름    |     required     |
|   price   | string  |    술 가격    |     required     |
|   brand   | string  |   술 브랜드   |     required     |
| imageUrl  | string  | 술 이미지 url |                  |
|   stock   | integer |   술 재고량   |     required     |
|  alcohol  | double  |    술 도수    |     required     |
|  volume   | integer |    술 용량    |     required     |

#### Example request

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

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 201,
  "code": "L101",
  "message": "술 등록이 완료되었습니다.",
  "data": null
}
```

### 술 상세 조회

#### Constraints

| HTTP method | URL                 | Authentication | Role |
| ----------- | ------------------- | -------------- | ---- |
| GET         | /liquors/{liquorId} | ❌             |      |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Example request

```java

```

#### Response parameters

| Parameter |  Type   |  Description  |
| :-------: | :-----: | :-----------: |
|    id     |  Long   |     술 id     |
|   name    | string  |    술 이름    |
|   price   | string  |    술 가격    |
|   brand   | string  |   술 브랜드   |
| imageUrl  | string  | 술 이미지 url |
|   stock   | integer |   술 재고량   |
|  alcohol  | double  |    술 도수    |
|  volume   | integer |    술 용량    |
| relatedLiquors | LiquorElementResponse | 함께 많이 구매된 상품 목록 |

#### Example response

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
    "volume": 1,
    "relatedLiquors": [
        {
            "id": 5,
            "name": "얼음딸기주",
            "price": "4500",
            "imageUrl": "/strawberry-url",
            "stock": 99
        }
    ]
  }
}
```

### 술 목록 조회

#### Constraints

| HTTP method | URL      | Authentication | Role |
| ----------- | -------- | -------------- | ---- |
| GET         | /liquors | ❌             |      |

#### Request param data

| Parameter |  Type   | Description | Requirement type |
| :-------: | :-----: | :---------: | :--------------: |
|   page    | integer |   페이지    |                  |
|   size    | integer | 페이지 크기 |                  |
|   brew    | string  |  제조 방식  |                  |
|  region   | string  |   지역명    |                  |
|  status   | string  |  판매 상태  |                  |
|   brand   | string  |   브랜드    |                  |

#### Request form data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Example request

```json

```

#### Response parameters

| Parameter |  Type   | Description |
| :-------: | :-----: | :---------: |
|    id     | integer |    술 Id    |
|   name    | integer |   술 이름   |
|   price   | string  |   술 가격   |
| imageUrl  | string  |  술 이미지  |
|   stock   | integer |  술 재고량  |

#### Example response

```json
{
  "status": 200,
  "code": "L101",
  "message": "술 목록 조회가 완료되었습니다.",
  "data": [
    {
      "id": 1,
      "name": "안동소주",
      "price": 4500,
      "imageUrl": "soolsool.png",
      "stock": 100
    },
    {
      "id": 2
    }
  ]
}
```

### 술 수정

#### Constraints

| HTTP method | URL                 | Authentication | Role   |
| ----------- | ------------------- | -------------- | ------ |
| PUT         | /liquors/{liquorId} | ✅             | 판매자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter |  Type   |  Description  | Requirement type |
| :-------: | :-----: | :-----------: | :--------------: |
|   name    | string  |    술 이름    |     required     |
|   price   | string  |    술 가격    |     required     |
|   brand   | string  |   술 브랜드   |     required     |
| imageUrl  | string  | 술 이미지 url |                  |
|   stock   | integer |   술 재고량   |     required     |
|  alcohol  | double  |    술 도수    |     required     |
|  volume   | integer |    술 용량    |     required     |

#### Example request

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

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 200,
  "code": "L101",
  "message": "술 정보 수정이 완료되었습니다.",
  "data": null
}
```

### 술 삭제

#### Constraints

| HTTP method | URL                 | Authentication | Role   |
| ----------- | ------------------- | -------------- | ------ |
| DELETE      | /liquors/{liquorId} | ✅             | 판매자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Example request

```json

```

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 204,
  "code": "L101",
  "message": "술 정보 삭제가 완료되었습니다.",
  "data": null
}
```

## 장바구니 endpoint

### 장바구니 상품 등록

#### Constraints

| HTTP method | URL         | Authentication | Role   |
| ----------- | ----------- | -------------- | ------ |
| POST        | /cart-items | ✅             | 구매자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter |  Type   | Description | Requirement type |
| :-------: | :-----: | :---------: | :--------------: |
| liquorId  |  Long   | 주문번호 id |     required     |
| quantity  | integer |  상품 수량  |     required     |

#### Example request

```json
{
  "liquorId": 1,
  "quantity": 3
}
```

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 201,
  "code": "C101",
  "message": "장바구니 상품 등록이 완료되었습니다.",
  "data": 1
}
```

### 장바구니 상품 수량 수정

#### Constraints

| HTTP method | URL                      | Authentication | Role   |
| ----------- | ------------------------ | -------------- | ------ |
| PATCH       | /cart-items/{cartItemId} | ✅             | 구매자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

|   Parameter    |  Type   |  Description  | Requirement type |
| :------------: | :-----: | :-----------: | :--------------: |
| liquorQuantity | integer | 장바구니 수량 |     required     |

#### Example request

```json
{
  "liquorQuantity": 3
}
```

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 200,
  "code": "C101",
  "message": "장바구니 아이템의 수량이 변경되었습니다.",
  "data": null
}
```

### 장바구니 전체 조회

#### Constraints

| HTTP method | URL         | Authentication | Role   |
| ----------- | ----------- | -------------- | ------ |
| GET         | /cart-items | ✅             | 구매자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Example request

```json

```

#### Response parameters

|   Parameter    |  Type   |      Description       |
| :------------: | :-----: | :--------------------: |
|       id       |  Long   |   장바구니 아이템 Id   |
|   liquorName   | String  |  장바구니 아이템 이름  |
|  liquorPrice   | String  |  장바구니 아이템 가격  |
|    imageUrl    | String  | 장바구니 아이템 이미지 |
| liquorQuantity | integer |  장바구니 아이템 수량  |

#### Example response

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
    {}
  ]
}
```

### 장바구니 상품 삭제

#### Constraints

| HTTP method | URL                      | Authentication | Role   |
| ----------- | ------------------------ | -------------- | ------ |
| DELETE      | /cart-items/{cartItemId} | ✅             | 구매자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Example request

```json

```

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 200,
  "code": "C101",
  "message": "장바구니 삭제가 완료되었습니다.",
  "data": null
}
```

### 장바구니 목록 삭제

#### Constraints

| HTTP method | URL         | Authentication | Role   |
| ----------- | ----------- | -------------- | ------ |
| DELETE      | /cart-items | ✅             | 구매자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Example request

```json

```

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 200,
  "code": "C101",
  "message": "장바구니의 모든 품목이 삭제되었습니다.",
  "data": null
}
```

## 회원 endpoint

### 회원 등록

#### Constraints

| HTTP method | URL      | Authentication | Role |
| ----------- | -------- | -------------- | ---- |
| POST        | /members | ❌             |      |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter |  Type  | Description | Requirement type |
| :-------: | :----: | :---------: | :--------------: |
| roleName  | string |    역할     |                  |
|   email   | string |   이메일    |     required     |
| password  | string |  비밀번호   |     required     |
|   name    | string |    이름     |     required     |
|  mileage  | string |  마일리지   |     required     |
|  address  | string |    주소     |     required     |

#### Example request

```json
{
  "roleName": "CUSTOMER",
  "email": "woowa@naver.com",
  "password": "woowa",
  "name": "김배달",
  "mileage": "13000",
  "address": "잠실역 루터회관"
}
```

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 201,
  "code": "M101",
  "message": "회원 등록이 완료되었습니다.",
  "data": null
}
```

### 회원 조회

#### Constraints

| HTTP method | URL      | Authentication | Role   |
| ----------- | -------- | -------------- | ------ |
| GET         | /members | ✅             | 구매자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Example request

```json

```

#### Response parameters

| Parameter |  Type  | Description |
| :-------: | :----: | :---------: |
| roleName  | string |    역할     |
|   email   | string |   이메일    |
|   name    | string |    이름     |
|  mileage  | string |  마일리지   |
|  address  | string |    주소     |

#### Example response

```json
{
  "status": 200,
  "code": "M101",
  "message": "회원 조회가 완료되었습니다.",
  "data": [
    {
      "roleName": "CUSTOMER",
      "email": "woowa@naver.com",
      "name": "김배달",
      "mileage": "13000",
      "address": "잠실역 루터회관"
    },
    {}
  ]
}
```

### 회원 수정

#### Constraints

| HTTP method | URL      | Authentication | Role   |
| ----------- | -------- | -------------- | ------ |
| PATCH       | /members | ✅             | 구매자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter |  Type  | Description | Requirement type |
| :-------: | :----: | :---------: | :--------------: |
| password  | string |  비밀번호   |     required     |
|   name    | string |    이름     |     required     |
|  address  | string |    주소     |     required     |

- 비밀 번호, 이름 , 주소만 바꿀 수 있다.

#### Example request

```json

```

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 200,
  "code": "M101",
  "message": "회원 수정이 완료되었습니다.",
  "data": null
}
```

### 회원 마일리지 충전

#### Constraints

| HTTP method | URL              | Authentication | Role   |
| ----------- | ---------------- | -------------- | ------ |
| PATCH       | /members/mileage | ✅             | 구매자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter |  Type  | Description | Requirement type |
| :-------: | :----: | :---------: | :--------------: |
|  mileage  | string |  마일리지   |     required     |

#### Example request

```json
{
  "mileage": 2000
}
```

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 200,
  "code": "M101",
  "message": "회원 마일리지 수정이 완료되었습니다.",
  "data": null
}
```

### 회원 삭제

#### Constraints

| HTTP method | URL      | Authentication | Role   |
| ----------- | -------- | -------------- | ------ |
| DELETE      | /members | ✅             | 구매자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Example request

```json

```

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 204,
  "code": "M101",
  "message": "회원 삭제가 완료되었습니다.",
  "data": null
}
```

## 주문서 endpoint

### 주문서 등록

#### Constraints

| HTTP method | URL       | Authentication | Role        |
| ----------- | --------- | -------------- | ----------- |
| POST        | /receipts | ✅             | 모든 사용자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Example request

```json

```

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 201,
  "code": "R101",
  "message": "주문서 등록이 완료되었습니다.",
  "data": null
}
```

### 주문서 조회

#### Constraints

| HTTP method | URL                   | Authentication | Role        |
| ----------- | --------------------- | -------------- | ----------- |
| GET         | /receipts/{receiptId} | ✅             | 모든 사용자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Example request

```json

```

#### Response parameters

- ReceiptResponse

|      Parameter      |           Type            |   Description   |
| :-----------------: | :-----------------------: | :-------------: |
|         id          |           Long            |  주문서 아이디  |
|      memberId       |           Long            |     멤버 ID     |
|    receiptStatus    |          String           |   주문서 상태   |
| originalTotalPrice  |          String           |  총 주문 금액   |
|    mileageUsage     |          String           | 마일리지 사용량 |
| purchasedTotalPrice |          String           |    실구매가     |
|    totalQuantity    |            int            |     총 수량     |
| receiptItemResponse | List<ReceiptItemResponse> |      주소       |

- ReceiptItemResponse

|    Parameter    |  Type   | Description |
| :-------------: | :-----: | :---------: |
|    liquorId     | string  |    술 ID    |
|      brew       | string  |    종류     |
|     region      | string  |    지역     |
|     status      | string  |  판매 상태  |
|      name       | string  |   술 이름   |
|      price      | string  |    가격     |
|      brand      | Integer |   브랜드    |
|    imageUrl     | string  |   이미지    |
|      stock      | string  |    재고     |
|     alcohol     | string  |    도수     |
|     volume      | string  |    용량     |
| expiration_date | string  |  유통기한   |

#### Example response

```json
{
  "status": 200,
  "code": "R103",
  "message": "주문서가 정상적으로 검색되었습니다.",
  "data": {
    "id": 3,
    "memberId": 3,
    "receiptStatus": "INPROGRESS",
    "originalTotalPrice": "12000",
    "mileageUsage": "1000",
    "purchasedTotalPrice": "11000",
    "totalQuantity": 1,
    "receiptItemResponse": [
      {
        "liquorId": 1,
        "quantity": 1,
        "brew": "막걸리",
        "region": "서울",
        "status": "SALE",
        "name": "안동소주",
        "price": "4500",
        "brand": "일품",
        "imageUrl": "soolsool.png",
        "stock": "100",
        "alcohol": "25",
        "volume": "1",
        "expiration_date": "2021-12-31"
      }
    ]
  }
}
```

### 주문서 수정

#### Constraints

| HTTP method | URL                   | Authentication | Role        |
| ----------- | --------------------- | -------------- | ----------- |
| PATCH       | /receipts/{receiptId} | ✅             | 모든 사용자 |

#### Request param data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |

#### Request form data

|     Parameter     |  Type  | Description | Requirement type |
| :---------------: | :----: | :---------: | :--------------: |
| receiptStatusType | String | 주문서 상태 |     Required     |

#### Example request

```json
{
  "receiptStatusType": "CANCELED"
}
```

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 201,
  "code": "R102",
  "message": "주문서 상태 변경이 완료되었습니다.",
  "data": null
}
```

## 주문(결제) endpoint

### 주문(결제) 준비 요청

#### Constraints

| HTTP method | URL          | Authentication | Role   |
| ----------- | ------------ | -------------- | ------ |
| POST        | /order/ready | ✅             | 구매자 |

#### Request form data

| Parameter | Type | Description | Requirement type |
| :-------: | :--: | :---------: | :--------------: |
| receiptId | Long |  주문서 id  |     required     |

#### Example request

```json
{
  "receiptId": 1
}
```

#### Example response

```json
{
  "status": 200,
  "code": "O101",
  "message": "결제 준비가 완료 되었습니다.",
  "data": null
}
```

---

### 주문(결제) 승인 요청

#### Constraints

| HTTP method | URL            | Authentication | Role   |
| ----------- | -------------- | -------------- | ------ |
| POST        | /order/approve | ✅             | 구매자 |

#### Request param data

| Parameter |  Type  |     Description      | Requirement type |
| :-------: | :----: | :------------------: | :--------------: |
| pg_token  | String | 결제 요청 응답 token |     required     |

#### Request Model Attribute data

| Parameter |  Type  | Description  | Requirement type |
| :-------: | :----: | :----------: | :--------------: |
| receiptId |  Long  |  주문서 id   |     required     |
|    tid    | String | 결제 고유 id |     required     |

#### Response parameters

| Parameter | Type | Description |
| :-------: | :--: | :---------: |

#### Example response

```json
{
  "status": 200,
  "code": "L102",
  "message": "상품 결제가 완료 되었습니다.",
  "data": null
}
```
