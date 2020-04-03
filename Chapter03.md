# Chapter03 개발 환경 구축 및 웹 서버 실습 요구사항

## 3.1 서비스 요구사항

### 질문/답변 게시판
1. **질문/답변 게시판**에 처음 접근하면 **질문 목록**을 볼 수 있다.
2. **질문 목록 화면**에서 **회원가입, 로그인, 로그아웃, 개인정보 수정, 질문하기 화면 이동**이 가능하다.
3. **회원가입 버튼**을 클릭하면 **회원가입 화면**을 통해 **회원가입**을 할 수 있다.
4. **로그인 버튼**을 클릭하면 **로그인 창**을 통해 가입된 회원이면 **로그인**이 가능하다.
5. **질문하기 버튼**을 클릭하면 **질문하기 화면**을 통해 사용자는 **질문**을 할 수 있다.
6. **질문 목록**에서 각 **질문**을 클릭하면 **질문 상세 보기 화면**으로 이동할 수 있다.
7. **질문 상세 보기 화면**에서는 **답변을 추가** 할 수 있다.
8. **질문 상세 보기 화면**에서는 **질문/답변 수정, 삭제**가 가능하다.


## 3.2 로컬 개발 환경 구축 [Issue #2](https://github.com/jinuk17/Onion/issues/2)

* 언어 : [Kotlin](https://kotlinlang.org) 1.3.21
* 개발환경 : [IntelliJ IDEA](https://www.jetbrains.com/ko-kr/idea/)
* 빌드도구 : [Gradle](https://kotlinlang.org/docs/reference/using-gradle.html)
* 소스저장소 : [:octocat: GitHub](https://github.com/jinuk17/Onion)

## 3.3 원격 서버에 배포 [Issue #3](https://github.com/jinuk17/Onion/issues/3)

`TODO 원격 서버 아직 준비 못함`

### 고려사항
1. `root` 가 아닌 배포 담당 계정 추가(ex. deploy)
2. UTF-8 인코딩 설정(한글 이슈)
3. JDK, 빌드 툴(Gradle, Maven...) 설치
3. 원격 소스 저장소 연동을 위한 git 설치
4. 방화벽 설정
5. CI, CD 

## 3.4 웹 서버 실습 [Issue #4](https://github.com/jinuk17/Onion/issues/4)