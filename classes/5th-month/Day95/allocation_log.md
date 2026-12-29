date: 2026.12.18

# Turtle Ninja 20강 작업 배정 실습 일지 (12/18)

> 작성: 김혜민 · 2026-12-18 (금)
> 강의 자료: [20강 Task Allocation과 비용 함수 (드라이브 PPT)](https://docs.google.com/presentation/d/10uEG0LS287Q7pFimazBi3K-YAhIUl-ivKaFWg1YpWAE/edit) · [20강 실습 README (GitHub)](https://github.com/SpartaPA/waffle-mpx-lyrical/blob/feature/lesson19-open-rmf/lessons/20-task-allocation/README.md)

오늘은 **20강 경기장 Gazebo 에서 로봇 4 대에 일을 직접 보내 보고, 막히고 · 꽉 막히는 걸 겪으면서 원인을 찾은 날**이에요.

- 강사님 force push 뒤 노트북 저장소를 맞추고 충돌을 직접 해결
- 자동 배정에서 waffle3 이 일을 한 건도 못 받음 (입찰에서 밀림)
- `fleet.py` 가 `Registering…` 에서 멈춤 → 다시 켜서 `READY`
- 주차한 waffle1 때문에 줄줄이 막히고, 4 대 교착 상태까지
- 비용 함수 과제 시작, Isaac Sim 으로 4 대 직접 구동하는 뼈대 만들기

<br>

## 1. 저장소 맞추기

- `git pull --ff-only` 거부: 노트북에 있던 28 개 커밋은 모두 강사님 커밋, GitHub 에는 새로 정리한 31 개
- 백업 → `git stash` → `reset --hard origin/feature/lesson19-open-rmf` → `stash pop`
- `waffle_identity.py` 한 파일만 충돌. GitHub 쪽 (도메인 51 ~ 54, RMF 29) 대신 우리 4팀 값을 남김
  ```python
  TEAM = 4
  DOMAINS = {f'waffle{i}': 50 + 4 * (TEAM - 1) + i for i in range(1, 5)}
  RMF_DOMAIN = 28 + TEAM
  ```
- 결과: GitHub 와 같은 위치, 팔 한계 수정 4 개 파일도 그대로

## 2. 20강 구조

| 터미널 | 도메인 | 역할 |
|---|---|---|
| A | (자동) | `bash gazebo.bash` 로 Gazebo · Nav2 4 세트 · RMF 띄우기, 계속 켜 둠 |
| B | 19 | 작업 보내기 (`task.py`), 기록 보기 |
| C | 81 ~ 84 | 로봇 한 대씩 엿보기 |

- `fleet.py` 는 도메인 19 에서 RMF 와 이야기하고, 로봇 방 (81 ~ 84) 마다 `waffleN_rmf_bridge` 노드를 만들어 각 Nav2 에 명령
- `check_nav2.py`: 81 ~ 84 모두 Nav2 가 `active` 이고 `/navigate_to_pose` 서버가 한 개씩인지 확인. 한 대라도 안 되면 작업을 보내지 않음
- 지정 배정과 자동 배정 사이에는 시뮬을 껐다 켬: 1회차가 끝나면 로봇이 G1 ~ G4 에 있어서 출발선이 달라짐

## 3. 자동 배정에서 waffle3 이 안 움직임

- 지정 배정 때는 waffle3 이 잘 달림 (Nav2 결과 코드 4)
- 자동 배정 때는 처음부터 끝까지 `IDLE`
  ```
  waffle1 → 2 건 (하나 끝내고 바로 다음)
  waffle2 → 1 건
  waffle4 → 1 건
  waffle3 → 0 건
  ```
- Nav2 고장이 아니라 입찰에서 한 건도 못 땀. 자동 배정은 빨리 끝나는 쪽에 몰아줌

## 4. 작업을 보내도 아무도 안 움직임

- 증거
  1. `states.csv` 1 줄 (기록 0) → `fleet.py` 가 일을 시작 못 함
  2. 터미널 A 로그가 `Registering…` 에서 멈춤 → Nav2 점검은 통과, fleet 등록 중 멈춤
  3. 노드 목록에 본부 노드 5 개는 보이는데 `waffle_fleet_adapter` 가 없음
- 가설: ① 시작할 때 한 번 꼬임 ② autobot 통신 설정 (`FASTDDS_DEFAULT_PROFILES_FILE`)
- 시험: 그대로 다시 켜니 `READY` → ①. 다만 ② 는 노드가 보였다 안 보였다 해서 아직 용의자
- 확인 명령: `pgrep -af "demo.py|fleet.py|bt_navigator"`, `ros2 node list --no-daemon`

## 5. 막힘과 교착 상태

- waffle2 막힘: 목적지 goal1 에 waffle1 이 일을 끝내고 그대로 서 있음 → waffle2 가 아래 통로 출구에서 70 초 넘게 `WAIT` → 그 뒤 waffle4 · waffle3 도 줄줄이 대기
  - 끝난 로봇은 비키지 않음 (`fleet.yaml` `finishing_request` = `"nothing"`)
  - 해결: `python3 task.py patrol home1 --robot waffle1` 로 자리 비우기
- 4 대 교착 상태: 4 대 모두 `WAIT`

| 로봇 | 위치 | 기다리는 것 |
|---|---|---|
| waffle1 | goal1 | 나가는 길 (waffle2 가 막음) |
| waffle2 | 아래 통로 출구 | goal1 자리 (waffle1) |
| waffle4 | 아래 통로 입구 | 통로 D 통행권 (waffle3) |
| waffle3 | 동쪽 | 통행권은 있는데 통로 안에 waffle4 · waffle2 |

- 새 골은 앞 작업 뒤에 줄을 서서 아무리 보내도 안 움직임
- RMF 통로 규칙 (mutex) 은 정면 충돌은 막지만, 사람이 이미 꽉 찬 자리로 보내는 건 못 막음
- 해결: 시뮬을 다시 켜고 서로 다른 목적지로

## 6. 기록 보기

- 회차마다 `lessons/19-open-rmf/runs/<날짜-시각-번호-모드>/` 에 `tasks.csv` · `states.csv` · `nav2.csv` · `graph.yaml` · `session.json`
- 두 회차 동시 재생: `python3 view.py --replay runs/<회차> --speed 3 &` 를 두 번
- `report.py` 결과 (다시 돌려 확인)

| 회차 | 완료 | WAIT (s) | GAP (s) |
|---|---|---|---|
| `20261218-100138` | 28 / 28 | 22.9 ~ 52.8 | 0 |
| `20261218-112727` (교착) | 1 / 5 | 274.6 ~ 505.0 | 0 |
| `20261218-114137` | 8 / 8 | 7.2 ~ 16.6 | 0 |

- WAIT = 일은 있는데 서 있음 (교통), GAP = 위치 보고가 1 초 넘게 끊김 (통신). 19강 `--drop-once` 로 GAP 을 일부러 만들 수 있음

## 7. 비용 함수 과제 (`lab.py 20`)

- 시작 코드는 이동 시간만 비교해서 waffle1 (12 초) 을 고름. 하지만 waffle1 은 20 초를 기다려야 해서 실제로는 가장 늦음
- 손계산 예 (과자 상자 0.679 kg, 한도 모두 1 kg)

| 로봇 | 이동 | 대기 | 합 |
|---|---:|---:|---:|
| waffle1 | 12 | 20 | 32 |
| waffle2 | 19 | 3 | 22 |
| waffle3 | 16 | 4 | 20 |

- 고칠 것: 한도보다 무거우면 후보에서 빼기, 비용에 대기 시간 넣기 (동점 이름순 · 보류는 이미 있음)

## 8. Isaac Sim 으로 해 보기

- 우리가 쓴 `fleet.py` 가 곧 fleet 어댑터. 드라이버만 갈아 끼우면 다른 시뮬도 붙일 수 있음
- 13강 `scene.py` 는 Isaac Python 이 노트북의 Lyrical `rclpy` 를 직접 불러서 통신 → jazzy · Lyrical 문제가 없음
- 4 대가 빠듯한 건 로봇 수가 아니라 센서 (카메라 · 라이다). A안 (직접 구동) 은 위치만 읽고 바퀴만 돌려서 센서가 필요 없음
- 뼈대 `~/waffle_mpx/isaac_rmf/`: `arena_scene.py` (경기장 벽 19 개 + 와플 4 대 + `/waffleN/pose` · `/waffleN/cmd_vel`), `check_blanks.py` (채점기), `blanks.py` (내가 채울 빈칸)
  - 빈칸 1 `wall_box`: 벽 직사각형 → 상자 가운데 · 크기
  - 빈칸 2 `yaw_quat`: 각도 → 쿼터니언
  - 빈칸 3 `wheels`: `cmd_vel` → 왼쪽 · 오른쪽 바퀴 각속도
- 빈칸 1 부터 같이 시작, 아직 다 못 채움

## 다음 할 일

- [ ] `work/20.py` 한도 검사 · 대기 반영 → `python3 lab.py 20` 통과
- [ ] Isaac 빈칸 3 개 → `check_blanks.py` 5 / 5 → Isaac 에서 4 대
- [ ] 지정 배정 vs 자동 배정을 같은 출발선에서 비교 (회차마다 껐다 켜기)
- [ ] autobot 통신 설정이 RMF 노드 보이기에 영향 주는지 확인
