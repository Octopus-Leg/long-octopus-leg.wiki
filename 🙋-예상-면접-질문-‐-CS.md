## [📖 면접을 위한 CS 전공지식 노트](https://github.com/2025-cs-study/long-octopus-leg/wiki/%EB%A9%B4%EC%A0%91%EC%9D%84-%EC%9C%84%ED%95%9C-CS-%EC%A0%84%EA%B3%B5%EC%A7%80%EC%8B%9D-%EB%85%B8%ED%8A%B8)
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
<summary>(질문 작성하기)</summary>
</details>

---
</details>

<details>
<summary><h3> 04 | 데이터베이스 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>

<details>
<summary><h3> 05 | 자료 구조 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>

## [📖 이것이 자바다](https://github.com/2025-cs-study/long-octopus-leg/wiki/%EC%9D%B4%EA%B2%83%EC%9D%B4-%EC%9E%90%EB%B0%94%EB%8B%A4)
<details>
<summary><h3> 05 | 참조 타입 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>

<details>
<summary><h3> 06 | 클래스 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>

<details>
<summary><h3> 07 | 상속 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>

<details>
<summary><h3> 08 | 인터페이스 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>

<details>
<summary><h3> 09 | 중첩 선언과 익명 객체 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>

<details>
<summary><h3> 10 | 라이브러리와 모듈 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>

<details>
<summary><h3> 13 | 제너릭 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>

<details>
<summary><h3> 14 | 멀티 스레드 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>

<details>
<summary><h3> 17 | 스트림 요소 처리 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>

<details>
<summary><h3> 21 | 자바 21에서 강화된 언어 및 라이브러리 </h3></summary>
<details>
<summary>(질문 작성하기)</summary>
</details>
</details>