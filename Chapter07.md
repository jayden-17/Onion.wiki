# Chapter07 DB를 활용해 데이터를 영구적으로 저장하기

#### 목표
* 데이터베이스를 도입해 데이터를 영구적으로 저장하고 조회하자.
* 현재 구현되어 있는 회원 정보를 데이터베이스를 이용해 저장하자.

#### JDBC
  * 데이터베이스와의 통신을 담당하도록 지원하는 자바 표준, `java.sql` 패키지
  * 구현코드는 거의 없고, 데이터베이스 통신을 위한 **인터페이스**만 제공
  * 구현은 각 데이터베이스 벤더에서 제공
  * (서블릿 동일, 서블릿 스펙만 제공, 구현은 서블릿 컨테이버 벤더에서 ex)spring framework)
---
## 7.1 회원 데이터를 DB에 저장하기 실습 
`http://github.com/slipp/jwp-basic` / `step2-user-with-mvc-framework` 
### 7.1.1 실습 코드 리뷰 및 JDBC 복습
#### `ServletContextListener`
  * `@WebListener` 설정 또는 `addListener()` 을 통해 등록 가능
  * `contextInitialized`, `contextDestroyed` 시점의 코드를 추가할 수 있다.

### 7.1.2 회원 목록 실습
### 7.1.3 개인정보 수정 실습
:octocat: [#12](https://github.com/jinuk17/Onion/issues/12)

---
## 7.2 DAO 리팩토링 실습
#### 리팩토링 팁
  * 변화가 발생하는 부분(개발자가 구현할 수 밖에 없는 부분), 변화가 없는 부분(공통 라이브러리로 분리할 부분) 분리

#### `컴파일타임 Exception` vs `런타임 Exception`
(https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html)
  * API 를 사용하는 모든 곳에서 이 예외를 처리해야하는가? Yes -> `컴파일타임 Exception`
  * API 를 사용하는 일부분에서 이 예외를 처리해야하는가? Yes -> `런타임 Exception`
  * 큰 문제가 발생했는가? 복구할 방법이 없는가? Yes -> `런타임 Exception`
  * 아직도 애매한가? Yes -> `런타임 Exception`

> 대부분 RuntimeException 사용

### 7.2.1 요구사항
### 7.2.2 요구사항 분리 및 힌트
---
## 7.3 동영상을 활용한 DAO 리팩토링 실습
---
## 7.4 DAO 리팩토링 및 설명
### 7.4.1 메소드 분리
### 7.4.2 클래스 분리
### 7.4.3 UserDao와 InsertJdbcTemplate의 의존관계 분리
### 7.4.4 InsertJdbcTemplate과 UpdateJdbcTemplate 통합
### 7.4.5 User 의존관계 제거 및 SQL 쿼리 인자로 전달
### 7.4.6 SELECT문에 대한 리팩토링
### 7.4.7 JdbcTemplate과 SelectJdbcTemplate 통합하기
### 7.4.8 인터페이스 추가를 통한 문제점 해결
### 7.4.9 런타임 Exception 추가 및 AutoClosable 활용한 자원 반환
### 7.4.10 제너릭(generic)을 활용한 개선
### 7.4.11 가변인자를 활용해 쿼리에 인자 전달하기
### 7.4.12 람다를 활용한 구현
:octocat: [#13](https://github.com/jinuk17/Onion/issues/13)