- 스프링 컨테이너는 다양한 형식의 설정 정보를 사용할 수 있게 유연하게 설계됨
  - 자바코드, XML, Groovy 등
<img width="652" alt="image" src="https://user-images.githubusercontent.com/80039556/214468082-6ed4825c-a93c-469e-bf3c-0b9833f84c29.png">

### 애노테이션 기반 자바 코드 설정 사용
- `new AnnotationConfigApplicationContext(AppConfig.class)`
- `AnnotationConfigApplicationContext` 클래스를 사용하면서 자바코드로 만든 설정 정보를 넘기면 됨

<img width="638" alt="image" src="https://user-images.githubusercontent.com/80039556/214468588-d971fc02-8459-44d2-98e9-d0ac194a15f2.png">

<img width="824" alt="image" src="https://user-images.githubusercontent.com/80039556/214468409-6e5f4a49-178c-419d-afa0-7ca47f8f674e.png">


### XML 설정 사용
- `GenericXmlApplicationContext`를 사용하면서 xml 설정 파일을 넘기면 됨

<img width="645" alt="image" src="https://user-images.githubusercontent.com/80039556/214468626-8e54639b-523d-4c27-bb9a-c33af11f6c2b.png">

<img width="799" alt="image" src="https://user-images.githubusercontent.com/80039556/214468430-6ffb9146-8fdc-426c-92f9-2fa4489fff1a.png">

<br>
<br>

> 최근 스프링부트를 많이 사용하면서 XML 기반 설정은 잘 사용하지 않지만, 많은 레거시 프로젝트들이 XML로 구성되어 있고, XML을 사용하면 컴파일 없이 빈 설정 정보를 변경할 수 있는 장점이 있음