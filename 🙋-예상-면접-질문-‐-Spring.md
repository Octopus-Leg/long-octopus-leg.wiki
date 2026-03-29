## [📖 스프링 교과서](https://github.com/2025-cs-study/long-octopus-leg/wiki/%F0%9F%93%96-%EC%8A%A4%ED%94%84%EB%A7%81-%EA%B5%90%EA%B3%BC%EC%84%9C)
<details>
<summary><h3> 01 | 현실 세계의 스프링 </h3></summary>

<details>
<summary>&nbsp;1. 스프링 프레임워크와 스프링 부트의 차이점은 무엇인지 설명해주세요.</summary>

```
스프링 프레임워크: 수동 설정, 보일러플레이트 코드, 외부 서버
스프링 부트: 자동 설정, 스타터 의존성, 내장 서버
```
</details>

<details>
<summary>&nbsp;2. 스프링 부트의 '구성보다 관례' 원칙이 개발 생산성에 어떤 영향을 미치는지 설명해주세요.</summary>

```
자동 설정, 스타터 의존성, 프로젝트 구조 표준화, 개발 생산성 향상
```
</details>

<details>
<summary>&nbsp;3. IoC와 DI에 대해 설명하고, 스프링에서 이들이 어떻게 구현되는지 설명해주세요.</summary>

```
IoC: 제어의 역전, IoC 컨테이너
DI: 생성자/세터/필드 주입, @Autoowired, 결합도 감소
```
</details>

<details>
<summary>&nbsp;4. 스프링의 AOP는 무엇인지 설명해주세요. 그리고 실제 프로젝트에서 사용해 본 적이 있는지 말씀해주세요.</summary>

```
관점 지향 프로그래밍, 횡단 관심사, Aspect/Advice/Join Point
```
</details>

<details>
<summary>&nbsp;5. 프레임워크를 사용하지 말아야 할 상황을 설명해주세요.</summary>

```
단순한 프로젝트, 프레임워크 설계 충돌, 리소스 제약
```
</details>

<details>
<summary>&nbsp;6. 마이크로서비스 아키텍처란 무엇이며, 모놀리식 아키텍처와 비교했을 때 장단점은 무엇인지 설명해주세요.</summary>

```
독립 배포, 분산 시스템, 오버헤드, 복잡성
```
</details>

<details>
<summary>&nbsp;7. 마이크로서비스 아키텍처에서 스프링 클라우드가 어떤 역할을 하는지 설명해주세요.</summary>

```
Service Discovery, API Gateway, Circuit Breaker 같은 기능을 제공하여 MSA를 안정적으로 운영
```
</details>

<details>
<summary>&nbsp;8. 스프링을 사용해 본 프로젝트에서 가장 어려웠던 문제는 무엇이었으며, 어떻게 해결했는지 설명해주세요.</summary>

```
쿼리가 기하급수적으로 늘어나는 N+1 문제 -> Fetch Join
```
</details>

</details>

<details>
<summary><h3> 02 | 스프링 컨텍스트: 빈 정의 </h3></summary>

<details>
<summary>&nbsp;1. 메이븐(Maven)이 무엇인지 설명해주세요.</summary>

```
빌드와 의존성을 관리해주는 도구, pom.xml, 컴파일 테스트 패키징 배포까지의 빌드 과정을 표준화
```
</details>

<details>
<summary>&nbsp;2. 스프링에서 빈을 등록하는 방법에 대해서 아는대로 설명해주세요.</summary>

```
@Component(@Controller, @Service...), @Configuration + @Bean(주로 외부 라이브러리), registerBean()(동적으로 빈 등록)
```
</details>

<details>
<summary>&nbsp;3. 스프링에서 스테레오타입 애너테이션에는 어떤 것들이 있는지 설명해주세요.</summary>

```
@Controller, @Service, @Repository, 역할 명시
```
</details>

<details>
<summary>&nbsp;4. 빈 이름 충돌이 발생했을 때 해결 방법에 대해서 설명해주세요.</summary>

```
@Primary, @Qualifier("빈 이름"), 빈 이름 직접 지정
```
</details>

<details>
<summary>&nbsp;5. 동적으로 빈을 등록할 경우 생길 수 있는 문제점에 대해서 설명해주세요.</summary>

```
디버깅, 복잡도, 싱글톤 보장 주의, 초기화 시점
```
</details>

</details>

<details>
<summary><h3> 03 | 스프링 컨텍스트: 빈 작성 </h3></summary>

<details>
<summary>&nbsp;1. @Bean 메서드에서 다른 @Bean 메서드를 직접 호출할 때 스프링이 어떻게 싱글톤 인스턴스를 보장하는지 설명해주세요.</summary>

```
@Configuration, CGLIB 프록시
```
</details>

<details>
<summary>&nbsp;2. 스프링에서 빈 간의 관계를 구현하는 두 가지 방법인 와이어링과 오토와이어링의 차이점에 대해 설명해주세요.</summary>

```
와이어링: 명시적 설정, 설정 기반(@Bean)
오토와이어링: 자동 주입, 애너테이션 기반(@Autowired)
```
</details>

<details>
<summary>&nbsp;3. @Autowired 애너테이션을 사용한 의존성 주입의 세 가지 방법에 대해 설명하고, 각각의 장단점을 비교해주세요.</summary>

```
생성자/세터/필드 주입, 불변성, 테스트 용이성
```
</details>

<details>
<summary>&nbsp;4. 생성자 주입 방식이 프로덕션 코드에서 가장 권장되는 이유에 대해 설명해주세요.</summary>

```
불변성, final, 필수 의존성, 순환 의존성 발견
```
</details>

<details>
<summary>&nbsp;5. 필드 주입 방식보다 생성자 주입 방식이 테스트하기 더 용이한 이유에 대해 설명해주세요.</summary>

```
POJO (순수 자바 객체), Mock 객체, 스프링 컨테이너 불필요, 단위 테스트
```
</details>

<details>
<summary>&nbsp;6. 스프링에서 순환 의존성이란 무엇이며, 어떤 상황에서 발생하는지 설명해주세요.</summary>

```
A가 B를 참조, B가 A를 참조, 무한 루프, A라는 빈이 B라는 빈을 주입 받아야 하는데 그 반대의 경우도 있을 때
```
</details>

<details>
<summary>&nbsp;7. 스프링에서 순환 의존성 문제를 해결할 수 있는 방법에는 어떤 것들이 있는지 설명해주세요.</summary>

```
클래스 설계 개선, 세터 주입, 지연로딩(@Lazy)
```
</details>

<details>
<summary>&nbsp;8. 스프링에서 동일한 타입의 빈이 여러 개 있을 때 스프링이 어떤 빈을 주입할지 결정하는 방법들을 설명해주세요.</summary>

```
빈 이름 매칭, @Qualifier, @Primary
```
</details>

<details>
<summary>&nbsp;9. @Primary와 @Qualifier 애너테이션의 차이점과 각각 언제 사용하는 것이 적절한지 설명해보세요.</summary>

```
@Primary: 기본값, 범용적, @Qualifier: 명시적 지정, 특정 상황
```
</details>

<details>
<summary>&nbsp;10. 매개변수 이름에 의존하여 빈을 주입하는 방식보다 @Qualifier 애너테이션을 사용하는 것이 권장되는 이유에 대해 설명해주세요.</summary>

```
리팩토링 안전성, 명시적, 휴먼 에러 방지
```
</details>

</details>

<details>
<summary><h3> 04 | 스프링 컨텍스트: 추상화 </h3></summary>

<details>
<summary>&nbsp;1. 인터페이스란 무엇이고, 왜 사용하는지 설명해주세요.</summary>

```
메서드 명세, 다형성, 결합도, 테스트
```
</details>

<details>
<summary>&nbsp;2. 인터페이스와 추상 클래스의 차이점에 대해 설명해주세요.</summary>

```
인터페이스: 다중 구현, 상태(인스턴스 변수) 없음, 생성자 없음, default / static 메서드 가능 (Java 8+)
추상 클래스: 단일 상속, 상태(인스턴스 변수) 가짐, 생성자 있음
```
</details>

<details>
<summary>&nbsp;3. 구현과 인터페이스를 분리함으로써 얻는 이점이 무엇인지 설명해주세요.</summary>

```
OCP, 유연성, 교체 가능성, 병렬 개발, 유지보수성
```
</details>

<details>
<summary>&nbsp;4. 의존성 주입(Dependency Injection)이란 무엇인지 설명해주세요.</summary>

```
외부 주입, 결합도, 생성자/세터/필드 주입
```
</details>

<details>
<summary>&nbsp;5. 생성자 주입과 필드 주입의 차이는 무엇인지 설명해주세요.</summary>

```
생성자 주입: 불변성, 순환 참조, 필수 의존성
필드 주입: 간결한 코드, 의존성 파악 어려움
```
</details>

<details>
<summary>&nbsp;6. 스프링에서 어떤 객체를 빈으로 등록해야 할지 설명해주세요.</summary>

```
재사용성, 의존성 주입, 생명주기 관리
```
</details>

<details>
<summary>&nbsp;7. 스프링이 관리하지 않는 객체는 어떤 경우에 생기며, 어떻게 처리할 수 있을까요?</summary>

```
DTO/Entity(데이터 전달 객체), new 키워드, 외부 라이브러리의 객체(@Component를 붙일 수 X), @Bean 메소드 + @Configuration 으로 직접 등록
```
</details>

</details>

<details>
<summary><h3> 05 | 스프링 컨텍스트: 빈의 스코프 및 수명 주기 </h3></summary>

<details>
<summary>&nbsp;1. 싱글톤이 무엇인지 설명해주세요.</summary>

```
하나의 인스턴스, 공유, stateless, 동시성, 메모리 효율
```
</details>

<details>
<summary>&nbsp;2. 싱글톤과 프로토타입의 차이점이 무엇인지 설명해주세요.</summary>

```
인스턴스 개수, 생성 시점, 생명주기 관리, stateless vs stateful
```
</details>

</details>

<details>
<summary><h3> 06 | 스프링 AOP로 애스펙트 사용 </h3></summary>

<details>
<summary>&nbsp;1. 스프링 AOP에서 프록시 방식의 장단점은 무엇인지 설명해주세요.</summary>

```
간단한 설정, JDK 동적 프록시, CGLIB, 자기 호출, public 메서드 제한
```
</details>

<details>
<summary>&nbsp;2. 애스펙트 로직에 대해 설명해주세요.</summary>

```
횡단 관심사, 모듈화, Advice + Pointcut, 로깅, 트랜잭션 관리
```
</details>

<details>
<summary>&nbsp;3. 스프링 AOP란 무엇이고, 사용하는 실제 사례에 대해 설명해주세요.</summary>

```
관점 지향 프로그래밍, @Transactional, 로깅, @Cacheable
```
</details>

<details>
<summary>&nbsp;4. @Aspect 애너테이션의 역할은 무엇인지, 스프링 컨텍스트에 자동으로 빈으로 등록되는지 설명해주세요.</summary>

```
횡단 관심사, @Component, 빈 수동 등록
```
</details>

<details>
<summary>&nbsp;5. 스프링 AOP에서 Aspect, Join Point, Pointcut, Advice의 개념을 설명해주세요.</summary>

```
Aspect: 모듈화
Join Point: 메서드 실행 시점
Pointcut: 필터링, 표현식
Advice: 부가 기능 로직
```
</details>

<details>
<summary>&nbsp;6. @Around, @Before, @After, @AfterReturning, @AfterThrowing 어드바이스의 차이점은 무엇인지 설명해주세요.</summary>

```
실행 시점, 제어 권한, ProceedingJoingPoint
Around - 실행 전후
Before - 실행 전
After - 실행 후 (무조건)
AfterReturning - 실행 후 정상 종료 시
AfterThrowing - 실행 후 예외 발생 시
```
</details>

<details>
<summary>&nbsp;7. 커스텀 애너테이션을 만들어 AOP를 적용하는 과정을 설명해주세요.</summary>

```
@interface 로 커스텀 애너테이션을 정의
적용 대상을 식별하기 메타 애너테이션을 붙임(@Target, @Retention)

Aspect 클래스에서 포인트컷 표현식에 @annotation(생성한 애너테이션)을 사용함
```
</details>

<details>
<summary>&nbsp;8. 스프링 AOP를 사용할 때 주의해야 하는 이유에 대해 설명해주세요.</summary>

```
프록시 내부 호출 - 같은 클래스 내의 메서드를 호출할 때는 프록시를 거치지 않아서 AOP 안 먹힘.
private - 프록시 기반이라 private에 적용할 수 없음.
중요한 로직을 AOP에 쓰면 가독성이 떨어짐.
```
</details>

<details>
<summary>&nbsp;9. 여러 애스펙트가 동일한 조인트 포인트에 적용될 때 실행 순서를 어떻게 제어할 수 있는지 설명해주세요.</summary>

```
@Order, Ordered 인터페이스
```
</details>

<details>
<summary>&nbsp;10. 스프링 AOP와 AspectJ의 차이점은 무엇인지 설명해주세요.</summary>

```
위빙 시점(런타임 vs 컴파일/로드타임)
프록시 vs 바이트코드 조작
```
</details>

</details>

<details>
<summary><h3> 07 | 스프링 부트와 스프링 MVC 이해 </h3></summary>

<details>
<summary>&nbsp;1. 웹 앱과 일반 앱의 차이점은 무엇인지 설명해주세요.</summary>

```
실행 환경(브라우저/운영체제), 배포 방식(서버 배포/설치 및 업데이트 필요), 플랫폼 의존성(크로스 플랫폼/플랫폼별 개발 필요)
```
</details>

<details>
<summary>&nbsp;2. 웹 앱의 프론트엔드와 백엔드는 각각 어떤 역할을 하는지 설명해주세요.</summary>

```
프론트엔드: 클라이언트, UI/UX, API 통신
백엔드: 서버, 비즈니스 로직, 데이터베이스 연동, 인증/인가
```
</details>

<details>
<summary>&nbsp;3. 경쟁 상태(Race Condition)는 어떤 상황에서 발생하며, 이를 방지하는 방법이 무엇인지 설명해주세요.</summary>

```
공유 자원 동시 접근, synchronized, 비관적 락(@Lock(PESSIMISTIC_WRITE)), 낙관적 락(@Version), 분산 락, 트랜잭션 격리수준
```
</details>

<details>
<summary>&nbsp;4. 서블릿 컨테이너가 무엇인지 설명해주세요.</summary>

```
서블릿 생명주기, Tomcat, HttpServletRequest/HttpServletResponse, 멀티스레딩, 세션 관리
```
</details>

<details>
<summary>&nbsp;5. 스프링 부트와 스프링 프레임워크의 차이점이 무엇인가요?</summary>

```
자동 설정, 내장 톰캣(WAS), 생산성, 의존성 관리
```
</details>

<details>
<summary>&nbsp;6. 의존성 스타터가 무엇인지 설명해 주세요.</summary>

```
의존성 묶음, 버전 호환성 관리, spring-boot-starter-web
```
</details>

<details>
<summary>&nbsp;7. 스프링 MVC로 웹 앱을 구현할 때, DispatcherServlet의 역할이 무엇인지 설명해 주세요.</summary>

```
프론트 컨트롤러, 요청 분기, 공통 처리
```
</details>

</details>

<details>
<summary><h3> 08 | 스프링 부트와 스프링 MVC를 이용한 웹 앱 구현 </h3></summary>

<details>
<summary>&nbsp;1. 동적 뷰와 정적 뷰의 차이점은 무엇이며, 스프링 부트에서 각각 어디에 저장되어야 하는지 설명해주세요.</summary>

```
동적 뷰: templates 디렉토리
정적 뷰: static 디렉토리, 템플릿 엔진
```
</details>

<details>
<summary>&nbsp;2. HTTP 요청 매개변수와 경로 변수의 차이점을 설명하고, 각각 어떤 상황에서 사용하는 것이 적합한지 설명해주세요.</summary>

```
HTTP 요청 매개변수: 쿼리 스트링, 필터링/검색, @RequestParam
경로 변수: 리소스 식별, @PathVariable
```
</details>

<details>
<summary>&nbsp;3. 타임리프의 주요 특징과 JSP와 비교했을 때의 장점은 무엇인지 설명해주세요.</summary>

```
내추럴 템플릿(Natural Templates), JAR 배포, 스프링 부트
```
</details>

<details>
<summary>&nbsp;4. Model 객체의 역할에 대해 설명해주세요.</summary>

```
데이터 전달자, Key-Value 구조, View로 데이터 매핑
```
</details>

<details>
<summary>&nbsp;5. HTTP 메서드의 종류와 각각에 대해 설명해주세요.</summary>

```
GET(조회), POST(생성), PUT(수정), DELETE(삭제), PATCH(부분 수정)
```
</details>

<details>
<summary>&nbsp;6. @RequestParam, @ModelAttribute, @RequestBody 애너테이션의 역할과 생략 가능 여부에 대해 설명해주세요.</summary>

```
쿼리 파라미터, 객체 바인딩, JSON/Body 데이터, 기본 타입 생략 가능
```
</details>

<details>
<summary>&nbsp;7. HTML 폼(form)은 어떤 HTTP 메서드에서 사용할 수 있는지 설명해주세요.</summary>

```
GET, POST
```
</details>

</details>

<details>
<summary><h3> 09 | 스프링 웹 스코프 </h3></summary>

<details>
<summary>&nbsp;1. 스프링의 웹 스코프 종류와 각각의 특징을 설명해주세요.</summary>

```
@RequestScope, HTTP 요청, @SessionScope, HTTP 세션, @ApplicationScope, 인스턴스 생명주기
```
</details>

<details>
<summary>&nbsp;2. 요청 스코프 빈을 어떤 상황에서 사용하는 것이 적합한지 설명해주세요.</summary>

```
로그인 자격 증명 처리, 민감한 데이터, 독립적 요청 처리
```
</details>

<details>
<summary>&nbsp;3. 요청 스코프 빈을 사용할 때 주의해야 할 점은 무엇인지 설명해주세요.</summary>

```
@PostConstruct, 데이터베이스 조회, 네트워크 호출, 성능 저하
```
</details>

<details>
<summary>&nbsp;4. 요청 스코프 빈이 멀티스레드 환경에서 안전한 이유에 대해 설명해주세요.</summary>

```
요청당 새 인스턴스, 독립적인 인스턴스, 동기화 불필요
```
</details>

<details>
<summary>&nbsp;5. 세션 스코프란 무엇이며, 요청 스코프와의 차이점은 무엇인지 설명해주세요.</summary>

```
세션 유지 기간, 인스턴스 재사용, 데이터 공유
```
</details>

<details>
<summary>&nbsp;6. 로그인 상태 유지를 위해 세션 스코프를 사용한 경험이 있다면, 어떻게 구현했는지 설명해주세요.</summary>

```
사용자 정보 DTO, @SessionScope, 프록시 모드
```
</details>

<details>
<summary>&nbsp;7. 세션에 민감한 정보를 저장하는 것이 왜 바람직하지 않은가요?</summary>

```
보안과 성능, 보안 - 세션 하이재킹(내부에 민감한 정보 유출될 가능성) / 성능 - 접속자에 따른 메모리 사용량
```
</details>

<details>
<summary>&nbsp;8. 애플리케이션 스코프란 무엇이며, 싱글톤 스코프와의 차이점은 무엇인지 설명해주세요.</summary>

```
애플리케이션 전역에 하나, 스프링 컨테이너, 서블릿 컨텍스트, 생명주기
```
</details>

<details>
<summary>&nbsp;9. 애플리케이션 스코프를 활용한 사례가 있다면 설명해주세요. (예: 로그인 횟수 기록 등)</summary>

```
모든 사용자가 공유, 누적 방문자 수
```
</details>

</details>

<details>
<summary><h3> 10 | REST 서비스 구현 </h3></summary>

<details>
<summary>&nbsp;1. REST API와 Spring MVC의 차이점은 무엇인지 설명해주세요.</summary>

```
뷰 렌더링 O / 뷰 렌더링 X, HTTP 응답으로 직접 전송, 디스패처 서블릿
```
</details>

<details>
<summary>&nbsp;2. @Controller 애너테이션과 @RestController 애너테이션에 대해서 설명해주세요.</summary>

```
뷰 이름 반환 / @Controller + @ResponseBody 결합, 코드 중복 방지
```
</details>

<details>
<summary>&nbsp;3. @ResponseBody 애너테이션의 역할은 무엇인지 설명해주세요.</summary>

```
뷰 이름이 아닌 데이터 직접 전송, HTTP 응답 본문, @RestController로 생략 가능
```
</details>

<details>
<summary>&nbsp;4. DTO(Data Transfer Object)란 무엇이고 왜 사용하는지 설명해주세요.</summary>

```
두 앱 간 데이터 전송 모델링, JSON 직렬화/역직렬화, 클라이언트-서버 간 데이터 교환
```
</details>

<details>
<summary>&nbsp;5. ResponseEntity를 사용하는 이유와 장점에 대해 설명해주세요.</summary>

```
응답 본문 / 상태 코드 / 헤더 직접 지정, 202 Accepted, 400 Bad Request, 유연한 응답 구성
```
</details>

<details>
<summary>&nbsp;6. HTTP 응답 상태 코드 200, 400, 404, 500의 의미에 대해 설명해주세요.</summary>

```
OK, Bad Request, Not Found, Interal Server Error
```
</details>

<details>
<summary>&nbsp;7. 컨트롤러에서 직접 예외 처리하는 방법과 @RestControllerAdvice를 사용하는 방법의 차이점은 무엇인지 설명해주세요.</summary>

```
비즈니스 로직, 예외 전역 처리
```
</details>

<details>
<summary>&nbsp;8. ResponseEntity&lt;?&gt; 에서 와일드카드(?)를 사용하는 이유는 무엇인지 설명해주세요.</summary>

```
제네릭, 다양한 응답 타입, 유연성
```
</details>

<details>
<summary>&nbsp;9. @RequestBody를 사용할 때 스프링이 기본적으로 가정하는 데이터 형식은 무엇인지 설명해주세요.</summary>

```
JSON
```
</details>

<details>
<summary>&nbsp;10. 클라이언트가 잘못된 JSON 형식으로 데이터를 보내면 어떤 HTTP 상태 코드가 반환되는지 설명해주세요.</summary>

```
400 Bad Request
```
</details>

<details>
<summary>&nbsp;11. POST 요청에서 @RequestBody를 사용하지 않고 데이터를 받을 수 있는 다른 방법은 무엇이 있을지 설명해주세요.</summary>

```
@ModelAttribute, @RequestParam
```
</details>

</details>

<details>
<summary><h3> 11 | REST 엔드포인트 사용 </h3></summary>

<details>
<summary>&nbsp;1. OpenFeign이란 무엇이며, 어떤 상황에서 사용하는지 설명해주세요.</summary>

```
Spring Cloud, 선언적 HTTP 클라이언트, @FeignClient, @EnableFeignClients
```
</details>

<details>
<summary>&nbsp;2. OpenFeign과 RestTemplate의 차이점은 무엇인지 설명해주세요.</summary>

```
명령형, 재시도, 폴백 / 선언적
```
</details>

<details>
<summary>&nbsp;3. RestTemplate이란 무엇이며, 어떤 상황에서 사용하는지 설명해주세요.</summary>

```
Spring 3, 동기, HttpHeaders, HttpEntity, exchange(), 레거시
```
</details>

<details>
<summary>&nbsp;4. WebClient란 무엇이며, 기존 RestTemplate과의 주요 차이점은 무엇인지 설명해주세요.</summary>

```
WebFlux, 비동기, 논블로킹, 리액티브 앱에만 권장, block()
```
</details>

</details>

<details>
<summary><h3> 12 | 스프링 앱에서 데이터 소스 사용 </h3></summary>

<details>
<summary>&nbsp;1. 데이터 소스(DataSource)란 무엇이고, 왜 사용하는지 설명해주세요.</summary>

```
커넥션 풀, 자원효율성
```
</details>

<details>
<summary>&nbsp;2. JDBC 드라이버를 직접 사용하는 것과 데이터 소스를 사용하는 것의 차이점에 대해 설명해주세요.</summary>

```
연결 방식의 유연성과 성능, 유지보수
```
</details>

<details>
<summary>&nbsp;3. JdbcTemplate이란 무엇이고, 언제 사용하는지 설명해주세요.</summary>

```
헬퍼 클래스, 반복 코드 제거, 리소스 반납 자동화, 예외 변환
```
</details>

<details>
<summary>&nbsp;4. RowMapper가 무엇이고 왜 사용하는지 설명해주세요.</summary>

```
ResultSet -> 자바 객체, 객체 매핑, 반복 로직 분리
```
</details>

<details>
<summary>&nbsp;5. 가격 데이터를 double 대신 BigDecimal로 사용하는 이유에 대해 설명해주세요.</summary>

```
부동 소수점 오차, 정밀도
```
</details>

</details>

<details>
<summary><h3> 13 | 스프링 앱에서 트랜잭션 사용 </h3></summary>

<details>
<summary>&nbsp;1. 트랜잭션이란 무엇이고, ACID 속성에 대해 설명해주세요.</summary>

```
논리적 작업 단위, 원자성(Atomicity), 일관성(Consistency), 격리성(Isolation), 지속성(Durability)
```
</details>

<details>
<summary>&nbsp;2. 트랜잭션 전파 속성에 대해 설명해주세요.</summary>

```
REQUIRED(기본값), REQUIRES_NEW, SUPPORTS, NOT_SUPPORTED, MANDATORY, NEVER, NESTED
```
</details>

<details>
<summary>&nbsp;3. 트랜잭션 격리 수준에 대해 설명해주세요.</summary>

```
READ_UNCOMMITTED, READ_COMMITTED, REPEATABLE_READ, SERIALIZABLE
```
</details>

<details>
<summary>&nbsp;4. 트랜잭션 동작 원리에 대해 설명해주세요.</summary>

```
AOP 프록시, @Transactional, commit(), rollback()
```
</details>

<details>
<summary>&nbsp;5. 체크 예외에 대해 설명하고, 트랜잭션에서 체크 예외가 롤백이 되려면 어떻게 해야하는지 설명해주세요.</summary>

```
컴파일 타임, 언체크 예외만 자동 롤백, rollbackFor 옵션
```

</details>

<details>
<summary>&nbsp;6. 트랜잭션 메서드에서 예외를 직접 처리하면 어떻게 되는지 설명해주세요.</summary>

```
예외 전파 차단, 롤백 실패
```

</details>

<details>
<summary>&nbsp;7. 읽기 전용 작업에는 @Transactional(readOnly = true)를 붙이는 것이 좋은지 설명해주세요.</summary>

```
변경 감지(Dirty Check) 생략, 성능 최적화, 가독성
```

</details>

</details>

<details>
<summary><h3> 14 | 스프링 데이터로 데이터 영속성 구현 </h3></summary>

<details>
<summary>&nbsp;1. 스프링 데이터가 무엇인지 설명해주세요.</summary>

```
영속성, 인터페이스, 보일러플레이트 코드 제거
```

</details>

<details>
<summary>&nbsp;2. 데이터 영속성을 구현하는 방법들을 나열하고 각각의 특징을 설명해주세요.</summary>

```
JDBC, ORM, NoSQL
```

</details>

<details>
<summary>&nbsp;3. Repository, CrudRepository, PagingAndSortingRepository의 차이점을 설명해주세요.</summary>

```
계층 구조: Repository → CrudRepository → PagingAndSortingRepository
Repository: 마커 인터페이스, 메서드X
CrudRepository: 기본 CRUD (save, findById, findAll, delete 등)
PagingAndSortingRepository: 정렬/페이징 추가 (Sort, Pageable)
```

</details>

<details>
<summary>&nbsp;4. 마커 인터페이스가 무엇인지 설명해주세요.</summary>

```
메서드 미포함, 런타임 타입 식별
```

</details>

<details>
<summary>&nbsp;5. @Query 애너테이션을 사용하는 이유를 설명해주세요.</summary>

```
JPQL 정의, 네이티브 SQL(nativeQuery = true), 복잡한 쿼리/조인, 컴파일 시점 문법 체크
```

</details>

<details>
<summary>&nbsp;6. 메서드 이름 기반 쿼리 생성의 단점을 설명해주세요.</summary>

```
가독성 저하, 동적 쿼리 한계
```

</details>

</details>

<details>
<summary><h3> 15 | 스프링 앱 테스트 </h3></summary>

<details>
<summary>&nbsp;1. 단위테스트와 통합테스트의 차이점에 대해 설명해주세요.</summary>

```
단위테스트: 의존성 격리, Mock 객체
통합테스트: @SpringBootTest
```

</details>

<details>
<summary>&nbsp;2. Mock 객체를 사용하는 이유는 무엇인지 설명해주세요.</summary>

```
의존성 격리, 속도, 동작 제어
```

</details>

<details>
<summary>&nbsp;3. @Mock과 @MockBean의 차이점에 대해 설명해주세요.</summary>

```
@Mock: Mockito 제공, 모의 객체를 생성하여 필드에 주입함
@MockBean: Spring Boot Test 제공, 모의 객체가 애플리케이션 컨텍스트에 추가됨
```

</details>

<details>
<summary>&nbsp;4. Given-When-Then 패턴에 대해 설명해주세요.</summary>

```
Given(가정), When(호출/실행), Then(유효성 검사)
```

</details>

<details>
<summary>&nbsp;5. verify() 메서드의 용도와 사용법에 대해 설명해주세요.</summary>

```
행위 검증(반환값이 없는 로직), 호출 횟수, 파라미터 확인, verify(service, times(1)).save(any())
```

</details>

<details>
<summary>&nbsp;6. assertThrows()는 언제 사용하는지 설명해주세요.</summary>

```
예외 테스트
```

</details>

<details>
<summary>&nbsp;7. 스프링 시큐리티가 적용된 컨트롤러는 어떻게 테스트하는지 설명해주세요.</summary>

```
@WithMockUser(가짜 인증 주체 생성), SecurityMockMvcConfigurers
```

</details>

<details>
<summary>&nbsp;8. 테스트 실행 시간을 단축하는 방법은 무엇인지 설명해주세요.</summary>

```
Context Caching, 계층별 테스트(@WebMvcTest), @Mock 사용
```

</details>

<details>
<summary>&nbsp;9. 테스트 코드도 리팩토링이 필요한지 설명해주세요.</summary>

```
O, 유지보수, 문서화 역할, 신뢰도
```

</details>

</details>

<details>
<summary><h3> A | 부록 </h3></summary>

<details>
<summary>&nbsp;1. 모놀리식 아키텍처와 마이크로서비스 아키텍처의 차이점을 설명해주세요.</summary>

```
모놀리식 아키텍처: 하나의 구성 요소, 모든 기능이 동일한 프로세스에서 동작
마이크로서비스 아키텍처: SOA(서비스 지향 아키텍처), 하나의 책임, 자체 영속성, DB 비공유
```

</details>

<details>
<summary>&nbsp;2. 마이크로서비스 아키텍처를 도입해야 하는 상황은 언제인지 설명해주세요.</summary>

```
작은 변경사항에도 전체 앱을 재배포해야 하는 부담이 커진 상황, 특정 기능만 선택적으로 확장하고 싶은 상황, 팀별로 서로 다른 서비스를 독립적으로 작업해야 하는 상황
```

</details>

<details>
<summary>&nbsp;3. 수평 확장(Scale Out)과 수직 확장(Scale Up)의 차이점을 설명해주세요.</summary>

```
수평 확장: 서버의 수를 늘리는 방식, 물리적 한계
수직 확장: 서버의 하드웨어 성능을 높이는 방식, 복잡한 아키텍처
```

</details>

<details>
<summary>&nbsp;4. HTTP에 대해 설명해주세요.</summary>

```
클라이언트-서버 모델, 무상태, 텍스트 기반 요청-응답 프로토콜
```

</details>

<details>
<summary>&nbsp;5. HTTP 메서드에 대해 설명해주세요. (GET, POST, PUT, DELETE)</summary>

```
GET(데이터 조회), POST(데이터 추가), PUT(데이터 변경), DELETE(데이터 제거)
```

</details>

<details>
<summary>&nbsp;6. HTTP 상태 코드에 대해 아는대로 설명해주세요.</summary>

```
2xx-성공, 3xx-리다이렉션, 4xx-클라이언트 오류, 5xx-서버오류
```

</details>

<details>
<summary>&nbsp;7. POST와 PUT의 차이점을 설명해주세요.</summary>

```
멱등성, 리소스 생성과 수정
```

</details>

<details>
<summary>&nbsp;8. JSON이란 무엇이고 왜 사용하는지 설명해주세요.</summary>

```
키-값 쌍, 경량 데이터 포맷, 가독성, 언어 독립성
```

</details>

<details>
<summary>&nbsp;9. JSON과 XML의 차이점을 설명해주세요.</summary>

```
직관적인 구조, 역직렬화 속도, 오버헤드
```

</details>

</details>