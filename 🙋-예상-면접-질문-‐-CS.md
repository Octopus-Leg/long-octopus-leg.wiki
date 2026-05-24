## [📖 면접을 위한 CS 전공지식 노트](https://github.com/2025-cs-study/long-octopus-leg/wiki/%F0%9F%93%96-%EB%A9%B4%EC%A0%91%EC%9D%84-%EC%9C%84%ED%95%9C-CS-%EC%A0%84%EA%B3%B5%EC%A7%80%EC%8B%9D-%EB%85%B8%ED%8A%B8)
<details>
<summary><h3> 02 | 네트워크 </h3></summary>

<details>
<summary>&nbsp;1. L4 스위치와 L7 스위치의 차이점에 대해 설명해주세요.</summary>

```
- L4 스위치: 전송 계층
- L7 스위치: 애플리케이션 계층
```

</details>
<details>
<summary>&nbsp;2. HTTP/2 프로토콜의 특징을 설명해주세요.</summary>

```
바이너리 프로토콜, 멀티플렉싱, 헤더 압축(HPACK), 서버 푸시, 스트림 우선순위
```

</details>
<details>
<summary>&nbsp;3. HTTP/1.0과 HTTP/1.1의 문제점에 대해 설명해주세요.</summary>

```
3-way handshake와 slow-start, HOL 블로킹, 무거운 헤더, 파이프라이닝, 단방향 통신
```

</details>
<details>
<summary>&nbsp;4. HTTPS에서 보안 세션이 어떻게 작동되는지 설명해주세요.</summary>

```
SSL/TLS 핸드셰이크, 공개키/개인키, 인증서, 세션 키, 대칭키 암호화
```

</details>
<details>
<summary>&nbsp;5. HTTPS 구축 방법에 대해 설명해주세요.</summary>

```
SSL/TLS 인증서, HSTS, 인증서 갱신
```

</details>
<details>
<summary>&nbsp;6. HTTP/3의 장점을 설명해주세요.</summary>

```
QUIC 프로토콜, UDP 기반, 암호화
```

</details>
<details>
<summary>&nbsp;7. HTTP 프로토콜에 대해 설명해주세요.</summary>

```
무상태성, 요청-응답 구조, HTTP 메서드, 상태 코드
```

</details>
<details>
<summary>&nbsp;8. HTTP와 HTTPS의 차이점에 대해 설명해주세요.</summary>

```
보안, 통신 암호화, SSL/TLS, 포트번호(80/443)
```
</details>
<details>
<summary>&nbsp;9. 공인 IP와 사설 IP의 차이점에 대해 설명해주세요.</summary>

```
외부에 공개, IPv4 주소 부족, NAT 장치
```
</details>
<details>
<summary>&nbsp;10. 병목현상이 무엇이고 왜 생기는지 설명해주세요.</summary>

```
많은 트래픽을 잘 관리하지 못해 느려지거나 성능 저하, 대역폭, 토폴로지, CPU, 메모리
```
</details>
<details>
<summary>&nbsp;11. TCP와 UDP의 차이점을 설명해주세요.</summary>

```
순서 보장, 신뢰성, 속도, 3-way handshake, 가상회선 패킷 교환 방식, 데이터그램 패킷 교환 방식, 헤더 크기
```
</details>
<details>
<summary>&nbsp;12. 3-way handshake와 4-way handshake를 설명해주세요.</summary>

```
TCP, 연결, 연결 해제, 3-way handshake 과정(SYN -> SYN+ACK -> ACK), 4-way handshake 과정(FIN -> ACK -> FIN -> ACK, TIME_WAIT)
```
</details>
<details>
<summary>&nbsp;13. OSI 7 계층과 각 계층에 대해 아는대로 설명해주세요.</summary>

```
7. 응용 계층 (Application) : 사람들에게 서비스 제공, HTTP, SMTP, 메시지
6. 표현 계층 (Presentation) : 데이터 형식 정의(번역 담당)
5. 세션 계층 (Session) : 세션 생성
4. 전송 계층(Transport) : 통신 서비스 제공, TCP(세그먼트), UDP(데이터그램)
3. 네트워크 계층(Network) : 패킷을 IP 주소로 지정된 목적지로 전송, IP, ARP
2. 데이터 링크 계층(Data Link) : 에러 검출, 흐름 제어, 접근 제어, 이더넷 프레임
1. 물리 계층(Physical) : 데이터를 전기 신호로, 비트, 리피터, 허브
```
</details>

---
</details>

<details>
<summary><h3> 03 | 운영체제 </h3></summary>


<details>
<summary>&nbsp;1. 뮤텍스(Mutex)와 세마포어(Semaphore)의 차이에 대해 설명해주세요.</summary>

```
스레드 접근 가능, 소유권
```
</details>

<details>
<summary>&nbsp;2. 컨텍스트 스위칭(Context Switching)이 무엇인지 설명해주세요.</summary>

```
PCB / 프로세스/스레드 상태 저장 및 복원 / CPU 제어권 전환
```
</details>

<details>
<summary>&nbsp;3. 임계영역(Critical Section)에 대해 설명해주세요.</summary>

```
공유 자원 동시 접근 금지 / 상호 배제, 한정 대기, 융통성 / 뮤텍스, 세마포어
```
</details>

<details>
<summary>&nbsp;4. 데드락에 대해 설명해주세요.</summary>

```
자원 점유 및 대기, 상호 배제, 비선점, 순환 대기, 교착 상태(Deadlock State) / 은행원 알고리즘
```
</details>

<details>
<summary>&nbsp;5. 운영 체제에 대해 설명해주세요.</summary>

```
하드웨어와 소프트웨어 사이의 시스템 소프트웨어, CPU 스케줄링과 프로세스 관리, 메모리 관리, 디스크 파일 관리, 입출력 장치 관리, 구조(GUI,CUI/시스템 콜/커널(장치드라이버 포함))
```
</details>

<details>
<summary>&nbsp;6. 커널이 무엇인지 설명해주세요.</summary>

```
운영체제의 핵심 부분, 메모리 상주, 하드웨어와 소프트웨어 사이의 인터페이스 제공, 자원 관리(CPU, 메모리, 입출력 장치 등), 시스템 콜, 사용자 모드, 커널 모드
```
</details>

<details>
<summary>&nbsp;7. CPU 스케줄링이란 무엇인가요?</summary>

```
어느 프로그램에 CPU 소유권 할당, 효율적으로 사용, CPU 이용률 높게, 주어진 시간에 많은 일을 하게, 준비 큐에 있는 프로세스를 적게 유지
```
</details>

<details>
<summary>&nbsp;8. CPU 스케줄링 방법에는 대표적으로 어떤 것들이 있나요?</summary>

```
비선점 방식 - FCFS(선착순), SJF(실행 시간이 짧은 것 먼저) / 선점 방식 - RR(동일한 시간 할당량을 주고 돌아가며), SRTF(중간에 더 짧은게 들어오면 그거 먼저)
비선점과 선점 방식의 차이 CPU 소유권을 강제로 다른 프로세스에 할당하는지 유무
```
</details>

---
</details>

<details>
<summary><h3> 04 | 데이터베이스 </h3></summary>

<details>
<summary>&nbsp;1. 정규화에 대해 설명해주세요.(제1정규형 ~ BCNF정규형)</summary>

```
도메인, 원자값 / 부분 함수 종속성 / 이행적 함수 종속 / 결정자, 후보키
```
</details>
<details>
<summary>&nbsp;2. 이상 현상 종류에 대해 설명해주세요.</summary>

```
삽입 이상, 삭제 이상, 갱신 이상, 데이터 중복
```
</details>
<details>
<summary>&nbsp;3. DELETE, TRUNCATE, DROP의 차이를 설명해주세요.</summary>

```
COMMIT, ROLLBACK, 삭제
```
</details>
<details>
<summary>&nbsp;4. 트랜잭션이 무엇인지 설명해주세요.</summary>

```
데이터베이스, 작업 단위
```
</details>
<details>
<summary>&nbsp;5. 트랜잭션의 특징은 무엇인지 설명해주세요.</summary>

```
원자성(Atomicity), 일관성(Consistency), 독립성(Isolation), 지속성(Durability)
```
</details>
<details>
<summary>&nbsp;6. 트랜잭션의 상태에 대해서 설명해주세요.</summary>

```
활동(Active) - 실행중, 부분 완료(Partially Committed) - 마지막 연산까지 실행했지만 아직 커밋X, 완료(Committed) - 커밋, 실패(Failed) - 오류 발생하여 중단, 철회(Aborted) - 트랜잭션 취소 원래대로 복구
```
</details>

<details>
<summary>&nbsp;7. 트랜잭션의 격리수준에 대해 설명해주세요.</summary>

```
Serializable(가장 높은 격리 수준) - 완전한 격리 보장 / Repeatable Read / Read Committed - 커밋된 것만 읽기 가능/ Read Uncommitted(가장 낮은 격리 수준)
```
</details>

<details>
<summary>&nbsp;8. 트랜잭션의 연산 중, Commit과 Rollback에 대해 설명해주세요.</summary>

```
Commit - 연산이 정상적으로 실행되면 모든 변경사항이 데이터베이스에 영구저장, 롤백 불가능 / Rollback - 모든 변경사항 취소되고 트랜잭션 이전 상태로 되돌아감.
```
</details>

<details>
<summary>&nbsp;9. 무결성이 무엇인지, 무결성 제약 조건은 무엇인지 설명해주세요.</summary>

```
데이터의 정확성, 일관성, 유효성을 유지하는 것 / 개체, 참조, 도메인 무결성
```
</details>

<details>
<summary>&nbsp;10. RDBMS와 NoSQL의 차이에 대해 설명해주세요.</summary>

```
RDBMS - 관계형 모델에 기반 테이블 간 관계를 통해 데이터 구조화, SQL 사용 / NoSQL - 스키마 유연, 대용량 데이터 처리에 적합, 수평적 확장이 용이, 각 종류
```
</details>

<details>
<summary>&nbsp;11. Redis의 특징에 대해 설명해주세요.</summary>

```
In-memory / 데이터 구조(String, List, Set, Hash, Sorted Set) / Pub/Sub / 캐싱, 메시지 브로커, 큐, 세션 관리
```
</details>

<details>
<summary>&nbsp;12. Index와 Index의 장/단점에 대해 설명해주세요.</summary>

```
SELECT 성능 향상, INSERT/UPDATE 비용 증가
```
</details>

<details>
<summary>&nbsp;13. 인덱스를 매 필드마다 설정하는 것이 좋을까요?</summary>

```
선택, 쓰기 성능 저하, 디스크 낭비
```
</details>

<details>
<summary>&nbsp;14. Index의 B+ 트리가 무엇인지 설명해주세요.</summary>

```
균형 트리, 리프 노드, 순차 접근
```
</details>

<details>
<summary>&nbsp;15. 해시 인덱스 방식과 B+ 트리 인덱스 방식의 차이에 대해 설명해주세요.</summary>

```
해시 함수, 등가 검색 / 균형 트리, 범위 검색
```
</details>

<details>
<summary>&nbsp;16. DBMS는 Index를 어떻게 관리하고 있나요?(Index 자료구조)</summary>

```
B+ 트리, 범위 검색에 효율적, 루트노드, 리프노드(여기에 값과 레코드 위치정보/연결리스트 순차적 접근 지원)
```
</details>

<details>
<summary>&nbsp;17. JOIN은 어떨 때 사용하는 것인지 설명해주세요.</summary>

```
여러 테이블의 데이텉를 조합, 일대일, 일대다, 다대다 표현 가능
```
</details>

<details>
<summary>&nbsp;18. Inner join과 Outer join의 차이를 설명해주세요.</summary>

```
inner join- 교집합과 유사, outer join - left, right, full outer join, 조인 조건 만족하지 않는 행도 결과에 포함.
```
</details>

<details>
<summary>&nbsp;19. JOIN에서 ON과 WHERE의 차이를 설명해주세요.</summary>

```
on - 연산 자체에 대한 조건, where - join이 완료된 결과에 대한 필터링
```
</details>

<details>
<summary>&nbsp;20. 중첩 루프 조인이 무엇인지 설명해주세요.</summary>

```
이중 for 문과 유사, 외부 테이블의 행을 하나씩 읽고, 각 행에 대해 내부 테이블의 모든 행을 스캔
```
</details>

---
</details>

<details>
<summary><h3> 05 | 자료 구조 </h3></summary>

<details>
<summary>&nbsp;1. Array(List)의 가장 큰 특징과 그로 인해 발생하는 장단점에 대해 설명해주세요.</summary>

```
연속된 메모리, 고정 크기, 빠른 인덱스 접근, 삽입/삭제 느림
```
</details>

<details>
<summary>&nbsp;2. Stack과 Queue, Tree와 Heap의 구조에 대해 설명해주세요.</summary>

```
LIFO / FIFO / 계층 구조 / 완전 이진 트리
```
</details>

<details>
<summary>&nbsp;3. Stack과 Queue을 실사용 예를 들어 간단히 설명해주세요.</summary>

```
브라우저 방문 기록, 함수 호출 / 프린터 대기열, 콜센터, 메시지 큐
```
</details>

<details>
<summary>&nbsp;4. Array와 ArrayList의 차이점에 대해 설명해주세요.</summary>

```
고정 크기, 기본형 & 객체 / 동적 크기, 객체만
```
</details>

<details>
<summary>&nbsp;5. Array와 LinkedList의 장단점에 대해 설명해주세요.</summary>

```
빠른 인덱스 접근, 느린 삽입/삭제 / 빠른 삽입/삭제, 느린 접근, 연결 노드
```
</details>

<details>
<summary>&nbsp;6. 해시 테이블(Hash Table)과 시간 복잡도에 대해 설명해주세요.</summary>

```
키-값, 해시 함수 / 평균: O(1), 최악: O(n) (해시 충돌이 많을 경우)
```
</details>

<details>
<summary>&nbsp;7. 해쉬맵과 해시 테이블의 차이점에 대해 설명해주세요.</summary>

```
기본적으로 같은 개념. 자바에서 
HashMap - 동기화 X, 멀티스레드에서 안전 X, 빠르고 null 키와 값을 허용.
Hashtable - 동기화(thread-safe), 멀티스레드 환경에서 안전, 상대적으로 느리고 null 키와 값 허용 X
```
</details>

<details>
<summary>&nbsp;8. 그래프와 트리의 차이점은 어떤 것이 있는지 설명해주세요.</summary>

```
순환, 루트 노드, 부모-자식 관계, 간선의 수, 연결성
```
</details>

<details>
<summary>&nbsp;9. 이진 탐색 트리는 어떤 문제점이 있고 이를 해결하기 위한 두가지의 트리에 대해 설명하세요.</summary>

```
정렬된 순서로 삽입 -> 치우친 트리 O(n)
AVL 트리 - 높이 차이가 최대 1, 회전 연산(불균형 발생 시)
레드-블랙 트리 - 루트 노드와 리프 노드 모두 검정, 빨간 색의 노드 자식은 검정
두 트리 모두 검색, 삽입, 삭제 연산을 O(logn) 보장
```
</details>

<details>
<summary>&nbsp;10. 힙에 대해 설명하고, 최소힙과 최대힙의 특징에 대해 설명해주세요.</summary>

```
완전 이진 트리, 최대힙 - 부모의 값이 자식보다 크거가 같음, 최소힙 - 부모의 값이 자식보다 작거나 같음
최대/최소 값 찾기 : O(1), 삽입 : O(logn), 최대/최소값 삭제 : O(logn)
```
</details>

<details>
<summary>&nbsp;11. 이진 트리와 이진 탐색 트리에 대해 설명하세요.</summary>

```
이진 트리는 각 노드가 최대 두 개의 자식 노드를 가질 수 있는 트리 구조, 순서나 관계 없음.
이진 탐색 트리는 노드의 왼쪽 서브 트리는 노드의 값보다 작고, 노드의 오른쪽 서브 트리는 노드의 값보다 크다는 특징이 있음.
이진 탐색 트리는 평균적으로 O(logn) 시간에 검색, 삽입, 삭제 연산이 가능함.
```
</details>

---
</details>

## [📖 이것이 취업을 위한 컴퓨터 과학이다 with CS 기술 면접](https://github.com/Octopus-Leg/long-octopus-leg/wiki/%F0%9F%93%96-%EC%9D%B4%EA%B2%83%EC%9D%B4-%EC%B7%A8%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EC%BB%B4%ED%93%A8%ED%84%B0-%EA%B3%BC%ED%95%99%EC%9D%B4%EB%8B%A4-with-CS-%EA%B8%B0%EC%88%A0-%EB%A9%B4%EC%A0%91)

<details>
<summary><h3> 02 | 컴퓨터 구조 </h3></summary>

<details>
<summary>&nbsp;1. RAM과 하드 디스크의 차이를 설명해 보세요.</summary>

```

```

</details>
<details>
<summary>&nbsp;2. 병렬성과 동시성, 두 개념의 차이를 예시와 함께 설명해 보세요.</summary>

```

```

</details>
<details>
<summary>&nbsp;3. CPU가 자발적으로 발생시키는 인터럽트와 CPU가 받아들이는 인터럽트의 차이가 무엇인지 설명해 보세요.</summary>

```

```

</details>
<details>
<summary>&nbsp;4. 다음 소스 코드의 결과는 '0.3000000000000000004'입니다. 그 이유를 설명해 보세요. 파이썬 <code>print(0.1 + 0.2)</code> </summary>

```

```

</details>
<details>
<summary>&nbsp;5. 다음 소스 코드에는 성능상의 문제가 있습니다. 어떤 문제인지 설명해 보세요.</summary>
<img width="430" height="250" alt="image" src="https://github.com/user-attachments/assets/700bb55a-8405-4c96-a35d-eb4d3b77035e" />


```

```

</details>
<details>
<summary>&nbsp;6. 장치 드라이버는 왜 설치해야 하나요?</summary>

```

```

</details>
<details>
<summary>&nbsp;7. 파이프라이닝이란 무엇이며, 어떻게 CPU의 성능을 향상시키는지 설명해 보세요.</summary>

```

```

</details>
<details>
<summary>&nbsp;8. GPU와 CPU를 비교하여 설명해 보세요.</summary>

```

```
</details>
<details>
<summary>&nbsp;9. base64 인코딩이란 무엇이며, 어디에서 base64 인코딩을 사용하는지 설명해 보세요.</summary>

```

```
</details>
<details>
<summary>&nbsp;10. 동일한 소스 코드라 하더라도 애플 M1 컴퓨터에서 컴파일해 만든 실행 파일을 인텔 x86 컴퓨터로 옮겨 실행할 수 없는 이유를 설명해 보세요.</summary>

```

```
</details>
<details>
<summary>&nbsp;11. 하드웨어적 스레드와 소프트웨어적 스레드의 차이에 대해 설명해 보세요.</summary>

```

```
</details>
<details>
<summary>&nbsp;12. 코딩을 하다가 한글이 깨지면 어떻게 대처해야 할까요?</summary>

```

```
</details>
<details>
<summary>&nbsp;13. PCIe란 무엇이며, PCIe가 연결 부품의 성능과 어떤 연관이 있는지 설명해 보세요.</summary>

```

```
</details>
<details>
<summary>&nbsp;14. 캐시 미스란 무엇이며, 캐시 미스가 프로그램의 성능에 어떤 영향을 끼치는지 설명해 보세요.</summary>

```

```
</details>
<details>
<summary>&nbsp;15. 유니코드란 무엇인지 설명해 보세요.</summary>

```

```
</details>

---
</details>

<details>
<summary><h3> 03 | 운영체제 </h3></summary>


<details>
<summary>&nbsp;1. </summary>

```

```
</details>

<details>
<summary>&nbsp;2. </summary>

```

```
</details>

<details>
<summary>&nbsp;3. </summary>

```

```
</details>

<details>
<summary>&nbsp;4. </summary>

```

```
</details>

<details>
<summary>&nbsp;5. </summary>

```

```
</details>

<details>
<summary>&nbsp;6. </summary>

```

```
</details>

<details>
<summary>&nbsp;7. </summary>

```

```
</details>

<details>
<summary>&nbsp;8. </summary>

```

```
</details>

---
</details>