# DowaDream | Customer Care

**MSA 기반 심부름 대행 플랫폼의 고객센터 백엔드**

KOSTA 팀 프로젝트에서 공지사항, FAQ, 사용자 문의 및 답변 기능을 담당한 서비스입니다.

## Tech Stack

Java 17 / Spring Boot / Spring Data JPA / Gradle / Spring Cloud Netflix Eureka / Spring Cloud Config / OpenAPI

## Architecture

```mermaid
flowchart LR
    U[Client] --> G[API Gateway]
    G --> C[CustomerCare]
    C --> DB[(Database)]
    G -. discovery .-> E[Eureka]
    C -. discovery .-> E
    C -. configuration .-> F[Config Server]
```

## API Overview

공통 요청 경로: `/customercare`

| 도메인 | 구현 기능 | Controller |
| --- | --- | --- |
| 공지사항 | 등록, 목록, 상세, 수정, 삭제 | [NotificationController](src/main/java/com/dowadream/customercare/controller/NotificationController.java) |
| FAQ | 등록, 목록, 상세, 수정, 삭제 | [FaqController](src/main/java/com/dowadream/customercare/controller/FaqController.java) |
| 문의 | 등록, 목록, 상세, 삭제, 검색 | [InquiryController](src/main/java/com/dowadream/customercare/controller/InquiryController.java) |
| 답변 | 등록, 삭제, 답변 상태별 문의 조회 | [InquiryController](src/main/java/com/dowadream/customercare/controller/InquiryController.java) |

## My Contributions

- 고객센터 기능을 Controller, Service, Repository, Entity 계층으로 구성
- 조회 GET, 등록 POST, 수정 PUT, 삭제 DELETE로 요청 방식 정리
- 공통 요청 경로를 `/customercare`로 통일
- FAQ 삭제 요청의 데이터 바인딩 문제 수정 (ModelAttribute → RequestBody)

### 문의에 답변을 등록하는 조건

[답변 등록 메서드](https://github.com/hinoky4693/CustomerCare/blob/main/src/main/java/com/dowadream/customercare/serviceImpl/InquiryServiceImpl.java#L120-L180)에서 문의 ID로 원문을 조회하고, 기존 답변이 없는 경우에만 문의와 답변을 연결해 저장합니다.

| 문의 상태 | 서비스 메서드 반환값 |
| --- | --- |
| 문의 없음 | `notFoundError` |
| 기존 답변 있음 | `alreadyExistError` |
| 새 답변 저장 | `created` |

### API 변경 기록

- [HTTP Method 정리](https://github.com/hinoky4693/CustomerCare/commit/a3896095be63e67d755a0467196d4c6eb80be1a4)
- [공통 요청 경로 정리](https://github.com/hinoky4693/CustomerCare/commit/935c6c031b95c0cff56b74896a67b7796d96f882)
- [FAQ 삭제 요청 바인딩 수정](https://github.com/hinoky4693/CustomerCare/commit/05a401aa79748248194ba009a270d2cc3127d5c7)

## DowaDream Repository Guide

| 저장소 | 역할 |
| --- | --- |
| CustomerCare (현재 저장소) | 고객센터 비즈니스 로직 |
| [GateWayServer](https://github.com/hinoky4693/GateWayServer) | 요청 라우팅 및 인증 관련 필터 |
| [EurekaServer](https://github.com/hinoky4693/EurekaServer) | 서비스 등록 및 탐색 |
| [ConfigServer](https://github.com/hinoky4693/ConfigServer) | 중앙 설정 관리 |

실행에는 프로젝트의 DB 및 외부 서비스 설정이 필요합니다. 운영 접속 정보는 문서에 포함하지 않습니다.
