date: 2026.12.04

# 분리수거 로봇 주행 (Nav2 · MPPI) 일지 (12/04)

> 작성: 김혜민 · 2026-12-04 (금)
> 폴더: 파이 `~/robot_nocam.launch.py` · `~/nav2_pi.launch.py` · `~/nav2_params_pi.yaml` · 초안 `~/바탕화면/git/project3-recycle-sim/nav2/`

오늘은 **Nav2 를 파이에서 돌리면서, 실물 주행을 막던 와이파이 · 파이 문제를 하나씩 찾아 없앤 날**이에요.

- Nav2 를 PC 가 아니라 **파이에서** 돌리기로 함 (센서 데이터가 와이파이를 안 타게)
- 파이에 Nav2 설치 → 쓰는 패키지 14 개만 남기고 정리 (공간 554 MB → 1.9 GB)
- 와이파이가 막히던 원인 4 가지를 찾아 하나씩 끔: 절전 · 카메라 · 탐색 패킷 · 무거운 rviz
- ping 수 초 → **2–12 ms**, 파이 송신 558 → 3 패킷/s
- 주행은 되는데 **뚝뚝 끊김** → 속도 명령 기록으로 원인 분석 중
- (오후) 튜터님 지시로 Nav2 는 **PC 에서** → PC 용 묶음 launch · rosbag 자동 녹화 추가
- (저녁) 주행은 정혁님이 맡기로 함 → 파이 SD 를 새로 밀고 Ubuntu · ROS · 팀 저장소 · 펌웨어 1차 업로드까지 다시 세팅

<br>

## 1. 와이파이 · 파이 문제와 해결

| 증상 | 원인 | 한 일 |
|---|---|---|
| 파이 IP 가 바뀌어 SSH 안 됨 (10.2.15.54 → .135) | 와이파이는 켤 때마다 IP 를 새로 받음 (DHCP) | MAC · SSH 키로 파이를 찾아 PC `~/.ssh/config` · `ROS_STATIC_PEERS` 수정 |
| PC 에서 Nav2 를 켜면 와이파이 막힘 | 센서 데이터 · Nav2 통신이 와이파이를 탐 | 파이에 Nav2 설치, 파이에서 실행 |
| Nav2 가 켜졌다가 스스로 다 꺼짐 (로봇 · map 사라짐) | 파이가 바빠 노드가 4 초 동안 "살아 있어" 신호를 못 보냄 → 관리자가 전부 내림 | `~/nav2_pi.launch.py`: `bond_timeout: 0.0` (생존 확인 끔) |
| rviz 를 켜면 파이 ping 100 % 실패 | Nav2 기본 rviz 화면은 구독이 많아 탐색 · 재전송이 쏟아짐 (PC 송신 1,144 패킷/s) | 가벼운 화면 `nav2_light.rviz` (지도 · 로봇 · 라이다 · 경로만) |
| 아무것도 안 켜도 ping 228 ms, 파이가 얼어붙음 | 파이 와이파이 **절전 모드** 켜짐 | `sudo iw dev wlan0 set power_save off` → 21 ms |
| `start.sh` 만 켜도 ping 수 초 | 카메라 (D435 · 파이 카메라) 가 CPU · 와이파이를 먹음 | `~/robot_nocam.launch.py`: 카메라 기본 끔 → 20 ms, 부하 0.8 |
| Nav2 를 켜면 ping 이 다시 1–2 초로 튐 | 파이 노드 약 20 개가 PC 쪽 64 개 자리에 탐색 패킷을 계속 보냄 (558 패킷/s) | 파이 `ROS_STATIC_PEERS` 끔 (PC 만 파이를 찾음) → 3 패킷/s, ping 2–12 ms |

- 교실 5G 와이파이는 1 · 2 · 3 조가 **36 번 채널 하나**를 같이 씀, 같은 망에 약 80 대
- 파이 Nav2 정리: `navigation2` · `nav2-bringup` 묶음 대신 쓰는 14 개만 (`apt-mark manual` → `apt remove` → `autoremove`), 패키지 407 개 삭제

<br>

## 2. 파이용 설정 (팀 저장소는 안 건드림)

| 파일 (파이 홈) | 원본과 다른 점 |
|---|---|
| `robot_nocam.launch.py` | `cameras:=false` 기본 (D435 · 파이 카메라 끔) |
| `nav2_pi.launch.py` | lifecycle_manager `bond_timeout: 0.0` |
| `nav2_params_pi.yaml` | MPPI 가볍게: 10 Hz · `model_dt` 0.1 · `time_steps` 20 · `batch_size` 500 · 충돌 검사 3 칸마다 · 후보 궤적 표시 끔 |
| `~/.bashrc` | `ROS_STATIC_PEERS` 끔, `ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST` |

<br>

## 3. RPP 주행 끊김 분석

- ping 1–11 ms (와이파이 문제 아님)
- `controller_server`: `Failed to make progress` 2 번 (10 초 동안 10 cm 못 감), 제어 주기 20 Hz → 한 번 5.8 Hz (costmap 갱신 0.17 s 대기)

### 속도 명령 기록 (06:20–06:23, 파이에서 `ros2 topic echo --csv` 3 분)

`/cmd_vel_nav` (RPP · 복구 동작) → `/cmd_vel_smoothed` (velocity_smoother) → `/cmd_vel` (collision_monitor 통과, 바퀴로)

| 시간 (기록 시작 후) | Nav2 가 낸 속도 | 무슨 일 |
|---|---|---|
| 0–1 s | 직진 −0.15 m/s (뒤로) | 앞 Goal 실패 뒤 복구 동작 (BackUp) |
| 1–116 s | 명령 없음 | 대기 |
| 116–118 s | 0 → 0.07 m/s, 회전 −0.27 rad/s | Goal 출발, 돌면서 가속 |
| 118–124 s | **0.07 → 0.030 m/s** 로 계속 줄어듦, 회전 −0.1 ~ −0.2 | 목표 속도 0.15 의 1/5 로 기어감 |
| 124.7–125.8 s | `/cmd_vel` 이 0.5 s 마다 끊김 | collision_monitor 출력이 띄엄띄엄 |
| **126 s (06:22:36)** | — | **보드 응답 없음 → 하드웨어 · 컨트롤러 비활성화** (모터 전원 끊김으로 추정) |
| 126–163 s | 직진 0, 회전 −0.1 계속 | 로봇이 안 움직이는데 Nav2 는 계속 명령 |
| 164 s– | 회전 +1.0 rad/s (10 Hz) | 복구 동작 (Spin) |

- **느린 이유**: 최소 접근 속도 `min_approach_linear_velocity: 0.03` 이 그대로 찍힘 (122 s 에 0.030). RPP 는 Goal 0.3 m 안 (`approach_velocity_scaling_dist: 0.3`) 에서 속도를 줄이는데, Goal 을 50 cm 앞에 찍으면 거의 전 구간이 감속 구간. 여기에 곡선 감속 (`regulated_linear_scaling_min_radius: 0.5`) 까지 겹침
- **끊김**: 기어가는 속도 (0.03 m/s) 에 0.5 s 끊김 · 모터 전원 끊김이 겹쳐 뚝뚝 멈추는 것처럼 보임
- 기록 한계: echo 가 늦게 붙어 `/cmd_vel_smoothed` · `/cmd_vel` 은 116 s 부터만, odom 은 시간 없이 저장됨
### 두 번째 기록 (06:30, 전원 복구 · 절전 고정 뒤, Goal 1 m 이상)

바퀴로 가는 명령 (`/cmd_vel`) 과 실제 바퀴 속도 (`/odom`) 비교, 0.5 s 평균

| 시간 | 명령 직진 | **실제 직진** | 명령 회전 | **실제 회전** | 비율 |
|---|---|---|---|---|---|
| 22.5 s | 0.095 | 0.038 | −0.30 | −0.30 | 가속 중 |
| 24.0 s | 0.150 | **0.149** | −0.03 | −0.22 | **잘 따라감** |
| 26.0 s | 0.101 | **0.035** | 0.03 | 0.02 | 약 1/3 |
| 29.0 s | 0.067 | **0.020** | 0.03 | 0.01 | 약 1/3 |
| 35.0 s | 0.030 | **0.008** | 0.00 | 0.00 | 약 1/4 |
| 40.0 s | 0 | 0 | 0.134 | **0.036** | 약 1/4 (제자리 회전) |

- 명령은 끊김 없이 20 Hz 로 잘 나감 (0.15 s 넘는 빈틈 0 번) → **와이파이 · Nav2 문제 아님**
- **바퀴가 느린 명령을 못 따라감**: 0.15 m/s 는 그대로, 0.1 m/s 이하 · 회전 0.13 rad/s 는 1/3 ~ 1/4 만 실제로 움직임
- 그래서 Goal 근처 감속 구간에서 거의 멈춤 → 제자리 회전도 거의 안 됨 → `Failed to make progress` (06:31) 로 Nav2 가 포기 → 뚝뚝 끊김
- 제어 주기 한 번 5.2 Hz 로 떨어짐 (costmap 0.19 s 대기)

### 조치 (파이 `~/nav2_params_rpp_pi.yaml`)

| 값 | develop | 파이용 | 이유 |
|---|---|---|---|
| `min_approach_linear_velocity` | 0.03 | **0.08** | 바퀴가 따라오는 속도 아래로 안 내려가게 |
| `approach_velocity_scaling_dist` | 0.3 m | **0.15 m** | 감속 구간을 짧게 |
| `regulated_linear_scaling_min_speed` | 0.05 | **0.08** | 곡선 감속 하한 |
| progress checker | `SimpleProgressChecker` 10 cm / 10 s | **`PoseProgressChecker`** 5 cm **또는 0.2 rad** / 10 s | 제자리 회전도 진행으로 침 |

- 근본 원인 (느린 속도에서 바퀴가 못 따라감) 은 보드 · 모터 쪽 → 정혁님께 공유 (속도 제어 게인, Overrun 37 ms)

### 세 번째 기록 (06:40–06:45, 새 RPP 설정, 5 분)

- 결과: Goal 4 번 중 **3 번 도착 성공**, 1 번은 경로 0 개 (`Resulting plan has 0 poses`, 그 순간 planner 2.4 Hz 로 느려짐). `Failed to make progress` 는 0 번
- 단계별 명령 비교: `cmd_vel_nav` ≈ `cmd_vel_smoothed` = `cmd_vel` → **collision_monitor 는 속도를 줄이지 않았음**

| 구간 | 명령 직진 | **실제 직진** | 명령 회전 | **실제 회전** | 위치 |
|---|---|---|---|---|---|
| 30–42 s | 0.150 | **0.036–0.045** | −0.25 → −0.06 | −0.08 → −0.02 | 벽 · 수거함 근처 (혜민 관찰) |
| 66–72 s | 0.150 | **0.149** | ±0.3 | ±0.3 | 넓은 곳 |
| 46–50 s · 73–83 s | 0 | 0 | −0.13 ~ −0.14 | **−0.03 ~ −0.04** | 도착 후 제자리 회전 (방향 맞추기) |

- 넓은 곳에서는 명령대로 0.15 m/s 로 잘 감 → 설정 · 통신은 정상
- **벽 · 수거함 근처에서는 같은 0.15 명령에 바퀴가 1/4 만 돎** → 명령이 아니라 바퀴가 실제로 못 돎 (로봇이 벽 · 수거함에 닿아 밀리거나, 바닥 · 캐스터가 걸리는 것으로 추정, 확인 필요)
- 도착 후 방향 맞추기 회전 0.13 rad/s 를 바퀴가 1/4 만 따라가서 제자리에서 오래 머묾 (10 초 넘게)

<br>

## 4. Nav2 를 PC 에서 (팀 방식) 다시 시험

팀은 Nav2 를 PC 에서 돌리기로 함 → 와이파이 문제를 고친 상태에서 다시 시험

| 시험 (07:00–07:40) | PC 송신 | 파이 ping | 결과 |
|---|---|---|---|
| 팀 `nav2.launch.py` (노드 8 개 따로) + `fastdds.xml` | 1,500–1,730 패킷/s | **2–4 s** | `/scan` 이 늦게 와 버려짐, AMCL 이 `map` 을 못 만듦 |
| 같은 것 + PC 최대 성능 모드 | 1,502 패킷/s | 0.2–3.6 s | 그대로 (PC 와이파이 절전도 켜져 있었음) |
| 정혁님 방식 (프로필 없음, `SUBNET` 방송 탐색) | – | **15 s, SSH 안 됨** | 파이 전원 껐다 켬 |
| **Nav2 한 프로세스로 묶음** (`nav2_pc_composed.launch.py`) | **168 패킷/s** | 0.5–2.5 s | 지도 · 라이다는 보임, **로봇 모델 안 보임** (`/robot_description` 을 PC 가 못 찾음, 발행자 0) |

- 한 프로세스로 묶으니 PC 송신은 1/10 로 줄었지만, 파이가 보내는 양 (458 패킷/s, 245 KB/s) 이 커서 ping 이 여전히 느림
- PC 지도 경로 한글 (`바탕화면`) 이 팀 launch 의 임시 yaml 에서 `바…` 로 깨져 map_server 실패 → `~/nav2_maps` 링크로 피함 (묶은 launch 는 `allow_unicode` 로 고침)
- 가벼운 rviz 는 로봇 모양을 토픽 대신 PC 의 URDF 파일에서 읽게 바꿈 (`nav2_light.rviz`)
- 정리: 이 교실 와이파이에서는 **파이에서 Nav2** 가 가장 안정적 (ping 2–12 ms). PC 에서 돌리려면 파이 → PC 로 가는 양 (`/tf` · `/scan` 등) 을 더 줄이거나 Discovery Server 가 필요

<br>

## 5. 오전에 확인한 것

- `develop` 변화: 정혁님 바퀴 보정 (반지름 × 0.95, 간격 1.12 → 1.06), 영상 best effort · D435 JPEG 80 → 60, 파이 카메라 보정. 내 PR #23 (arena-map) · #24 (측정표) merge
- 내 예전 PR #11 과 함께 `sim/` · `teleop/` · `twin/` (약 70 MB) 이 `develop` 에 잘못 들어가 있는 것 발견 (아직 정리 안 함)
- 발제 다시 읽음: **도면으로 그린 지도는 SLAM 으로 인정 안 됨 → 실물 SLAM 지도 필요**. 오늘은 3–4 일차 STEP 2 단위 시험
- 이더넷 선은 안 쓰고, 와이파이에서 MPPI 시험으로 정함
- PC 를 PA_Group1_5G 로 옮김 (PC 10.2.15.136), 파이에서 `develop` (#26) pull · 빌드 5 패키지 성공

<br>

## 6. Nav2 는 PC 에서 — 실행 파일 · 기록

튜터님 지시로 Nav2 는 PC 에서 돌리기로 다시 정함 (16:42).

- `nav2_pc_composed.launch.py` (`~/바탕화면/git/project3-recycle-sim/nav2/`)
  - Nav2 노드를 한 프로세스로 묶음 (PC 송신 1,500 → 168 패킷/s, 4 장 표)
  - PC 가 로봇 고정 좌표 (`base_footprint → base_link → base_scan`) 를 직접 냄, 한글 경로 문제 고침
  - **rosbag (mcap) 자동 녹화** 추가 (`record:=false` 로 끔). 오늘 주행 시험 rosbag 이 하나도 없던 것을 보고 넣음, 격리된 ROS domain 에서 녹화 시험 성공
- 오늘 기록 모음: `nav2/logs/20261204/` (`pi_ping.log` · `pi_ping_per_minute.md` · 속도 명령 기록 `rec/` · `rec2/` · `rec4/`)
  - 파이 ping 1 분 평균: 14:55–15:01 은 수 초 ~ 43 초, 와이파이 정리 뒤 15:11 부터 **5–10 ms**
- PC 에서 묶은 launch 로 실물 주행까지 했는지는 기록 없음

![PC rviz: 도면 지도 위 AMCL 위치 후보 (초록 화살표) 와 Nav2 경로 (14:09)](pic/rviz_amcl_path.png)

<br>

## 7. 로봇 실행이 늦게 뜨던 이유

| 증상 | 원인 |
|---|---|
| bringup 이 READY 를 안 띄움 | 로봇 실행이 두 번 겹침 → spawner `Failed to acquire lock` |
| 카메라 끈 실행도 READY 안 뜸 | 카메라를 120 s 씩 기다리는 구조 (원래 안 뜸) |
| 통신이 이상하게 느림 | `/dev/shm` 에 Fast DDS 찌꺼기, 다른 PC (10.2.15.161) 가 파이에 접속해 있었음 |
| Overrun 37 ms · 느린 속도에서 바퀴가 못 따라감 | (추정) 팀 펌웨어 (서보 10 ms 갱신 · sync read) 를 보드에 안 올려서. `firmware/README.md` 를 오늘 처음 읽음 — 확인 필요 |

<br>

## 8. 역할 정리 · 파이 새로 세팅 (저녁)

- 주행은 정혁님이 맡기로 함. 정혁님 브랜치 (아직 merge 전) 확인: `feat/nav2-tuning` (collision_monitor `base_shift_correction: false` — 명령이 최대 0.72 s 늦어 4 초 멈추던 원인, bt timeout 20 → 100 ms, `record_nav.sh`), `feat/lidar-yaw-wall` (라이다 각도 4.0° 보정)
- 커밋 기록상 `mission` · `perception` · `manipulation` · `interfaces` 는 아직 아무도 시작 안 함 → 판단 (FSM 규칙) 쪽 할 일 검토
- 수용님 VLM 라벨 핸드오프 문서 (`feat/vla-finetune`) 읽음, 맡을지는 결정 전
- **파이 SD 새로**: Imager 로 Ubuntu Server 26.04 → 자동 업데이트 152 개 (끝날 때까지 기다린 뒤 재부팅) → ROS Lyrical 설치 (518 개) → 팀 저장소 clone · `develop` → colcon 빌드 5 패키지 (1 분 50 초)
  - 파이 IP 가 하루에 세 번 바뀜 (.54 → .135 → .162 → .120) → 그때마다 PC `~/.ssh/config` 수정 (백업 `config.bak-20261204`, `…b`)
  - cartographer-ros 는 ARM 용 패키지가 없음, camera-info-manager · image-view 는 따로 설치
  - `rosdep` 을 `--skip-keys` 없이 돌려 `ros-lyrical-libcamera` 가 깔림 → 지우고 `libcamera-dev` 로 `camera_ros` 다시 빌드 (1 분 31 초)
- **OpenCR 펌웨어**: 파이 (ARM) 에선 안 돼서 PC 에 arduino-cli 1.6.0 · OpenCR 1.5.3 · Dynamixel2Arduino 0.8.2 설치 (팀 `flash.sh` 에 이 라이브러리가 빠져 있었음) → 1 차 업로드 (`IMU_ACC_BIAS="0 0 0"`) 성공
- bringup 에서 `OpenCR reports manipulator 0, wheels 0` → 12 V 가 꺼져 있던 것으로 추정 (원격이라 확인 못 함)

<br>

## 다음 할 일

- [ ] 12 V 켜고 OpenCR 리셋 → `start.sh` 실행 → IMU 측정 → 2 차 펌웨어 업로드
- [ ] 파이 `.bashrc` 통신 설정 (ROS 4 줄) · PC peers 새 IP 로, 와이파이 절전 끔 다시
- [ ] 실물 경기장 SLAM 지도 (도면 지도는 인정 안 됨)
- [ ] 팀에 제안: `flash.sh` · README 에 Dynamixel2Arduino 추가, `develop` 에 들어간 `sim/` 등 정리
- [ ] 판단 (FSM 규칙) · VLA 라벨 중 맡을 일 정하기
- [ ] 끊김 원인 확인 후 설정 조정 → 순찰 1 바퀴
- [ ] MPPI (`nav2_params_pi.yaml`) 로 같은 Goal 비교
- [ ] 와이파이 절전 끔을 재부팅 후에도 유지
- [ ] 정혁님께 공유: 카메라 끄기 옵션, `fastdds.xml` 탐색 범위 64 와 와이파이, bond 시간
