## Java code style

Java code
style은 [Google Java Style Guide](https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml)
를 따르되 일부 수정하여 사용한다.

IntelliJ의 경우 [IntelliJ Java code style 적용]()을 참고한다.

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

[정적 팩토리 메서드(Static Factory Method)는 왜 사용할까? - Tecoble](https://tecoble.techcourse.co.kr/post/2020-05-26-static-factory-method/)
를 참고한다.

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

### Controller layer

패키지 이름은 controller로 짓는다.

컨트롤러 클래스 내에서 메서드 명을 작성할 때는 아래의 규칙을 따른다.

| HTTP Method | Naming rules     | Description          |
|-------------|------------------|----------------------|
| GET         | XXX**List**()    | 목록 조회를 할 경우          |
| GET         | XXX**Details**() | 하나를 상세 조회할 경우        |
| PUT         | **save**XXX()    | 덮어쓰기(등록/수정/삭제)를 할 경우 |
| POST        | **add**XXX()     | 새로운 등록을 할 경우         |
| PATCH       | **modify**XXX()  | 수정만 할 경우             |
| DELETE      | **remove**XXX()  | 삭제만 할 경우             |

### Service layer

패키지 이름은 controller로 짓는다.

서비스 클래스 내에서 메서드 명을 작성할 때는 아래의 규칙을 따른다.

| HTTP Method | Naming rules    | Description          |
|-------------|-----------------|----------------------|
| GET         | **find**XXX()   | 조회를 할 경우             |
| PUT         | **save**XXX()   | 덮어쓰기(등록/수정/삭제)를 할 경우 |
| POST        | **add**XXX()    | 새로운 등록을 할 경우         |
| PATCH       | **modify**XXX() | 수정만 할 경우             |
| DELETE      | **remove**XXX() | 삭제만 할 경우             |
