# 캡스톤 매니저 | 팀 프로젝트 관리 웹 서비스

팀 일정과 회의록, 산출물을 한곳에서 관리하는 팀 프로젝트입니다. 저는 Java와 Spring Boot로 일정·회의록·산출물 API, WebSocket 실시간 채팅, 통합 검색을 맡았습니다.

**정휘수 · 백엔드 기능 개발 · 2025년 10~11월(기여 기록 기준)**  
[팀 원본 저장소](https://github.com/mk8048/Sanhak_CapstoneDesign) · [프로필로 돌아가기](https://github.com/hwisu-jung)

## 시스템 아키텍처

팀 원본 `dev` 브랜치에서 **제가 담당한 기능의 요청 흐름**을 정리했습니다.

```mermaid
flowchart TD
    WEB["브라우저 · Thymeleaf 화면에서 API 호출"]
    GANTT["일정 Controller · 등록과 프로젝트별 조회"]
    MEETING["회의록 Controller · 등록과 목록·상세 조회"]
    DELIV["산출물 Controller · 등록과 목록 조회"]
    SEARCH["통합 검색 Controller · 키워드로 5개 도메인 조회"]
    CHAT["채팅 Controller · 저장한 메시지 브로드캐스트"]
    SVC["Service · 저장과 조회, D-day 계산"]
    JPA["Spring Data JPA · 파생 쿼리"]
    DB[("MySQL")]
    BROKER[("STOMP 브로커 · /topic/public")]

    WEB -->|"/api/gantt"| GANTT
    WEB -->|"/api/meetings"| MEETING
    WEB -->|"/api/deliverables"| DELIV
    WEB -->|"/api/search"| SEARCH
    WEB -->|"/api/chat"| CHAT
    GANTT --> SVC
    MEETING --> SVC
    DELIV --> SVC
    CHAT --> SVC
    SEARCH --> JPA
    SVC --> JPA
    JPA --> DB
    CHAT -->|"저장한 메시지"| BROKER
```

## 제 역할과 변경 기록

| 담당 | 구현 내용 | 확인 |
| --- | --- | --- |
| 일정 등록·조회 | 간트 차트에 표시할 작업을 등록하고 프로젝트의 작업 목록을 조회 | [등록 API](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/f8e274e363e290a39d0cb7881e638ebbecce09d5) · [목록 조회 API](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/e378723b27d2209e9d4a5148fdf1a818fb534c0d) |
| 남은 일정 표시 | 일정 조회 결과에 마감일까지 남은 일수를 포함 | [D-day 계산 변경](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/e074c066a947c4e45728cca8e6fe6545c108c47a) |
| 회의록 등록·조회 | 회의록 등록, 전체 목록 조회, 개별 회의록 상세 조회 | [회의록 API](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/27873499210cfcd9d99ef49f099a2bcccfd08cda) |
| 산출물 등록·조회 | 산출물 등록과 전체 목록 조회. 쓰기와 읽기 조회의 트랜잭션 경계를 분리 | [산출물 API](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/9da353cf13f6b707490aa38c10167a595006a548) |
| 양식 조회 | 카테고리 값이 있으면 해당 양식만, 없으면 전체 양식을 반환 | [양식 기능](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/6ff40308c3050cc7787fad0bfe6a544c69b31f0b) |
| 실시간 채팅 | STOMP 엔드포인트와 `/topic` 브로커를 설정하고, 저장한 메시지를 구독자에게 전송 | [WebSocket 설정](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/33168b650a45032c2413263f189e95d7630fbfeb) · [채팅 API](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/3b898f808f0c39b8606be0b60272b9ade39e198e) |
| 통합 검색 | 키워드 하나로 산출물·프로젝트·메모·회의록·작업 5개 도메인을 조회해 한 응답으로 반환 | [통합 검색 구현](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/aa6583e06c1723a5ab4f7518571d98a7e4a2ddf0) · [엔티티 변경 반영](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/29aa4cc924e191489dd28f0ae80ed385fa6cb7a9) |

## 구현에서 고려한 점

- **조회 조건은 Repository의 파생 쿼리로 넘겼습니다.** 프로젝트별 일정은 `findByProjectId`, 카테고리별 양식은 `findByCategory`, 검색은 `findByTitleContainingOrContentContainingOrSummaryContaining`처럼 메서드 이름으로 조건을 선언해 Service에 조회 로직이 쌓이지 않게 했습니다. ([일정 Repository](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/src/main/java/com/example/capstone25_2/ganttTask/GanttTaskRepository.java) · [회의록 Repository](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/src/main/java/com/example/capstone25_2/meeting/MeetingRepository.java))
- **없는 회의록은 예외로 구분했습니다.** 상세 조회에서 `findById` 결과가 없으면 `orElseThrow`로 예외를 던져, 빈 응답과 조회 실패를 섞지 않았습니다. ([회의록 Service](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/src/main/java/com/example/capstone25_2/meeting/MeetingService.java))
- **읽기 조회에 `@Transactional(readOnly = true)`를 붙여 쓰기와 분리했습니다.** ([산출물 Service](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/src/main/java/com/example/capstone25_2/deliverable/DeliverableService.java))
- **통합 검색은 도메인마다 다른 응답을 하나로 맞췄습니다.** 요약 문자열을 100자로 자를 때 null을 먼저 처리하고, 결과는 날짜 내림차순으로 정렬하되 날짜가 없는 작업은 뒤로 보냈습니다. ([통합 검색 Service](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/src/main/java/com/example/capstone25_2/search/SearchService.java))
- **채팅은 저장과 전송을 나눴습니다.** 메시지를 먼저 DB에 저장하고, 저장된 메시지를 그대로 `/topic/public` 구독자에게 전송해 화면과 저장 내용이 어긋나지 않게 했습니다. ([채팅 Controller](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/src/main/java/com/example/capstone25_2/chat/ChatController.java))

## 기술과 소스

- Java · Spring Boot · Spring Data JPA · MySQL · WebSocket(STOMP). [빌드 설정](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/build.gradle.kts)
- 팀 프로젝트에서 제가 구현한 기능과 변경 기록만 정리했습니다. 전체 소스는 [팀 원본 저장소](https://github.com/mk8048/Sanhak_CapstoneDesign)에 있습니다.
