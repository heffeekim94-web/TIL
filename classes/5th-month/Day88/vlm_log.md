date: 2026.12.09

# Turtle Ninja VLM LoRA · 정주행 일지 (12/09)

> 작성: 김혜민 · 2026-12-09 (수)
> 강의 자료: [프로젝트 3 발제 (노션)](https://app.notion.com/p/teamsparta/3-4252dc3ef51480a1b27bf5191d5eae3e)

오늘은 **팀 정주행 (`fake:=ai`) 을 pa06 로 돌려 보고, 빈 바닥 사진으로 VLM 을 다시 학습해 (`lora_v2`) 팀 코드에 옵션으로 붙인 날**이에요.

- 오전 정주행: FSM 흐름은 끝까지 돌았지만 실패는 전부 주행 (Nav2) 쪽. 경기장 안 지도에 없는 물체 2 개 + 틀린 시작 위치 + 와이파이 지연
- 어젯밤 학습한 `lora_v1` 확인: 물건 3 종 99% 인데 빈 바닥은 0% (학습 사진에 빈 바닥이 없었음)
- observe 자세로 빈 바닥 · 세운 박스를 동영상으로 찍어 106 장 → `lora_v2` 학습 → eval_v2 **98.4%** (빈 바닥 37/37)
- 규진님 주관식 (동의어) 방식으로 채점하면 LoRA 효과가 거의 없음 (60.9% → 61.7%) → 질문 형식이 학습 때와 같아야 함
- `feat/vlm-lora`: `vlm_worker --adapter` 옵션 (커밋 · 푸시는 내가), PR #50 → `feat/integration`, 어댑터 zip 을 슬랙으로 규진님께 전달
- 저녁 `fake:=none` + VLM 시험: 출발 전 점검 · 순찰 시간 초과 · 팔 자세 실패로 아직 VLM 판정까지는 못 감

<br>

## 1. 오전 정주행 (`fake:=ai`, pa06)

### 준비
- PC 빌드가 12/3 것이라 미션 패키지 (`waffle_mission` · `recycling_interfaces` · `recycling_perception` · `recycling_manipulation`) 가 없었음 → `colcon build`
- `recycling_interfaces` 만 실패: 경로의 한글 폴더 (`바탕화면`) 때문 → 이 패키지만 `--build-base ~/.cache/autobot_ros_build` 로 빌드
- PC 혼자 시험 `check_fsm.py`: `OK (mission: 38 states in 34 s, 3 picked ...)` 4 가지 상황 통과
- 모드 3 가지 (`mission.launch.py fake:=`)

| 모드 | 진짜 | 가짜 |
|---|---|---|
| `all` | 미션 순서만 | 로봇 · 주행 · 판별 · 집기 전부 |
| `ai` | 로봇 + Nav2 주행 | 물체 위치 · 판별 · 집기 (`fake_servers.py` 의 가상 물체) |
| `none` | 전부 (깊이 localizer · VLM · VLA) | 없음 |

- pa06 기준은 bashrc 그대로 (`ROS_DOMAIN_ID=63`, `ROS_STATIC_PEERS=10.2.170.98`)
- 12/8 부터 켜져 있던 `teleop_twist_keyboard` 를 끔 (바퀴를 모는 프로그램은 하나만)

### 결과 (`~/bags/fullrun_1209_0942`, 09:42 ~ 09:54)
- 첫 bag `fullrun_1209_0937` 은 `PATROL: ARM_FAILED no arm_controller` 로 바로 멈춤
- 두 번째: PATROL → INSPECT → CONFIRM → PICK → NAV_TO_BIN 흐름은 돌았지만 주행 실패가 이어짐

| 실패 | 로그 | 원인 |
|---|---|---|
| 종이팩 통 (1.80, 1.50) · 순찰 지점 (1.45, 1.30) 으로 경로를 못 만듦 (0.1 초 만에 실패) | `Goal was in lethal cost` | 목표 칸이 장애물로 찍혀 있었음 |
| 캔 통으로 가다 멈춤, 다음 물건 · 순찰 2 번째 시간 초과 | `Failed to make progress`, `Path validation failed` | 경로 위 장애물 |

![정주행 bag 분석: 빨간 점 = 지도에 없는데 LiDAR 가 본 것, 파란 선 = 로봇 경로, X = 실패 지점](pic/fullrun_1209_bag.png)

- **경기장 안에 지도에 없는 40 cm 쯤 되는 ㄱ자 물체 두 개** (상자 모서리처럼 보임): 순찰 2 번째 지점 위, 캔 통 앞
- **시작 위치가 틀림**: 로봇은 (0.57, 1.17) 에 있었는데 Nav2 는 (0.51, 0.60) 으로 시작 → 약 40 초 동안 LiDAR-지도 일치 25% → 2D Pose Estimate 후 75%. 틀린 위치로 찍힌 장애물이 costmap 에 남음
- **와이파이 지연**: `map→odom` 이 최대 2.1 초 끊김, 0.5 초 넘게 끊긴 게 34 번. scan 이 늦어 collision monitor 가 로봇을 세운 적도 있음
- `chat.py` 는 정해진 문장 (`clean all`, `pick up the cans`) 만 알아들음. `find can` 같은 문장은 거절
- `fake:=ai` 는 물건을 실제로 집지 않음 (가상 물체가 0.35 m 안에 있으면 "집었다" 처리)

### 다음 정주행 전에
- 로봇은 시작 표시 (0.55, 0.55), +X 방향. 다른 곳이면 2D Pose Estimate 후 costmap 비우기
  ```bash
  ros2 service call /global_costmap/clear_entirely_global_costmap nav2_msgs/srv/ClearEntireCostmap
  ```
- 경기장 안 지도에 없는 물건 치우기

<br>

## 2. 와이파이 · 팔 자세 (오후)

| 구간 | 평균 | 최대 |
|---|---|---|
| PC → 파이 | 7.7 ms | 18 ms |
| 파이 → PC | 27.7 ms | **111 ms** |
| PC → 인터넷 | 33 ms | 37 ms |

- 파이 → PC 만 들쭉날쭉: 파이가 재부팅되면서 어제 끈 **절전 모드가 다시 켜짐** (`Power save: on`)
- 파이 IP 는 그대로 10.2.170.98. 주변에 `PA_Group1` 이 신호 100 으로 잡힘 (직접 연결해 재 보지는 않음)
- 팔 주차 자세는 SRDF `stow` (0, −1.7191, 1.2303, 0.7583). observe ↔ stow 는 `/arm_controller/follow_joint_trajectory` 액션으로 보냄

<br>

## 3. VLM: lora_v1 확인 → 빈 바닥 촬영 → lora_v2

### lora_v1 (12/8 21:18 ~ 22:23 학습, 결과는 오늘 확인)
- 학습 사진 `train_v1`: LogiCat grid 시연 영상 (손목 D435) 에서 종류마다 500 장 (에피소드마다 앞쪽 2/3 에서 3 장)
- eval_v2 (128 장): 캔 100% · 페트 97% · 종이팩 **50% → 100%** · 빈 바닥 0% → 전체 70.3%
- 빈 바닥을 주로 carton 으로 답함 → 학습에 빈 바닥 사진이 한 장도 없었기 때문

### 받은 VLA 가중치를 VLM 으로 쓸 수 있나? → 쓸 이유 없음
- `logicat_smolvla_grid_v1_20k/config.json`: `train_expert_only = True`, `freeze_vision_encoder = True`
- 원래 SmolVLM2 와 VLM 텐서 343 개 비교 → **차이 0**. 게다가 32 층 중 앞 16 층만 있음
- 우리 물체를 배운 흔적은 팔 움직임 부분 (action expert) 에만 있음
- 참고: USB 로 옮긴 폴더 `~/Downloads/logicat_smolvla_grid_v1_20k/` 는 CRC 가 원본과 같아 멀쩡함 (깨진 건 따로 받은 zip 만)

### 빈 바닥 · 세운 박스 촬영 (observe 자세)
- 사진을 한 장씩 찍는 대신 손목 영상만 bag 으로 녹화하고 teleop 으로 천천히 돌아다님
  ```bash
  ros2 bag record -o ~/autobot_data/vlm_raw/none_$(date +%m%d_%H%M) --topics /camera/wrist/color/image_raw/compressed
  ```
- `none_1209_1557` (97 초) 56 장 + `none_1209_1600` (89 초) 50 장 = **106 장** → `~/autobot_data/vlm_images/train_v2_none/none/`
- 흔들린 사진 · 바로 앞과 거의 같은 사진은 뺌. 팔이 observe 가 되기 전에 찍힌 영상 (`none_1209_1555`) 과 capture 5 장은 `_excluded/` 로
- 다른 로봇 · 눕힌 박스가 보이는 장면도 nothing 으로 둠
- eval_v2 의 빈 바닥 사진과 같은 자리 · 같은 박스 배치는 피함

![lora_v2 에 넣은 nothing 사진 (106 장 중 16 장)](pic/none_train_sheet.jpg)

### lora_v2 학습 (16:04 ~ 17:06, 3,698 초)
- 데이터 `train_v2` = train_v1 1,500 장 + nothing 106 장 (복사 없이 링크). 학습 1,526 · 확인 80
- 설정은 v1 과 같게 (r 8, lr 1e-4, 3 epoch, 시드 1000) → 빈 바닥 사진의 효과만 보이게
- val loss 0.62 → 0.0127

| eval_v2 정답 | 학습 전 | lora_v1 | **lora_v2 (epoch 3)** |
|---|---|---|---|
| 캔 (31) | 87% | 100% | **100%** |
| 페트병 (30) | 97% | 97% | **97%** |
| 종이팩 (30) | 50% | 100% | **97%** |
| 빈 바닥 · 박스 (37) | 3% | 0% | **100%** |
| 전체 | 56% | 70% | **98.4%** |

- epoch 별 전체: 96.1% → 97.7% → 98.4%. 한 장 약 1.3 초
- 틀린 2 장은 물건을 "nothing" 으로 답한 것 (다른 물건으로 착각한 건 없음)

<br>

## 4. 객관식 vs 주관식 (질문 형식)

| | 우리 학습 (lora_v1 · v2) | 규진님 `vlm_worker.py` (develop `f4a71ad`) |
|---|---|---|
| 질문 | "What is the main object in this image? Answer with exactly one of: can, plastic bottle, carton, nothing." | "What is this object?" + 답이 "The object is a" 로 시작 |
| 후보 | 단어 4 개 | 종류별 동의어 여러 개 (carton: carton, milk carton, juice box ...) |
| 학습 | LoRA | 없음 |

같은 eval_v2 128 장을 규진님 방식 그대로 (`vlm_worker.py` 를 불러와서) 채점:

| | 주관식 + 원래 모델 | 주관식 + lora_v1 | 주관식 + lora_v2 | **객관식 + lora_v2** |
|---|---|---|---|---|
| 캔 | 100% | 100% | 100% | **100%** |
| 페트병 | 97% | 97% | 97% | **97%** |
| 종이팩 | 60% (12 장을 캔으로) | 60% | 63% | **97%** |
| 빈 바닥 | 0% | 0% | 0% | **100%** |
| 전체 | 60.9% | 61% | 61.7% | **98.4%** |

- **LoRA 는 학습 때 받은 질문 형식에서만 효과가 남**. 눈 (비전 인코더) 은 고정하고 말하는 부분 (언어 모델 attention q · k · v · o) 만 고쳐서, "이 객관식 질문에는 이 단어로 답한다" 를 배운 것
- 주관식에서 빈 바닥이 0% 인 이유: none 동의어가 floor · carpet 2 개뿐이고 "The object is a floor" 가 어색해서 none 확률이 평균 2%, 최대 7%
- 객관식 질문은 핸드오프 v1.1 단계 2 · 3 에 정해진 것 (`vla/vlm_label_score.py`). 같은 시기에 규진님은 학습 없이 주관식으로 바꿈 (시연 첫 프레임 150 장에서 객관식 33% → 주관식 91%)
- 주관식용 `lora_v3` 는 18:35 에 시작했다가 바로 멈춤 (`runs/_stopped_lora_v3`). 로봇은 객관식으로 간다고 정리 → lora_v2 그대로 쓰면 됨

<br>

## 5. 팀 코드에 붙이기 (`feat/vlm-lora`)

| 파일 | 바뀐 것 |
|---|---|
| `perception/scripts/vlm_worker.py` | `--adapter <LoRA 폴더>`: 주면 peft 로 LoRA 를 불러와 객관식 질문으로 채점, 출력은 그대로 `can / bottle / carton / none`. 안 주면 기존 주관식 그대로 |
| `perception/scripts/vlm_node.py` | `--adapter` 또는 `$VLM_ADAPTER` 를 worker 로 넘김 |
| `mission/launch/mission.launch.py` | `vlm_adapter:=` 인자 |
| `vla/setup_vlm_env.sh` · `requirements_vlm.lock.txt` · `README.md` | `peft==0.22.0` |

- worker 를 vlm_node 처럼 돌려 eval_v2 시험: `--adapter` 98.4% (1.3 초), 옵션 없음 60.9% (기존 결과와 한 장 한 장 같음)
- 커밋 · 푸시 (내가): `1455a73` "add: vlm_node and vlm_worker.py", `2d0c436` "feat: add vlm"
- 규진님 요청으로 PR #50 은 `feat/integration` 으로 (충돌 없음). 그쪽에 새로 생긴 **box 종류는 `--adapter` 에서 안 나옴** (상자는 nothing → 모름 예상, 실물로는 미확인) 이라고 적음
- 가중치는 커밋하지 않음 (팀 규칙). `~/autobot_data/share/lora_v2_epoch_3.zip` (adapter_config.json + adapter_model.safetensors, 5.8 MB) 을 슬랙 프로젝트3-autobot 채널에 규진님께 전달
- 쓰는 법
  ```bash
  ros2 launch waffle_mission mission.launch.py fake:=none vlm_python:=$HOME/바탕화면/git/autobot-smrt-rycl/vla/.venv_vlm/bin/python vlm_adapter:=$HOME/autobot_data/vlm_train/runs/lora_v2/epoch_3
  ```

<br>

## 6. 저녁: `fake:=none` + VLM 시험 · costmap

### develop 에 새로 들어온 것 (규진님)
- `objects_layer`: 손목 D435 로 찾은 물체 (`/mission/object_map`) 를 전역 costmap 에 장애물로 넣음
- MPPI 후진 금지 (`vx_min` −0.08 → 0.0)
- `robot_body` 제외 구역 (collision monitor 에만)
- **chat 의 `stop` 명령이 빠짐** (`1c42cd0`): 멈출 때는 mission 창 Ctrl+C

### 막힌 것
- 빌드 에러 `No module named 'ament_package'`: ROS 를 source 안 한 창에서 빌드
- `fake:=none` 만 주고 띄워서 `vlm_python` 이 빠짐 → `INIT: START_CHECK no /perception/inspect (vlm_node)`
- VLM 을 넣고 다시 띄운 뒤에는 순찰 2 · 3 번째 지점이 60 초 시간 초과
- Nav2 만 다시 띄우면 `map → odom` 이 없음 (FSM 이 시작 위치를 알려 주지 않아서) → 2D Pose Estimate 필요
- `~/bags/vlm_1209_2010`: PATROL 시작 14 초 뒤 `PATROL: ARM_FAILED observe not reached` → INIT. **VLM 판정 (INSPECT) 까지 간 적은 아직 없음**
- 이 ROS (lyrical) 의 `ros2 bag record` 는 토픽 앞에 `--topics` 가 꼭 필요

### costmap 두께
| | inflation_radius | cost_scaling_factor | 비고 |
|---|---|---|---|
| 전역 (팀 기본) | 0.45 | 4.0 | 벽 옆 경로 붙음 때문에 12/4 에 키운 값 |
| 지역 (팀 기본) | 0.27 | 20.0 | 제자리 회전 반경 0.264 m 보다 커야 함 |
| 오늘 시험 | 전역 0.1 / 3.0, 지역 0.12 / 30.0 | | `~/nav2_params_thin.yaml` 사본을 `params:=` 로 |

- RViz 색: 하늘색 = 로봇 중심이 들어가면 부딪히는 구역 (`robot_radius` 0.17, inflation 으로 안 줄어듦), 분홍 고리 = inflation 비용
- `python3 -c ...` 로 만든 사본은 Nav2 를 다시 띄울 때 적용 · 계속 남음, `ros2 param set` 은 켜진 Nav2 에 바로 적용 · 끄면 사라짐
- 로봇 바로 밑에 생기는 원: LiDAR 가 observe 자세의 팔을 장애물로 보는 것으로 추정
- 두께를 아무리 줄여도 **위치가 틀어지면** (LiDAR 벽과 지도 벽이 15 도쯤 어긋남) 엉뚱한 곳에 벽이 생김

<br>

## 다음 할 일

- [ ] `fake:=none` + `vlm_adapter` 로 실제 INSPECT 까지 가 보기 (rosbag + `VLM_SAVE` 로 판정 사진 남기기), 320 × 320 잘라 보기에서도 점수 확인
- [ ] `ARM_FAILED observe not reached` 원인 찾기
- [ ] box (장애물 상자) 를 객관식 보기에 넣을지 팀과 정하기 → 넣으면 상자 사진 모아 다시 학습
- [ ] 규진님 시연 첫 프레임 150 장으로 lora_v2 도 채점 (같은 사진으로 91% 와 비교)
- [ ] costmap 값 · 시작 위치 · 경기장 안 물건 정리 후 정주행 다시
- [ ] 파이 절전 모드를 재부팅 후에도 꺼지게
