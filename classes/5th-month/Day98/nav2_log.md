date: 2026.12.23

# Turtle Ninja SLAM 최적화 · pa06 Nav2 일지 (12/23)

> 작성: 김혜민 · 2026-12-23 (수)
> 강의 자료: [주행 성능 최적화 (노션)](https://app.notion.com/p/43d79696939580daa1f8dcbcaa3a73e6?v=b6879696939582caa7ca8867d3aee2e8)

오늘은 **바꾼 Cartographer 설정을 Gazebo 와 실제 경기장에서 확인하고, pa06 용 Nav2 패키지를 만들어 실제 로봇으로 자율주행까지 해 본 날**이에요.

- Cartographer 설정 변경 → 같은 bag 재생 비교에서 SLAM CPU 약 26 % 감소
- Gazebo 경기장 (`arena_1216_final`) 월드로 SLAM, 지도 저장
- PC 에서 바꾼 코드를 Pi 에 맞추고 (rsync + 빌드) 실제 경기장 SLAM → 벽 97 % 가 원본 10 cm 안
- `tools/teleop` 멈칫 · 너무 빠름 고침
- `pa06_nav2` 패키지 → 실제 pa06 이 RViz 목표 4 번 모두 도착
- 팀 미션 (DWB + Dijkstra 튜닝) 정리, 플래너 × 컨트롤러 9 개 조합표

<br>

## 1. Cartographer 설정 효과 (Gazebo)

- 노션 「주행 성능 최적화」 의 할 일: coin_d4 라이다 유효 거리 조절, `turtlebot3_2d.lua` 조절, 효과 확인
- 바꾼 것: 라이다 범위 0.05 ~ 12 m → 0.12 ~ 3.5 m, `pose_publish_period_sec` 0.2, 샘플링 75 % (그 밖에 팔 속도 500 → 100, 관절 한계, MoveIt `home` 자세)
- Gazebo 에서 녹화한 같은 46 초 주행을 변경 전 / 후 설정으로 2 번씩 재생

| | 변경 전 | 변경 후 |
|---|---|---|
| SLAM CPU 시간 | 4.10 / 4.23 초 | 3.13 / 3.05 초 |
| 지도 생성 노드 CPU 시간 | 1.41 / 1.46 초 | 1.35 / 1.31 초 |
| 메모리 | 60 MB | 59 MB |
| 위치 갱신 (`map→odom` TF) | 약 200 Hz | 5 Hz |
| 최대 위치 보정량 | 4.2 cm | 5.6 cm |
| 지도에서 채워진 칸 | 5,659 | 5,709 |

- PC 에서는 코어 하나 기준 약 9 % → 6 % 라 체감은 작음. 위치 갱신이 5 Hz 로 느려져서 SLAM 을 켠 채 Nav2 로 달리면 TF 지연이 생길 수 있음 (0.02 ~ 0.05 추천)
- 시뮬레이션은 도메인 90 · `GZ_PARTITION=myslam` 으로 분리 (`.bashrc` 기본 63 은 실물 waffle1 과 같은 번호)
- TurtleBot3 world 지도 저장: `ros2 run nav2_map_server map_saver_cli -f ~/maps/gazebo_world --ros-args -p use_sim_time:=true`

## 2. Gazebo 경기장 SLAM

- "우리 미로" 후보 3 개 중 1 번 = 12/16 경기장 `arena_1216_final` (4.50 × 3.83 m, 가운데 십자 벽)
- 월드 생성: `ros2 launch ~/waffle_mpx/arena_slam/arena.launch.py` (저장소 밖)
- 자동으로 한 바퀴 돌렸을 때 오른쪽 위 모서리부터 지도가 틀어짐. 벽에 안 닿았는데도 odom 이 실제와 최대 93 cm · 29° 어긋남 → odom 오차가 유력 (설정 탓인지는 비교를 멈춰서 모름)
- 텔레옵 속도 조절: `turtlebot3_teleop teleop_keyboard` (`w`/`x` ±0.01 m/s, `a`/`d` ±0.1 rad/s, `s` 정지)
  - `w` 가 안 먹음 → 텔레옵 터미널 클릭 · 영문 · Caps Lock 끄기, 한 번에 1 cm/s 씩이라 여러 번 눌러야 함
  - Gazebo 창을 띄우면 시뮬레이션이 실제 시간의 절반쯤으로 돎 → `gui:=false`
- 직접 조종해서 `~/maps/arena_gazebo` 저장

## 3. Pi 코드 맞추기 · 실제 경기장 SLAM

- Pi (`pa06` = waffle4, 도메인 66, `10.2.170.66`) 읽기 점검: OpenCR · 라이다 USB · D435 인식, PC → Pi 통신, 온도 51 ℃. 단 Pi 코드는 12/17 빌드
- 코드는 **실행되는 기기의 것**이 적용 → Cartographer · teleop 은 PC, 라이다 범위 · 팔 속도 · 관절 한계는 Pi

```bash
ssh pa06 'cp -a ~/waffle_mpx/src ~/waffle_src_backup_1223'
cd ~/waffle_mpx/src
rsync -rlpci --exclude=__pycache__ turtlebot3_manipulation_* vendor tools pa06:waffle_mpx/src/
ssh pa06
cd ~/waffle_mpx && colcon build --symlink-install --parallel-workers 2 --cmake-args -DBUILD_TESTING=OFF --packages-select dynamixel_sdk coin_d4_driver topic_based_ros2_control turtlebot3_manipulation_description turtlebot3_manipulation_hardware turtlebot3_manipulation_bringup
```

- 처음엔 빌드를 홈 폴더 (`~`) 에서 해서 아무것도 안 빌드됨 → `~/waffle_mpx` 에서 다시, 6 개 성공
- 실물: Pi `robot.launch.py` → PC `waffle_env.bash waffle4` + `ROS_STATIC_PEERS=10.2.170.66` → `cartographer.launch.py start_rviz:=true` (실물은 `use_sim_time` 빼기)
- RViz 가 안 떴던 건 `ros2 topic hz /scan` 에 머물러 있었기 때문
- `~/maps/arena_real` 저장, 원본 경기장과 겹쳐 비교

| 비교 | 결과 |
|---|---|
| 그려진 벽이 원본 벽 10 cm 안 | 97 % (중앙값 2 cm) |
| 원본 벽이 새 지도 10 cm 안 | 86 % |

- 가운데 십자 벽 한쪽과 짧은 벽 몇 개는 회색 (불확실) → Nav2 가 벽으로 안 볼 수 있음

![왼쪽 Gazebo 경기장 지도 (arena_gazebo), 오른쪽 실제 경기장 지도 (arena_real)](pic/arena_maps_1223.png)

## 4. `tools/teleop` 고치기

- 증상: 누르면 갔다가 잠깐 멈췄다 다시 감, 너무 빠름 (키 반복 시작 전 빈 시간)

| | 전 | 후 |
|---|---|---|
| 누르는 동안 명령이 끊기는 시간 | 최대 0.5 초 | 최대 0.05 초 |
| 키를 뗐을 때 | 0.5 초 뒤 정지 | 약 0.2 초 뒤 정지 명령 |
| 기본 속도 | 0.12 m/s, 0.65 rad/s | 0.06 m/s, 0.33 rad/s |

- `Q` / `E` 로 1 ~ 10 단계 (기본 5, 10 이 예전 속도). 톡 한 번 눌러도 약 0.65 초 움직임 (4 cm · 12°)
- PC 파일 하나만 바꿈, 커밋 안 함, 실물 확인은 아직

## 5. 팀 미션: DWB + Dijkstra

- 팀은 DWB (컨트롤러) 와 Dijkstra (플래너) 를 손봐서 비교하기로 함
- Nav2 는 2 단: `global_costmap → planner_server` (어느 길로, 약 1 Hz) / `local_costmap → controller_server` (지금 속도, 20 Hz)
- 저장소 `nav2.yaml` 의 `FollowPath` 는 지금 MPPI → DWB 로 실험하려면 블록을 `dwb_core::DWBLocalPlanner` 로 바꿔야 함
- Dijkstra (NavFn) 파라미터 뜻: `use_astar: false` = Dijkstra, `tolerance` = 목표 칸이 막혔을 때 대신 도착점으로 잡을 거리, `use_grid_path: true` = 격자 계단 경로, `allow_unknown` = 회색 칸도 지나감
- 경로 모양을 크게 바꾸는 건 global costmap 의 `inflation_radius` · `cost_scaling_factor`
- DWB: 0.1 초 뒤 낼 수 있는 속도 범위 → (vx, ωz) 샘플 → `sim_time` 동안 궤적 시뮬레이션 → critic 점수 × scale 합이 가장 낮은 것. 튜닝 = 속도 · 가속 한계 + critic 가중치
- 노션 우선순위 표: Local Costmap · Controller Server "매우 높음", Global Costmap · Planner · AMCL · Inflation "높음"
- 노션 페이지 제목 "추행" 오타 발견 → 고침
- 실험 원칙: 같은 출발 · 목표, 한 번에 하나만 바꾸기, 시간 · 경로 길이 · 최소 거리 · 복구 횟수 · 도착 오차 기록

## 6. `pa06_nav2` 패키지 (`~/ros2_ws_test`)

```
~/ros2_ws_test/
├── nav2-pa06                  ← 로봇 연결 + Nav2 실행
├── rviz-nav2                  ← Nav2 용 RViz 화면
└── src/nav2/                  (패키지 이름: pa06_nav2)
    ├── package.xml, CMakeLists.txt
    ├── launch/navigation.launch.py
    ├── config/  localization, planner, controller, costmap, navigator, velocity (.yaml), nav2.rviz
    └── map/     room1.pgm, room1.yaml
```

- ROS 설정은 YAML 이라 `.config` 대신 `.yaml`
- `slam:=true` (기본, Cartographer 와 같이) / `slam:=false` (저장 지도 + AMCL, 오도메트리가 없어 아직 못 씀)
- 가상 로봇 시험: 앞을 막은 상자를 피해 2.3 m 이동 4 번 모두 도착 (오차 11 ~ 14 cm), 벽으로 계속 전진 명령 4 번 모두 벽 앞 정지. 최고 0.15 m/s
- 반복 시작 23 번 중 1 번 `Aborting bringup` → 다시 켜기. 끌 때 `process has died` 는 종료 중 문제
- 실물: 창 1 라이다 (`./sensors-pa06 lidar`) → 창 2 `pa06_cartographer` → 창 3 `./rviz-nav2` → 창 4 `./nav2-pa06`
- "Nav2 창이 안 뜸" → Nav2 는 창 없이 로그만, 화면은 RViz
- 17:02 ~ 17:05 RViz `2D Goal Pose` 로 찍은 목표 **4 번 모두 도착**
- 그 뒤 반응 없음 → Nav2 터미널에 `Ctrl+C` 가 들어가 꺼져 있었음 (복사는 `Ctrl+Shift+C`)
- 발견한 버그: `pa06_drive` 가 통신 도중 꺼지면 마지막 정지 명령을 못 보냄 → 고치기 전까지 teleop 은 `k` 로 세운 뒤 끄기

## 7. 9 개 조합표

| 번호 | 경로 계획 | 주행 제어 | 예상 |
|---|---|---|---|
| 1 | A* | RPP | 지금 설정, 기준 |
| 2 | A* | DWB | 장애물 앞에서 스스로 비켜 감 |
| 3 | A* | MPPI | 부드럽게 회피, 계산량 많음 |
| 4 | Dijkstra | RPP | 1 번과 비슷할 듯 |
| 5 | Dijkstra | DWB | 2 번과 비슷할 듯 |
| 6 | Dijkstra | MPPI | 3 번과 비슷할 듯 |
| 7 | Hybrid A* | RPP | 둥근 경로를 그대로 따라감 |
| 8 | Hybrid A* | DWB | 둥근 경로에서 조금 벗어날 수 있음 |
| 9 | Hybrid A* | MPPI | 가장 부드러울 듯, 계산량 최대 |

- 위치 추정은 모두 AMCL 고정. 코스 3 개 (직선 · 상자 피하기 · 좁은 길 + 90° 회전) × 3 번 = 81 번
- 바퀴 오도메트리가 없으면 AMCL 이 안 돌고 DWB · MPPI 도 현재 속도를 몰라 시작 불가 → `pa06_drive` 오도메트리 추가가 먼저

## 8. 그 밖에

- 아침 "refresh": `10.2.170.66` 접속 안 됨, 같은 대역에 파이 없음 (나중에 켜진 뒤 `10.2.170.66` 그대로 확인)
- 파일 앱이 `Failed to open display` 로 바로 꺼짐 → D-Bus 에 화면 정보가 빠진 것. `dbus-update-activation-environment --systemd DISPLAY=:1 XAUTHORITY=/run/user/1000/gdm/Xauthority`

## 다음 할 일

- [ ] `pa06_drive` 에 오도메트리 추가 + 종료 때 정지 명령 버그 고치기
- [ ] 9 개 조합을 `planner:=` · `controller:=` 로 고르게 해서 가상 비교
- [ ] DWB + Dijkstra 튜닝 계획 직접 세우기
- [ ] 회색으로 남은 안쪽 벽 다시 돌아 지도 보강
- [ ] 고친 teleop 실물 확인
