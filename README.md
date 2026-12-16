## Tech Stack

### Backend
- Java (Spring Boot)
### Data
- MySQL, Redis
### Infrastructure
- AWS, Docker, kubernetes
### Observability
- Prometheus, Grafana, Loki, OpenTelemetry 
### Testing
- JUnit, k6

### Open Source Contributions
 
| 프로젝트 | 기여 내용 |
|---|---|
| Spring Boot |빈 issuer-uri 설정 시 모든 JWT가 거부되던 버그 수정 (Spring Boot 4.0.9) [#52249](http://github.com/spring-projects/spring-boot/pull/52249) <br> |
|             |커스터마이저로 StringHttpMessageConverter를 교체할 수 없던 버그 수정 (Spring Boot 4.0.10) [#52251](https://github.com/spring-projects/spring-boot/pull/52251) <br> |
|             |JavaMailSender의 SSL 번들 옵션 미적용 버그 수정 (Spring Boot 4.0.10) [#52307](https://github.com/spring-projects/spring-boot/pull/52307)|
| Spring Framework|Spring Framework ProtobufJsonEncoder의 JSON Lines 인코딩 미지원 버그 수정 [#37559](https://github.com/spring-projects/spring-framework/pull/37559)|
|                 |Support primitive arrays in HTTP interface arguments [#37883](https://github.com/spring-projects/spring-framework/pull/37883) |
|                 |HTTP interface cookies lost with RestClient default cookies [#37888](https://github.com/spring-projects/spring-framework/pull/37888) |
| Spring Batch|CompositeItemReader에서 청크가 두 delegate에 걸치면 이전 delegate의 상태가 저장되지 않아 재시작 시 아이템이 중복으로 읽히는 버그 수정 [#5593](https://github.com/spring-projects/spring-batch/pull/5593)
