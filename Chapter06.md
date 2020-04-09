# Chapter06 서블릿/JSP를 활용해 동적인 웹 애플리케이션 개발하기

### 학습 목표
* 서블릿/JSP
* 쿠키 & 세션의 동작 원리
* MVC 패턴

## 6.1 서블릿/JSP로 회원관리 기능 다시 개발하기
### 6.1.1 서블릿/JSP 복습
* 서블릿에서 프로그래밍으로 HTML을 동적으로 직접 생성하는데에는 비용이 많이 든다. 
* *.jsp -> *.html
* JSP(Java Server Page) : 정적인 HTML은 그대로 두고 동적으로 변경되는 부분만 JSP 구문을 활용해 프로그래밍으로 구현한다.
  * JSP scriptlet`<% %>` : 자바 구문을 그대로 사용할 수 있다. 
    * JSP 에 복잡한자바 코드가 섞여 유지보수가 힘들다.
  * JSTL(JavaServer Pages Standard Tag Library), EL(Expression Language) 
    * JSP를 템플릿 기반으로 사용, 데이터를 바인딩하는 기능, 문법들
    * JSP에서 자바 코드를 제거 할 수 있다.
    * 완벽하게 제거하려면 **MVC 패턴** 기반의 개발이 필요하다.
### 6.1.2 개인정보수정 실습
### 6.1.3 로그인/로그아웃 기능 실습
### 6.1.4 회원 목록 및 개인정보 수정 보안 강화 실습
### 6.1.5 중복 코드 제거
---
## 6.2 세션(HttpSession) 요구사항 및 실습
* HTTP는 무상태(Stateless) 프로토콜
* 상태 유지를 위해 Cookie를 사용
  * 보안에 취약하다
* Cookie의 단점을 보안하기 위해 Session 등장
* Cookie & Session 으로 HTTP 상태(stateful) 프로토콜 사용
  * 쿠키 : client side 에서 상태 유지를 위해 최소한의 정보를 저장한다.(session key or id)
  * 세션 : server side 에서 상태 정보를 저장한다.
### 6.2.1 요구사항
### 6.2.2 요구사항 분리 및 힌트
---
## 6.3 세션(HttpSession) 구현
### 6.3.1 고유한 아이디 생성
### 6.3.2 쿠키를 활용해 아이디 전달
### 6.3.3 모든 클라이언트의 세션 데이터에 대한 저장소 추가
### 6.3.4 클라이언트별 세션 저장소 추가
* 쿠키는 보안을 좀 더 강화하기 위해 domain, path, max-age, expired, secure 속성을 사용할 수 있다. [Cookies](https://developer.mozilla.org/ko/docs/Web/HTTP/Cookies)
---
## 6.4 MVC 프레임워크 요구사항 1단계
### 6.4.1 요구사항
### 6.4.2 요구사항 분리 및 힌트
---
## 6.5 MVC 프레임워크 구현 1단계
---
## 6.6 쉘 스크립트를 활용한 배포 자동화
