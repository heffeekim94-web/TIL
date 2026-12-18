date: 2026.12.17

# Turtle Ninja Open-RMF 다중 로봇 실습 일지 (12/17)

> 작성: 김혜민 · 2026-12-17 (목)
> 강의 자료: [19강 다중 로봇 시스템의 역할 (드라이브 PPT)](https://drive.google.com/file/d/1XOLVnGvjD05JFCeEbmeOhgNqSVu4o_6B/view) · [19강 강의 원문 (노션)](https://app.notion.com/p/teamsparta/19-4122dc3ef5148139a6ffcfc885d850ff) · [20강 Task Allocation과 비용 함수 (드라이브 PPT)](https://docs.google.com/presentation/d/10uEG0LS287Q7pFimazBi3K-YAhIUl-ivKaFWg1YpWAE/edit) · [19강 실습 코드 (GitHub)](https://github.com/SpartaPA/waffle-mpx-lyrical/tree/feature/lesson19-open-rmf/lessons/19-open-rmf)

오늘은 **19강 Open-RMF 실습 환경을 pa06 · 노트북에 갖추고, 모의 · Gazebo 로 다중 로봇 관제를 처음 돌려 본 날**이에요.

- pa06 디스크 정리 (3.2 GB → 6 GB), 19강 브랜치 clone · bringup 빌드, 노트북 빌드 · 점검 통과
- 4팀 도메인표 적용: RMF 32, waffle1 ~ 4 = 63 ~ 66 (pa06 = waffle4, 66)
- pa06 bringup → 노트북에서 센서 · 컨트롤러 확인
- mock · Gazebo 로 교차 주행 (2 대 · 4 대), 1 대 지정 주행 · 복귀 · 취소, 자동 배정
- 오후에는 명령만 받아 직접 실행 (Gazebo 4 대 자동 배정, mock 1 대 `workload`)

<br>

## 1. pa06 준비

- 남은 공간 3.2 GB (SD 15 GB) → apt 캐시 · 저널 · `~/.ros/log` (157 MB) · 안 쓰는 VS Code 서버 3 개 정리 → 약 6 GB
- VS Code 서버가 쌓인 이유: VS Code 의 Agent Host 가 새 버전 서버를 받고 옛것을 안 지움 → `~/.local/bin/prune-vscode-servers` + crontab (부팅 2 분 뒤, 매일 4 시) 로 자동 정리
- `~/waffle_mpx/src` 에 19강 브랜치 clone (344 MB)
- 가이드대로 `rosdep install` 하면 패키지 542 개 · 설치 후 2.5 GB (대부분 `nav2_bringup`). Nav2 는 관제 PC 에서 돌리므로 Pi 에는 bringup 과 의존 패키지 6 개만 빌드 (2 분 55 초)
- `check_setup.bash pi` 통과
- 처음 점검이 실패한 이유: `source … | tail` 처럼 파이프로 이으면 자식 쉘에만 적용됨

## 2. 노트북 (관제 PC) 준비

- 노트북 저장소를 `feature/open-instruction-vla` → `feature/lesson19-open-rmf` 로 바꿈. 예전 로컬 수정은 stash 로 백업하고 다시 적용 (관절 한계 충돌 2 곳은 둘 다 살려 합침)
- 빌드 8 개 패키지 성공, Open-RMF 패키지는 설치돼 있었음
- `check_setup.bash` mock · nav2 · full 모두 통과 (웹 대시보드 이미지 2 개는 아직 안 받음)
- 저장소 위치: 본체는 `~/waffle_mpx/src`, `~/바탕화면/git/waffle-mpx-lyrical` 은 링크. 처음엔 반대로 했다가 Gazebo 가 한글 경로 메시를 못 읽어서 창이 바로 닫힘

## 3. 팀 도메인

| 팀 | 노트북 RMF | waffle1 | waffle2 | waffle3 | waffle4 |
|---|---|---|---|---|---|
| 4팀 | 32 | 63 | 64 | 65 | 66 |

- 수업 코드 `waffle_identity.py` 는 waffle4 = 54 → 팀 표 공식으로 바꿈 (노트북 · pa06 둘 다)
  ```python
  TEAM = 4
  DOMAINS = {f'waffle{i}': 50 + 4 * (TEAM - 1) + i for i in range(1, 5)}
  RMF_DOMAIN = 28 + TEAM
  ```
- pa06 `.bashrc`: 백업 (`~/.bashrc.bak-20261217-1033`) 후 `export ROS_DOMAIN_ID=63` → `source ~/waffle_mpx/src/tools/waffle_env.bash waffle4`, `LOCALHOST` 줄은 주석 (남겨 두면 노트북이 로봇을 못 찾음)
- 새 터미널: `[Waffle] waffle4  ROS_DOMAIN_ID=66`

## 4. pa06 bringup

- 통신 확인: 노트북 ↔ pa06 ping 평균 13 ms, 도메인 66 메시지 수신, 54 로 바꾸면 아무것도 안 보임 (도메인 분리 확인)
- 첫 bringup: `Package … not found` → `.bashrc` 를 바꾸기 전에 열린 터미널이라서, `source ~/.bashrc`
- `There is no status packet!` 은 켜질 때 한 번, 바로 활성화 성공이라 괜찮음
- `arm_controller` 가 꺼짐: joint2 = −2.046, 수업 한계 [−1.791, 1.571] 밖 → 팔을 펴고 다시 켜서 5 개 컨트롤러 active
- 남는 경고: `Overrun … 50 Hz` (Write 약 35 ms, Pi ↔ OpenCR 통신이 느림), `Velocity command timed out. Braking.` (명령이 없을 때 정상)
- 이 bringup 에는 "ready" 메시지가 없고, `Configured and activated all the parsed controllers` 가 준비 신호
- 수업 지도 `arena_1216_final.zip` 을 `~/maps/arena_1216_final/` 에 풀어 둠 (4.50 × 3.83 m 경기장, 한 칸 2.5 cm)

## 5. 모의 · Gazebo 실습

지도: 1 · 3 번은 서 → 동, 2 · 4 번은 동 → 서. 가운데 통로 C 는 `mutex: C` 라 한 번에 한 대만.

| 회차 | 모드 | 결과 |
|---|---|---|
| 교차 2 대 | mock | 2 / 2, 65.1 초, waffle2 대기 26.1 초 |
| 교차 2 대 | Gazebo | 2 / 2, 71.8 초, waffle2 대기 33.4 초 (가속 · 회전 때문에 mock 보다 느림) |
| 교차 4 대 | Gazebo | 4 / 4, 132.0 초, 대기 2.1 → 34.4 → 62.2 → 90.0 초 |
| 1 대 지정 → 복귀 | Gazebo | goal1 도착 56.4 초, home1 복귀 (누적 2 / 2) |
| 1 대 취소 | Gazebo | 통로 안에서 취소 → 약 0.27 m 더 가서 멈춤 |
| 자동 배정 4 대 (직접) | Gazebo | 4 / 4, 67.3 초, 3.57 건/분 |
| `workload` 1 대 (직접) | mock | 4 / 4, 122.8 초 |

- 교차 4 대는 약 28 초 간격으로 한 대씩 통로를 지남 → 로봇을 2 배로 늘려도 처리량은 1.67 → 1.82 건/분 (통로 C 가 병목)
- 자동 배정은 가까운 로봇이 맡아서 같은 4 대인데 132.0 초 → 67.3 초
- 취소 뒤 로봇은 통로 안 (x = −0.89) 에 서 있는데 통로 C 잠금은 풀림 → "RMF 가 아는 것 ≠ 실제". 실물에서는 로봇을 통로 밖으로 뺀 뒤 다음 작업
- 직접 실행할 때 막힌 것: `autobot-smrt-rycl` 폴더에서 `demo.py` 실행 (현재 폴더 확인), `domo.py` 오타 (Tab 자동완성), 터미널 B 도메인 63 → 19 로 맞춤

## 6. 원리 정리

```
task.py ──► RMF (dispatcher · traffic schedule · mutex) ◄──► fleet.py (어댑터)   ← 그대로
                                                               │
                                  mock_robot / gazebo_robot / nav2_robot           ← 이것만 교체
```
- `task.py` 는 주문만 넣고 끝남 (`queued`). 주행은 터미널 A 의 fleet adapter 가 함
- 작업 고치기: `task.py patrol goal1 goal3 --robot waffle2`, `rounds`, 시작 시각
- 비용 고치기: `config/fleet.yaml` (속도 · 회전 한계), `config/graph.yaml` (경로). 빌드 필요 없음
- 20강: 예상 완료 비용 = 거리 ÷ 속도 + 대기 + 작업 시간, 필수 조건 미달은 제외, 탐욕법 vs 전체 비교, 위험 가중치 λ

## 다음 할 일

- [ ] mock 2 · 3 · 4 대 `workload` → 1 대 결과 (122.8 초) 와 비교
- [ ] 6 절 속도 튜닝, 7 절 보고 지연 (`--drop-once waffle1`)
- [ ] 20강 실습 (`python3 lab.py 20`, `work/20.py` TODO)
- [ ] 실물: `arena_1216_final` 로 Nav2 위치 잡기 → 단독 주행 → `fleet.py --mode nav2 --names waffle4`
- [ ] 노트북 `.bashrc` 예전 도메인 · `ROS_STATIC_PEERS` 정리
