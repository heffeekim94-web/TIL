date: 2026.12.08

# Turtle Ninja VLM 평가 · 로봇 복구 일지 (12/08)

> 작성: 김혜민 · 2026-12-08 (화)
> 강의 자료: [프로젝트 3 발제 (노션)](https://app.notion.com/p/teamsparta/3-4252dc3ef51480a1b27bf5191d5eae3e)

오늘은 **멈춘 로봇 (pa06) 을 다시 살리고, VLM 평가 세트를 실제 판별 자세로 찍어 처음 채점한 날**이에요.

- 파이를 새 와이파이 `KANT_PA1_15F` 로 옮김 (SD 카드 netplan 직접 수정)
- OpenCR 에 다른 펌웨어가 올라가 있던 것을 찾아 모터 설정 되돌리고 팀 펌웨어 다시 올림 → BRINGUP READY
- 그리퍼 반대로 닫힘 · LiDAR 포트 바뀜 · 오른쪽 바퀴 과부하를 하나씩 해결
- observe 자세 평가 세트 eval_v1 (118 장) → eval_v2 (128 장)
- SmolVLM2 학습 없이 채점 8 번: 팀 라벨로 can 87% · plastic bottle 97% · carton 50% → 단계 3 (추가 학습) 필요
- 채점 기록을 `feat/vlm-eval-v1` 브랜치 `docs/experiments.md` 에 올림 (`5eeca55`)

## 1. 파이 와이파이 · IP

| 시각 | 일 | 결과 |
|---|---|---|
| 12:37 | refresh | IP 10.2.150.186 (KANT_15F) |
| 15:20 무렵 | 와이파이가 `KANT_PA1_15F` 로 바뀜 → 파이가 안 보임 | 다른 팀 파이 5~6 대만 보임 |
| 15:34 | SD 카드 로그 확인 | `4-Way Handshake failed ... reason=WRONG_KEY` |
| 15:35~15:46 | netplan 정리 | `auth:` 줄 · 남은 `key-management` 줄 삭제, 비밀번호 끝 두 글자 순서 (`@!` ↔ `!@`) 가 PC 저장값과 반대였음 |
| 15:50 | 연결 | IP 10.2.170.82, 신호 −41 dBm |
| 15:58 | 파이 · PC 절전 모드 끔 | 핑 평균 24~44 → 18~26 ms (최대 47~86 ms) |
| 17:28 | 파이 재부팅 | IP 10.2.170.98 → ssh config · `ROS_STATIC_PEERS` 수정 |

- 같은 채널 (5200 MHz) 에 KANT 와이파이 여러 개가 같이 나옴 → 핑이 가끔 튀는 원인으로 추정
- 비밀번호 비교는 PC 에 저장된 값과 "같음 / 다름" 만 찍는 명령으로 함 (화면에 비밀번호 안 나옴)

## 2. OpenCR 펌웨어 · 모터 설정 복구

**증상:** bringup 이 `no OpenCR (ID 200) on /dev/ttyACM0` 로 멈춤. 파이 재부팅해도 같음.

**원인:** OpenCR 에 팀 펌웨어가 아닌 통과용 (usb_to_dxl 계열) 펌웨어가 올라가 있었음. OpenCR 은 대답이 없고 모터 7 개가 직접 대답함. 파이 부팅 기록상 12/7 15:41 이후 OpenCR 이 한동안 빠져 있었음 → 다른 기기에서 작업한 것으로 추정.

| 모터 | 12/5 값 | 오늘 아침 | 되돌린 값 |
|---|---|---|---|
| ID 1 · 2 (바퀴) | 모드 1, offset 0 | 같음 | 그대로 |
| ID 11 | 모드 3, offset 0 | **모드 4, offset 1032** | 모드 3, offset 0 |
| ID 12 · 13 · 14 | 모드 3, offset 0 | offset −34 · 2 · −533 | offset 0 |
| ID 15 (그리퍼) | offset −480 | −507 | −480 |

- 되돌리기 전 값은 `~/autobot_data/pa06_servo_backup/` 에 백업
- 팀 펌웨어: OpenCR 을 PC 에 꽂고 `IMU_ACC_BIAS="-134 -99 818" firmware/flash.sh /dev/ttyACM0` → `CRC OK`, OpenCR (ID 200) 응답
- OpenCR 업로드 도구는 PC (x86) 용만 있어서 파이에서는 못 올림 (12/5 확인)
- 펌웨어를 다시 올려도 모터 안의 모드 · offset 은 남음 → 이번처럼 따로 되돌려야 함

## 3. bringup 문제 3 가지

| 문제 | 원인 | 해결 |
|---|---|---|
| READY 안 뜸 | 그리퍼 값 −0.026 (허용 −0.0063 ~ 0.0229). 크랭크 그리퍼가 링크 일직선을 넘어 **반대쪽으로 닫힘** | 전원 끄고 손으로 다시 넘김 → 16:00 READY, IMU z 9.81, 손목 영상 15.2 Hz |
| `Detected lidar stuck` 1,550 줄, 카메라 · LiDAR 노드 꺼짐 | 16:12 LiDAR USB 순간 끊김 → `ttyUSB0` → `ttyUSB1` | `ros_ws/start.sh lidar_port:=/dev/serial/by-id/usb-Silicon_Labs_CP2102_..._port0`. 재부팅 후 다시 `ttyUSB0` |
| 오른쪽 바퀴만 안 돎, 빨간 불 | 과부하 보호로 모터가 멈춤 (오른쪽 전류 5.44 A, 왼쪽 0.17 A) | 12 V 껐다 켬 → 양쪽 ±2.88 rad, 0.05 · 0.06 A |

- 오른쪽 바퀴가 다시 멈춰서 통과용 펌웨어로 좌우 모터 설정 28 가지를 비교 → 회전 방향 (Drive Mode) 만 다르고 (원래 거울 장착이라 정상) 나머지 같음
- 멈춘 시점이 **로봇을 들었다 내린 때** → bringup 이 켜진 채로 바퀴가 억지로 돌려져 과부하로 추정. 옮길 땐 bringup 먼저 끄기
- 비교 후 팀 펌웨어 다시 올림 (CRC OK)

## 4. VLM 평가 세트 촬영

- 처음엔 팔이 stow 자세였음 → 실제 판별 (INSPECT) 은 **observe** 자세 (`model/waffle.srdf`), 물체 앞 0.45 m (`STANDOFF`, 로봇 앞 끝에서 약 30 cm)
- stow 사진 90 장 (캔 50, 우유팩 40) 은 `practice_stow/` 로 따로 보관
- 팔 옮기는 명령 (PC, ROS 환경 3 줄 후):

```bash
ros2 action send_goal /arm_controller/follow_joint_trajectory control_msgs/action/FollowJointTrajectory "{trajectory: {joint_names: [joint1, joint2, joint3, joint4], points: [{positions: [0.0, -0.86, -0.38, 1.43], time_from_start: {sec: 8}}]}}"
```

- 촬영: `vla/capture_wrist.py --topic /camera/wrist/color/image_raw/compressed` (파이 코드가 바뀌어 토픽 이름이 `/camera/wrist/...`)
- 키보드 teleop 으로 방향을 바꾸고, 손목 카메라 실시간 창을 보면서 찍음

| 세트 | can | plastic bottle | carton | none | 합계 |
|---|---|---|---|---|---|
| eval_v1 | 31 (세움 16 · 누움 15) | 30 (15 · 15, 라벨 유무 섞음) | 30 (15 · 15, 초코에몽) | 27 (누운 박스 5 포함) | 118 |
| **eval_v2** | 31 | 30 | 30 | **37** (누운 박스 빼고 **세운 박스 15**) | **128** |

- 튜터님이 장애물 박스를 라이다에 잡히게 **세워 둔다**고 해서, 평가 환경도 세운 박스로 바꿈
- 배경은 실습실 카펫 · 흰 벽 · 파란 칸막이 (경기장 아님)
- 저장 위치: `~/autobot_data/vlm_images/` (레포 밖, 팀 `docs/experiments.md` 규칙)

![eval_v2 평가 세트: 종류별 4 장](pic/eval_v2_sheet.jpg)

## 5. 채점 (단계 2, 학습 없음)

`vla/vlm_label_score.py`, SmolVLM2-500M-Video-Instruct bf16, RTX 5060 Laptop, 사진 전체, margin 0.2.

| run_id | 라벨 | 설정 | can | plastic bottle | carton | 상자 (누움 5) | 1 장 |
|---|---|---|---|---|---|---|---|
| 190744 | milk carton | sum | 0.903 | 0.667 | 0.200 | 페트 2 · 캔 1 · 보류 2 | 1.27 s |
| 191036 | milk carton | mean | 0.903 | 0.867 | 0.200 | 보류 4 · 페트 1 | 1.25 s |
| 191309 | paper carton | sum | 0.903 | 0.933 | 0.733 | **종이팩 5** | 1.24 s |
| 191542 | paper carton | mean | 0.806 | 0.867 | 0.600 | 종이팩 5 | 1.24 s |
| 191815 | milk carton | `--no-split` | 1.000 | 0.000 | 0.000 | 캔 5 (전부 캔) | 0.31 s |
| 191916 | paper carton + cardboard box | sum | 0.871 | 0.967 | 0.533 | 박스 4 · 보류 1 | 1.55 s |
| **팀 라벨** | can · plastic bottle · **carton** · nothing | sum | **0.871** | **0.967** | **0.500** | 보류 4 · carton 1 | |

- eval_v2 (201037) 도 물품은 같은 사진이라 같은 점수. 세운 박스 15 장은 carton 8 · 보류 7 (세우면 `is_obstacle()` 에서 빠져 VLM 까지 안 감 → 참고용)
- `none` 은 모든 설정에서 거의 0: VLM 이 '없음' 으로 답하지 않음 → 유무는 깊이로 판정 (설계대로)
- 확신 기준 (팀 라벨, 물품 91 장): margin 0.2 = 맞음 71 · 틀림 5 · 보류 15 / 확률 0.7 = 53 · **0** · 38
- 박스 필터 (`localize.py`): 높이 > 0.15 m **그리고** 폭 > 0.12 m 일 때만 장애물. 눕히면 높이 7 cm 라 VLM 까지 옴
- 실제 `vlm_node.py` 는 물체 주변 320 × 320 px 만 잘라서 봄 → 사진 전체 채점과 숫자가 다를 수 있음 (깊이를 같이 저장해야 잘라서 채점 가능)
- 결과 원본: `~/autobot_data/vlm_results/<run_id>/`
- 기록: `feat/vlm-eval-v1` 브랜치 `docs/experiments.md` (`5eeca55` "feat: upload experiment 1 result")

## 6. 그 밖에

- 규진님이 받으라고 한 파일 3 개를 풀지 않고 확인
  - `logicat_smolvla_grid_v1_20k.zip` (1.2 GB): LogiCat 팀 SmolVLA "접근" 정책 20k step. `model.safetensors` 만 `bad CRC` → 다시 받아야 함
  - `grid_20261208_1133.tar.gz` (7.2 GB): 손목 D435 시연 프레임, 물건 하나씩. carton 약 590 · can 약 160 (구겨진 캔 포함) · plastic bottle 약 160 에피소드, none 0
  - `combo_20261208_1231.tar.gz` (362 MB): 여러 물건이 같이 있어 라벨이 애매
- grid 프레임 확인: 에피소드 처음 ~ 1/3 은 평가 사진과 거의 같은 시점, 끝 1/4 은 물체가 잘리고 흔들림 → 처음 · 1/3 · 2/3 에서 몇 장씩 뽑아 학습에 쓰기로
- 노션: 수용님 "SmolVLM2 물품 라벨 고정 핸드오프 v1.1" 을 프로젝트 DB 의 새 페이지로 만들고 지금 하는 단계에 ⭐
- 로컬 팀 저장소가 16 커밋 뒤처진 채 최신 파일만 덮어써져 있어 `git stash -u` → `git pull` → `git stash drop` 으로 정리
- develop 에 들어온 것: `feat/integration` (FSM · VLM/VLA 노드), 정혁님 #39 #40 #41 #43, 규진님 #42 (수용님 VLA/VLM)

## 다음 할 일

- [ ] `train_v1`: grid 프레임에서 뽑기 (다른 팀 데이터 사용 허락 확인) + none · 세운 박스 약 50 장 직접 촬영
- [ ] 학습용 환경 (`.venv_vlm` 복사 + peft · trl · datasets), LoRA 학습 스크립트
- [ ] 학습 후 eval_v2 로 다시 채점 (carton 50% → ?)
- [ ] 팀과 정하기: 라벨 표현 · `cardboard box` 후보 · 확신 기준 (margin 0.2 / 확률 0.7)
- [ ] LogiCat 모델 zip 다시 받기 (sha256 비교)
- [ ] 정혁님께 LiDAR 기본 포트를 `/dev/serial/by-id/...` 로 제안
