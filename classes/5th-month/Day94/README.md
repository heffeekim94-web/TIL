Date: 2026 Dec 17, Thursday

## 오늘 배운 것
- Open-RMF = 여러 로봇의 업무 배분 · 교통정리 담당. dispatcher (누가 맡을지), traffic schedule (경로 겹침), mutex (통로 C 를 한 번에 한 대만)
- 계층별 역할: 작업 관리자 → 할당기 → 교통 조정기 → 로봇 어댑터 (fleet adapter) → 로컬 제어기. Nav2 는 "한 대가 어떻게 갈지", RMF 는 "누가 · 언제 · 누구 먼저"
- 19강 구조는 위 칸 (RMF + `fleet.py` + `task.py`) 은 그대로, 아래 구동부만 `mock_robot.py` ↔ `gazebo_robot.py` ↔ `nav2_robot.py` 로 바꿔 끼움. 세 드라이버 모두 `start` · `cancel` · `read` · `poll` 같은 약속을 지킴
- 자동 배정 = 입찰. 각 로봇의 예상 완료 시간 (거리 ÷ 속도 + 대기 + 작업 시간) 이 가장 작은 로봇이 맡음. 필수 조건 (적재 한도 · 그리퍼 · 구역) 을 못 지키면 비용 비교에서 빠짐 (xᵢⱼ = 0)
- 가장 싼 칸부터 고르는 탐욕법은 전체 합계가 커질 수 있음 (예: 102 분 vs 7 분). 작은 문제는 순열로 다 비교, 크면 `linear_sum_assignment`
- 시간과 위험도를 한 점수로 합칠 때 가중치 λ 에 따라 선택이 바뀜 (예제에서 λ = 1 이 경계)
- `queued` 는 접수일 뿐, 완료는 `completed`. 상태는 queued → standby → underway → completed
- 위치 보고가 끊겨도 작업 소유권은 그대로 둠. 마지막 위치에서 "최대 속력 × 지난 시간" 만큼 어디든 있을 수 있음
- mock 은 물리가 없어서 빠르고 같은 조건이면 결과가 같음 (재현성) → 대수 비교 · 튜닝은 mock 으로
- RTF (Real-Time Factor) = 시뮬 시간 ÷ 실제 시간. 계산이 밀리면 100 % 아래로 내려감
- ROS 도메인은 "방 번호". 같은 노트북이라도 터미널마다 `ROS_DOMAIN_ID` 가 다르면 서로 못 봄
- `source` 는 그 터미널에만 적용됨. 새 터미널마다 자동으로 하려면 `.bashrc` 에 넣어야 함 (이미 열린 터미널은 `source ~/.bashrc`)
- ROS · Gazebo 는 한글 경로를 못 읽는 경우가 있음 (메시 경로가 `%EB%B0%94…` 로 바뀌어 월드를 못 띄움)



<br>

## 오늘 한 것 

- 강의 자료: [19강 다중 로봇 시스템의 역할 (드라이브 PPT)](https://drive.google.com/file/d/1XOLVnGvjD05JFCeEbmeOhgNqSVu4o_6B/view) · [19강 강의 원문 (노션)](https://app.notion.com/p/teamsparta/19-4122dc3ef5148139a6ffcfc885d850ff) · [20강 Task Allocation과 비용 함수 (드라이브 PPT)](https://docs.google.com/presentation/d/10uEG0LS287Q7pFimazBi3K-YAhIUl-ivKaFWg1YpWAE/edit) · [19강 실습 코드 (GitHub)](https://github.com/SpartaPA/waffle-mpx-lyrical/tree/feature/lesson19-open-rmf/lessons/19-open-rmf)
- [Open-RMF 다중 로봇 실습 일지 (12/17)](rmf_log.md)
- pa06 디스크 정리 (3.2 GB → 6 GB 남음), 19강 브랜치 clone · bringup 까지 6 개 패키지 빌드
- 노트북 (관제 PC) 을 19강 브랜치로 바꾸고 빌드, `check_setup.bash` pi · mock · nav2 · full 통과
- 4팀 도메인표 적용 (RMF 32, waffle1 ~ 4 = 63 ~ 66), pa06 = waffle4 (도메인 66)
- pa06 bringup → 노트북에서 `/scan` · `/odom` 수신, 컨트롤러 5 개 active
- 모의 실습: mock 2 대 교차, Gazebo 2 대 · 4 대 교차, 1 대 지정 주행 · 복귀 · 취소, 4 대 자동 배정 (`workload`), mock 1 대 `workload`
- 수업 지도 `arena_1216_final` 받아 둠 (`~/maps/arena_1216_final/`)
- 배운 내용 복습 문답 (dispatcher, 도메인, queued, mock 쓰는 이유)



<br>

## 문제점
- pa06 SD 카드가 3.2 GB 만 남음, 가이드대로 `rosdep install` 하면 Nav2 때문에 2.5 GB 가 더 필요
- 수업 코드는 waffle4 = 도메인 54 인데 우리 팀은 66 → bringup 이 도메인 검사에서 멈출 상황
- pa06 `.bashrc` 에 예전 `ROS_DOMAIN_ID=63` 과 `LOCALHOST` 설정이 남아 있음
- 첫 bringup 에서 `arm_controller` 가 꺼짐 (joint2 = −2.05, 수업 한계 −1.79 밖)
- 저장소를 `바탕화면` 아래로 옮기자 Gazebo 창이 떴다가 바로 닫힘
- `task.py workload` 가 "Check ROS_DOMAIN_ID" 로 멈춤 (터미널 A 는 19, B 는 63)
- Claude 가 실습을 대신 다 돌려서 직접 해 볼 기회가 없었음



<br>

## 해결 방법

- apt 캐시 · 저널 · ROS 로그 · 안 쓰는 VS Code 서버 정리, Pi 에는 Nav2 를 빼고 bringup 에 필요한 패키지만 빌드
- `waffle_identity.py` 를 팀 표 공식으로 바꿈 (`TEAM = 4`, 도메인 = 50 + 4 × (TEAM − 1) + 번호, RMF = 28 + TEAM), 노트북 · pa06 둘 다
- pa06 `.bashrc` 백업 후 `source ~/waffle_mpx/src/tools/waffle_env.bash waffle4` 로 바꾸고 `LOCALHOST` 줄은 주석
- 팔을 수업 한계 안으로 펴고 다시 bringup → 5 개 컨트롤러 active
- 저장소 본체는 `~/waffle_mpx/src` (영어 경로), `~/바탕화면/git/waffle-mpx-lyrical` 은 그쪽을 가리키는 링크로
- 터미널 B 에서 `export ROS_DOMAIN_ID=19 ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST` 후 `ros2 topic echo /fleet_states --once` 로 연결 확인
- 오후부터는 명령만 받아서 직접 실행



<br>

## 결과

- Gazebo 4 대 교차: 4 / 4 완료, 132.0 초, 대기 2.1 → 34.4 → 62.2 → 90.0 초 (통로 C 가 병목)
- Gazebo 4 대 자동 배정 (`workload`, 직접 실행): 4 / 4 완료, 67.3 초, 3.57 건/분
- mock 1 대 `workload` (직접 실행): 4 / 4 완료, 122.8 초
- 취소: 통로 안에서 취소 → 약 0.27 m 더 가서 멈춤, 로봇은 통로 안인데 통로 C 잠금은 풀림



<br>

## 느낀 점

- 감기에 걸리고.. 드디어 돌아와서 다시 수업을 듣는데.. 반은 이미 실습을 많이 마친 상태다. 나만 뒤처져서 겨우겨우 따라 오는데..뭘 해야 하는건지 좀 막막하긴 하다. 




<br>

## 할 일

- 대수 효과 비교 나머지 (mock 2 · 3 · 4 대 `workload`) 직접 돌리고 `report.py` 로 비교
- 6 절 튜닝 (속도 바꾸기), 7 절 보고 지연 (`--drop-once`)
- 20강 실습: 비용표 손계산 · 순열 코드, `python3 lab.py 20` (`work/20.py` TODO)
- 8 절 실물: `arena_1216_final` 지도로 Nav2 위치 잡기 → 단독 주행 → `fleet.py --mode nav2 --names waffle4`
- 노트북 `.bashrc` 의 예전 `ROS_DOMAIN_ID=63` · `ROS_STATIC_PEERS` 정리
