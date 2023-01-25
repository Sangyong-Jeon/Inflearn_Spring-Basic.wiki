# 들어가기에 앞서

- ApplicationContext를 스프링 컨테이너라고 함
- ApplicationContext는 인터페이스
- 스프링 컨테이너를 부를 때 BeanFactory와 ApplicationContext를 구분해서 이야기하지만 일반적으로 ApplicationContext를 뜻함
- 스프링 컨테이너를 생성할 때는 구성 정보를 지정해야 함
  - 스프링 컨테이너는 파라미터로 넘어온 설정 클래스 정보를 사용해 스프링 빈을 등록함
  - 스프링 컨테이너는 설정 정보를 참고해서 의존관계를 주입(DI)함

# BeanFactory와 ApplicationContext

<img width="339" alt="image" src="https://user-images.githubusercontent.com/80039556/214464748-5e6a01c6-3a60-47de-aeff-adb0c5ab8e6d.png">

### BeanFactory

- 스프링 컨테이너의 최상위 인터페이스
- 스프링 빈을 관리하고 조회하는 역할 담당

### ApplicationContext

<img width="649" alt="image" src="https://user-images.githubusercontent.com/80039556/214464884-445826e9-ad7e-4cd6-9e1b-cd48f0f6820a.png">


- BeanFactory 기능을 모두 상속받아서 제공
- 메시지소스를 활용한 국제화 기능 : 예를 들면 한국이면 한국어, 영어권이면 영어로 출력
- 환경 변수 : 로컬, 개발, 운영 등을 구분해서 처리
- 애플리케이션 이벤트 : 이벤트를 발행하고 구독하는 모델을 편리하게 지원
- 편리한 리소스 조회 : 파일, 클래스패스, 외부 등에서 리소스를 편리하게 조회