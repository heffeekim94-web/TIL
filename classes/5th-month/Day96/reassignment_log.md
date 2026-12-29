date: 2026.12.21

# Turtle Ninja 21강 재배정 실습 일지 (12/21)

> 작성: 김혜민 · 2026-12-21 (월)
> 강의 자료: [21강 부하 분산과 재배정 (드라이브 PPT)](https://drive.google.com/file/d/1dRpChyAY4XAUHzFsq5QCnU2HsaigADK_/view) · [20강 Task Allocation (노션)](https://app.notion.com/p/20-Task-Allocation-1dc79696939582abaccc81872e9a6b51)

오늘은 **20강 비용 함수를 다시 짚고, 21강 "J17 을 누구에게 줄까" 실습을 keep 회차까지 돌린 날**이에요.

- 20강 노션 복습: 원자적 소유권, 가중치 · λ · b, 경매
- 21강 인계 시간 개념과 `solve()` 식
- `starter/` 를 고쳐서 채점이 안 되던 것 → `work/` 로
- README 경로 · `source` · 폴더 위치 · 도메인 64 를 하나씩 맞춰 Gazebo keep 회차 4 / 4
- 튜터님 ros2 패키지 과제 뜻 확인

<br>

## 1. 20강 복습

- 비용 함수 `c = 이동 예상 시간 + 작업 시간 + 대기 예상 시간`: 전부 초라서 가중치 1
- 거리 d (m) 는 속도로 나눠 시간으로: d ÷ v = d × (1/v) → 거리 앞에 곱하는 가중치 1/v
- 위험 항 b = 배터리 부족 위험 (0 ~ 1). 초 단위 시간과 그대로 더하면 시간이 지배하므로 λ 를 곱함
  ```
  ① 로봇 × 작업 칸마다  cᵢⱼ = 시간ᵢⱼ + λ × bᵢⱼ
  ② 칸을 모아 비용 행렬 C
  ③ Σ cᵢⱼ xᵢⱼ 가 가장 작은 배정  ← λ 는 직접 안 보고 행렬만 받음
  ```
- λ 조정: 좋다의 기준 (makespan, 평균 대기, 충전 복귀 횟수) 을 먼저 정하고 λ 를 바꿔 여러 번 돌려 비교
- 경매 그림 ("Going once, going twice, sold!"): GUI (의뢰인) → Task Dispatcher (경매사) → Fleet Adapter (운송 회사) 입찰 → 낙찰
- 순열로 최적 할당: `from itertools import permutations`, `(1, 2, 0)` = 로봇0 → 작업1 …
- `best = (p, total)` 은 튜플 (딕셔너리가 아님), `enumerate` 는 번호와 값을 같이 꺼냄

## 2. 21강 문제

| 로봇 | 처음 맡은 주문 | 남은 시간 |
|---|---|---:|
| A waffle1 | **J17** → G1 | 6 초 |
| B waffle2 | J19 → G3 | 9 초 |
| C waffle3 | J18 → G2 | 0 초 |
| D waffle4 | J20 → G4 | 0 초 |

- 놀고 있는 로봇에게 J17 을 넘기면 더 빨리 끝날까? 넘기면 인계 시간 (기본 3 초) 이 듦
- J17 을 다른 로봇이 가져가면 그 로봇의 원래 주문은 A 가 받음. 보내기 **전에** 결정
- keep (A 유지) · student (내 함수가 고른 담당자) 두 회차를 Gazebo 에서 비교

## 3. 코드 과제 `lab.py 21`

- `python3 lab.py 21` → `sys.argv` 의 `21` 로 `tests/cases/21.json` 을 읽고 `work/21.py` 의 `solve(queue, handoff)` 를 부름. 번호는 `python3 lab.py` (목록) · `README.md` · `guides/21.md` 에 나옴
- 고친 식: `remaining + job + (0 if robot == "A" else handoff)`, 동점이면 A 유지 다음 이름순
- "수정 필요" 원인: `starter/21.py` 를 고침. `lab.py` 는 처음 한 번만 starter → work 로 복사하고 그 뒤로는 `work/21.py` 만 채점
- 손 검산

| 시험 | A | B | C | D | 고른 로봇 |
|---|---:|---:|---:|---:|---|
| 인계 3 초 | 19 | 16 | 21 | 29 | B |
| 인계 6 초 | 19 | 19 | 24 | 32 | A (동점) |
| 인계 20 초 | 19 | 33 | 38 | 46 | A |

- `mission.py keep` (계획만): J17 은 waffle1, 마지막 예상 완료 53.5 초

## 4. Gazebo keep 회차까지

| 증상 | 원인 | 고침 |
|---|---|---|
| Gazebo 가 안 뜸, LOG 없음 | README 의 `~/waffle-mpx-lyrical` 이 이 노트북에 없음 | `~/waffle_mpx/src/lessons/21-reassignment` |
| `env.bash: Permission denied` | `source` 빠짐 → 파일을 실행하려 함 | `source ../19-open-rmf/env.bash && unset ROS_LOCALHOST_ONLY WAFFLE_NAME FASTDDS_DEFAULT_PROFILES_FILE ROS_STATIC_PEERS` |
| `gazebo.bash: No such file` | 20강 폴더에 있음 | `bash ../20-task-allocation/gazebo.bash 64` |
| `81 map_server 응답 없음` | 터미널 A (Gazebo · Nav2) 가 안 켜져 있었음 | A 를 먼저 켜고 다시 → 81 ~ 84 모두 `active` |
| 첫 LOG 경로가 틀림 | `~/.ros/log/...` (ROS 일반 로그) 를 복사 | `LOG ... 19-open-rmf/runs/<회차>` (실험 기록 폴더) |

- B 환경: `export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST RMW_IMPLEMENTATION=rmw_fastrtps_cpp ROS_DOMAIN_ID=64`
- keep 회차 `runs/20261221-160018-153969-gazebo`: 4 / 4 완료, 80.7 초 (`$FIRST` 로 메모)
- 16:38 에 만든 `20261221-163850` 은 아무것도 안 보낸 빈 회차

## 5. 그 밖에

- 원격 저장소에 12/18 10:01 에 올라온 커밋 3 개 (노트북은 아직 안 받음): `6d6556b` 토픽 제어기를 ros2_control 관리 방식으로, `33eb1be` OpenCR 시작 시 실제 자세로 명령 초기화, `13da422` Cartographer 소스 설치 안내. 우리 수정 파일과 겹치지 않음
- 파이 IP 갱신 `10.2.170.56` → `10.2.170.75` (`~/.ssh/config` 백업 `config.bak-20261221`)
- 튜터님 과제 "TurtleBot3 를 쓰되 TurtleBot3 패키지는 쓰지 말고 ros2_ws 에 내 패키지": bringup 은 두고 `/cmd_vel` 을 보내는 응용을 직접 만드는 뜻일 가능성이 큼

## 다음 할 일

- [ ] student 회차 → keep 과 비교표
- [ ] `--handoff 33` / `34` 에서 담당자가 바뀌는 이유 계산
- [ ] `git pull --ff-only` 후 다시 빌드
- [ ] 내 TurtleBot 패키지 만들기
