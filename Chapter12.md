# Chapter12 확장성 있는 DI 프레임워크로 개선

11장의 DI 프레임워크를 개선한다. 

## 12.1 필드와 setter 메소드에 `@Inject` 기능 추가

* 생성자, 필드, setter 메소드를 통해 DI를 지원한다.(각 클래스가 한 가지의 DI 방식만 지원하도록 제한)


## 12.2 필드와 setter 메소드 `@Inject` 구현
:octocat: [#17](#https://github.com/jinuk17/Onion/issues/17)

## 12.3 `@Inject` 개선 
#### 문제점
* 모든 빈과 관련한 정보는 BeanFactory 가 관리하고 있는데, 빈 인스턴스 생성과 주입 작업을 Injector 구현 클래스가 담당하다보니 BeanFactory에게 일을 시키는 거시 아니라 빈 정보를 조회하는 상황이 계속 발생한다.
* 빈 클래스의 상태 정보를 관리하는 `BeanDefinition` 으로 빈 상태 정보 추상화 
* `BeanScanner` 클래스의 이름을 좀 더 명시적으로 `ClasspathBeanDefinitionScanner` 로 rename 리팩토링
* `ClasspathBeanDefinitionScanner`는 애노테시연이 설정된 클래스를 조회한 후 `BeanDefinition` 을 생성해 `BeanFactory`에 전달 
* `ClasspathBeanDefinitionScanner`가 `BeanDefinition`를 `BeanFactory`에 전달할때 강한 의존관계를 가지지 않도록 설계한다.
  * `BeanFactory` 는 2가지 역할을 한다. 
    1. `BeanDefinition`의 저장소 역할
    2. `BeanDefinition`을 이용해 빈 인스턴스를 생성, 의존관계 주입을 담당하는 역할
  * `ClasspathBeanDefinitionScanner`와 `BeanFactory`는 저장과 관련된 의존성을 갖는다. -> `BeanDefinitionRegistry`를 인터페이스를 이용해 느슨한 의존관계를 설정한다.

## 12.4 설정 추가를 통한 유연성 확보
## 12.5 외부 라이브러리 클래스를 빈으로 등록하기 
## 12.6 초기화 기능 추가
## 12.7 인터페이스, DI, DI 컨테이너
## 12.8 웹 서버 도입을 통한 서비스 운영