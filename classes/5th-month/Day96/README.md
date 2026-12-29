Date: 2026 Dec 21, Monday

## 오늘 배운 것
- 원자적 소유권 확정 = "이 작업은 이 로봇 거야" 를 한 번에, 한 명에게만 찍는 것. 확인하고 찍는 사이에 끼어들 틈이 없어서 성공이든 실패든 반쯤 된 상태가 없음
- 가중치는 공식이 정해 주는 게 아니라 "무엇을 얼마나 중요하게 볼지" 사람이 정함. 단위를 맞추는 가중치 (거리 d 를 시간으로: d ÷ v = d × 1/v → 가중치 1/v) 와 실험으로 조정하는 가중치 (λ) 가 있음
- λ 는 위험 항 b (배터리 부족 위험, 0 ~ 1) 에만 곱함: cᵢⱼ = 시간ᵢⱼ + λ × bᵢⱼ → 비용 행렬 C → Σ cᵢⱼ xᵢⱼ 가 가장 작은 배정. λ 는 makespan · 평균 대기 같은 지표를 정해 두고 바꿔 가며 비교해서 정함
- RMF 작업 배정은 경매: Task Dispatcher (경매사) 가 작업을 알리고 Fleet Adapter (운송 회사) 들이 입찰
- `itertools.permutations` 로 모든 배정 조합을 만들어 최적을 찾음. `best = (p, total)` 은 튜플 (`best[1]` = 총비용)
- 인계 시간 (handoff) = 일을 다른 로봇에게 넘길 때 추가로 드는 시간. 21강 비용 = 남은 시간 + 새 작업 시간 + (담당자를 바꾸는 후보만) 인계 시간. 이미 보낸 작업은 중간에 넘기지 않음
- `python3 lab.py 21` 의 `21` 은 `sys.argv` 로 들어가 `tests/cases/21.json` 을 읽고 `work/21.py` 의 `solve(queue, handoff)` 를 부름. 채점은 `starter/` 가 아니라 `work/` 파일만
- `env.bash` 는 실행하지 말고 `source` 로 읽어야 함 (실행하면 새 bash 에만 설정이 남고 사라짐)



<br>

## 오늘 한 것 

- 강의 자료: [21강 부하 분산과 재배정 (드라이브 PPT)](https://drive.google.com/file/d/1dRpChyAY4XAUHzFsq5QCnU2HsaigADK_/view) · [20강 Task Allocation (노션)](https://app.notion.com/p/20-Task-Allocation-1dc79696939582abaccc81872e9a6b51)
- [21강 재배정 실습 일지 (12/21)](reassignment_log.md)
- 20강 노션 복습 (원자적 소유권, 가중치 · λ · b, 경매 그림, `itertools` · 튜플 · `enumerate`)
- 21강 인계 시간 개념, `starter/21.py` 한 줄씩 읽기, `lab.py` 가 입력을 받는 흐름
- 원격 저장소 새 커밋 3 개 확인 (`git fetch`)
- 21강 코드 과제 (`work/21.py` `finish` 식) 와 Gazebo keep 회차
- 파이 IP 갱신 (refresh: `10.2.170.56` → `10.2.170.75`)
- 튜터님 과제: TurtleBot3 패키지 없이 ros2_ws 에 내 패키지 만들기 (뜻 확인), ChatGPT 와 pa06 조종 패키지를 만들어 주행해 봄 (`~/ros2_ws_test`)



<br>

## 문제점
- `finish` 식을 맞게 썼는데 `lab.py 21` 이 "수정 필요"
- README 명령을 그대로 붙여 넣으니 Gazebo 가 안 뜸
- `../19-open-rmf/env.bash` → `Permission denied`
- `bash gazebo.bash 64` → `No such file or directory`
- `check_nav2.py` → `81 map_server 응답 없음`
- 회차 LOG 경로 대신 `~/.ros/log/...` 를 복사함
- "TurtleBot3 지만 TurtleBot3 패키지를 쓰지 말라" 는 말이 어려움



<br>

## 해결 방법

- `starter/21.py` 를 고쳤던 것 → 식을 `work/21.py` 로 옮기고 `git restore starter/21.py`
- README 의 `~/waffle-mpx-lyrical` 은 이 노트북에 없음 → `~/waffle_mpx/src` 로 바꿔 읽기, 4팀 도메인 64
- `source ../19-open-rmf/env.bash` 로 다시
- `gazebo.bash` 는 20강 폴더에 있음 → `bash ../20-task-allocation/gazebo.bash 64`
- Nav2 가 없었던 것 (터미널 A 를 먼저 켜야 함) → A 를 켠 뒤 4 대 모두 `active`
- 수업 코드가 만드는 `LOG ... runs/<회차>` 경로를 다시 복사
- 로봇은 누가 `/cmd_vel` 을 보냈는지 모름 → bringup 은 그대로 쓰고 teleop 같은 응용만 내 패키지로 (튜터님께 확인할 것)



<br>

## 결과

- `lab.py 21` 손계산 검산: 인계 3 초 → B, 6 초 → A (동점이면 A 유지), 20 초 → A
- keep 회차 `runs/20261221-160018-153969-gazebo`: 4 / 4 완료, 첫 이벤트부터 마지막 완료까지 80.7 초



<br>

## 느낀 점

- 보충수업을 들으면서 이제는 파일 구조와 연계된 프로그램들을 하나씩 뜯어볼 줄 알게 되는 것 같다. 단지 너무 깊게 잘 못 파면 헤어나올 수 없듯이 파는 우물을 잘 잘골라야 하는데 뭔가 정돈된 lecture가 너무 듣고싶다. 



<br>

## 할 일

- 21강 student 회차 돌리고 keep 과 표로 비교
- `mission.py student --handoff 33` · `34` 에서 담당자가 왜 바뀌는지 계산
- 저장소 `git pull --ff-only` 후 다시 빌드 (OpenCR 시작 자세 수정 포함)
- ros2_ws 에 내 TurtleBot 패키지 만들기
