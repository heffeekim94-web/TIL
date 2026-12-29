date: 2026.12.24

# Turtle Ninja Nav2 조합 비교 · DWB 튜닝 계획 일지 (12/24)

> 작성: 김혜민 · 2026-12-24 (목)
> 강의 자료: [주행 성능 최적화 (노션)](https://app.notion.com/p/43d79696939580daa1f8dcbcaa3a73e6?v=b6879696939582caa7ca8867d3aee2e8)

오늘은 **플래너 × 컨트롤러 9 개 조합을 기본 설정으로 가제보와 아이작에서 비교하고, 팀 미션인 Dijkstra + DWB 튜닝 계획을 세워 첫 기준 시험까지 돌린 날**이에요.

- 가제보 9 개 조합 기본 비교: DWB 가 가장 빠르고 MPPI · RPP 가 약 3 배 부드러움, 실패는 전부 RPP 좁은 길
- 기본만 비교하자고 했는데 튜닝까지 앞서 가 버림 → 튜닝 결과는 빼고 기본 비교표만 봄
- 아이작 `arena_1216_final` 경기장에서 9 개 조합을 하나씩, 지연 원인 비교표
- Dijkstra + DWB 튜닝 계획 (`DWB_튜닝계획.md`), `./dwb-try` 로 기본 5 바퀴 → 좁은 길 2 / 5
- 팀 `nav2.yaml` 을 MPPI → DWB 로 마저 바꿈, `bt_navigator` · costmap 개념 정리
- 컴퓨터가 느림 → Isaac · 스왑 · ROS 공유 메모리 정리

<br>

## 1. 가제보 9 개 조합 기본 비교

- 시험장: `~/ros2_ws_test/bench` (가상 Waffle Pi 5 대, `tb3_waffle_pi_gazebo` 모델), 코스 3 개 × 3 번 = 81 번
  - 직선 3 m (속도), 지도에 없는 상자 (돌발 장애물), 폭 75 cm 길 + 90° 회전 (정밀함)
- 처음엔 좁은 길에서 거의 다 실패 → 제어기가 아니라 AMCL 위치가 최대 23 cm 틀린 탓. 지도 · AMCL 설정을 고쳐 5 ~ 7 cm 로 줄이고 시작
- 9 개 창 대신 `watch.py` 로 3 × 3 한 창에서 위에서 보기 (`python3 watch.py results/stage1`)
- 공정하게 맞춘 값: 최고 속도 0.26 m/s, 로봇 반지름 22 cm, AMCL. 나머지는 Nav2 기본 (DWB 만 TurtleBot3 설정 바탕)

| 조합 | 성공 | 직선 | 장애물 | 좁은 길 | 합계 | 흔들림 | 벽과 최소 거리 | 복구 |
|---|---|---|---|---|---|---|---|---|
| A* + RPP | 8/9 | 11.7 | 14.1 | 27.7* | 53.4* | 0.17 | 11.6 cm | 13 |
| A* + DWB | 9/9 | 11.6 | 13.9 | 24.9 | 50.4 | 0.54 | 11.0 cm | 0 |
| A* + MPPI | 9/9 | 11.3 | 14.3 | 28.9 | 54.5 | 0.18 | 15.6 cm | 0 |
| Dijkstra + RPP | 8/9 | 11.7 | 14.1 | 29.7* | 55.5* | 0.17 | 6.3 cm | 14 |
| Dijkstra + DWB | 9/9 | 11.6 | 14.2 | 25.1 | 50.9 | 0.53 | 11.7 cm | 0 |
| Dijkstra + MPPI | 9/9 | 11.3 | 14.4 | 32.6 | 58.3 | 0.18 | 13.6 cm | 1 |
| Hybrid A* + RPP | 6/9 | 11.6 | 13.8 | 모두 실패 | - | 0.15 | 11.9 cm | 28 |
| Hybrid A* + DWB | 9/9 | 11.6 | 13.6 | 25.3 | 50.6 | 0.57 | 7.4 cm | 0 |
| Hybrid A* + MPPI | 9/9 | 11.2 | 13.9 | 26.0 | 51.2 | 0.16 | 11.2 cm | 0 |

(시간은 초, * 는 성공한 주행만 평균, 흔들림 = 회전 명령이 1 초에 바뀌는 정도)

- 차이는 거의 제어기에서 남. DWB 3 개가 50.4 ~ 50.9 초로 빠르지만 차이가 작아 순위라 하기 어려움
- 가제보 로봇은 실제 pa06 과 다름: 라이다 360 점 (실제 COIN-D4 약 398 점), 초음파 없음, 미끄러짐 · 통신 지연 거의 없음 → 조합 고르기용
- 로봇팔은 안 쓰기로 함 → 접어서 반지름 22 cm 안에 고정, 라이다 안 가리게
- 내가 고르기 전에 상위 2 개 (A* + DWB, Hybrid A* + MPPI) 를 튜닝 · 결승까지 돌려 버림 → 기본 비교만 남기고 튜닝은 내가 고른 뒤에

## 2. 아이작 경기장에서 하나씩

- `arena_1216_final` 을 Isaac Sim 6.1.0 에 띄우고 9 개 조합 차례로 (`./isaac-try 2` 처럼 번호로 다시 보기)
- 코스: `straight` 오른쪽 통로 2.2 m, `obstacle` H3 → 상자 피해 G1, `narrow` H1 → 가운데 벽 위 68 cm 틈 → G4
- 분홍 네모 = 코스 목표. 25 cm 안에 오면 도착, 끝나면 로봇이 다음 출발점으로 순간이동
- 비교표 `~/ros2_ws_test/bench/results/isaac/비교표.md` (결과 · 시간이 어디로 · 계산 · 통신 지연 · 네트워크)

| 번호 | 조합 | 성공 | 직선 | 상자 | 좁은 길 | 복구 | 코스당 멈춘 시간 |
|---|---|---|---|---|---|---|---|
| 1 | A* + RPP | 6/6 | 8.7 | 13.4 | 26.2 | 26 | 3.1 |
| 2 | A* + DWB | 4/6 | 8.2 | 7.6 | 2 번 모두 실패 | 12 | 16.1 |
| 3 | A* + MPPI | 3/3 | 8.9 | 7.9 | 15.5 | 0 | 0 |
| 4 | Dijkstra + RPP | 2/3 | 8.8 | 실패 | 23.7 | 16 | 4.6 |
| 5 | Dijkstra + DWB | 2/3 | 8.2 | 9.5 | 실패 | 7 | 18.5 |
| 6 | Dijkstra + MPPI | 3/3 | 8.8 | 8.8 | 14.4 | 0 | 0 |
| 7 | Hybrid A* + RPP | 2/3 | 8.8 | 12.8 | 실패 | 14 | 3.0 |
| 8 | Hybrid A* + DWB | 2/3 | 8.1 | 8.5 | 실패 | 7 | 16.5 |
| 9 | Hybrid A* + MPPI | 3/3 | 8.3 | 56.1 | 61.9 | 10 | 25.6 |

(조합마다 1 바퀴, 1 · 2 번은 2 바퀴)

- 왜 늦었나: DWB 는 68 cm 틈 앞에서 멈춤, RPP 는 "충돌 위험" 으로 섰다가 복구, Hybrid A* + MPPI 는 목표 36 ~ 42 cm 앞에서 약 40 초 서 있음
- 계산 · 통신 탓은 아님: 경로 계산 대부분 3 ms 이하, 제어 주기 중간값 50 ms, 라이다 누락 0. 늦은 건 로봇이 서 있던 시간
- 네트워크 (PC ↔ pa06 Wi-Fi) 는 아이작이 PC 안에서만 돌아서 빠져 있음 → 로봇 켜고 `./net-check`
- 가제보에서 가장 빨랐던 DWB 가 이 경기장 좁은 길은 못 지나감 → 코스가 달라 두 결과를 바로 비교하면 안 됨

## 3. Dijkstra + DWB 튜닝 계획

- 미션: Dijkstra + DWB 를 튜닝해서 다른 조합보다 잘 가게. 평가 기준은 없고 다른 팀이 튜닝한 다른 조합과 비교
- 이번엔 내가 직접 튜닝 → 계획만 받음: `~/ros2_ws_test/bench/DWB_튜닝계획.md`
- 막히는 이유 (추정): 틈 가운데서도 양옆 12 cm 뿐인데 위험 구역이 70 cm 라 틈 전체가 위험해 보임 → DWB 가 서 있거나 도는 쪽을 더 좋게 채점

| 순서 | 값 | 지금 | 시험할 값 | 기대 효과 |
|---|---|---|---|---|
| 1 | `inflation_radius` / `cost_scaling_factor` | 0.70 / 3.0 | 0.45 / 5, 0.40 / 8 | 틈 가운데를 덜 위험하게 |
| 2 | `BaseObstacle.scale` | 0.02 | 0.01, 0.04 | 벽을 피하려는 정도 |
| 3 | `PathAlign` · `GoalAlign` 의 `forward_point_distance` | 0.1 | 0.2, 0.3 | 경로 방향으로 몸 맞추기 |
| 4 | `PathDist` / `GoalDist` 의 `scale` | 32 / 24 | 40 / 20, 24 / 32 | 경로 지키기 vs 전진 |
| 5 | `sim_time` | 1.5 초 | 1.2, 2.0 | 얼마나 앞을 내다볼지 |
| 6 | `acc_lim_theta` | 3.2 | 2.0, 2.5 | 회전 흔들림 줄이기 |

- 합격 기준: 모두 성공 → 벽과 8 cm 이상 → 복구 0 번 → 그다음 시간. 한 번에 한 항목만 바꾸기
- 다른 팀과 맞출 것: 경기장 `arena_1216_final`, 같은 코스, 최고 0.26 m/s · 1.0 rad/s, 반지름 22 cm · 도착 허용 25 cm, 같은 AMCL, 10 바퀴 · 코스당 75 초
- 위험 구역 값 위치: 시험용 `bench/params.py` 47 번 줄 (local · global 둘 다, 9 개 조합 기본값이라 고치지 말고 `bench/tune/*.json` 으로), 실제 로봇용 `src/nav2/config/costmap.yaml` 30 ~ 31 · 66 ~ 67 줄 (0.45 / 5.0)
- `bench/results/stage1/w2/dijkstra_dwb.yaml` 항목별 설명 `dijkstra_dwb_설명.md` (54 행 `use_astar` 하나로 Dijkstra / A*)

## 4. 첫 기준 시험 (`./dwb-try 0 5`)

```bash
cd ~/ros2_ws_test/bench
./dwb-try 0 5      # 기본 설정 5 바퀴
./dwb-try 1a 5     # 1 번 실험
./dwb-try show     # 표 다시 보기
```

| 코스 | 성공 | 평균 시간 (성공만) |
|---|---|---|
| 직선 | 5/5 | 8.2 초 |
| 상자 | 4/5 | 8.0 초 |
| 좁은 길 | 2/5 | 13.8 초 |

- 15 번 중 11 번 성공, 벽과 최소 3 cm, 복구 26 번 (실패한 4 번에서만)
- "DWB 는 좁은 길을 항상 실패" 는 성급했음. 통과할 땐 13.5 ~ 14.1 초로 Dijkstra + MPPI (14.4 초) 와 비슷 → 목표는 **매번 통과하게**
- 성공이 들쭉날쭉해서 3 바퀴로는 운인지 모름 → 1a 도 5 바퀴

## 5. Nav2 개념 · 팀 `nav2.yaml`

- `bt_navigator` = Behavior Tree Navigator. 목표를 받아 `planner_server` → `controller_server` 에 일을 시키고, 막히면 costmap 지우기 · `behavior_server` 복구 (spin · wait · backup). 순서는 BT XML
  - `default_server_timeout: 500` (기본 20 ms 면 조금만 늦어도 목표 취소)
- costmap 층: Static (저장 지도 벽), Obstacle (라이다가 지금 본 물체), Inflation (벽 주변 비용 띠), Unknown (회색 칸)
- Local costmap = 로봇을 따라다니는 3 × 3 m 창, DWB 후보 궤적 = `/local_plan`, Dijkstra 경로 = `/plan`, AMCL 파티클 = `/particle_cloud`
- 노션 "매우 높음 / 높음" ≈ 한 번 계산량 × 주기 × 늦어지면 망가지는 정도 (Local Costmap · Controller 매우 높음)
- 팀 저장소 `turtlebot3_manipulation_bringup/config/nav2.yaml`: 반쯤 바꿔 둔 DWB 블록에서 `max_vel_x: -.26` → `0.26`, 남은 MPPI critic 삭제 (백업 `nav2.yaml.mppi-backup`). 확인 `ros2 param get /controller_server FollowPath.plugin`
- Nav2 는 노트북에서 돌리니 계산량보다 주행 품질 비교가 핵심, Wi-Fi 는 여전히 병목

## 6. 컴퓨터가 느림

| 원인 | 처리 |
|---|---|
| Isaac Sim 2 시간 넘게 CPU 100 %, RAM 6.7 GB | 종료 |
| RViz 22 시간째 | 종료 |
| 스왑 7.4 / 8 GB | `sudo swapoff -a && sudo swapon -a` → 23 MB |
| `/dev/shm` 에 Fast DDS 파일 약 2,900 개 (1.9 GB) | `source /opt/ros/lyrical/setup.bash && fastdds shm clean` → 448 MB |

- 부하 2.71 → 0.54. `fastdds` 가 없다고 나와도 apt 설치 X → ROS 환경을 source 안 한 것
- `fastdds shm clean`: 좀비 포트 193 개 · 세그먼트 1,177 개 청소. `Ctrl+C` 로 여러 번 껐다 켠 날엔 끝나고 한 번씩
- 남은 큰 것: ChatGPT 앱 (약 7 GB, 창을 닫아도 트레이에 남음), 11 일째 재부팅 안 함

## 다음 할 일

- [ ] `./dwb-try 1a 5` · `1b` → 좁은 길 2 / 5 보다 나은지, 최소 거리 3 cm 보다 큰지
- [ ] 계획 순서대로 한 항목씩 튜닝, 결과 표 채우기
- [ ] 다른 팀과 비교 조건 맞추기 (시뮬레이션인지 실물인지)
- [ ] 실물이면 `pa06_drive` 오도메트리 먼저, `./net-check` 로 Wi-Fi 지연
