Date: 2026 Dec 8, Tuesday

## 오늘 배운 것
- 로봇 안에는 컴퓨터가 둘: 라즈베리파이 (ROS, `colcon build`) 와 OpenCR (모터 · IMU 펌웨어). 파이를 다시 빌드해도 OpenCR 펌웨어는 그대로 → bringup 이 `no OpenCR (ID 200)` 로 멈추면 펌웨어를 PC 에서 다시 올려야 함 (`firmware/flash.sh`, IMU 보정값 포함)
- 모터 안에 저장되는 값 (모드 · Homing Offset) 은 펌웨어를 다시 올려도 남음 → 다른 사람이 바꾸면 따로 되돌려야 함
- 모터 빨간 불 = 과부하 보호로 스스로 멈춘 상태. bringup 이 켜진 채로 로봇을 들거나 손으로 돌리면 바퀴가 버티다 걸림 → 전원을 껐다 켜야 풀림. 옮길 땐 bringup 을 먼저 끄기
- LiDAR USB 가 순간 끊기면 `ttyUSB0` → `ttyUSB1` 로 바뀌어 bringup 이 `lidar stuck` 을 찍음 → `/dev/serial/by-id/...` 고유 주소로 지정하면 안 깨짐
- VLM 평가 사진은 실제 판별 순간과 같은 팔 자세 (SRDF `observe`) · 거리 (로봇 중심 0.45 m) 로 찍어야 함. 평가 사진은 학습에 절대 쓰지 않음
- 지금 하는 VLM 일은 YOLO 의 "분류" 부분만: 이미 아는 AI 에게 보기 4개 중 하나를 고르게 함. 라벨 단어 하나로 점수가 크게 바뀜 (milk carton 20% → paper carton 73%, 대신 박스를 종이팩으로 봄)
- VLM 은 "없음 (none)" 을 거의 답하지 않음 (확률 최대 0.05) → 물체 유무는 깊이로 판정하는 설계가 맞음
- 확신 기준: margin 0.2 (1등 − 2등) 는 과감, 확률 0.7 (FSM) 은 조심스러움 (틀림 0 개, 대신 40% 다시 보기)
- 와이파이 netplan: `password:` 와 `auth:` 를 같이 쓰면 안 됨, 비밀번호는 PC 에 저장된 값과 비교해 확인



<br>

## 오늘 한 것 

- 강의 자료: [프로젝트 3 발제 (노션)](https://app.notion.com/p/teamsparta/3-4252dc3ef51480a1b27bf5191d5eae3e)
- [VLM 평가 · 로봇 복구 작업 일지 (12/08)](vlm_log.md)
- 파이 와이파이를 새 와이파이 (`KANT_PA1_15F`) 로 옮김: SD 카드 netplan 직접 고침 (비밀번호 끝 두 글자 순서, `auth:` 줄) → 연결, 절전 모드 끔
- OpenCR 에 다른 펌웨어 (usb_to_dxl 계열) 가 올라가 bringup 이 멈춘 걸 찾음 → 팔 · 그리퍼 모터 설정을 12/5 값으로 되돌리고 팀 펌웨어 다시 올림 → BRINGUP READY, IMU z 9.81
- 그리퍼 크랭크 반대로 닫힘 · LiDAR 포트 바뀜 · 오른쪽 바퀴 과부하 (빨간 불) 를 하나씩 풀고, 좌우 바퀴 모터 설정 28 가지 비교 (설정은 같음)
- VLM 평가 세트를 observe 자세로 새로 찍음: eval_v1 118 장 → 누운 박스를 빼고 세운 박스 배경을 넣은 eval_v2 128 장
- 학습 없이 SmolVLM2 채점 8 번 (라벨 · 점수 방식 · 분할 비교) → 팀 라벨 (`carton`) 로 can 87% · plastic bottle 97% · carton 50%, 기록은 `feat/vlm-eval-v1` 브랜치 `docs/experiments.md` 에 올림
- 수용님 핸드오프 v1.1 을 노션 프로젝트 DB 에 새 페이지로 만들고 내가 하는 일에 ⭐ 표시
- 규진님이 받으라고 한 파일 3 개 (LogiCat SmolVLA 모델 zip · grid · combo) 확인 → 모델 zip 은 `model.safetensors` 가 깨짐 (CRC 오류), grid 프레임은 VLM 학습에 쓸 만함



<br>

## 문제점
- 파이가 새 와이파이에 안 붙음, 하루에 IP 가 세 번 바뀜 (10.2.150.186 → 10.2.170.82 → 10.2.170.98)
- bringup 이 `no OpenCR (ID 200)` 로 멈춤, 팔 모터 영점 · 모드가 바뀌어 있었음
- 그리퍼 값이 허용 범위 밖 (−0.026) 이라 READY 가 안 뜸
- LiDAR USB 가 순간 끊기며 `ttyUSB1` 로 바뀌어 카메라 · LiDAR 노드가 다 꺼짐
- 오른쪽 바퀴만 반복해서 빨간 불 (전류 5.44 A, 왼쪽의 30 배)
- 처음 사진을 stow 자세로 찍음 (실제 판별 자세와 다름)
- 채점: carton (초코에몽) 정답률이 낮고, 누운 박스는 깊이 필터를 통과해 VLM 이 종이팩 · 페트병으로 봄
- 로컬 팀 저장소가 16 커밋 뒤처진 채 최신 파일만 덮어써져 있었음



<br>

## 해결 방법

- netplan: `auth:` · `key-management` 줄 지우고 비밀번호를 PC 저장값과 "같음" 확인 후 꽂음. IP 바뀔 때마다 refresh (`~/.ssh/config` · `ROS_STATIC_PEERS` 수정)
- OpenCR: 통과용 펌웨어 상태에서 팔 ID 11~14 모드 3 · offset 0, 그리퍼 ID 15 offset −480 으로 되돌림 (백업 `~/autobot_data/pa06_servo_backup/`) → `IMU_ACC_BIAS="-134 -99 818" firmware/flash.sh` 로 팀 펌웨어
- 그리퍼: 전원 끄고 손으로 링크 일직선을 다시 넘겨 원래 쪽으로
- LiDAR: `ros_ws/start.sh lidar_port:=/dev/serial/by-id/...` (재부팅 후엔 다시 `ttyUSB0`)
- 오른쪽 바퀴: 전원 껐다 켜서 풀림 (양쪽 2.88 rad, 0.05 · 0.06 A). 들거나 옮길 땐 bringup 을 끄기로
- 팔을 `arm_controller` 액션으로 observe (0, −0.86, −0.38, 1.43) 로 옮겨 다시 촬영, stow 사진 90 장은 `practice_stow/` 로 따로 보관
- 로컬 저장소: `git stash -u` → `git pull` → `git stash drop`



<br>

## 결과

- 파이: `KANT_PA1_15F` 연결, 신호 −41 dBm, 핑 평균 18~26 ms (최대 47~86 ms)
- 로봇: 팀 펌웨어 다시 올림 (CRC OK, OpenCR ID 200 응답), BRINGUP READY, 손목 영상 15.2 Hz
- 평가 세트 eval_v2: can 31 · plastic bottle 30 · carton 30 · none 37 (세운 박스 15 포함)
- 채점 (eval_v1, 사진 전체, margin 0.2):

| 라벨 · 설정 | can | plastic bottle | carton | 상자 5 장 (누움) |
|---|---|---|---|---|
| milk carton, sum | 90% | 67% | 20% | 페트 2 · 캔 1 · 보류 2 |
| paper carton, sum | 90% | 93% | 73% | 전부 종이팩 ❌ |
| paper carton + cardboard box | 87% | 97% | 53% | 박스 4 · 보류 1 |
| `--no-split` | 100% | 0% | 0% | 전부 캔 (못 씀) |
| **carton (팀 라벨)** | **87%** | **97%** | **50%** | 보류 4 · carton 1 |

- 팀 라벨 + FSM 기준 (확률 0.7): 물품 91 장 중 맞음 53 · 틀림 0 · 보류 38
- 종류별 90% 기준을 넘는 설정 없음 → 단계 3 (LoRA 추가 학습) 필요. carton 이 가장 약함

![eval_v2 평가 세트: 종류별 4 장 (observe 자세, 손목 D435)](pic/eval_v2_sheet.jpg)



<br>

## 느낀 점

- 그래도 간단한 일이 없진 않아서 좋네.



<br>

## 할 일

- 학습용 사진 `train_v1`: LogiCat grid 프레임에서 에피소드마다 몇 장씩 뽑기 (사용 허락 확인), none · 세운 박스 사진 약 50 장 직접 찍기
- 학습용 환경 (`.venv_vlm` 복사 + peft · trl · datasets) · LoRA 학습 스크립트
- 학습 후 같은 eval_v2 로 다시 채점해 carton 50% → ? 비교
- 팀에 정할 것: 라벨 표현, `cardboard box` 후보, 확신 기준 (margin 0.2 vs 확률 0.7), 박스를 항상 세우는지
- LogiCat 모델 zip 다시 받기 (체크섬 확인)
- 정혁님께 제안: LiDAR 기본 포트를 고유 주소로
