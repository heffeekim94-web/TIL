Date: 2026 Dec 9, Wednesday

## 오늘 배운 것
- 미션 모드 3 가지 (`mission.launch.py fake:=`): `all` 은 PC 혼자 순서만, `ai` 는 로봇 주행만 진짜 (판별 · 집기는 가짜 서버), `none` 은 전부 진짜. `ai` 로 주행 문제를 먼저 걸러야 `none` 실패를 AI 문제와 나눠 볼 수 있음
- Nav2 `Goal was in lethal cost` = 목표 칸이 장애물로 찍혀 있음. 시작 위치가 틀린 채로 달리면 엉뚱한 곳에 찍힌 장애물이 costmap 에 남음 → 시작 표시에 두거나 2D Pose Estimate 후 costmap 비우기
- costmap 두께 = `inflation_radius` (얼마나 멀리 칠할지) + `cost_scaling_factor` (얼마나 빨리 옅어질지). 로봇 몸 구역 (`robot_radius` 0.17) 은 줄어들지 않음. `ros2 param set` 은 켜진 Nav2 에 바로 · 끄면 사라짐, 사본 파일 + `params:=` 는 다시 띄울 때 · 계속 남음
- LoRA = 큰 모델은 얼려 두고 작은 덧붙임 (6.4 MB) 만 학습. 우리는 눈 (비전 인코더) 은 고정하고 언어 모델 attention 만 고쳐서, **학습 때와 같은 질문 형식으로 물어야** 효과가 남 (객관식 98.4% vs 주관식 61.7%)
- 학습 데이터에 없는 종류는 못 배움: lora_v1 은 빈 바닥 사진 0 장 → 빈 바닥 0%, 106 장 넣은 lora_v2 → 100%
- VLA (SmolVLA) 가중치 안의 VLM 은 `train_expert_only` 라 원래 모델과 똑같음 → VLM 판별에는 도움 안 됨
- 학습 사진은 한 장씩 찍기보다 bag 으로 녹화하고 흔들린 · 거의 같은 프레임을 빼고 고르는 게 빠름
- ROS lyrical 의 `ros2 bag record` 는 `--topics` 필수, 빌드는 ROS 를 source 한 창에서



<br>

## 오늘 한 것 

- 강의 자료: [프로젝트 3 발제 (노션)](https://app.notion.com/p/teamsparta/3-4252dc3ef51480a1b27bf5191d5eae3e)
- [VLM LoRA · 정주행 작업 일지 (12/09)](vlm_log.md)
- 팀 정주행: PC 미션 패키지 빌드 (`check_fsm.py` 통과) → pa06 로 `fake:=ai` 주행 (bag `~/bags/fullrun_1209_0942`), bag 분석으로 실패 원인 정리
- 어젯밤 학습한 `lora_v1` 결과 확인, 받은 VLA 가중치 · 사진을 VLM 에 쓸 수 있는지 확인
- observe 자세로 빈 바닥 · 세운 박스를 녹화해 nothing 사진 106 장 → `lora_v2` 학습 → eval_v2 98.4%
- 규진님 주관식 (동의어) 방식으로도 채점해 비교
- `feat/vlm-lora`: `vlm_worker --adapter` 옵션 추가, 커밋 · 푸시 (`1455a73`, `2d0c436`), PR #50 (→ `feat/integration`), 어댑터 zip 을 슬랙으로 규진님께 전달
- 저녁에 `fake:=none` + VLM + LoRA 로 주행 시험, costmap 두께 줄여 보기 (bag `~/bags/vlm_1209_2010`)



<br>

## 문제점
- 정주행: 종이팩 통 · 순찰 지점으로 경로를 못 만들고 (`Goal was in lethal cost`), 캔 통 앞에서 막힘 (`Failed to make progress`)
- 로봇이 시작 표시가 아닌 (0.57, 1.17) 에서 출발, 40 초 동안 위치가 틀림. `map→odom` 이 0.5 초 넘게 34 번 끊김
- lora_v1 은 빈 바닥을 거의 carton 으로 답함 (빈 바닥 0%)
- lora_v2 를 규진님 주관식 질문에 끼우면 효과 없음 (60.9% → 61.7%), 종이팩 60%
- 저녁 시험: `vlm_python` 빠져서 출발 못 함, `stop` 명령이 develop 에서 빠짐, 순찰 시간 초과, `ARM_FAILED observe not reached`
- costmap 이 너무 두꺼워 보임, Nav2 만 다시 띄우면 지도 위 위치 (`map→odom`) 가 없음



<br>

## 해결 방법

- 정주행 bag 을 지도 위에 그려 봄 → 경기장 안 지도에 없는 40 cm 물체 2 개 + 틀린 시작 위치 + 와이파이 지연. 다음엔 시작 표시 (0.55, 0.55, +X) 에 두고 물건을 치우기로
- 빈 바닥 · 세운 박스 · 벽 · 수거함을 observe 자세로 녹화 (`none_1209_1557`, `none_1209_1600`) → 106 장 골라 `train_v2` 로 다시 학습
- 질문 형식을 바꾸지 않도록 `vlm_worker.py` 에 `--adapter` 옵션: 주면 학습 때와 같은 객관식, 안 주면 기존 주관식 그대로
- VLM 가상환경에 `peft==0.22.0` 설치, setup · lock 파일에도 추가
- 저녁: `vlm_python:=` · `vlm_adapter:=` 를 넣어 다시 띄움, 멈출 땐 mission 창 Ctrl+C
- costmap: `~/nav2_params_thin.yaml` 사본 (전역 0.1 / 3.0, 지역 0.12 / 30.0) 을 `params:=` 로, 위치는 2D Pose Estimate 후 costmap 비우기



<br>

## 결과

- 정주행 FSM 흐름 (PATROL → INSPECT → CONFIRM → PICK → NAV_TO_BIN) 은 돌았고, 실패는 전부 주행 쪽

![정주행 bag 분석: 빨간 점 = 지도에 없는데 LiDAR 가 본 것, 파란 선 = 로봇 경로, X = 실패 지점](pic/fullrun_1209_bag.png)

- VLM eval_v2 (128 장) 결과

| | 캔 | 페트병 | 종이팩 | 빈 바닥 | 전체 |
|---|---|---|---|---|---|
| 학습 전 (객관식) | 87% | 97% | 50% | 3% | 56% |
| lora_v1 (객관식) | 100% | 97% | 100% | 0% | 70% |
| **lora_v2 (객관식)** | **100%** | **97%** | **97%** | **100%** | **98.4%** |
| 주관식 (규진님, 학습 없음) | 100% | 97% | 60% | 0% | 60.9% |
| 주관식 + lora_v2 | 100% | 97% | 63% | 0% | 61.7% |

![lora_v2 에 넣은 nothing 사진 (106 장 중 16 장, observe 자세)](pic/none_train_sheet.jpg)

- 레포 worker 시험: `--adapter` 98.4% (한 장 1.3 초), 옵션 없음 60.9% (기존과 같음)
- 로봇은 객관식으로 가기로 → lora_v2 (`~/autobot_data/vlm_train/runs/lora_v2/epoch_3`) 를 씀
- 저녁 주행에서는 아직 VLM 판정 (INSPECT) 까지 가지 못함



<br>

## 느낀 점

- 로라를 만들어서 다행히라는 팀.. ㅎㅎ 그럼 그 다음 버전이 필요하면 말해줘야 내가 더 훈련 시키는데.. 근데 그냥 미션 하면서 찍힌 사진 갖고 훈련 시키느라 굳이 서로에게 맡길 필요가 없어졌다. 역할이라는게 무의미해질때쯤 정말 프로젝트가 하기 싫어진다. 내 존재가 무의미해진다는 의미처럼 다라올때 사람은 혼란스럽다. 손 놓고 아무것도 안하게 되면 보는 눈도 있는데 내가 아무것도 안했다고 생각하게 되면 어떻게 하나 걱정도 된다. 그렇지만 난 아무것도 안하지 않았지. ㅎㅎ 난 공부했지~




<br>

## 할 일

- `fake:=none` + `vlm_adapter` 로 실제 INSPECT 까지 가 보기 (rosbag + `VLM_SAVE`), 물체 주변 320 × 320 으로 잘라 볼 때 점수 확인
- `ARM_FAILED observe not reached` 원인 찾기
- box (장애물 상자) 를 객관식 보기에 넣을지 팀과 정하기
- 규진님 시연 첫 프레임 150 장으로 lora_v2 도 채점
- 시작 위치 · 경기장 정리 · costmap 값 정해서 정주행 다시
- 파이 절전 모드를 재부팅 후에도 꺼지게
