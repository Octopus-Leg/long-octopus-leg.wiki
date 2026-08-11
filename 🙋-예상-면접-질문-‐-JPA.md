## [📖 자바 ORM 표준 JPA 프로그래밍](https://github.com/Octopus-Leg/long-octopus-leg/wiki/%F0%9F%93%96-%EC%9E%90%EB%B0%94-ORM-%ED%91%9C%EC%A4%80-JPA-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D)

<details>
<summary>&nbsp;1. JPA(Java Persistence API)란 무엇인가요?</summary>

```
ORM 기술 표준, 인터페이스 모음, 패러다임 불일치 해결, 객체 중심 설계
```
</details>
<details>
<summary>&nbsp;2. JPA가 제공하는 ORM(Object-Relational Mapping) 기능이란 무엇인가요?</summary>

```
객체와 테이블 매핑, SQL 자동 생성, 상태 변화 감지
```
</details>
<details>
<summary>&nbsp;3. JPA를 사용하는 이유(장점)는 무엇인가요?</summary>

```
개발 생산성 향상, 유지보수성, 비즈니스 로직 집중, DB 종속X
```
</details>
<details>
<summary>&nbsp;4. JPA를 사용할 때 고려해야 할 단점은 무엇인가요?</summary>

```
N+1 문제, 영속성 컨텍스트, 복잡한 쿼리 한계(QueryDSL 필요)
```
</details>
<details>
<summary>&nbsp;5. JPA는 어떤 데이터베이스 시스템과 호환되나요?</summary>

```
데이터베이스 방언(Dialect), 대부분의 RDBMS, 특정 DB 종속성 없음
```
</details>
<details>
<summary>&nbsp;6. JPA의 주요 구현체에는 무엇이 있나요?</summary>

```
Hibernate(하이버네이트), EclipseLink, Spring Data JPA
```
</details>
<details>
<summary>&nbsp;7. JPA와 JDBC의 차이점은 무엇인가요?</summary>

```
자바 최하위 DB API, 반복적인 SQL 작업, 생산성과 추상화 레벨
```
</details>
<details>
<summary>&nbsp;8. JPA와 Hibernate의 차이점은 무엇인가요?</summary>

```
인터페이스와 구현체의 관계
```
</details>
<details>
<summary>&nbsp;9. Hibernate에서 Session과 Transaction의 역할은 무엇인가요?</summary>

```
Session: DB 연결, 영속성 컨텍스트 관리
Transaction: 작업의 논리적 단위, 원자성 보장
```
</details>
<details>
<summary>&nbsp;10. JPA에서 엔티티(Entity)란 무엇인가요?</summary>

```
DB 테이블 매핑, 자바 객체, @Entity, @Id
```
</details>
<details>
<summary>&nbsp;11. JPA에서 Entity의 생명 주기(Life Cycle)와 상태(State) 전이는 어떻게 이루어지나요?</summary>

```
비영속, 영속, 준영속, 삭제
```
</details>
<details>
<summary>&nbsp;12. JPA에서 영속성 컨텍스트(Persistence Context)란 무엇인가요?</summary>

```
엔티티 영구 저장, EntityManager, 1차 캐시, 동일성 보장, 쓰기 지연, 변경 감지
```
</details>
<details>
<summary>&nbsp;13. JPA에서 영속성 컨텍스트의 생명 주기는 어떻게 이루어지나요?</summary>

```
EntityManager, 트랜잭션, 생성 및 종료, 트랜잭션 범위의 연속성 컨텍스트
```
</details>
<details>
<summary>&nbsp;14. JPA에서 영속성 컨텍스트가 엔티티를 관리하는 방법은 무엇인가요?</summary>

```
1차 캐시, 동일성 보장, 쓰기 지연, 변경 감지(Dirty Checking)
```
</details>
<details>
<summary>&nbsp;15. JPA에서 쓰기 지연 SQL 저장소란 무엇인가요?</summary>

```
쿼리 저장, 트랜잭션 커밋, flush(), 네트워크 비용 감소
```
</details>
<details>
<summary>&nbsp;16. JPA에서 Dirty Checking이란 무엇이며, 어떻게 이루어지나요?</summary>

```
변경 감지, 스냅샷, 트랜잭션 커밋 시점, 자동 Update 쿼리
```
</details>
<details>
<summary>&nbsp;17. JPA에서 Proxy란 무엇이며, 어떻게 생성되고 사용되나요?</summary>

```
가짜 객체, 지연 로딩(Lazy Loading), getReference(), 프록시 초기화
```
</details>
<details>
<summary>&nbsp;18. JPA에서 EntityManager란 무엇인가요?</summary>

```
영속성 컨텍스트 접근, EntityManagerFactory, 트랜잭션 단위
```
</details>
<details>
<summary>&nbsp;19. JPA에서 EntityManager의 주요 메서드는 무엇인가요?</summary>

```
persist() - 저장
find() - 조회
remove() - 삭제
merge() - 병합
flush() - DB 동기화
detach() - 분리
clear() - 초기화
getReference() - 프록시
```
</details>
<details>
<summary>&nbsp;20. JPA에서 EntityManager를 사용할 때 주의할 점은 무엇인가요?</summary>

```
스레드 간 공유 금지(Thread-safe 하지 않음), 동시성 문제, 트랜잭션
```
</details>
<details>
<summary>&nbsp;21. JPA에서 persist() 메서드는 무엇을 하는 메서드인가요?</summary>

```
비영속 상태의 엔티티 객체를 영속성 컨텍스트에 저장해서 영속 상태로 만드는 메서드
+ 쓰기 지연 SQL 저장소에 쿼리되었다가 커밋 혹은 플러시 시에 한 번에 반영
```
</details>
<details>
<summary>&nbsp;22. JPA에서 flush() 메서드는 무엇을 하는 메서드인가요?</summary>

```
영속성 컨텍스트 변경 내용 데이터베이스 동기화, 쓰기 지연 SQL 저장소 데이터베이스 즉시 전송, 커밋X
```
</details>
<details>
<summary>&nbsp;23. JPA의 1차 캐시와 2차 캐시의 차이점은 무엇인가요?</summary>

```
캐시 유지 범위 - 1차: 엔티티 매니저 내부(하나의 트랙잭션, 요청 단위) / 2차: 애플리케이션 전체 공유(전역 캐시)
```
</details>
<details>
<summary>&nbsp;24. JPA에서 쿼리 캐시를 사용하는 방법은 무엇인가요?</summary>

```
2차 캐시 활성화(hibernate.cache.use_query_cache 속성 true)
setCacheable(true) 혹은 @QueryHints를 사용.
```
</details>
<details>
<summary>&nbsp;25. JPA에서 트랜잭션(Transaction) 관리는 어떻게 이루어지나요?</summary>

```
EntityTransaction (begin, commit, rollback), flush, dirty checking, @Transactional
```
</details>
<details>
<summary>&nbsp;26. JPA에서 Transaction의 Isolation Level은 무엇인가요?</summary>

```
데이터베이스의 기본 격리 수준(READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ(기본값), SERIALIZABLE), @Transactional 옵션
```
</details>
<details>
<summary>&nbsp;27. JPA에서 Transaction의 Propagation은 무엇인가요?</summary>

```
전파 속성, REQUIRED(기본값), REQUIRES_NEW(새로 생성)
```
</details>
<details>
<summary>&nbsp;28. JPA에서 @Transactional 어노테이션을 사용하는 이유는 무엇인가요?</summary>

```
선언적 트랜잭션 관리, AOP 프록시, 트랜잭션 범위의 영속성 컨텍스트, LazyInitializationException 방지
```
</details>
<details>
<summary>&nbsp;29. JPA에서 지연 로딩(Lazy Loading)과 즉시 로딩(Eager Loading)의 차이점은 무엇인가요?</summary>

```
FetchType.LAZY, FetchType.EAGER, 프록시 객체 조회, 연관된 엔티티 조회 시점.
```
</details>
<details>
<summary>&nbsp;30. JPA에서 FetchType.LAZY로 설정했을 때 N+1 문제가 발생하는 이유는 무엇인가요?</summary>

```
조회 대상 엔티티 수(쿼리 1회), 연관 데이터 각각 조회(쿼리 N회), 루프를 통한 프록시 초기화
```
</details>
<details>
<summary>&nbsp;31. JPA를 사용할 때 고려해야 할 성능 최적화 전략은 무엇인가요?</summary>

```
지연 로딩, N+1 문제 해결 -> fetch join 혹은 entitygraph, 배치 크기(IN), DTO 직접 조회(영속성 컨텍스트 관리X)
```
</details>
<details>
<summary>&nbsp;32. JPA의 낙관적(Optimistic) 락과 비관적(Pessimistic) 락의 차이는 무엇인가요?</summary>

```
낙관적 - 충돌이 안 날거라고 가정, 실제 락 X, @Version 필드 수정 시 버전 체크, 애플리케이션 레벨
비관적 - 충돌이 날거라고 가정, 실제 락 O 
```
</details>
<details>
<summary>&nbsp;33. JPA에서 연관 관계(OneToMany, ManyToOne 등)를 매핑하는 방법은 무엇인가요?</summary>

```
외래 키(FK) 참조, @ManyToOne, @OneToMany, @JoinColumn, 연관관계의 주인 설정
```
</details>
<details>
<summary>&nbsp;34. JPA에서 OneToOne 양방향 연관 관계를 설정하는 방법은 무엇인가요?</summary>

```
@OneToOne, 연관관계의 주인 - @JoinColumn(), 연관관계의 주인X - mappedBy()
```
</details>
<details>
<summary>&nbsp;35. JPA에서 OneToMany 양방향 연관 관계를 설정하는 방법은 무엇인가요?</summary>

```
다대일(N:1) 양방향, 다(N)가 연관관계의 주인, @OneToMany(mappedBy="...")
```
</details>
<details>
<summary>&nbsp;36. JPA에서 ManyToMany 양방향 연관 관계를 설정하는 방법은 무엇인가요?</summary>

```
@ManyToMany+@JoinTable, 양방향은 mappedBy, @ManyToMany 사용 지양, @OneToMany와 @ManyToOne로 분해
```
</details>
<details>
<summary>&nbsp;37. JPA에서 CascadeType의 종류와 의미는 무엇인가요?</summary>

```
CascadeType, 영속성 전이, ALL, PERSIST, REMOVE
```
</details>
<details>
<summary>&nbsp;38. JPA에서 orphanRemoval 옵션은 무엇인가요?</summary>

```
orphanRemoval = true, 고아 객체 제거, 참조 제거
```
</details>
<details>
<summary>&nbsp;39. JPA에서 Inheritance(상속) 매핑이란 무엇인가요?</summary>

```
@Inheritance, 객체의 상속 구조, DB 관계형 테이블 매핑
```
</details>
<details>
<summary>&nbsp;40. JPA에서 Inheritance 전략에는 어떤 것이 있나요?</summary>

```
JOINED, SINGLE_TABLE, TABLE_PER_CLASS
```
</details>
<details>
<summary>&nbsp;41. JPA에서 Single Table 전략이란 무엇인가요?</summary>

```
InheritanceType.SINGLE_TABLE, @DiscriminatorColumn, @DiscriminatorValue, 조인 없음, null 허용
```
</details>
<details>
<summary>&nbsp;42. JPA에서 Joined Table 전략이란 무엇인가요?</summary>

```
InheritanceType.JOINED, PK = FK, @PrimaryKeyJoinColumn, 정규화, 조회 시 성능 저하
```
</details>
<details>
<summary>&nbsp;43. JPA에서 Table per Concrete Class 전략이란 무엇인가요?</summary>

```
InheritanceType.TABLE_PER_CLASS, 부모 컬럼 포, 추상 클래스, not null, UNION 조회
```
</details>
<details>
<summary>&nbsp;44. JPA에서 Embedded Object란 무엇이며, 어떻게 사용하나요?</summary>

```
@Embeddable, @Embedded, 기본 생성자 필수, @AttributeOverrides, 불변 객체, equals와 hashCode 재정의
```
</details>
<details>
<summary>&nbsp;45. JPA에서 JPQL(JPA Query Language)이란 무엇인가요?</summary>

```

```
</details>
<details>
<summary>&nbsp;46. JPA에서 Named Query란 무엇인가요?</summary>

```

```
</details>
<details>
<summary>&nbsp;47. JPA에서 Criteria API란 무엇이며, 사용하는 이유는 무엇인가요?</summary>

```

```
</details>
<details>
<summary>&nbsp;48. Hibernate에서 Native SQL Query를 작성하는 방법은 무엇인가요?</summary>

```

```
</details>