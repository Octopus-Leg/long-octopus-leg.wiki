## [📖 이것이 자바다](https://github.com/2025-cs-study/long-octopus-leg/wiki/%F0%9F%93%96-%EC%9D%B4%EA%B2%83%EC%9D%B4-%EC%9E%90%EB%B0%94%EB%8B%A4)
<details>
<summary><h3> 05 | 참조 타입 </h3></summary>
<details>
<summary>&nbsp;1. 자바의 기본 타입(원시 타입)과 참조 타입에는 어떤 것들이 있나요?</summary>

```
- 정수형(byte/short/int/long), 실수형(float/double), 문자형(char), 논리형(boolean)
- 참조 타입(배열/열거/클래스/인터페이스)
```
</details>

<details>
<summary>&nbsp;2. 기본 타입과 참조 타입의 차이점은 무엇인가요?</summary>

```
값 저장 vs 주소 저장, 스택 영역 vs 힙 영역, null 허용 여부
```
</details>

<details>
<summary>&nbsp;3. 자바의 메모리 영역에 대해 설명해주세요.</summary>

```
메소드 영역, 힙 영역, 스택 영역
```
</details>

<details>
<summary>&nbsp;4. 스택과 힙 영역의 차이점을 설명해주세요.</summary>

```
메모리 할당, LIFO, 가비지 컬렉션
```
</details>

<details>
<summary>&nbsp;5. 메소드 영역에 저장되는 정보에는 무엇이 포함되나요?</summary>

```
클래스 바이트코드, 메타데이터, 메소드 정보, 정적 변수, 상수 풀, 런타임 상수 풀
```
</details>

<details>
<summary>&nbsp;6. 자바에서 == 연산자와 .equals() 메소드의 차이점은 무엇인가요?</summary>

```
동등성, 동일성
```
</details>

<details>
<summary>&nbsp;7. 배열에서 == 연산자를 사용할 때 주의해야 할 점은 무엇인가요?</summary>

```
참조값 비교
```
</details>

<details>
<summary>&nbsp;8. NullPointerException이 발생하는 경우와 예방 방법은 무엇인가요?</summary>

```
참조 변수가 null인 상태에서 객체의 데이터나 메소드 사용 / null 체크 습관화, 초기화, Optional 클래스
```
</details>

<details>
<summary>&nbsp;9. 자바에서 null을 사용하는 이유와 그로 인해 발생할 수 있는 문제점은 무엇인가요?</summary>

```
'값이 없다', '초기화되지 않았다' 상태 표현 / NullPointerException 발생, 가독성 저하 / Optional
```
</details>

<details>
<summary>&nbsp;10. 참조 타입 변수에 null을 대입하는 경우 어떤 일이 발생하나요?</summary>

```
대입 자체로는 예외 발생 X. 객체를 사용할 수 없게 되고, 어떤 변수에서도 객체를 참조하지 않으면 가비지 컬렉터에 의해 메모리에서 제거됨.
```
</details>

<details>
<summary>&nbsp;11. 가비지 컬렉션(Garbage Collection)에 대해 설명해주세요.</summary>

```
JVM이 자동으로 사용하지 않는 객체들을 찾아 메모리에서 해제(참조가 존재하지 않을 때)
```
</details>

<details>
<summary>&nbsp;12. 자바에서 문자열을 생성하는 두 가지 방법과 그 차이점은 무엇인가요?</summary>

```
리터럴 방식 / new 연산자 방식 , 리터럴은 String pool에 저장되어 같은 값이면 같은 객체를 참조 / new 연산자 방식은 힙에 항상 새로운 객체 생성.
리터럴 방식이 메모리 효율적
```
</details>

<details>
<summary>&nbsp;13. String의 immutable 속성이 의미하는 바와 그 장단점은 무엇인가요?(String 객체가 불변인 이유에 대해 아는대로 설명해주세요.)</summary>

```
한번 생성된 String 객체의 내용을 변경할 수 없음. 수정하면 새로운 String 객체 생성.
String pool에서 효율적인 관리, 스레드 안전성 보장의 장점 / 문자열 연산할 때마다 새로운 객체 생성 -> 이 때는 StringBuilder나 StringBuffer 사용.
```
</details>

<details>
<summary>&nbsp;14. 생성자(Constructor)에 대해 설명해주세요.</summary>

```
클래스 이름과 동일, 반환 타입 없음, 다른 생성자 없으면 컴파일러가 기본 생성자 자동 생성, 생성자 오버로딩, this()로 다른 생성자 호출 가능
```
</details>

<details>
<summary>&nbsp;15. String, StringBuffer, StringBuilder의 차이를 설명해주세요.</summary>

```
String: 불변(Immutable)
StringBuffer: 가변(Mutable), synchronized(O), 멀티스레드
StringBuilder: StringBuffer와 동일, synchronized(X), 단일스레드
```
</details>

<details>
<summary>&nbsp;16. 배열과 일반 변수의 차이점은 무엇인가요?</summary>

```
배열: 힙 메모리, 인덱스, 참조 타입, 연속 할당
일반 변수: 스택 메모리, 기본 타입
```
</details>

<details>
<summary>&nbsp;17. 배열의 선언과 초기화에서 흔히 발생할 수 있는 오류는 어떤 것이 있나요?</summary>

```
배열 크기 0 이하 - NegativeArraySizeException
크기와 초기값 동시 지정 - 컴파일 에러
초기화X(static 제외) - NullPointerException
```
</details>

<details>
<summary>&nbsp;18. 배열을 사용할 때 발생할 수 있는 ArrayIndexOutOfBoundsException과 NullPointerException의 차이점은 무엇인가요?</summary>

```
ArrayIndexOutOfBoundsException: 인덱스 범위, 배열 존재
NullPointerException: null 참조, 배열 존재X
```
</details>

<details>
<summary>&nbsp;19. 깊은 복사와 얕은 복사의 차이점에 대해서 설명해주세요.</summary>

```
깊은 복사: 실제값 복사, 새 객체 생성, System.arraycopy(), clone()
얕은 복사: 주소값 복사, 같은 객체 참조
```
</details>

<details>
<summary>&nbsp;20. for-each 문의 장단점에 대해 설명해 주세요.</summary>

```
장점: 가독성, 순회
단점: 인덱스 접근 불가, 역순 순회 불가
```
</details>

<details>
<summary>&nbsp;21. Enum의 특징에 대해 설명해주세요.</summary>

```
상수들의 집합, 예시(요일, 배송상태), 컴파일 타임에 체크, 메서드나 필드 추가 가능, 싱글톤으로 생성
```
</details>

<details>
<summary>&nbsp;22. String str1 = new String("Hello").intern(); 의 메모리 할당 과정을 설명해주세요.</summary>

```
new String("Hello")로 힙에 새 객체 생성, intern() 호출 시 문자열 풀에 같은 값이 있는지 확인. 없으면 풀에 추가 있으면 풀의 참조 반환
```
</details>

<details>
<summary>&nbsp;23. main() 메소드의 (String[] args) 매개변수의 용도는 무엇인지 설명해주세요.</summary>

```
터미널 등에서 프로그램을 실행할 때 전달하는 인수들을 받음
```
</details>

<details>
<summary>&nbsp;24. ArrayList와 LinkedList의 차이점에 대해 설명해주세요.</summary>

```
ArrayList : 빠른 검색(O(1)) , 삽입 삭제 (O(n))
LinkedList : 느린 검색(순회해야 함)(O(n)), 삽입 삭제 (O(1))
```
</details>

<details>
<summary>&nbsp;25. synchronized에 대해 설명해주세요.</summary>

```
멀티스레드 환경, 공유 자원에 대한 동시 접근 제어, 한 번에 하나의 스레드만 접근 가능, 무결성 보장, 성능은 down, 데드락 방지
```
</details>

<details>
<summary>&nbsp;26. 오버로딩과 오버라이딩에 대해 설명해주세요.</summary>

```
오버로딩 - 메서드 이름 동일, 매개변수 달라야 함(개수나 타입) / 오버라이딩 - 상속 받은 메서드를 재정의(이름, 매개변수 반환타입) 동일
```
</details>
</details>

<details>
<summary><h3> 06 | 클래스 </h3></summary>
<details>
<summary>&nbsp;1. 인스턴스 멤버와 정적 멤버의 차이점을 설명해주세요.</summary>

```
인스턴스 멤버: 객체 소속, 객체마다 고유, 힙 영역, 인스턴스 변수, 인스턴스 메서드
정적 멤버: 클래스 소속, 모든 객체 공유, 메소드(정적) 영역, 정적 변수, 정적 메서드, 클래스 이름으로 접근
```
</details>

<details>
<summary>&nbsp;2. this 키워드는 어떤 경우에 사용하나요? 예시를 들어 설명해 주세요.</summary>

```
this: 자기 자신 참조
예시: 인스턴스 변수와 매개변수 구분, 다른 생성자 호출, 현재 객체 반환
```
</details>

<details>
<summary>&nbsp;3. 정적 메소드와 인스턴스 메소드의 차이점은 무엇인가요?</summary>

```
인스턴스 메서드: 객체 생성 후 호출, 객체에 종속, 인스턴스/정적 멤버 모두 접근 가능
정적 메서드: 클래스 이름으로 직접 호출, 객체 독립적, 정적 멤버만 직접 접근 가능, this 사용 불가
```
</details>

<details>
<summary>&nbsp;4. static에 대해 설명해주세요.</summary>

```
클래스 레벨, 객체 독립적, 값 공유, 메소드 영역, 클래스 이름으로 직접 접근, 프로그램 종료 시까지 유지
```
</details>

<details>
<summary>&nbsp;5. static을 사용하는 이유에 대해 설명해주세요.</summary>

```
자원 공유, 메모리 효율성, 유틸리티 기능, 싱글톤 패턴
```
</details>

<details>
<summary>&nbsp;6. final 필드에 대해 설명해 주세요.</summary>

```
불변성, 선언 시 또는 생성자 내 초기화, 상수
```
</details>

<details>
<summary>&nbsp;7. 불변 객체가 무엇인지 설명하고 대표적인 Java의 예시를 설명해주세요.</summary>

```
불변 객체: 상태 불변, 새 객체 생성
Java 예시: String, Wrapper 클래스 (Integer, Long), LocalDate, LocalDateTime
```
</details>

<details>
<summary>&nbsp;8. 불변 객체나 final을 굳이 사용해야 하는 이유가 있을까요?</summary>

```
스레드 안정성(멀티스레드 환경)
```
</details>

<details>
<summary>&nbsp;9. 상수와 final 필드의 차이점은 무엇인가요? 각각 어떤 경우에 사용하나요?</summary>

```
상수 - static final, 클래스 레벨에서 공유, 네이밍 규칙
final - 객체마다 다를 수 있음. 한번 설정되면 안 바뀜.
```
</details>

<details>
<summary>&nbsp;10. 자바에서 패키지를 사용하는 이유와 장점에 대해 설명해주세요.</summary>

```
모듈화, 접근 제어, 클래스 분류, 이름 충돌 방지
```
</details>

<details>
<summary>&nbsp;11. Getter와 Setter 메소드에 대해 설명해주세요.</summary>

```
캡슐화, 데이터 은닉, 접근 제어, private, 객체 지향
```
</details>

<details>
<summary>&nbsp;12. 싱글톤 패턴에 대해 설명해주세요.</summary>

```
인스턴스 하나, 전역 접근, Lazy/Eager 초기화, 스레드 안정성
```
</details>

<details>
<summary>&nbsp;13. import 문의 역할은 무엇이며, import java.util.*;와 import java.util.Date;의 차이를 설명해주세요.</summary>

```
네임스페이스 단축(전체 경로 X), 와일드 카드, 명시적(일반적으로 명시적으로 사용하는 것이 좋음.)
```
</details>

<details>
<summary>&nbsp;14. 접근 제한자(Access Modifier)에 대해 설명해주세요.</summary>

```
클래스, 메소드, 변수의 접근 범위 제한
public - 어디서든 접근 가능
protected - 같은 패키지나 상속받은 클래스
default - 같은 패키지
private - 같은 클래스
```
</details>

<details>
<summary>&nbsp;15. default 접근 제한자와 protected 접근 제한자 사이의 차이점은 무엇인가요?</summary>

```
default: 같은 패키지
protected: 같은 패키지 + 상속
```
</details>

<details>
<summary>&nbsp;16. 클래스와 객체의 차이점은 무엇인지 설명해주세요.</summary>

```
클래스: 추상적 개념, 메모리 할당X
객체: 인스턴스, 메모리 할당O
```
</details>

<details>
<summary>&nbsp;17. 객체지향 프로그래밍의 특징 4가지에 대해 설명해주세요.</summary>

```
캡슐화, 상속, 다형성, 추상화
```
</details>

<details>
<summary>&nbsp;18. 객체지향 프로그래밍의 5대 원칙에 대해 설명해주세요.</summary>

```
SOLID 원칙
```
</details>

<details>
<summary>&nbsp;19. Java의 main() 메소드가 static인 이유에 대해 설명해주세요.</summary>

```
JVM, 객체 생성 전 호출
```
</details>

<details>
<summary>&nbsp;20. 생성자의 특징과 용도는 무엇인지 설명해주세요.</summary>

```
특징: 클래스와 동일한 이름, 리턴 타입 없음, 객체 생성 시 자동 호출, 오버로딩
용도: 객체 생성 및 초기화
```
</details>

<details>
<summary>&nbsp;21. new 연산자는 어떤 역할을 하는지 설명해주세요.</summary>

```
힙 영역에 메모리 할당, 생성자 호출, 참조 값 반환
```
</details>

<details>
<summary>&nbsp;22. 필드와 변수의 차이점(선언, 존재, 사용 위치)에 대해 설명해주세요.</summary>

```
필드 : 클래스 내부 선언, 객체 생명주기와 동일, 힙 영역
지역변수 : 메소드/생성자 내부 선언, 메소드 종료시 소멸, 스택 영역
```
</details>

<details>
<summary>&nbsp;23. 객체 생성 시 메모리에서 일어나는 일을 설명해주세요.</summary>

```
JVM이 클래스 정보를 메소드 영역에 로드 (최초 1회 - 없으면 로드) -> 
힙 영역에 메모리 공간 할당 -> 필드 기본값 초기화 -> 생성자 실행 -> 참조값을 스택 변수에 저장
```
</details>

<details>
<summary>&nbsp;24. 클래스의 구성 멤버에 대해 설명해주세요.</summary>

```
필드, 생성자, 메소드, 정적 멤버(정적 필드/메서드), 인스턴스 멤버(인스턴스 필드/메서드)
```
</details>

<details>
<summary>&nbsp;25. 스프링에서 setter 쓰지 말라고 하는 이유를 설명해주세요.</summary>

```
객체 무결성 보장, 불변성 유지
예측 가능한 코드, 스레드 안전성, 생성자 주입 권장
NPE, 순환 참조 방지
```
</details>

<details>
<summary>&nbsp;26. NullPointerException은 Optional 클래스로 해결할 수 있다고 했는데, Optional 클래스란 무엇인지 설명해주세요.</summary>

```
null 값을 감싸는 래퍼 클래스
명시적 null 체크 강제, NPE 방지
isPresent(), orElse(), map() 등 메소드 제공
```
</details>

<details>
<summary>&nbsp;27. Optional은 java8에 도입되었습니다. 이외에 java8의 특징에 대해 설명해주세요.</summary>

```
스트림, 람다, 함수형 인터페이스
디폴드 메소드, 날짜/시간
```
</details>
</details>

<details>
<summary><h3> 07 | 상속 </h3></summary>
<details>
<summary>&nbsp;1. 상속은 무엇이고, 왜 사용하는지 설명해주세요.</summary>

```
extends, 코드 재사용, 다형성
```
</details>

<details>
<summary>&nbsp;2. 자바에서 클래스는 다중 상속을 지원하는지 설명해주세요.</summary>

```
단일 상속, 다이아몬드 문제, 인터페이스 다중 구현
```
</details>

<details>
<summary>&nbsp;3. 인터페이스에도 동일한 메소드가 상속되지 않나요?</summary>

```
default 메서드, 메소드 충돌, 재정의(Override)
```
</details>

<details>
<summary>&nbsp;4. 자식 클래스에서 부모 클래스의 생성자는 어떻게 호출하는지 설명해주세요.</summary>

```
super()
```
</details>

<details>
<summary>&nbsp;5. 부모 클래스에 기본 생성자가 없다면 어떻게 해야 하는지 설명해주세요.</summary>

```
부모 클래스에 기본 생성자 추가, super(매개변수)로 생성자 명시적 호출
```
</details>

<details>
<summary>&nbsp;6. 오버라이딩과 오버로딩의 차이점에 대해 설명해주세요.</summary>

```
오버라이딩: 재정의, 상속, 런타임
오버로딩: 중복 정의, 매개변수, 컴파일타임
```
</details>

<details>
<summary>&nbsp;7. @Override 어노테이션의 역할이 무엇인지 설명해주세요.</summary>

```
메서드를 재정의한다는 것을 명시적으로 알려줌, 컴파일 타임 검사(컴파일 에러 발생시켜 실수 방지), 가독성
```
</details>

<details>
<summary>&nbsp;8. 자식 메소드 내에서 부모 메소드는 어떻게 호출하는지 설명해주세요.</summary>

```
super.메서드명() 형태로 사용, 부모 클래스의 원래 구현을 활용하면서 추가 기능 구현, 재사용, 중복 방지
```
</details>

<details>
<summary>&nbsp;9. final 메소드와 final 클래스에 대해 설명해주세요.</summary>

```
final 메소드 - 자식 클래스에서 오버라이딩 X, 동작 보장
final 클래스 - 다른 클래스가 상속 X, String, Integer 등의 래퍼 클래스, 불변성 보장, 안정성 제공
```
</details>

<details>
<summary>&nbsp;10. protected 접근 제한자에 대해 설명해주세요.</summary>

```
같은 패키지, 다른 패키지는 상속한 자식 클래스에서 접근 가능
public 보다는 제한적, default 보다 넓음 -> 외부에 완전히 공개 X 상속 받은 클래스에서는 사용 가능
캡슐화, 확장 가능성
```
</details>

<details>
<summary>&nbsp;11. 다른 패키지에 있는 자식 클래스가 부모 클래스의 protected 멤버에 접근할 때는 어떻게 해야 하는지 설명해주세요.</summary>

```
상속 관계에서만 접근 가능. super 사용
```
</details>

<details>
<summary>&nbsp;12. 자동 타입 변환과 강제 타입 변환에 대해 설명해주세요.</summary>

```
자동 타입 변환 - 업 캐스팅 / 자식 객체를 부모 타입으로 변환. 다형성 구현 가능. ex) Animal animal = new Dog();
강제 타입 변환 - 다운 캐스팅 / 부모 타입을 자식 타입으로 변환. 원래 자식 객체였던 경우만 가능, 아니면 ClassCastException 발생. 안전한 다운 캐스팅을 위해 instanceof 검사하면 런타임 에러 방지.
```
</details>

<details>
<summary>&nbsp;13. 추상 클래스와 인터페이스의 차이점에 대해 설명해주세요.</summary>

```
추상 클래스: extends 키워드, 단일 상속, 생성자O
인터페이스: implements 키워드, 다중 상속, 생성자X 
```
</details>

<details>
<summary>&nbsp;14. 다형성(Polymorphism)이 무엇인지 설명해주세요.</summary>

```
메서드 오버라이딩, 객체 참조
```
</details>

<details>
<summary>&nbsp;15. 다형성이 객체지향 프로그래밍에서 왜 중요한지 설명해주세요.</summary>

```
유연성, 확장성, 개방-폐쇄 원칙, 결합도 감소
```
</details>

<details>
<summary>&nbsp;16. Field Polymorphism과 Parameter Polymorphism의 차이를 설명해주세요.</summary>

```
필드 다형성, 매개변수 다형성
```
</details>

<details>
<summary>&nbsp;17. 상속을 구현하기 위해 필요한 기능을 설명해주세요.</summary>

```
extends 키워드, 메서드 오버라이딩, super 키워드, 접근 제어자, final 키워드
```
</details>

<details>
<summary>&nbsp;18. instanceof 연산자의 역할에 대해 설명해주세요.</summary>

```
타입 확인, 다운캐스팅, ClassCastException
```
</details>

<details>
<summary>&nbsp;19. 객체의 타입을 확인하는 것은 어떤 상황에 필요한지 설명해주세요.</summary>

```
다운캐스팅, 자식 클래스 고유 멤버 사용
```
</details>

<details>
<summary>&nbsp;20. instanceof 연산자를 사용하는 방법 이외에 객체 타입을 확인할 방법을 설명해주세요.</summary>

```
getClass()
getClass() - 실제 클래스 타입을 정확히 비교, instanceof - 상속 관계를 포함한 넓은 범위의 객체 타입 비교
```
</details>

<details>
<summary>&nbsp;21. 추상 클래스(Abstract Class)와 실체 클래스(Concrete Class)의 차이를 설명해주세요.</summary>

```
abstract 키워드, 추상 메소드, 인스턴스화
```
</details>

<details>
<summary>&nbsp;22. 추상 메소드란 무엇이며, 자식 클래스에서 어떻게 사용되는지 설명해주세요.</summary>

```
abstract 키워드, 메소드 시그니처, 구현 강제, 오바라이딩
```
</details>

<details>
<summary>&nbsp;23. 추상 클래스가 객체를 직접 생성할 수 없는 이유를 설명해주세요.</summary>

```
불완전한 구현(추상 메서드) -> 인스턴스화 제한
```
</details>

<details>
<summary>&nbsp;24. 봉인된 클래스(Sealed Class)에 대해서 설명해주세요.</summary>

```
sealed, permits, 상속 제한, Java 17
```
</details>

<details>
<summary>&nbsp;25. 봉인된 클래스에서 자식 클래스는 어떤 키워드로 선언할 수 있는지 설명해주세요.</summary>

```
final, sealed, non-sealed
```
</details>

<details>
<summary>&nbsp;26. Java에서 봉인된 클래스가 도입되기 전에는 어떻게 상속 제한을 구현했는지 설명해주세요.</summary>

```
final 클래스 : 클래스를 상속하지 못하게 함.
private 생성자
접근 제어자 : 같은 패키지 내에서만 상속하게
```
</details>
</details>

<details>
<summary><h3> 08 | 인터페이스 </h3></summary>
<details>
<summary>&nbsp;1. 인터페이스가 무엇인지 설명해주세요.</summary>

```
`interface`, `implements`, 다중 상속 가능, 추상 메소드
```
</details>

<details>
<summary>&nbsp;2. 인터페이스를 사용하는 이유를 설명해주세요.</summary>

```
클래스의 다중 상속 한계, 다형성, 느슨한 결합
```
</details>

<details>
<summary>&nbsp;3. 다형성을 구현하기 위해 인터페이스와 추상 클래스 중 어떤 것을 선호하시나요? 그 이유는 무엇인가요?</summary>

```
인터페이스: 다중 상속, 낮은 결합도
추상 클래스: 공통 상태(필드) 공유, 높은 응집도
```
</details>

<details>
<summary>&nbsp;4. Java에서 인터페이스를 어떻게 선언하는지 설명해주세요.</summary>

```
interface 키워드, 상수 필드, 추상메소드, default 메소드(자바8 이후), static 메소드(자바8 이후), private 메소드(자바9 이후)
```
</details>

<details>
<summary>&nbsp;5. implements 키워드의 역할은 무엇인지 설명해주세요.</summary>

```
인터페이스 구현, 메소드 재정의(오버라이딩), 구현 강제, 다중 구현
```
</details>

<details>
<summary>&nbsp;6. 인터페이스에서 상수 필드를 사용하는 이유는 무엇인지 설명해주세요.</summary>

```
공통 상수, 해당 인터페이스를 구현한 모든 클래스들이 공통 사용, 표준화, public static final
```
</details>

<details>
<summary>&nbsp;7. 인터페이스의 상수 필드와 클래스의 상수 필드에는 어떤 차이가 있나요?</summary>

```
접근제한자 차이
초기화 방식(인터페이스의 상수 - 컴파일 타임에 결정/클래스의 상수 - 생성자나 static 블록에서 초기화 가능)
```
</details>

<details>
<summary>&nbsp;8. 추상 메소드가 무엇인지 설명해주세요.</summary>

```
abstract, 시그니처만 정의, 구현부 없음, 오버라이딩 강제
```
</details>

<details>
<summary>&nbsp;9. 인터페이스의 추상 메소드를 구현 클래스에서 재정의할 때 주의해야 할 점은 무엇인가요?</summary>

```
- 메소드 시그니처가 같아야 함
- 접근제한자 public
- @Override를 붙이는걸 추천
- 예외처리(언체크 예외/ 예외 없음 - 가능, 체크 예외 - 인터페이스에서 선언한 체크 예외보다 더 넓은 범위 불가)
```
</details>

<details>
<summary>&nbsp;10. 인터페이스의 디폴트 메소드는 무엇이고, 왜 필요한지 설명해주세요.</summary>

```
- Java8 도입, 구현부를 가진 메소드를 정의, default 키워드
- 인터페이스에 새로운 메소드를 추가할 때 하위 호환성 유지를 위해(새 추상 메소드를 추가하면 모든 구현 클래스에서 컴파일 에러가 남)
```
</details>

<details>
<summary>&nbsp;11. 디폴트 메소드가 기존 Java 인터페이스와 어떻게 다른가요?</summary>

```
구현부, 오버라이딩X, 하위 호환성 유지
```
</details>

<details>
<summary>&nbsp;12. 정적 메소드가 무엇인지 설명해주세요.</summary>

```
static 키워드, 클래스 레벨, 객체 생성X, 클래스명.메소드명()
```
</details>

<details>
<summary>&nbsp;13. 인터페이스의 정적 메소드와 클래스의 정적 메소드의 차이는 무엇인가요?</summary>

```
상속, 호출 방식
```
</details>

<details>
<summary>&nbsp;14. 인터페이스에서 정적 메소드를 사용하는 경우를 예로 들어 설명해주세요.</summary>

```
팩토리 메소드, 유틸리티 메소드, Comparator, CharSequence
```
</details>

<details>
<summary>&nbsp;15. private 메소드가 무엇인지 설명해주세요.</summary>

```
Java 9, private 접근 제어자, 내부 접근
```
</details>

<details>
<summary>&nbsp;16. 인터페이스에서 private 메소드를 사용하는 이유는 무엇인가요?</summary>

```
코드 중복 제거, 캡슐화, 가독성 향상, 내부 구현 은닉
```
</details>

<details>
<summary>&nbsp;17. 인터페이스의 private 메소드와 private 정적 메소드의 차이점은 무엇인지 설명해주세요.</summary>

```
private - 인스턴스 컨텍스트에서 동작 -> 디폴트 메소드에서만 호출가능
private static - 정적 메소드에서 호출 가능 + 독립적 유틸리티성
```
</details>

<details>
<summary>&nbsp;18. 인터페이스 상속과 구현에 대해 설명해주세요.</summary>

```
다중 상속 가능
인터페이스끼리도 extends로 상속 가능(상위 인터페이스의 모든 추상 메소드를 포함)
인터페이스를 구현하는 클래스는 모든 추상 메소드를 구현해야 함. 디폴트 메소드는 선택적 오버라이딩 가능.
```
</details>

<details>
<summary>&nbsp;19. 인터페이스 다형성에 대해 설명해주세요.</summary>

```
같은 인터페이스 타입 -> 서로 다른 구현체
같은 메소드를 호출해도 각 구현체마다의 방식으로 동작하게 됨.
유연성, 확장성
```
</details>

<details>
<summary>&nbsp;20. Java에서 sealed 클래스와 sealed 인터페이스를 상속받을 때, 하위 클래스와 인터페이스를 선언하는 방식에 대해 설명해주세요.</summary>

```
final(인터페이스x)/sealed/non-sealed
```
</details>

<details>
<summary>&nbsp;21. instanceof 사용을 지양해야 하는 이유에 대해 설명해주세요.</summary>

```
캡슐화 원칙 위배, 다형성 활용X - 타입별로 분기, 유지보수성 저하
```
</details>
</details>

<details>
<summary><h3> 09 | 중첩 선언과 익명 객체 </h3></summary>
<details>
<summary>&nbsp;1. 중첩 클래스가 무엇이고, 어떤 경우에 사용하나요?</summary>

```
캡슐화, 논리적 그룹화, 헬퍼 클래스
```
</details>

<details>
<summary>&nbsp;2. 중첩 클래스의 종류와 각각의 특징에 대해 설명해주세요.</summary>

```
인스턴스 멤버, 정적 멤버, 로컬 클래스, 익명 클래스
```
</details>

<details>
<summary>&nbsp;3. 로컬 클래스와 익명 클래스의 차이점은 무엇인가요?</summary>

```
이름, 재사용성, 생성자
```
</details>

<details>
<summary>&nbsp;4. 인스턴스 멤버 클래스를 사용하는 이유는 무엇인가요?</summary>

```
외부 클래스, 멤버 접근, 응집도
```
</details>

<details>
<summary>&nbsp;5. 인스턴스 멤버 클래스와 정적 멤버 클래스의 차이점을 설명해주세요.</summary>

```
인스턴스 종속성, static 독립성, 접근 범위: 인스턴스 멤버 vs 정적 멤버
```
</details>

<details>
<summary>&nbsp;6. 정적 멤버 클래스를 사용할 때의 장단점은 무엇인가요?</summary>

```
장점: 메모리 누수 방지, 독립성
단점: 접근 제한
```
</details>

<details>
<summary>&nbsp;7. 로컬 클래스를 사용하는 이유는 무엇인가요?</summary>

```
메소드 범위 제한, 로컬 변수 접근, 캡슐화
```
</details>

<details>
<summary>&nbsp;8. 메소드 내부에서 로컬 클래스를 선언했을 때의 장단점은 무엇인가요?</summary>

```
캡슐화, 응집도, 재사용성 제한
```
</details>

<details>
<summary>&nbsp;9. 인스턴스 멤버 클래스와 정적 멤버 클래스에서 바깥 클래스의 멤버에 접근하는 방식의 차이점을 설명해주세요.</summary>

```
- 인스턴스 멤버 클래스: 바깥 클래스의 모든 멤버(인스턴스, 정적 모두) 접근 가능
- 정적 멤버 클래스: 바깥 클래스의 정적 멤버만 접근 가능
```
</details>

<details>
<summary>&nbsp;10. 중첩 클래스에서 바깥 클래스의 인스턴스를 참조하려면 어떻게 해야 하나요?</summary>

```
바깥클래스명.this, 명시적 참조
```
</details>

<details>
<summary>&nbsp;11. 클래스 내부에 인터페이스를 중첩하여 선언하는 이유는 무엇인가요?</summary>

```
논리적 그룹핑, 캡슐화, 관련성
```
</details>

<details>
<summary>&nbsp;12. 익명 객체를 사용하는 이유가 무엇인지 설명해주세요.</summary>

```
일회성 사용, 즉석 생성, 이벤트 처리, 콜백
```
</details>

<details>
<summary>&nbsp;13. 익명 객체 내에서 'this' 키워드는 어떤 객체를 참조하나요?</summary>

```
익명 객체 자신, 바깥클래스명.this
```
</details>
</details>

<details>
<summary><h3> 10 | 라이브러리와 모듈 </h3></summary>
<details>
<summary>&nbsp;1. 자바 라이브러리가 무엇인지 설명해주세요.</summary>

```
JAR 파일, 재사용성, 표준 라이브러리, 외부 라이브러리
```
</details>

<details>
<summary>&nbsp;2. 모듈에 대해 설명해주세요.</summary>

```
Java 9, module-info.java, 캡슐화, 의존성 관리
```
</details>

<details>
<summary>&nbsp;3. 모듈 기술자(module-info.java)에 기술되는 키워드인 `exports, requires, transitive`에 대해 설명해주세요.</summary>

```
exports: 패키지 외부 공개
requires: 모듈 의존성 선언
transitive: 의존성 전이
```
</details>

<details>
<summary>&nbsp;4. 집합 모듈에 대해 설명해주세요.</summary>

```
requires transitive, java.se
```
</details>

<details>
<summary>&nbsp;5. `open, opens`에 대해 설명해주세요.</summary>

```
리플렉션, 캡슐화
open: 모듈 전체를 리플렉션에 개방
opens: 특정 패키지를 리플렉션에 개방
```
</details>

<details>
<summary>&nbsp;6. 작은 사이즈의 자바 실행환경이 필요한 경우에 대해 설명해주세요.</summary>

```
마이크로서비스 환경, IoT 디바이스, 모바일 애플리케이션, 클라우드 환경
```
</details>

<details>
<summary>&nbsp;7. java.base 모듈에는 어떤 패키지가 있는지 설명해주세요.</summary>

```
java.lang, java.util, java.io 등
```
</details>
</details>
<details>
<summary><h3> 11 | 예외처리 </h3></summary>
<details>
<summary>&nbsp;1. 자바에서 예외란 무엇이며, 에러와는 어떻게 다른지 설명해주세요.</summary>

```
에러 : 애플리케이션에서 처리하기 어려운 문제(ex.메모리부족)
예외 : 처리할 수 있는 문제, try-catch
예외(Exception)와 에러(Error)는 Throwable을 상속 받음.
```
</details>

<details>
<summary>&nbsp;2. 일반 예외와 실행 예외의 차이점은 무엇인지 설명해주세요.</summary>

```
일반 예외(checked) - 컴파일 시점에 처리해야 하는 예외, IOException, SQLException, try-catch나 throws 강제
실행 예외(unchecked) - 런타임에 발생하는 예외, RuntimeException(NullPointerException, ArrayIndexOutOfBoundsException)
```
</details>

<details>
<summary>&nbsp;3. try-catch-finally 블록의 실행 순서를 설명해주세요.</summary>

```
try 블록 실행, 예외 발생하면 catch 블록, 발생하지 않으면 catch 블록 건너뜀.
finally 블록은 무조건 실행됨(return문이 있어도)
```
</details>

<details>
<summary>&nbsp;4. try-with-resource 구문은 무엇이며 어떤 장점이 있는지 설명해주세요.</summary>

```
try문이 끝날 때 자동으로 close()호출, 자동 리소스 관리, 메모리 누수 방지
```
</details>

<details>
<summary>&nbsp;5. 예외처리에서 `throws`와 `throw`의 차이점을 설명해주세요.</summary>

```
throw - 예외를 발생시키는 키워드
throws - 이러한 예외를 던질 수 있다고 알려주는 키워드
```
</details>

<details>
<summary>&nbsp;6. 사용자 정의 예외를 만드는 이유와 방법을 설명해주세요.</summary>

```
Exception 상속, 비즈니스 로직에 특화된 예외를 표현하기 위해서
```
</details>
</details>

<details>
<summary><h3> 13 | 제너릭 </h3></summary>
<details>
<summary>&nbsp;1. 제네릭이 무엇인지, 왜 쓰는지 설명해주세요.</summary>

```
타입 파라미터, 컴파일 시점 타입 안정성, ClassCastException 방지
```
</details>

<details>
<summary>&nbsp;2. 제네릭을 사용하지 않고 Object 타입으로만 처리할 경우에 어떤 문제가 발생할 수 있나요?</summary>

```
ClassCastException, 명시적 형 변환, 오버헤드, 코드 가독성 저하
```
</details>

<details>
<summary>&nbsp;3. 제네릭 타입이란 무엇인지, 어떻게 사용하는지 설명해주세요.</summary>

```
타입 파라미터, <T>, 구체적인 타입 지정
```
</details>

<details>
<summary>&nbsp;4. 왜 외부에서 제네릭 타입을 사용할 때 타입 파라미터에 구체적인 타입을 지정해야 하나요?</summary>

```'
컴파일 시점 타입 체크, 원시 타입(Raw Type), IDE 기능 활용
```
</details>

<details>
<summary>&nbsp;5. 제네릭 메소드(Generic Method)란 무엇인지 설명해주세요.</summary>

```
반환 타입 앞 선언, 호출 시점에 타입 결정
```
</details>

<details>
<summary>&nbsp;6. 제한된 타입 파라미터(Bounded Type Parameter)가 무엇인지 설명해주세요.</summary>

```
extends 키워드, 타입 제한, 메소드 호출 안정성
```
</details>

<details>
<summary>&nbsp;7. 와일드카드 타입 파라미터(Wildcard Type Parameter)란 무엇인지, 어떻게 사용하는지 설명해주세요.</summary>

```
?, ? extends T, ? super T, 유연성, 불공변성 보완, PECS 원칙
```
</details>

<details>
<summary>&nbsp;8. 제네릭의 불공변성에 대해 간단히 설명해주세요.</summary>

```
타입 안정성, 상속 관계 차단
```
</details>
</details>

<details>
<summary><h3> 14 | 멀티 스레드 </h3></summary>
<details>
<summary>&nbsp;1. synchronized에 대해 아는 대로 말해주세요.</summary>

```
스레드 동기화 ,모니터 락, 임계 영역, 데이터 무결성
```
</details>

<details>
<summary>&nbsp;2. synchronized 메소드와 synchronized 블록의 차이점은 무엇인가요?</summary>

```
락의 범위, 락 객체 선택, 성능 차이
```
</details>

<details>
<summary>&nbsp;3. 스레드를 안전하게 종료하는 방법에 대해서 설명해주세요.</summary>

```
boolean 플래그, interrupt(),InterruptedException, stop() 사용 X, 협조적 중단
```
</details>

<details>
<summary>&nbsp;4. interrupt() 메소드는 스레드에 어떤 영향을 미치나요?</summary>

```
중단 요청, 중단 플래그 설정, InterruptedException, isInterrupted(),  sleep(), wait(), join() 같은 블로킹 상태 -> 블로킹 상태 해제
```
</details>

<details>
<summary>&nbsp;5. 데몬 스레드란 무엇이며, 어떤 경우에 사용하는지 설명해주세요.</summary>

```
백그라운드, 보조 작업, JVM 자동 종료, 가비지 컬렉션(Garbage Collection)
```
</details>

<details>
<summary>&nbsp;6. 데몬 스레드와 일반 스레드의 차이점은 무엇인지 설명해주세요.</summary>

```
JVM 자동 종료, setDaemon(true)
```
</details>

<details>
<summary>&nbsp;7. 스레드풀이란 무엇이고, 왜 사용하는지 설명해주세요.</summary>

```
스레드 재사용, 자원 관리, 동시 실행 제한, ExecutorService(Java의 경우)
```
</details>

<details>
<summary>&nbsp;8. Executors.newCachedThreadPool()과 Executors.newFixedThreadPool()의 차이점은 무엇인지 설명해주세요.</summary>

```
Executors.newCachedThreadPool(): 동적 크기, 자동 제거
Executors.newFixedThreadPool(): 고정 크기, 작업 큐
```
</details>

<details>
<summary>&nbsp;9. 멀티 프로세스와 멀티 스레드의 차이점에 대해 설명해주세요.</summary>

```
멀티 프로세스: 독립 메모리, IPC(Inter-Process Communication)
멀티 스레드: 공유 메모리, 동기화 문제
```
</details>

<details>
<summary>&nbsp;10. 메인 스레드에 대해 설명해주세요.</summary>

```
JVM 생성, main() 메소드, 부모 스레드, 일반 스레드
```
</details>

<details>
<summary>&nbsp;11. 작업 스레드를 생성하는 방법에 대해 설명해주세요.</summary>

```
Thread 상속, run() 오버라이딩, Runnable 인터페이스 구현해서 Thread 생성자에 전달(이 방법을 많이 씀), Callable & ExecutorService
```
</details>

<details>
<summary>&nbsp;12. 스레드 상태엔 어떤 것이 있고, 각 상태에 대해 설명해주세요.</summary>

```
NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED
```
</details>

<details>
<summary>&nbsp;13. 컨텍스트 스위칭에 대해 설명해주세요.</summary>

```
CPU 스케쥴링으로 실행 중인 스레드를 멈추고 다른 스레드로 바꾸는 과정, 오버헤드 발생
현재 스레드의 상태를 저장하고, 새로운 스레드의 상태를 복원
```
</details>

<details>
<summary>&nbsp;14. 공유 자원과 임계 영역에 대해 설명해주세요.</summary>

```
여러 스레드가 동시에 접근할 수 있는 변수가 객체
공유 자원에 접근하는 코드 부분 -> 데이터 불일치, 경쟁 상태 유발, 동기화 필요
```
</details>

<details>
<summary>&nbsp;15. StringBuffer와 StringBuilder를 동시성과 관련해서 설명해주세요.</summary>

```
StringBuffer - thread-safe, 멀티 스레드 환경, 동기화 오버헤드
StringBuilder - 빠르지만 멀티 스레드 환경 안전 X
```
</details>
</details>

<details>
<summary><h3> 17 | 스트림 요소 처리 </h3></summary>
<details>
<summary>&nbsp;1. Java의 스트림(Stream)이 무엇인지 설명해주세요.</summary>

```
Java 8, 함수형 프로그래밍, 선언적
```
</details>

<details>
<summary>&nbsp;2. Collection과 Stream의 차이점을 설명해주세요.</summary>

```
Collection: 데이터 저장, 외부 반복, 즉시 계산, 재사용
Stream: 데이터 처리, 내부 반복, 지연 계산, 일회용
```
</details>

<details>
<summary>&nbsp;3. 내부 반복자와 외부 반복자의 차이점을 설명해주세요.</summary>

```
내부 반복자: forEach(), map(), 병렬 처리
외부 반복자: for문, Iterator, 제어 역전
```
</details>

<details>
<summary>&nbsp;4. I/O Stream이 무엇인지 설명해주세요.</summary>

```
연속적인 데이터 흐름, 바이트 기반 스트림(InputStream, OutputStream), 문자 기반 스트림(Reader, Writer)
```
</details>

<details>
<summary>&nbsp;5. 필터 스트림이 무엇인지 설명해주세요.</summary>

```
보조 스트림, 데코레이터 패턴, BufferedInputStream, DataInputStream, ObjectInputStream
```
</details>

<details>
<summary>&nbsp;6. 버퍼링과 Buffered 필터 스트림에 대해서 설명해주세요.</summary>

```
버퍼링: 버퍼(Buffer)
Buffered 필터 스트림: BufferedInputStream, BufferedOutputStream, BufferedReader, BufferedWriter
```
</details>

<details>
<summary>&nbsp;7. 스트림 파이프라인(pipelines)이 무엇인지 설명해주세요.</summary>

```
중간 연산(Intermediate Operation), 최종 연산(Terminal Operation), 지연 평가(Lazy Evaluation)
```
</details>

<details>
<summary>&nbsp;8. 문자 스트림이 무엇인지 설명해주세요.</summary>

```
Reader, Writer, 문자 인코딩 처리, 유니코드, FileReader, FileWriter, BufferedReader, BufferedWriter
```
</details>

<details>
<summary>&nbsp;9. 스트림을 생성하는 방법에 대해 아는대로 설명해주세요.</summary>

```
컬렉션(list.stream()), 배열(Arrays.stream()), Stream.of(), Files.lines(), 무한 스트림(Stream.iterate(), Stream.generate())
```
</details>

<details>
<summary>&nbsp;10. Files.lines() 메소드를 사용하여 파일로부터 스트림을 얻는 과정을 설명해주세요.</summary>

```
BufferedReader, Stream<String>, 지연 생성/읽기, 자동 자원 해제(try-with-resources)
```
</details>

<details>
<summary>&nbsp;11. 스트림의 필터링 메소드에 대해서 설명해주세요.</summary>

```
filter(), distinct(), 조건 충족, 중복 제거, 중간 연산
```
</details>

<details>
<summary>&nbsp;12. 스트림에서 map()과 flatMap()의 차이점을 설명해주세요.</summary>

```
변환, 1:1 매핑/평탄화, 스트림 내 스트림
```
</details>

<details>
<summary>&nbsp;13. 기본 타입 스트림(IntStream, LongStream, DoubleStream)에서 요소를 변환하는 방법에 대해서 설명해주세요.</summary>

```
박싱/언박싱, mapToInt(), mapToLong(), mapToObj(), boxed(), 성능 최적화
```
</details>

<details>
<summary>&nbsp;14. 스트림 요소를 정렬하는 방법에 대해서 설명해주세요.</summary>

```
sorted(), 자연적 순서(Comparable), 커스텀 순서(Comparator), 중간 연산
```
</details>

<details>
<summary>&nbsp;15. Comparable, Comparator의 차이점에 대해 설명해주세요.</summary>

```
Comparable - 하나의 정렬 기준 compareTo() 메소드 구현, 객체 자신의 정렬 기준
Comparator - 다양한 정렬 기준 compare() 메소드 구현, 객체 외부에서 별도의 정렬 기준
```
</details>

<details>
<summary>&nbsp;16. 스트림에서 루핑이란 무엇인지 설명하고, peek()와 forEach() 메소드의 차이점에 대해 설명해주세요.</summary>

```
요소 반복/처리, 중간(peek)/최종 연산(forEach), 디버깅(peek)/부수 효과(forEach), 스트림 소모(forEach)
```
</details>

<details>
<summary>&nbsp;17. 함수형 인터페이스란 무엇인지 설명해주세요.</summary>

```
단일 추상 메소드, Java 8, 람다 표현식
```
</details>

<details>
<summary>&nbsp;18. Consumer 인터페이스는 어떤 역할을 하는지 설명해주세요.</summary>

```
accept() 메서드, forEach(), peek()
```
</details>

<details>
<summary>&nbsp;19. 스트림에서 지연 연산(lazy evaluation)이란 무엇이며, 어떤 장점이 있는지 설명해주세요.</summary>

```
중간 연산, 최종 연산, 성능 최적화, short-circuit
```
</details>

<details>
<summary>&nbsp;20. peek() 메소드를 사용하여 데이터를 수정하는 것이 권장되지 않는 이유에 대해 설명해주세요.</summary>

```
디버깅용, 불변성
```
</details>

<details>
<summary>&nbsp;21. 스트림에서 매칭이란 무엇인지 설명하고, 어떤 메소드가 있는지 설명해주세요.</summary>

```
최종 연산, allMatch(), anyMatch(), noneMatch()
```
</details>

<details>
<summary>&nbsp;22. Predicate 인터페이스는 어떤 역할을 하는지 설명해주세요.</summary>

```
매개변수, test() 메소드, 조건 검사
```
</details>

<details>
<summary>&nbsp;23. Optional 클래스에 대해 설명해주세요.</summary>

```
Java 8, NullPointerException, isPresent(), orElse(), 함수형 메소드
```
</details>

<details>
<summary>&nbsp;24. OptionalDouble, OptionalInt, OptionalLong과 같은 기본형 특화 Optional 클래스들이 존재하는 이유에 대해 설명해주세요.</summary>

```
오토박싱(기본형 -> 래퍼 클래스) 발생, 오버헤드
(Optional<Integer>와 같은 제네릭을 사용하면 래퍼 클래스로 바꾸는 과정 -> 오버헤드 발생)
```
</details>

<details>
<summary>&nbsp;25. reduce() 메소드에 identity 매개값의 유무에 따른 차이점에 대해 설명해주세요.</summary>

```
초기값 유무, 스트림 비어 있으면 초기값 반환/ Optional.empty를 반환
```
</details>

<details>
<summary>&nbsp;26. BinaryOperator 인터페이스의 역할에 대해 설명해주세요.</summary>

```
동일한 타입의 두 개의 매개변수, 하나의 결과값을 반환, 함수형 인터페이스, apply()
```
</details>

<details>
<summary>&nbsp;27. collect() 메소드의 용도와 역할에 대해 설명해주세요.</summary>

```
최종 연산, 스트림의 요소들을 List, Set, Map 같은 컬렉션으로 변환하거나 다른 객체로 변환하여 수집함
그룹핑, 통계 계산 등 가공 작업을 마무리할 때 사용됨. (ex. collect(Collectors.toList()))
```
</details>

<details>
<summary>&nbsp;28. Collector와 Collectors에 대해 설명해주세요.</summary>

```
Collector - 인터페이스, collect() 메소드가 스트림을 어떻게 수집할지 정의(collect() 메소드의 매개변수)
Collectors - 유틸리티 클래스, Collector 구현체들을 제공하는 팩토리 메소드 모음, toList(), groupingBy() 정적 메소드
```
</details>

<details>
<summary>&nbsp;29. Collectors.groupingBy()에서 두 번째 매개변수의 역할은 무엇인지 설명해주세요.</summary>

```
첫 번째 매개변수(분류 기준), 두 번째 매개번수(다시 수집을 정의)
생략하면 기본적으로 Collectors.toList()가 적용됨.
```
</details>

<details>
<summary>&nbsp;30. 동시성과 병렬성에 대해 설명해주세요.</summary>

```
동시성 - 논리적, 싱글 코어에서도 컨텍스트 스위칭을 통해 동시에 실행하는 것처럼 보이게 함
병렬성 - 물리적, 실제로 여러 작업이 동시에 여러 코어에서 실행되는 것
```
</details>

<details>
<summary>&nbsp;31. 병렬 스트림의 내부 동작 방식(포크조인 프레임워크)을 설명해주세요.</summary>

```
분할 정복 알고리즘, 포크(재귀적으로 분할, ForkJoinPool에서 병렬로 처리), 조인(하나로 병합)
```
</details>

<details>
<summary>&nbsp;32. 병렬 처리 성능에 영향을 미치는 요인은 어떤게 있는지 설명해주세요.</summary>

```
데이터 크기, 요소당 처리하는 비용, 오버헤드(순차 처리보다 느릴 수도), 데이터 구조(LinkedList는 분할 어려움)
CPU 코어의 수
```
</details>

<details>
<summary>&nbsp;33. 병렬 스트림 사용시 데이터의 순서(ordering)가 유지되는지 설명해주세요.</summary>

```
순서 유지 X
ForEach() -> 순서 유지 X
ForEachOrdered() -> 순서 유지 O, 속도 저하
```
</details>
</details>

<details>
<summary><h3> 21 | 자바 21에서 강화된 언어 및 라이브러리 </h3></summary>
<details>
<summary>&nbsp;1. 자바 21에서 강화된 내용을 간략하게 설명해주세요.</summary>

```
가상 스레드, 스위치 패턴 매칭, 레코드 패턴, 순차 컬렉션
```
</details>

<details>
<summary>&nbsp;2. var의 역할이 무엇인지 설명하고, 사용하는 것을 추천하지 않는 이유에 대해 설명해주세요.</summary>

```
Java 10, 지역 변수 타입 추론, 컴파일러, 가독성 저하
```
</details>

<details>
<summary>&nbsp;3. 자바 17 이전과 자바 21 이후 switch 문의 null 처리에 대해 설명해주세요.</summary>

```
Java 17 이전: NullPointerException, null 체크
Java 21: null case 지원. case null ->
```
</details>

<details>
<summary>&nbsp;4. 가드에 대해 설명해주세요.</summary>

```
스위치 패턴 매칭, when 키워드, boolean 조건
```
</details>

<details>
<summary>&nbsp;5. switch 문에서 인터페이스 타입의 표현값이 어떻게 사용되는지 설명해주세요.</summary>

```
인터페이스 타입, 타입 검사, default 절X
```
</details>

<details>
<summary>&nbsp;6. 자바 21에서 지원하는 레코드 패턴에 대해 설명해주세요.</summary>

```
구조 분해, Record 컴포넌트 추출
```
</details>

<details>
<summary>&nbsp;7. 가상 스레드(Virtual Thread)란 무엇이고, 플랫폼 스레드와의 차이에 대해 설명해주세요.</summary>

```
가상 스레드: 경량 스레드, JVM 관리, M:N 매핑
플랫폼 스레드: OS 스레드, 1:1 매핑, 비용
```
</details>

<details>
<summary>&nbsp;8. 가상 스레드를 생성하는 메서드에 대해서 설명해 주세요.</summary>

```
Thread.ofVirtual().start() - Builder 패턴으로 가상 스레드를 만들고 시작하는 방법
Thread.startVirtualThread(Runnable) - 바로 가상 스레드를 생성하고 실행하는 간편한 방법
Executors.newVirtualThreadPerTaskExecutor() - ExecutorService를 통해 가상 스레드를 관리하는 방법
```
</details>

<details>
<summary>&nbsp;9. 가상 스레드를 스레드풀에 넣어서 풀링해서 써도 될까요?</summary>

```
안티패턴, 경량 스레드, 생성 비용 저렴, per-task 생성
```
</details>

<details>
<summary>&nbsp;10. SequencedCollection은 왜 도입되었나요?</summary>

```
순서가 있는 컬렉션, 일관된 API, 첫/마지막 요소 접근, 역순 뷰 + List - get(0)/Deque - getFirst()
```
</details>

<details>
<summary>&nbsp;11. LinkedHashSet과 SequencedSet의 차이점이 무엇인지 설명해주세요.</summary>

```
인터페이스 vs 구현 클래스, 순서 보장 API
```
</details>

<details>
<summary>&nbsp;12. 순차 컬렉션이 없는 환경에서 순서를 보장하기 위한 방법으로 무엇이 있을까요?</summary>

```
순서를 보장하는 구현체 선택(LinkedList/LinkedHashSet/LinkedHashMap)
```
</details>

<details>
<summary>&nbsp;13. 불변 순차 컬렉션을 어떻게 만들 수 있나요?</summary>

```
Collections.unmodifiableSequencedXXX(), Collections.unmodifiableXXX()
```
</details>

<details>
<summary>&nbsp;14. 자바 21에서는 문자셋이 어떻게 바뀌었는지 설명해주세요.</summary>

```
Java 18+ UTF-8 기본 문자셋, Windows - MS949 (CP949), Linux, macOS - UTF-8, 한글 바이트 수 다름.
```
</details>

<details>
<summary>&nbsp;15. 운영체제마다 다른 문자셋을 썼을 때 발생 가능한 문제에 대해서 설명해주세요.</summary>

```
인코딩 불일치, 문자 깨짐, 크로스 플랫폼 이슈
```
</details>
</details>