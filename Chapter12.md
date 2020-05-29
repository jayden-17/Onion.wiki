# Chapter12 확장성 있는 DI 프레임워크로 개선

11장의 DI 프레임워크를 개선한다. 

## 12.1 필드와 setter 메소드에 `@Inject` 기능 추가

* 생성자, 필드, setter 메소드를 통해 DI를 지원한다.(각 클래스가 한 가지의 DI 방식만 지원하도록 제한)


## 12.2 필드와 setter 메소드 `@Inject` 구현
:octocat: [#17](https://github.com/jinuk17/Onion/issues/17)

## 12.3 `@Inject` 개선 
:octocat: [#18](https://github.com/jinuk17/Onion/issues/18)

## 12.4 설정 추가를 통한 유연성 확보
* 패키지 명을 외부에서 전달할 수 있게 하자 :octocat: [#19](https://github.com/jinuk17/Onion/issues/19)
* JdbcTemplate 을 빈으로 등록하자 :octocat: [#20](https://github.com/jinuk17/Onion/issues/20)
## 12.5 외부 라이브러리 클래스를 빈으로 등록하기 
* 데이터베이스에 종속되지 않고, Connection Pooling 을 지원하도록 개선하다.:octocat: [#21](https://github.com/jinuk17/Onion/issues/21)
## 12.6 초기화 기능 추가
## 12.7 인터페이스, DI, DI 컨테이너
## 12.8 웹 서버 도입을 통한 서비스 운영