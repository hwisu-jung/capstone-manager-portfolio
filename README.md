# 캡스톤 매니저 | 팀 프로젝트 관리 웹 서비스

팀 일정과 회의록, 산출물을 한곳에서 관리하는 팀 프로젝트입니다. 저는 Java와 Spring Boot로 일정 및 회의록의 등록·조회 API를 맡았습니다.

**정휘수 · 백엔드 기능 개발 · 2025년 10~11월(기여 기록 기준)**  
[팀 원본 저장소](https://github.com/mk8048/Sanhak_CapstoneDesign) · [프로필로 돌아가기](https://github.com/hwisu-jung)

## 제 역할과 변경 기록

| 담당 | 구현 내용 | 확인 |
| --- | --- | --- |
| 일정 등록·조회 | 간트 차트에 표시할 작업을 등록하고 프로젝트의 작업 목록을 조회 | [등록 API](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/f8e274e363e290a39d0cb7881e638ebbecce09d5) · [목록 조회 API](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/e378723b27d2209e9d4a5148fdf1a818fb534c0d) |
| 남은 일정 표시 | 일정 조회 결과에 마감일까지 남은 일수를 포함 | [D-day 계산 변경](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/e074c066a947c4e45728cca8e6fe6545c108c47a) |
| 회의록 등록·조회 | 회의록 등록, 전체 목록 조회, 개별 회의록 상세 조회 | [회의록 API](https://github.com/mk8048/Sanhak_CapstoneDesign/commit/27873499210cfcd9d99ef49f099a2bcccfd08cda) |

## 시스템 아키텍처

팀 원본 `dev` 브랜치에서 **제가 담당한 일정·회의록 기능의 요청 흐름**을 정리했습니다.

```mermaid
flowchart TD
    WEB["브라우저 · Thymeleaf 화면에서 API 호출"]
    GANTT["일정 Controller · 등록과 프로젝트별 조회"]
    MEETING["회의록 Controller · 등록과 목록·상세 조회"]
    GANTT_SVC["일정 Service · 마감일까지 남은 일수 계산"]
    MEETING_SVC["회의록 Service · 등록과 조회 처리"]
    JPA["Spring Data JPA · 일정·회의록 Repository"]
    DB[("MySQL")]

    WEB -->|"/api/gantt"| GANTT
    WEB -->|"/api/meetings"| MEETING
    GANTT --> GANTT_SVC
    MEETING --> MEETING_SVC
    GANTT_SVC --> JPA
    MEETING_SVC --> JPA
    JPA --> DB
```

**코드 확인:** [일정 API](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/src/main/java/com/example/capstone25_2/ganttTask/GanttTaskController.java) · [D-day 계산](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/src/main/java/com/example/capstone25_2/ganttTask/GanttTaskService.java) · [회의록 API](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/src/main/java/com/example/capstone25_2/meeting/MeetingController.java) · [JPA·MySQL 구성](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/build.gradle.kts)

## 기술과 확인 범위

- 팀 프로젝트 기술: Java, Spring Boot, Spring Data JPA, MySQL. [빌드 설정 확인](https://github.com/mk8048/Sanhak_CapstoneDesign/blob/dev/build.gradle.kts)
- 위 링크는 제가 작업한 변경 기록입니다. 서비스 전체를 혼자 구현한 것은 아닙니다.
- 이 저장소는 개인 기여를 모아 볼 수 있는 포트폴리오입니다. 팀 원본 코드와 변경 이력은 원본 저장소에 있으며, 여기에는 원본의 설정 파일이나 커밋 이력을 복제하지 않았습니다.
