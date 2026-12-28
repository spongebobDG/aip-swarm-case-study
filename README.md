# AIP Swarm Project — Contribution Case Study

ROS 2 Humble 기반 군집 순찰 로봇 팀 프로젝트에서 제가 담당한 **카메라 비전, 웹 관제, 서브 차량 구동**을 설명하는 공개 case study입니다.

> This repository documents my scoped contribution to a team-built ROS 2 swarm system. It does not present the complete team system as my individual work.

| 구분 | 내용 |
|---|---|
| 기간 | 2026.04–2026.06 |
| 구성 | 5인 팀 · K-Digital Training 최종 프로젝트 |
| 본인 담당 | 카메라·열화상 연동, 웹 관제·WebSocket, 서브차량 구동 흐름, 통신 계약·시연 자료 |
| 전체 워크스페이스 | [aip-swarm-portfolio](https://github.com/spongebobDG/aip-swarm-portfolio) |

## Why This Repository Exists

팀 전체 코드는 팀의 공개 동의를 받아 [aip-swarm-portfolio](https://github.com/spongebobDG/aip-swarm-portfolio)에 공개했습니다. 이 저장소는 그중 제가 맡은 부분과 팀이 만든 부분의 경계만 따로 설명합니다.

## Project Context

- ROS 2 Humble 기반 다중 차량 순찰 시스템
- Gazebo Ignition, Nav2, FastDDS Discovery Server, Foxglove/Web dashboard
- RGB·열화상 인식과 중앙 관제
- 실차와 시뮬레이션을 단계적으로 통합하는 팀 프로젝트

```text
Vehicle sensors / cameras
        │
        ├── ROS 2 perception topics ──> central monitoring
        ├── vehicle state / alerts ───> web dashboard
        └── drive commands ───────────> scout vehicle control path
```

## My Contribution

| 구분 | 담당 내용 | 관련 원본 모듈 |
|---|---|---|
| 본인 수행 | 웹 관제 서버·화면과 WebSocket 연결 | `aip_fleet_dashboard`, `FleetDashboard.tsx` |
| 본인 수행 | 카메라·인식 결과의 관제 연동 | `aip_fleet_perception`, `PerceptionAlert` 인터페이스 |
| 본인 수행 | 서브 차량 구동 연동 | scout firmware·구동 명령 경로 |
| 공동 수행 | 위 기능을 팀 ROS 2 graph와 통합·시험 | 팀 launch/config와 인터페이스 조율 |
| 팀 시스템 | Gazebo world, Nav2 전체 구성, `gz_ros2_control` 기반 제어 | 개인 성과로 주장하지 않음 |

자세한 경계는 [CONTRIBUTIONS.md](CONTRIBUTIONS.md)를 참고하십시오.

## Technical Decisions

### 1. 관제와 로봇 제어의 경계

웹 관제는 로봇의 상태와 경보를 표시하고 명령을 전달하지만, 실제 속도 제한과 안전 정지는 로봇 측 제어 경로가 책임지도록 분리했습니다. UI 연결 상태가 로봇 안전 상태를 대신하지 않도록 한 결정입니다.

### 2. 카메라 결과의 공통 메시지화

카메라·열화상 처리 결과를 중앙 관제가 소비할 수 있도록 detection 결과와 경보를 ROS 2 인터페이스로 분리했습니다. 관제 화면이 특정 detector 내부 구현에 직접 의존하지 않게 하는 목적입니다.

### 3. 서브 차량의 독립성

서브 차량은 자신의 namespace와 구동 인터페이스를 유지하고 중앙 시스템은 계약된 토픽을 통해 상태와 명령을 교환하도록 구성했습니다.

## Result

시뮬레이션에서는 3대의 상태와 위치를 함께 표시했습니다. 실차 최종 시연에서는 **3대 동시 구동에 실패**했고 메인 차량만 정상 동작했습니다.

차량을 한 대씩 시험할 때는 문제가 없었지만, 3대가 공유기 하나를 함께 쓰자 무선 통신이 밀려 제어 명령과 상태 전달까지 늦어졌습니다. 카메라 영상은 메인 차량 한 대만 보냈고, 서브 차량은 라이다·위치·상태 데이터를 주고받았습니다. 다시 만든다면 제어·상태를 영상·라이다와 나눠 먼저 보내고, 두 번째 차량을 붙이는 시점부터 통합 부하 시험을 하겠습니다.

## Evidence Policy

- 원본 저장소의 많은 커밋이 공용 `AIP Team` 저자로 기록되어 commit count를 개인 기여 증거로 사용하지 않습니다.
- 전체 코드는 aip-swarm-portfolio에 있으며, 이 저장소에는 설명 문서만 둡니다.
- 코드나 영상은 팀 합의 범위와 개인 기여 경계가 확인된 자료만 이후 추가합니다.

## Current Limitations

- 이 저장소는 실행 가능한 전체 swarm workspace가 아니라 contribution case study입니다.
- `gz_ros2_control` 설정과 관련 장애 해결은 팀 시스템 설명에 포함되지만 제 개인 구현으로 표시하지 않습니다.
- 정량 성능은 원본 실험 로그가 개인 담당 기능과 직접 연결되는 경우에만 추가할 예정입니다.

## Related Portfolio

- [ROS 2 Robot Systems Software Portfolio](https://github.com/spongebobDG/robotics-software-portfolio)
- [TurtleBot Fleet Ops](https://github.com/spongebobDG/turtlebot-fleet-ops)
