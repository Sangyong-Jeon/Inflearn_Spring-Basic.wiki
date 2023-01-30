- 스프링 컨테이너는 싱글톤 레지스트리이므로, 스프링 빈이 싱글톤이 되도록 보장해줘야 함
- 스프링이 자바 코드로 무언가 하기는 어렵기 때문에 바이트코드를 조작하는 라이브러리인 CGLIB를 사용한다
- CGLIB는 @Configuration를 통해 사용된다
- @Configuration이 붙은 `AppConfig` 클래스를 살펴보면 다음과 같다

```java
ApplicationContext ac = new AnnotationConfigApplicationContext(AppConfig.class);
AppConfig bean = ac.getBean(AppConfig.class);
System.out.println("bean = " + bean.getClass());
```

- `AnnotationConfigApplicationContext` 에 파라미터에 넘긴 값은 스프링 빈으로 등록되므로 위 코드처럼 빈을 조회할 수 있음
- 클래스 정보를 출력해보면 bean = class hello.core.AppConfig$$EnhancerBySpringCGLIB$$bd47923 이런 식으로 나온다
  - 이는 스프링이 CGLIB를 통해 AppConfig 클래스를 상속받은 임의의 클래스를 만들어서 스프링 빈으로 등록한 것
  - CGLIB는 @Bean이 붙은 메서드마다 스프링 빈이 존재하면 존재하는 빈을 반환하고, 없으면 생성해서 등록하고 반환하는 코드를 동적으로 만들기에 싱글톤이 보장되는 것

### 정리
- `@Bean`만 사용해도 스프링 빈으로 등록되지만, 싱글톤 보장 X
  - [memberRepository()](https://github.com/Sangyong-Jeon/Inflearn_Spring-Basic/blob/main/spring-basic/src/main/java/core/AppConfig.java)처럼 의존관계 주입이 필요해서 메서드를 직접 호출할 때 싱글톤 보장 X
- 스프링 설정 정보는 항상 `@Configuration`을 사용할 것