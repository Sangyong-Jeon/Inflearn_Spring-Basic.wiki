
<img width="648" alt="image" src="https://user-images.githubusercontent.com/80039556/214500279-7ba2ac5e-9708-451b-b9e6-d0af45f0d163.png">

- 스프링은 `BeanDifinition`이라는 추상화를 통해 다양한 설정 형식을 지원함
- 쉽게 말하자면 역할과 구현을 개념적으로 나눈 것
  - XML을 읽어서 BeanDefinition 생성
  - 자바 코드를 읽어서 BeanDifinition 생성
  - 스프링 컨테이너는 자바 코드인지, XML인지 몰라도 되고, 오직 BeanDefinition만 알면 됨
- `BeanDefinition`을 빈 설정 메타정보라고 함
  - `@Bean` , `<bean>` 당 각각 하나씩 메타 정보가 생성됨
- 스프링 컨테이너는 이 메타정보를 기반으로 스프링 빈을 생성함

<img width="644" alt="image" src="https://user-images.githubusercontent.com/80039556/214500385-61a46368-ea35-4998-a62b-11963285566f.png">

### BeanDefinition 정보
- BeanClassName : 생성할 빈의 클래스 명 (자바 설정처럼 팩토리 역할의 빈을 사용하면 없음)
- factoryBeanName : 팩토리 역할의 빈을 사용할 경우 이름 (예: appConfig)
- factoryMethodName : 빈을 생성할 팩토리 메서드 지정 (예: memberService)
- Scope : 싱글톤 (기본값)
- lazyInit : 스프링 컨테이너를 생성할 때 빈을 생성하는 것이 아니라, 실제 빈을 사용할 때까지 최대한 생성을 지연처리 하는지 여부
- InitMethodName : 빈을 생성하고, 의존관계를 적용한 뒤에 호출되는 초기화 메서드 명
- DestroyMethodName : 빈의 생명주기가 끝나서 제거하기 직전에 호출되는 메서드 명
- Constructor arguments, Properties : 의존관계 주입에서 사용함 (자바 설정처럼 팩토리 역할의 빈을 사용하면 없음)

### 정리
- BeanDefinition을 직접 생성해서 스프링 컨테이너에 등록할 수 있음
- 하지만 실무에서 직접 정의하거나 사용할 일은 거의 없으므로 개념만 이해하고 넘어가자
- 여기서도 중요한 것은 추상화를 통해 여러 형식을 지원하는 것!!!