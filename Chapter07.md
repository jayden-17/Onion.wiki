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
:bangbang:
### 7.1.2 회원 목록 실습
### 7.1.3 개인정보 수정 실습
:octocat: [#12](https://github.com/jinuk17/Onion/issues/12)
---
## 7.2 DAO 리팩토링 실습
#### `ServletContextListener`
`컴파일타임 Exception` vs `런타임 Exception`
(https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html)
:octocat: [#13](https://github.com/jinuk17/Onion/issues/13)