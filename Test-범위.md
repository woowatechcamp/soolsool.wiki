## Test 작성
- 인수 테스트 (@SpringBootTest)
    - Controller (Happy Case, RestAssured Test)

- 통합 테스트 (@SpringBootTest)
    - Controller (선택) -> RestAssured Test
    - Service (UnHappy Case)
    - Repository - 추가 정의 메서드 위주 (Happy Case, @DataJpaTest)

- 단위 테스트
    - Service (Happy & UnHappy Case, Mock Test)
    - Domain (Happy & UnHappy Case, Mock Test)