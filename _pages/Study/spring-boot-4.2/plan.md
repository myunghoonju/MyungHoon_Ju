---
title: "Spring Boot 4.2 학습 계획 및 주차별 체크리스트"
date: "2026-12-13"
---

## 현재 상태 / 다음 할 일

> 이어서 진행하는 사람이나 에이전트는 이 섹션부터 읽는다. 실습할 때마다 갱신한다.

- 마지막 갱신: 2026-12-16
- 완료: 학습 계획(이 문서) 작성, practice를 Boot 4.2.0으로 올림(커밋 `db7ba5b`), 컴파일 성공
- 진행 중 (1주차 실습 첫 항목, practice에 커밋 전 변경 있음)
  - 됨: `spring-boot-starter-restclient` 추가, `DirectPostService`가 `RestClient.Builder`를 주입받음, `application.yml`에 `spring.http.clients` 타임아웃 설정
  - 확인함(12-16): `/direct/posts/1` 호출에서 read timeout 발생. `spring.http.clients` 값이 주입받은 `RestClient.Builder`에 적용된다.
  - 됨(12-16): `read-timeout`을 `2s`로 되돌림, `RestClientCommonConfig`에 `RestClientCustomizer` 빈 작성(`X-Client-Name: practice`), HttpClient 5 헤더 로그(`org.apache.hc.client5.http.headers: debug`) 설정
  - 확인함(12-16): 헤더 로그에서 JSONPlaceholder로 나가는 요청에 `X-Client-Name: practice`가 붙음. 이 헤더는 앱이 보내는 요청에 붙으므로 HTTPie가 받는 응답에는 보이지 않는다.
  - 확인함(12-16): `ProxyConfig`도 `RestClient.Builder`를 주입받도록 바꾼 뒤 `/proxy/posts/1` 요청에 `X-Client-Name: practice`가 붙음. 1주차 실습 첫 항목 완료.
- 세션 시작 시 먼저 보기: 같은 폴더의 `2026-12-16.md` (RestClient 구현 방식 비교)
- 다음 할 일: 헤더 로그 설정을 지운다. 그다음 1주차 실습 두 번째 항목(`FakeClient`의 `Thread.sleep`을 `@HttpExchange` 인터페이스 호출로 교체)을 `talk()` 하나부터 시작한다.
- 막힌 부분: 없음

## 개요

4주 동안 Spring Boot 4 세대의 핵심 기능을 익히고 4.2로 업그레이드할 준비를 마치는 계획이다.

- 기준 버전: Spring Boot 4.2.0, Spring Framework 7.1, JDK 17 이상 (Boot 4의 JDK 최소 버전은 17)
- 실습 환경: 기존 practice 프로젝트를 Boot 4.2로 올려, VirtualThreadApiController 같은 기존 HTTP 요청 코드를 직접 수정하며 학습. 기존 코드에 없는 기능만 start.spring.io 샘플로 보조. IntelliJ. 인프라는 AWS EC2 서버만 사용하고, 미들웨어(OTel Collector, Jaeger, RabbitMQ, Kafka)는 EC2에 직접 설치
- 실습 저장소: [myunghoonju/practice](https://github.com/myunghoonju/practice) (로컬 경로는 머신마다 다름: `/Users/ju/apps/practice` 또는 `/Users/ju/Projects/practice`)
  - 시작 버전: Spring Boot 4.0.6, JDK 25 (Gradle toolchain)
  - 대상 코드: `src/main/java/practice/others/thread/virtual/VirtualThreadApiController.java`, `src/main/java/practice/others/sping7/`
  - 브랜치: `main`에서 사용자가 직접 작업한다. 에이전트는 commit, push를 하지 않는다.
  - practice 저장소의 `CLAUDE.md`는 코딩테스트용이다. Boot 4.2 학습 계획과 상태는 이 문서에서만 관리한다.
- 외부 HTTP 호출 대상: [JSONPlaceholder](https://jsonplaceholder.typicode.com/). 인증이 없고 호출 제한이 시간당 3,600,000회라 사실상 무제한이다. 응답은 0.2~0.6초다. 실패 케이스는 없는 리소스(`/posts/9999`)의 404로 재현한다. 기존 `sping7` 패키지도 같은 API를 쓴다.

## 새 머신에서 환경 재현

1. `git clone https://github.com/myunghoonju/practice.git`, IntelliJ로 열기 (JDK 25)
2. 1~2주차는 로컬과 JSONPlaceholder만 있으면 된다.
3. EC2: 아직 준비하지 않음. 3주차 시작 전에 준비하고 아래 표를 채운다. 접속 키, 비밀번호 같은 값은 적지 않고 이름만 적는다.

| 항목 | 내용 |
| --- | --- |
| 인스턴스 (리전, 타입, OS) | 미정 |
| 접속 방법 (SSH 키 이름, 보안 그룹) | 미정 |
| OTel Collector / Jaeger 버전, 포트 | 미정 (3주차) |
| RabbitMQ 버전, 포트 | 미정 (4주차) |
| Kafka 버전, listeners 설정 | 미정 (4주차) |
| 애플리케이션 쪽 엔드포인트 설정 위치 | 미정 |

## Road to GA 시리즈 (Boot 4.0 / Framework 7.0)

Road to GA는 2025년 11월 Spring Boot 4.0 GA 전까지 매주 신기능 하나씩을 소개한 12편짜리 블로그 시리즈다. 세대 공통 기반은 JDK 17 baseline 유지, Jakarta EE 11(Tomcat 11, Hibernate ORM 7, Hibernate Validator 9), Kotlin 2, Jackson 3, JUnit 6이다. [source](https://spring.io/blog/2025/09/02/road_to_ga_introduction)

| 게시일 | 주제 | 학습 주차 |
| --- | --- | --- |
| 2025-11-25 | [Ahead of Time Repositories (Part 2)](https://spring.io/blog/2025/11/25/spring-data-ahead-of-time-repositories-part-2) | 4주차 (선택) |
| 2025-11-18 | [OpenTelemetry with Spring Boot](https://spring.io/blog/2025/11/18/opentelemetry-with-spring-boot) | 3주차 |
| 2025-11-12 | [Null-safe applications with Spring Boot 4](https://spring.io/blog/2025/11/12/null-safe-applications-with-spring-boot-4) | 2주차 |
| 2025-11-05 | [Spring gRPC - Next Steps](https://spring.io/blog/2025/11/05/spring-grpc-next-steps) | 4주차 (선택) |
| 2025-10-28 | [Modularizing Spring Boot](https://spring.io/blog/2025/10/28/modularizing-spring-boot) | 2주차 |
| 2025-10-21 | [Multi-Factor Authentication in Spring Security](https://spring.io/blog/2025/10/21/multi-factor-authentication-in-spring-security-7) | 4주차 |
| 2025-10-14 | [Share Consumer - Kafka Queues in Spring Kafka](https://spring.io/blog/2025/10/14/introducing-spring-kafka-share-consumer) | 4주차 |
| 2025-10-07 | [Introducing Jackson 3 support in Spring](https://spring.io/blog/2025/10/07/introducing-jackson-3-support-in-spring) | 2주차 |
| 2025-09-30 | [The state of HTTP clients in Spring](https://spring.io/blog/2025/09/30/the-state-of-http-clients-in-spring) | 1주차 |
| 2025-09-23 | [HTTP Service Client Enhancements](https://spring.io/blog/2025/09/23/http-service-client-enhancements) | 1주차 |
| 2025-09-16 | [API Versioning in Spring](https://spring.io/blog/2025/09/16/api-versioning-in-spring) | 1주차 |
| 2025-09-09 | [Core Spring Resilience Features](https://spring.io/blog/2025/09/09/core-spring-resilience-features) (`@ConcurrencyLimit`, `@Retryable`, `RetryTemplate`) | 2주차 |

## Road to GA 이후 변경사항 (Release Highlights)

Release Highlights 페이지는 현재 Boot 4.1 릴리스 트레인(11개 프로젝트)을 보여준다. 아래는 그중 학습 주제와 연결되는 변경만 추린 것이다. 4.2 트레인 내용은 다음 섹션의 Release Notes로 보완한다. [source](https://spring.io/projects/release-highlights)

| 프로젝트 | 버전 | 학습 관련 변경 | 연결 주제 / 주차 |
| --- | --- | --- | --- |
| Spring Boot | 4.1.0 | `InetAddressFilter`로 HTTP 클라이언트 SSRF 차단 | HTTP 클라이언트 / 1주차 |
| Spring Boot | 4.1.0 | `@Async` 스레드로 관측 컨텍스트 자동 전파, OTLP SSL bundle 지원 | OpenTelemetry / 3주차 |
| Spring Boot | 4.1.0 | Spring gRPC 지원 (Netty 단독 서버, Servlet HTTP/2) | gRPC / 4주차 선택 |
| Spring Boot | 4.1.0 | Log4j 파일 롤링 4가지 전략 (size, time, size-and-time, cron) | 운영 / 참고 |
| Spring Security | 7.1.0 | `RestClientOpaqueTokenIntrospector`, `InetAddressMatcher`, WebAuthn 인증 이벤트 | 보안 / 4주차 |
| Spring Kafka | 4.1.0 | `@KafkaListener`의 `ackMode` 속성, Share Consumer 개선, Kafka Streams DLQ | Kafka / 4주차 |
| Spring AMQP | 4.1.0 | AMQP 1.0용 `spring-amqp-client` 모듈 신설 | AMQP / 4주차 |
| Spring Integration | 7.1.0 | `HttpRequestExecutingMessageHandler`에 RestClient 사용 가능, RestTemplate 설정 deprecated | HTTP 클라이언트 / 1주차 |
| Spring Data | 2026.0.0 | 타입 안전 property path, JDBC/R2DBC 단일 statement upsert, `@RedisListener` | 데이터 / 4주차 |
| Spring Modulith | 2.1.0 | 이벤트 외부화 Outbox 모드, 모듈 테스트와 slice 테스트 결합 | 아키텍처 / 참고 |
| Spring AI | 2.0.0 | Boot 4.0, Jackson 3, JSpecify 기반. MCP SDK 2.0 (`@McpTool` 등) | AI / 참고 |

Road to GA 이후의 흐름은 세 가지로 정리된다.

- RestTemplate에서 RestClient로 옮기는 흐름이 생태계 전체로 퍼졌고, 4.2에서 공식 deprecated 됐다.
- 관측성은 OpenTelemetry 중심으로 굳어졌다.
- AMQP 1.0은 4.1에서 클라이언트가 생겼고, 4.2에서 Boot 스타터가 재편됐다.

## Spring Boot 4.2 핵심 변경

4.2는 Spring Framework 7.1 기반이다. 4.0에서 deprecated 된 API가 모두 제거되고 기본값이 바뀐 항목이 많아, 업그레이드 전 점검이 필요하다. [source](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes)

| 영역 | 변경 | 영향 | 주차 |
| --- | --- | --- | --- |
| HTTP 클라이언트 | RestTemplate, TestRestTemplate deprecated. 대체는 `RestClient`, `RestTestClient`(`@AutoConfigureRestTestClient`) | 큼 | 1 |
| Forwarded 헤더 | `server.forward-headers-strategy` 대신 `server.request.header.forwarded.strategy` (`native`는 `web-server`로). `X-Forwarded-Prefix`는 기본으로 무시 | 프록시 뒤 서비스 | 2 |
| Tomcat | 서블릿 속성이 `server.tomcat.servlet.*`로 이동. `use-relative-redirects` 기본값 true | 리다이렉트 | 2 |
| WebFlux multipart | `max-parts`=50, `max-disk-usage-per-part`=1MB가 기본값 | 업로드 API | 2 |
| Redis | master/replica 구성에도 `spring.data.redis.database` 적용 | DB 번호 | 2 |
| 설정 바인딩 | Set/Map이 파일 순서를 유지. `@DefaultValue`에 placeholder 사용 가능. properties-migrator에 실패 옵션 추가 | 중간 | 2 |
| 관측성 | `management.observations.conventions=open-telemetry`, 공통 OTLP 설정, MDC 키 변경, baggage를 span tag로. Micrometer JVM convention 분리, 테스트에서 global registry 미등록 | 중간 | 3 |
| AMQP | `spring-boot-starter-amqp`가 AMQP 1.0 범용 스타터가 됨. 0.9를 계속 쓰려면 `spring-boot-starter-rabbitmq` | RabbitMQ 사용 시 큼 | 4 |
| Kafka | template과 listener에 전용 `KafkaAdmin` (`spring.kafka.template.admin`, `spring.kafka.listener.admin`) | 낮음 | 4 |
| Buildpacks | 기본 builder가 Ubuntu 26.04 resolute로 변경. Spring Cloud Bindings는 `BP_SPRING_CLOUD_BINDINGS_DISABLED=true`로 끄기 | 컨테이너 빌드 | 4 선택 |
| 기타 | Pulsar 지원 deprecated, Janino 의존성 관리 제거, `spring.mvc.pathmatch.matching-strategy` deprecated | 사용 시 | - |

주요 의존성: Spring Framework 7.1.0, Security 7.2.0, Data 2026.1.0, Kafka 4.2.0, Micrometer 1.18.0, OpenTelemetry 1.68.0, HikariCP 7.1.0, JUnit Jupiter 6.1.3.

## 1주차: HTTP 클라이언트와 API 버저닝

목표는 RestTemplate을 쓰지 않고 RestClient와 HTTP Interface만으로 외부 API 호출과 테스트를 작성하는 것이다.

**읽기**

- [ ] Road to GA: The state of HTTP clients in Spring (RestTemplate deprecation 배경)
- [ ] Road to GA: HTTP Service Client Enhancements (`@HttpExchange`, HTTP service group 설정)
- [ ] Road to GA: API Versioning in Spring
- [ ] 4.2 Release Notes의 "Deprecation of (Test)RestTemplate Support" 절
- [ ] Boot 4.1 SSRF 차단(`InetAddressFilter`) 내용 확인

**실습**

- [x] practice 프로젝트를 Boot 4.2로 올리고 `RestClient.Builder` 빈과 `RestClientCustomizer`로 공통 헤더와 타임아웃 설정
- [ ] VirtualThreadApiController의 FakeClient(현재 Thread.sleep)를 JSONPlaceholder 호출로 바꾸고, 각 호출을 `@HttpExchange` 인터페이스로 선언해 호출
- [ ] 기존 RestTemplate 코드 한 곳을 RestClient로 변환하고 예외 처리(`onStatus`) 비교
- [ ] `@RestClientTest`와 `MockRestServiceServer`로 클라이언트 단위 테스트 작성
- [ ] `TestRestTemplate` 통합 테스트를 `RestTestClient`(`@AutoConfigureRestTestClient`)로 재작성
- [ ] 컨트롤러 하나에 헤더 기반 API 버전(v1, v2)을 적용하고 테스트

**완료 기준**

- [ ] practice 프로젝트에서 RestTemplate import가 0건
- [ ] RestTemplate을 왜 deprecated 했는지 3문장으로 설명할 수 있다

## 2주차: Boot 4 기반 변화와 4.2 업그레이드 리허설

목표는 Boot 4 세대의 기반 변화(모듈화, null safety, Jackson 3, resilience)를 이해하고 4.1에서 4.2로 업그레이드할 체크리스트를 완성하는 것이다.

**읽기**

- [ ] Road to GA: Modularizing Spring Boot (기술별 모듈과 스타터 구조)
- [ ] Road to GA: Null-safe applications with Spring Boot 4 (JSpecify `@Nullable`, `@NullMarked`)
- [ ] Road to GA: Introducing Jackson 3 support in Spring (패키지와 `JsonMapper` 변경)
- [ ] Road to GA: Core Spring Resilience Features (`@Retryable`, `@ConcurrencyLimit`, `RetryTemplate`)
- [ ] 4.2 Release Notes의 "Upgrading from Spring Boot 4.1" 절 전체
- [ ] Spring-Boot-4.2-Configuration-Changelog 위키

**실습**

- [ ] 외부 API 호출에 `@Retryable`을 붙이고, `@ConcurrencyLimit`로 동시 호출 수를 제한
- [ ] 패키지 하나에 `@NullMarked`를 적용하고 IntelliJ에서 null 경고를 확인
- [ ] Jackson 3 기준으로 커스텀 직렬화 설정 하나를 작성
- [ ] 기존 프로젝트(또는 4.1 샘플)를 4.2로 올리고 `spring-boot-properties-migrator`로 경고 정리
- [ ] Forwarded 헤더 설정을 `server.request.header.forwarded.*`로 전환하고 프록시 뒤 리다이렉트 URL 확인
- [ ] Tomcat 상대 리다이렉트, WebFlux multipart 제한, Redis DB 번호 변경을 영향 범위 표로 정리

**완료 기준**

- [ ] 4.2 업그레이드 체크리스트 문서가 완성됨
- [ ] 샘플 프로젝트가 4.2에서 deprecated 경고 없이 빌드됨

## 3주차: Observability와 OpenTelemetry

목표는 traceId가 포함된 로그와 분산 추적을 로컬에서 끝까지 확인하는 것이다.

**읽기**

- [ ] Road to GA: OpenTelemetry with Spring Boot
- [ ] Boot 4.1 하이라이트의 `@Async` 컨텍스트 전파와 OTLP SSL bundle
- [ ] 4.2 Release Notes의 Observability Improvements 절 (semantic conventions, 공통 OTLP 설정, MDC 키, baggage)
- [ ] 4.2 Release Notes의 Micrometer 절 (JVM convention 분리, LongTaskTimer, 테스트 global registry)

**실습**

- [ ] EC2에 OTel Collector와 Jaeger(또는 Grafana Tempo)를 설치해 실행
- [ ] `management.opentelemetry.otlp.endpoint` 하나로 trace, log, metric을 export
- [ ] `management.observations.conventions=open-telemetry` 적용 전후의 metric 이름을 비교
- [ ] `management.tracing.mdc.trace-id-key`를 바꿔 로그 패턴에 반영
- [ ] `@Async` 메서드와 RestClient 호출이 같은 trace로 묶이는지 확인
- [ ] baggage 필드를 `management.tracing.baggage.tag-fields`로 span tag에 붙이기

**완료 기준**

- [ ] HTTP 요청 → `@Async` → 외부 호출이 하나의 trace로 Jaeger에 보임
- [ ] Observation, Micrometer, OpenTelemetry의 관계를 그림 한 장으로 설명할 수 있음

## 4주차: 메시징, 보안, 데이터

목표는 실제로 쓰는 메시징과 보안 스택의 4.x 변경을 파악하고, 4주 내용을 마이그레이션 가이드로 정리하는 것이다.

**읽기**

- [ ] Road to GA: Share Consumer - Kafka Queues in Spring Kafka
- [ ] Spring Kafka 4.1 what's new (`@KafkaListener`의 `ackMode`, Kafka Streams DLQ)
- [ ] Road to GA: Multi-Factor Authentication in Spring Security
- [ ] Spring Security 7.1 what's new (`RestClientOpaqueTokenIntrospector`, `InetAddressMatcher`)
- [ ] Spring AMQP 4.1의 `spring-amqp-client`와 4.2 Release Notes의 "AMQP 0.9 Support Moved", "AMQP 1.0 Support" 절
- [ ] (선택) Road to GA: Ahead of Time Repositories (Part 2), Spring gRPC - Next Steps

**실습**

- [ ] EC2에 RabbitMQ 4.x를 설치하고 `spring-boot-starter-rabbitmq`(0.9)와 `spring-boot-starter-amqp-rabbitmq`(1.0)로 각각 pub/sub 구현
- [ ] EC2에 Kafka 4.x를 KRaft 모드로 직접 설치 (`listeners`, `advertised.listeners`를 EC2 public 주소로 설정)
- [ ] Kafka 리스너별로 `ackMode`를 다르게 주고, `spring.kafka.listener.admin`으로 전용 admin 설정
- [ ] Spring Security MFA 예제를 샘플에 적용
- [ ] (선택) Spring Data 2026.x의 타입 안전 property path나 `@RedisListener` 실습

**마무리**

- [ ] 1~4주차 내용을 "우리 서비스 Spring Boot 4.2 마이그레이션 가이드"로 정리
- [ ] 면접용으로 RestClient 전환 이유와 관측성 구조를 각각 1분 분량으로 말해보기

## 참고 자료

- [Spring Boot 4.2 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes)
- [Spring Boot 4.2 Configuration Changelog](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Configuration-Changelog)
- [Road to GA Introduction](https://spring.io/blog/2025/09/02/road_to_ga_introduction)
- [Spring Release Highlights](https://spring.io/projects/release-highlights)
- [Spring Boot 4.1 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.1-Release-Notes)
- [Spring Security 7.1 What's New](https://docs.spring.io/spring-security/reference/7.1.0/whats-new.html)
- [Spring Kafka 4.1 What's New](https://docs.spring.io/spring-kafka/reference/4.1.0/whats-new.html)
- [Spring AMQP 4.1 Reference](https://docs.spring.io/spring-amqp/reference/4.1.0/index.html)
- [Spring Data 2026.0 Release Notes](https://github.com/spring-projects/spring-data-commons/wiki/Spring-Data-2026.0-Release-Notes)
