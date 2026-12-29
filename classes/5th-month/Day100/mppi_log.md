date: 2026.12.28

# Turtle Ninja pa06 MPPI 일지 (12/28)

> 작성: 김혜민 · 2026-12-28 (월)

오늘은 **pa06 의 Nav2 컨트롤러를 RPP 에서 MPPI 로 바꿔 실제 로봇에서 처음 달려 본 날**이에요.

- 오늘 목표 3 가지 (지도 0.05 · MPPI 조정 · AMCL 줄이기) 중 지도는 이미 0.05, MPPI 는 교체까지, AMCL 은 못 함
- 막힌 곳 6 군데를 하나씩 풀어 18:30 에 실물에서 Nav2 가 켜짐
- `/cmd_vel` 은 MPPI 출력이 아니라 velocity_smoother 출력이라 항상 20 Hz → `/cmd_vel_nav` 를 재야 함
- 추정 위치가 실제와 약 1.5 m 어긋남. 바퀴 오도메트리가 없는 게 유력한 원인

<br>

## 1. 오늘 목표와 결과

| 단계 | 결과 |
|---|---|
| 1. 지도 resolution 0.05 | 이미 되어 있었음. `room1.yaml` 과 local · global costmap 모두 0.05 |
| 2. MPPI batch · 주기 조정 | RPP → MPPI 교체, `batch_size` 150 으로 주행. 값별 비교는 아직 |
| 3. AMCL 파티클 · 탐색 범위 | 실물에서는 못 함 (`odom` 이 없음) |

- `room1.pgm`: 133 × 97 픽셀 × 0.05 m = 6.65 × 4.85 m. 흰색 254 빈 곳 80 %, 검정 0 벽 8 %, 회색 205 모름 12 %
- resolution 은 한 칸의 크기라 숫자가 커질수록 거칠어짐. 0.025 → 0.05 면 칸 수가 1/4

## 2. MPPI 가 하는 일과 계산량

1. 지금 속도에서 시작하는 궤적을 `batch_size` 개 무작위로 만듦
2. critic 으로 채점하고, 점수로 가중 평균
3. 맨 앞 스텝의 명령 하나만 로봇에 보내고, 다음 주기에 다시

- 계산량 ≈ `batch_size` × `time_steps` × critic × `iteration_count` × `controller_frequency`
- 스텝 = 시간 한 토막. `model_dt` 0.1 초 × `time_steps` 28 = 2.8 초 앞까지 예측
- `model_dt` 는 제어 주기와 같아야 함. 10 Hz 면 명령 하나가 실제로 0.1 초 유지되니 예측도 0.1 초. 주기를 바꾸면 `model_dt` = 1 / 주기, `time_steps` = 예측 시간 / `model_dt`
- Nav2 기본 (20 Hz · 0.05 × 56) 과 예측 시간은 같고 계산은 약 1/4

## 3. RPP → MPPI 교체 (`src/nav2/config/controller.yaml`)

```bash
cp ~/ros2_ws_test/src/nav2/config/controller.yaml ~/ros2_ws_test/src/nav2/config/controller_rpp.yaml.bak
cd ~/ros2_ws_test && colcon build --packages-select pa06_nav2
grep plugin: ~/ros2_ws_test/install/pa06_nav2/share/pa06_nav2/config/controller.yaml
```

| 값 | 설정 |
|---|---|
| `batch_size` / `time_steps` / `model_dt` | 150 / 28 / 0.1 |
| `vx_max` / `wz_max` | 0.15 m/s / 0.5 rad/s (RPP 와 같게) |
| `vx_std` / `wz_std` | 0.2 / 0.4 |
| critic | Constraint · Cost · Goal · GoalAngle · PathAlign · PathFollow · PathAngle · PreferForward |

- `--symlink-install` 없이 빌드해서 `install/` 은 복사본 → yaml 을 고치면 저장하고 다시 빌드해야 적용됨

## 4. 막힌 곳 6 군데

| # | 증상 | 원인 | 해결 |
|---|---|---|---|
| 1 | 실행 전 검토에서 발견 | `CostraintCritic`, `batch size` 오타, RPP 값이 남아 있음 | 이름 고치고 남은 값 삭제 |
| 2 | `Can not get 'plugin' param value for FollowPath.diff_drive` | Lyrical 의 MPPI 는 운동 모델도 플러그인 | `diff_drive: plugin: mppi::DiffDriveMotionModel` 추가 |
| 3 | 빌드해도 그대로 | yaml 을 저장하지 않음 | 저장 → 값 출력해 확인 → 빌드 |
| 4 | `slam:=false` 에서 `Invalid frame ID "odom"` → `Aborting bringup` | `pa06_drive` 가 오도메트리를 안 내보냄 | `slam:=true` (Cartographer 가 `odom` 도 만듦) |
| 5 | Cartographer 가 켜지자마자 죽음 (`collect_metrics` 두 번 정의) | apt 로 설치한 `cartographer_ros` 의 버그 | 직접 빌드한 `waffle-lyrical-slam` 을 먼저 source |
| 6 | `Managed nodes are active` 가 안 나옴 | 라이다 센서가 꺼져 있었음 | 센서를 따로 켜 두기 |

- 오타 난 파라미터는 에러 없이 무시되고 기본값이 쓰일 수 있음 → 들어간 키를 출력해 확인
- RealSense 는 `No device connected` 로 꺼졌지만 Nav2 는 라이다만 써서 상관없음

## 5. 실물에서 켜는 순서 (탭마다 하나씩)

```bash
~/ros2_ws_test/sensors-pa06 lidar
```
```bash
cd ~/ros2_ws_test && source sensor-env.bash
source ~/workspaces/waffle-lyrical-slam/install/local_setup.bash
source install/local_setup.bash
ros2 launch pa06_cartographer cartographer.launch.py
```
```bash
~/ros2_ws_test/nav2-pa06
```
```bash
~/ros2_ws_test/rviz-nav2
```

- 앞 단계가 올라온 걸 보고 다음으로. 켠 탭에서는 `Ctrl+C` 를 누르지 않고, 빌드 · 확인은 새 탭에서

## 6. 주기 측정

```
MPPI → /cmd_vel_nav (10 Hz) → velocity_smoother (20 Hz) → collision_monitor → /cmd_vel → 로봇
```

- `ros2 topic hz /cmd_vel` → 20.0 Hz. MPPI 가 아니라 smoother 의 주기를 잰 것
- 뒤에 평균이 16.7 Hz 로 내려간 건 도착해서 멈춘 시간 (최대 31 초) 이 섞인 것 → 움직이는 동안만 재기
- smoother 가 최고 속도를 0.10 m/s 로 다시 자름 → MPPI 의 0.15 와 어긋남

## 7. 위치가 약 1.5 m 어긋남

- 마지막에서 두 번째 목표에서 RViz 의 추정 위치와 실제 위치가 약 1.5 m 차이 (눈으로 본 값)
- MPPI 는 Cartographer 가 알려 준 위치를 믿고 달림 → 컨트롤러보다 위치 추정 문제로 보임
- 의심되는 원인 (아직 확인 전)
  - 바퀴 오도메트리 · IMU 없이 라이다 스캔끼리만 비교
  - 벽을 따라 달리면 앞뒤 스캔이 비슷해 이동 거리를 덜 셈
  - 저장된 `room1` 을 쓰지 않고 매번 지도를 새로 그림
- 다음에 볼 것: 서서히 밀리는지, 갑자기 튀는지, 제자리 회전 직후인지

## 8. 그 밖에

- 파이 IP `10.2.170.66` → `10.2.170.81`, `~/.ssh/config` 갱신 (`config.bak-20261228`). `~/.bashrc` 의 `ROS_STATIC_PEERS` 는 따로 바꿔야 함
- 튜터님 클라우드 GPU 테스트 공지 (RTX 5090 · 4090): 노트북 8 GB 로 어려운 후보로 SmolVLA 파인튜닝, 큰 LLM 비교를 살펴봄
- 용어: SOTA = 정해진 벤치마크에서 지금까지 가장 높은 성능. GitLab = GitHub 처럼 저장소를 올리는 곳, PR 대신 MR
- 재난 구조 로봇 연구실 찾아보기 (KAIST IRiS Lab 등). vine robot = 덩굴처럼 끝이 뒤집히며 자라나 좁은 틈으로 들어가는 로봇
- [VFP](../../../personal_project/VFP/README.md): 실제 재난 현장은 못 찍으니 가림 · 어두움 · 낮은 시점 · 먼 거리 · 자세를 연출하고, 잔해 · 연기는 Isaac 합성으로
- 리눅스는 지금 폴더의 프로그램도 `./` 를 붙여야 실행됨 (`./antigravity-app`)

## 다음 할 일

- [ ] `/cmd_vel_nav` 주기와 CPU 를 `batch_size` 150 · 1000 · 2000 에서 비교
- [ ] MPPI `vx_max` 와 smoother 최고 속도 맞추기
- [ ] `odom` 을 어떻게 만들지 튜터님께 묻기 (바퀴 엔코더 / 라이다 오도메트리)
- [ ] AMCL 줄이기는 실물인지 시뮬레이션인지 튜터님께 확인
- [ ] 위치가 어긋나는 순간을 RViz 로 확인
