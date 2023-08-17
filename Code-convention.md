## Java code style

Java code style은 [Google Java Style Guide](https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml)를 따르되 일부 수정하여 사용한다.

### 적용 방법

IntelliJ IDEA를 사용할 경우 다음 과정을 따라 적용한다. 

1. IntelliJ IDEA code style XML을 다운한다.
2. IntelliJ를 실행한다.
3. `Settings` - `Editor` - `Code Style` - `Java`을 따라 이동한다.
4. Scheme 옆 톱니바퀴를 클릭한다.
5. Import Scheme 클릭
6. 1번에서 다운로드 받은 파일을 선택한다.

### Tab size

Tab size는 4로 사용한다. (기본값: 2)

### 개행 컨벤션

1. parameter
  * 기본적으로 다음과 같이 작성한다.
    ```java
    // example
    public void method(final Integer param1, final Long param2) {
    }

    // or
    @Column(name = "email", unique = true, nullable = false, length = 100)
    private String email;
    ```
  * method signature 길이가 120자를 초과할 경우 다음과 같이 작성한다.
    ```java
    // example
    public void method(
        final int param1,
        final char param2,
        final String param3
    ) {
        // code
    }
    ```
  * class annotation parameter가 2개 이상일 경우 다음과 같이 작성한다.
    ```java
    // example
    @Entity
    @Table(
        name = "users",
        indexes = @Index(columnList = "publishedDateOn")
    )
    public class Users {
        // definition
    }
    ```
  * method annotation parameter가 2개 이상일 경우 다음과 같이 작성한다.
    ```java
    // example
    @ExceptionHandler({
            IllegalArgumentException.class,
            CustomException.class
    })
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    protected ErrorResponse exampleHandler(Exception e) {
    }
    ```

2. Stream API

  * 첫 라인은 stream()으로 마무리하고, 이후 한 라인 당 한 메서드 할당
    ```java
    // example
    List<Price> numbers = new ArrayList<>();

    long sum = numbers.stream()
        .map(Price::getValue)
        .reduce(Integer::add)
        .orElse(0L);
    ```
    
  * 코드가 라인을 초과할 경우 자동 정렬에 따라 개행
    ```java
    // example
    List<Price> numbers = new ArrayList<>();

    long sum = numbers.stream()
        .map(Price::getValue)
        .reduce(Integer::add)
        .orElseThrow(() -> new IllegalArgumentException(
                "{120자를 초과하는 코드}"));
    ```

### final

* production code에는 불가능한 경우가 아니면 모두 붙인다.
* test code에는 붙이지 않는다.

### static factory method

[정적 팩토리 메서드(Static Factory Method)는 왜 사용할까? - Tecoble](https://tecoble.techcourse.co.kr/post/2020-05-26-static-factory-method/)를 참고한다.

* from: 하나의 매개 변수로 객체를 생성
* of: 둘 이상의 매개 변수로 객체를 생성

### boolean naming

* `isXXX`: 매개 변수와 동등한 지를 표현할 때 사용
* `canXXX`: 행위를 할 수 있는 지 표현할 때 사용
* `existsXXX`: 매개 변수가 존재하는 지 표현할 때 사용
* `hasXXX`: 매개 변수를 소유하고 있는지 표현할 때 사용

## Java class convention

### 대표 class

하나의 java 파일에는 하나의 class만 존재해야한다.

### layer naming

컨트롤러 패키지는 controller, 서비스 패키지는 service로 짓는다.

### controller

컨트롤러 클래스 내에서 메서드 명을 작성할 때는 아래와 같은 접미사를 붙인다.

* [GET] orderList() – 목록 조회 유형의 서비스
* [GET] orderDetails() – 단 건 상세 조회 유형의 controller 메서드
* [PUT] saveOrder() – 등록/수정/삭제 가 동시에 일어나는 유형의 controller 메서드
* [POST] addOrder() – 등록만 하는 유형의 controller 메서드
* [PATCH] modifyOrder() – 수정만 하는 유형의 controller 메서드
* [DELETE] removeOrder() – 삭제만 하는 유형의 controller 메서드

### service

서비스 클래스 안에서 메서드 명을 작성 할 때는 아래와 같은 접두사를 붙인다.

* [GET] findOrder() - 조회 유형의 service 메서드
* [PUT] saveOrder() – 등록/수정/삭제 가 동시에 일어나는 유형의 service 메서드
* [POST] addOrder() - 등록 유형의 service 메서드
* [PATCH] modifyOrder() - 변경 유형의 service 메서드
* [DELETE] removeOrder() - 삭제 유형의 service 메서드
