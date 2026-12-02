date: 2026.12.01

# 분리수거 정책 시뮬 시험 일지 (12/01)

> 작성: 김혜민 · 2026-12-01 (화)
> 강의 자료: [분리수거 미션 실습 가이드 (드라이브 PPT)](https://drive.google.com/file/d/1k4r-39kdOHZAh3WzW0jv6dn3ulfBkljO/view) · [실습 저장소 (GitHub project3-recycling-policy-lab)](https://github.com/SpartaPA/project3-recycling-policy-lab)
> 폴더: `~/바탕화면/git/project3-recycle-sim` (git 저장소 아님)

오늘은 **판단 정책을 임의로 짜서, 가상 환경에서 주문부터 수거함 확인까지 한 회차를 처음부터 끝까지 돌려 본 날**이에요.

- 시뮬 연습장을 튜터님 교안 5쪽 구조 (`project3/` · `src/learning/`) 로 새로 시작. 가상 환경 (`sim/`) 만 남김
- 환경이 바뀔 거라고 해서 받침대 · 태그 대신 바닥 pickup zone (노란 테이프) 으로 바꿈
- 판단 정책 VERSION 1 = 노션 `policy.py` 예시안 + 기준 높이를 mission.json 크기 (세움 · 눕힘) 로
- 한 회차 결과: 집음 2 · 보류 3 · 실패 1 (병을 종이팩 수거함에). 이동 · 집기 · SmolVLA · 확인은 아직 가짜
- 시뮬 로봇을 새 xacro (RM-X52 팔) 로 바꾸고, 회차마다 기록 폴더를 남기게 함
- 회차 분석: 눈 (깊이 · 위치) 은 정확, 문제는 SmolVLM2 자신감 · 높이 감점 폭 · 낱말 목록
- 실제 이동은 순간이동이 아니라 SLAM + Nav2 로 해야 함을 정리
- 다음: 실제 로봇에서도 실행되는지 확인

<br>

## 1. 새로 시작한 구조

| 위치 | 하는 일 |
|---|---|
| `mission.json` | 공용 미션 설정 (zone · 수거함 태그 · 물건 크기). 시뮬과 로봇 코드가 같이 읽음 |
| `sim/` | 가상 환경: 경기장 · 수거함 · zone 테이프 · 쓰레기 · 로봇 · D435 |
| `project3/chat.py` | 터미널 주문 → `runs/orders.json`, "지금 어디까지 했어?" → `events.log` 로 답 |
| `project3/final_run/mission.py` | Trial: travel · observe · identify · pick · place · verify · log |
| `project3/final_run/perception.py` | zone 안 쓰레기 찾기 · 높이 · SmolVLM2 설명 (SmolVLA 는 아직 고정값) |
| `src/learning/policy.py` | 판단 `decide()` → execute / hold / reobserve |
| `src/learning/actions.py` | 행동 후보 형식 · 범위 검사 (차체 속도 · 관절 · 열림값) |

- 예전 연습 코드 (태그 찾기 · 측정값 규칙 v0/v1) 는 참고용으로 루트에 남김
- 정책 버전 규칙: `policy.py` ↔ `plan_diagram/plan.png` 짝. 바꿀 땐 `policyN.py` ↔ `planN.png` 로 남기고 새 VERSION

![전체 흐름 (policy VERSION 1)](pic/plan_v1.png)

<br>

## 2. 미션 v1 (임의) — pickup zone

- zone 3개: 바닥 노란 테이프 40 × 40 cm, 태그 없이 맵 좌표로만 앎
- zone 마다 쓰레기 1~3개, 서로 1~2 cm, 세우거나 눕힘 (반반)
- 로봇은 zone 중심에서 0.6 m 앞에 서서 봄. 수거함은 한 벽에 한 줄 (태그 10 캔 · 11 페트 · 12 종이팩)

![zone 배치 (layout seed 11~13)](pic/zone_layouts.png)

<br>

## 3. 판단 정책 VERSION 1

- 노션 예시안 그대로, 기준 높이만 바꿈: 물건을 눕히기도 하니까 종류마다 높이 구간 두 개 (세움 = 높이, 눕힘 = 지름 · 옆면)
- 구간 밖 높이는 `((차이) / 0.015)²` 로 감점 (교안 45쪽 식), 1등과 2등 점수 차 < 2.0 이면 애매 → 다시 보기, 2번 넘으면 `hold`
- 열림값 0.012~0.019 m 안일 때만 `execute`

<br>

## 4. 한 회차 시험 (layout 11 · seed 3)

```bash
python3 project3/chat.py "재활용품 분리수거해 줘"
HF_HUB_OFFLINE=1 $ISAAC_LAB_PYTHON project3/final_run/mission.py --layout-seed 11 --seed 3 --headless
```

- 결과: **집음 2 · 보류 3 · 실패 1**
- 실패: zone 3 에서 선 병을 "a yellow cube" → 종이팩으로 판단해 수거함 12 에 넣음
  - 추정 원인 (확인 필요): 쓰레기 간격이 1~2 cm 라 자른 사진에 옆 노란 종이팩이 같이 들어감
- 보류: 캔 · 눕힌 물건을 SmolVLM2 가 잘 못 가림 ("gray cylinder and a white block") → 점수 차가 작아 다시 보기 2번 후 `hold`
- 참고: 앞서 60장 트라이얼에서 맞게 집음 22 · 잘못 집음 0 · 다시 관측 38

![회차 끝난 뒤 위에서 본 모습](pic/top_after_episode.jpg)

<br>

## 5. 로봇 모델 · 회차 기록

- 11/27 에 xacro 를 RM-X52 팔 · LDS-03 메시로 바꿨는데, 시뮬은 아직 11/26 `waffle.usda` 를 쓰고 있었음
  → `sim/make_robot.py` 로 새 xacro 에서 `sim/robot/` 을 만들어 `scene.py` 가 그걸 쓰게 함. 위 회차가 새 모델 첫 회차
- 회차마다 폴더를 따로 남김: `runs/<월일>_<시분>_layout<지도>_seed<배치>/` (같은 분이면 `_2`)
  - 안에 `truth.json` · `orders.json` · `events.log` · `top_after.png` · `zoneN_lookM/` (rgb · 상자 그림 · depth · 판단 결과 · 자른 사진)
  - `runs/` 바로 아래 `events.log` · `orders.json` 은 "지금 회차" 용 (chat.py 진행 질문 · 실시간 보기), 회차가 끝나면 폴더로 복사
- 위 회차 (`1201_1707_layout11_seed3`) 는 이 기능 전에 돌려서 마지막 관측 (zone 3, 3번째) 사진만 남음. 나머지 관측은 `events.log` 숫자로만 있음

![zone 3 마지막 관측: 흰 캔 · 노란 종이팩](pic/zone3_look3_boxes.png)

<br>

## 6. 회차 분석 (1201_1707, 66초)

물건 14번 관측을 정답 (`truth.json`) 과 비교했어요.

| 무엇 | 결과 |
|---|---|
| 높이 | 실제와 거의 0 mm 차이, 가장 큰 게 −2 mm (선 병) |
| 위치 | 1~3 cm 차이 (카메라 쪽 겉면을 재서 조금 앞으로 나옴) |
| 개수 | zone 마다 모두 맞음 |
| SmolVLM2 점수 1등 = 정답 | 11 / 14 |
| 설명 라벨에 정답 종류 있음 | 9 / 14 |
| 1등 − 2등 점수 차 | 0.12 ~ 1.9 (MARGIN 2.0 보다 작아 거의 다 다시 보기) |
| 다시 보기 6번 중 결과가 바뀐 것 | 1번 |
| 시간 | 66초 중 약 53초가 perception (관측 7번 × 7~9초, 매번 SmolVLM2 를 새로 불러옴) |

- 눈 (깊이 · 위치) 은 잘 봄 → 판단이 틀린 건 눈 탓이 아님
- 눕힌 병을 "gray cylinder" 라고 했는데 내 낱말 목록이 cylinder 를 캔으로 읽음
- 잘못 집은 병: 병 높이 0.094 m 는 세운 종이팩 최대 (0.078 m) 보다 1.6 cm 높은데, 감점 폭 0.015 m 가 넓어서 0.6점만 깎임. 0.08 m 넘는 건 세운 병뿐인데 그걸 못 씀
- 눕힌 물건은 종류와 상관없이 0.026~0.030 m 라 높이로는 못 가림
- 같은 자리에서 조금만 흔들어 다시 찍으니 SmolVLM2 답이 비슷함

고칠 후보 (아직 안 함):

| 어디 | 무엇 |
|---|---|
| 정책 VERSION 2 | 높이 감점 폭을 측정 정확도에 맞게 좁히기 (예: 0.005 m) |
| 정책 VERSION 2 | MARGIN 을 SmolVLM2 점수 크기에 맞게 낮추기 |
| perception | 자른 사진에서 그 물건 아닌 픽셀을 깊이로 지우기 · "cylinder → 캔" 매핑 빼기 · SmolVLM2 한 번만 불러 두기 |
| mission | 다시 볼 때 zone 의 다른 자리에서 보기 |

분석은 노션 프로젝트 노트 "프로젝트3 시뮬 회차 분석 · 1201_1707 layout11 seed3" 에도 남김.

<br>

## 7. 실제로는 SLAM + Nav2

지금 시뮬의 `travel()` 은 순간이동 (가짜). 튜터님 교안 · 평가표 기준으로 실제는 SLAM 으로 지도를 만들고 Nav2 로 가야 해요.

| 단계 | 지금 (시뮬) | 실제 |
|---|---|---|
| 지도 | `layouts.json` 좌표를 그대로 앎 | 처음 한 번 Cartographer + teleop 으로 지도 저장 |
| zone · 수거함 위치 | `mission.json` 좌표 | 그 지도 좌표계로 다시 정함 |
| 내 위치 | 시뮬이 앎 | AMCL (라이다 + 지도) |
| `travel(zone)` | 순간이동 | Nav2 NavigateToPose → 도착 · 실패 · 취소 결과를 events.log 에 |
| 수거함 앞 | 좌표로 순간이동 | Nav2 로 근처까지 + AprilTag 로 마지막 몇 cm 맞추기 |

- 시뮬에서도 쓰려면 `/scan` · `/odom` · `/tf` · `/cmd_vel` 이 필요한데 지금 `scene.py` 는 ROS 와 연결이 없음. waffle 저장소의 Isaac ↔ ROS 연결 코드를 가져다 붙이는 방법을 생각 중 (아직 안 함)

<br>

## 다음 할 일

- [ ] 실제 로봇에서 같은 흐름이 실행되는지 확인
- [ ] 정책 VERSION 2: 높이 감점 폭 · MARGIN 조정 (`policy2.py` ↔ `plan2.png`)
- [ ] 자른 사진에서 옆 물건 지우기 (깊이 마스크), "cylinder → 캔" 매핑 빼기
- [ ] 시뮬을 ROS 에 연결 → 시뮬에서 SLAM · Nav2 로 `travel()` 바꾸기 → 실물 (pa06) 에서 같은 명령
- [ ] 가짜 → 진짜: SmolVLA 행동, 팔 집기, 수거함 재관측
- [ ] 12/2 정식 발제 듣고 mission.json · 순서 맞추기
