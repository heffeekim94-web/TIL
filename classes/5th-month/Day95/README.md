Date: 2026 Dec 18, Friday

## 오늘 배운 것
- 20강 = "일을 누구에게 맡겨야 가장 좋은가, 그걸 숫자로 증명할 수 있나". 19강이 RMF 구조였다면 20강은 RMF 결정의 평가
- 20강 Gazebo 는 로봇마다 Nav2 가 따로 돎 (도메인 81 ~ 84), RMF 는 19. `fleet.py` 가 로봇 방마다 `waffleN_rmf_bridge` 노드를 하나씩 꽂아 각 Nav2 와 이야기함
- 자동 배정은 공평하게 나누지 않고 빨리 끝나는 쪽에 몰아줌 → 일을 한 건도 못 받는 로봇이 생길 수 있음
- 일 끝난 로봇도 자리를 차지함 (`finishing_request: nothing`). 이미 차 있는 자리로 보내면 줄줄이 막히고, 서로 기다리는 고리가 생기면 교착 상태 (deadlock)
- 새 골은 바로 실행되지 않고 앞 작업 뒤에 줄을 섬. 앞 작업이 막히면 뒤도 못 감
- `report.py` WAIT = 일은 있는데 서 있음 (교통 문제), GAP = 위치 보고가 1 초 넘게 끊김 (통신 문제). GAP 동안 새 입찰에서 빠지지만 하던 일은 안 뺏김
- 같은 "속도" 라도 `fleet.yaml` (RMF 예상 → 배정) 과 `nav2.yaml` (실제 주행) 은 다른 층
- 비용 = 이동 + 대기. 한도를 못 지키는 로봇은 후보에서 빼고, 동점이면 이름순, 아무도 없으면 보류
- 디버깅 순서: 증상 → 증거 (기록 · 로그 · 노드 목록) → 가설 → 시험
- 차동 구동 바퀴: (앞 속도, 회전 속도) → 왼쪽 · 오른쪽 바퀴 각속도 (바퀴 반지름 0.033 m, 간격 0.288 m)



<br>

## 오늘 한 것 

- 강의 자료: [20강 Task Allocation과 비용 함수 (드라이브 PPT)](https://docs.google.com/presentation/d/10uEG0LS287Q7pFimazBi3K-YAhIUl-ivKaFWg1YpWAE/edit) · [20강 실습 README (GitHub)](https://github.com/SpartaPA/waffle-mpx-lyrical/blob/feature/lesson19-open-rmf/lessons/20-task-allocation/README.md)
- [20강 작업 배정 실습 일지 (12/18)](allocation_log.md)
- 강사님 force push 뒤 노트북 저장소 맞추기 (stash → reset → stash pop, `waffle_identity.py` 충돌 직접 해결)
- 20강 경기장 Gazebo 4 대 + Nav2 4 세트: 지정 배정 · 자동 배정, 한 대씩 보내기
- `fleet.py` 가 `Registering…` 에서 멈춘 것, waffle2 막힘, 4 대 교착 상태 직접 겪고 원인 찾기
- `view.py` 로 두 회차 동시 재생, `report.py` 로 WAIT · GAP 보기
- 비용 함수 과제 (`lab.py 20`) 손계산 시작
- Isaac Sim 으로 경기장 + 와플 4 대 직접 구동하는 뼈대 (`~/waffle_mpx/isaac_rmf/`), 빈칸 3 개 중 1 번 시작
- 19 · 20강 복습 문답 (fleet adapter 역할, dispatcher · traffic schedule · mutex)



<br>

## 문제점
- `git pull --ff-only` 가 거부됨 (강사님이 기록을 다시 써서 올림)
- 지정 배정 버튼만으로는 "내가 고른 로봇" 을 못 정하는 줄 알았음
- 자동 배정 때 보라색 waffle3 이 안 움직임
- 작업을 보내도 아무 로봇도 안 움직이고 `task.py` 가 도메인 확인하라고 함
- waffle2 가 멈추더니 4 대가 모두 꼼짝 안 함, 새 골을 줘도 안 움직임
- 설명만 들으니 잘 안 잡힘 ("너무 교과적인 설명")
- CVAT 컨테이너가 5 일째 켜져 있었음



<br>

## 해결 방법

- 백업 후 stash → `reset --hard origin/...` → stash pop, 충돌난 `waffle_identity.py` 는 4팀 값 (`TEAM = 4`) 을 남김
- waffle3: Nav2 고장이 아니라 입찰에서 한 건도 못 땀 (waffle1 이 2 건 연달아)
- `fleet.py` 멈춤: `/fleet_states` 없음, 노드 목록에 `waffle_fleet_adapter` 없음 → 그대로 다시 켜서 `READY` (시작할 때 한 번 꼬인 것)
- waffle2: goal1 에 waffle1 이 주차해 있어서 대기 → waffle1 을 home1 으로 빼기. 교착 상태는 시뮬을 다시 켜고 서로 다른 목적지로
- 지금 막힌 문제를 같이 풀면서 로그 줄을 단계에 맞춰 읽는 방식으로 바꿈
- CVAT 끄는 명령 받음 (지금은 꺼져 있음)



<br>

## 결과

- `100138` 회차: 28 / 28 완료, WAIT 22.9 ~ 52.8 초, GAP 0
- `112727` 회차 (교착 상태): 1 / 5 완료, WAIT 274.6 ~ 505.0 초
- `114137` 회차: 8 / 8 완료, WAIT 7.2 ~ 16.6 초, GAP 0
- Isaac 뼈대: 지도에서 벽 19 개 · 출발점 4 개 읽기까지 확인, 빈칸은 아직 다 못 채움



<br>

## 느낀 점

- 이번 회차는 진짜 열심히 공부했는데 그래도 아직 쪽지시험같은건 질문이 예상치 못한 질문들이 많은게 당혹스럽다. 도대체 어떻게 공부해야 공부했다 할 수 있을까?



<br>

## 할 일

- `lab.py 20` 비용 함수 (`work/20.py` 한도 검사 · 대기 반영) 마무리
- Isaac 빈칸 3 개 (`wall_box` · `yaw_quat` · `wheels`) 채우고 `check_blanks.py` 5 / 5 → Isaac 에서 4 대 띄우기
- 지정 배정 vs 자동 배정을 같은 출발선에서 다시 비교 (회차마다 껐다 켜기, LOG 폴더 메모)
- `.bashrc` 의 autobot 통신 설정 (`FASTDDS_DEFAULT_PROFILES_FILE`) 정리할지 보기
