# Contribution Boundaries

## 본인 수행

### 카메라 비전

- RGB·열화상 등 카메라 입력을 차량/중앙 인식 경로와 연결
- 인식 결과와 경보를 관제에서 사용할 수 있는 메시지로 전달
- 관제 화면에서 인식 상태를 확인할 수 있도록 인터페이스 조율

### 웹 관제

- 로봇 상태와 경보를 표시하는 웹 UI·서버 기능
- 여러 차량을 구분하는 상태 표현과 관제 데이터 흐름
- ROS 2 데이터와 웹 계층 사이의 변환·전달 경로

### 서브 차량 구동

- 서브 차량 구동 명령 경로와 팀 ROS 2 graph 연동
- namespace와 상태/명령 인터페이스 조율
- 팀 통합 시험 과정의 구동 확인

## 공동 수행

- 담당 모듈을 팀 launch/config에 연결
- 메시지·토픽 이름과 데이터 계약 협의
- 통합 환경에서 카메라, 관제, 차량 동작 확인

공동 수행은 개인 단독 설계·구현으로 표현하지 않습니다.

## 팀 시스템이며 개인 성과로 주장하지 않는 영역

- Gazebo Ignition world와 전체 multi-vehicle simulation
- Nav2·SLAM·EKF의 전체 구성
- `gz_ros2_control` plugin과 controller manager 초기화 문제 해결
- 전체 fleet coordinator와 순찰 정책
- 다른 팀원이 담당한 차량 자체 소프트웨어

## 공개 및 저작권 원칙

- 팀원에게 GitHub 공개 동의를 받았습니다.
- 전체 팀 코드는 [aip-swarm-portfolio](https://github.com/spongebobDG/aip-swarm-portfolio)에 있고, 이 저장소는 기여 설명만 다룹니다.
- 이후 코드·사진·영상 추가 시 팀 크레딧과 원본 프로젝트 출처를 유지합니다.
- 공동 결과물을 개인 단독 결과로 표현하지 않습니다.
