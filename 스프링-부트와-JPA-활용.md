## recompile 노하우 :

spring-devtools 의존성 추가 → 상단메뉴의 build → recomplie’’ 클릭 → 해당 파일만 리컴파일 함

## Test 관련

* Test 실행시 `Transactional`내에서 이루어 져야 함
   * spring annotation사용이 좋음(라이브러리 2개임, javax도 있음)
   * test에 있는 transactional은 실행 후 롤백 진행.

* test 작성 단축키 : crtl + shift + t 