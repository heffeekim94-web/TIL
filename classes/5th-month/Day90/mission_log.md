date: 2026.12.11

# Turtle Ninja 미션 FSM · 수거함 DOCK · develop 합치기 일지 (12/11)

> 작성: 김혜민 · 2026-12-11 (금)
> 강의 자료: [프로젝트 3 발제 (노션)](https://app.notion.com/p/teamsparta/3-4252dc3ef51480a1b27bf5191d5eae3e)

오늘은 **Isaac 에서 미션 3 / 3 을 처음 성공하고, 같은 코드로 실물 2 / 3 까지 간 뒤, "포기 없는 재시도" 와 develop 기능을 내 브랜치에 합친 날**이에요.

- 직진 주행 · 파이카메라 AprilTag DOCK · VLA 1.0 배속을 넣고 Isaac 회차 **3 / 3 성공** (약 13 분 30 초, bag `~/bags/sim_1211_1033`)
- 실물 pa06 회차 **2 / 3** (pet · carton 성공, 5 분 36 초, bag `~/bags/real_1211_1111`). 집기는 첫 시도에 4 청크 (약 19 초)
- 실물 문제: 벽 밑 후보를 bottle 로 판별, can 기억 지움, 직진 뒤 제자리 회전에서 벽 충돌, 마지막 can 포기
- 수거 단계는 **포기 없이** 끝까지 (5 초 뒤 다른 방향 자리에서 다시), 돌기 전에 주변 확인
- develop 에서 5 가지 (Spin 뺀 BT, EKF, 칸 정면 줄 + DOCK 0.30 m, IK 놓기, 잡기 판정) 를 가져와 합침
- 저녁: 방해 상자 시험, `mission_fsm.py` 정리, RAG 를 VLM 종류 판별에 쓰는 방법 정리
- 커밋 · 푸시 (`feat/policy-object-avoid`): `be8f5ab`, `844cb4d`, `6689e76`

<br>

## 1. 오전 Isaac: 3 / 3 성공

- **직진 주행**: 목표까지 전역 costmap 직선이 비어 있으면 FSM 이 한 번 돌고 쭉 직진 (최대 2.0 m, 0.22 m/s). LiDAR 로 앞 0.35 m 를 보고 막히면 Nav2 로 넘김
- **파이카메라 AprilTag DOCK**: Isaac 수거함 칸 안 뒷벽에 tag36h11 (can 30 · pet 31 · carton 32, 0.0488 m) 이 붙어 있음
  - OpenCV 4.6 aruco + solvePnP 로 거리만 씀 (태그 쪽으로 틀면 can 칸에서 칸막이로 감)
  - 회색 벽 위 흰 테두리를 먼저 잡고 태그를 버리는 문제 → `minMarkerDistanceRate=0.02`
  - 거리 원천: 태그 → 앞 LiDAR → 마지막 측정값 − odom 이동 거리 (Isaac LiDAR 는 0.4 m 안을 못 봄)
- VLA 속도 1.0 배 (`vla_speed` 인자), `vla_chunks` 12, MPPI `vx_max` 0.22
- 결과: 탐색 can · carton · bottle 모두 1.00, 집기 3 개 모두 첫 시도, DOCK 은 태그 2 번 · 바퀴 거리 1 번, 직진 9 번 모두 성공

## 2. 실물 pa06: 2 / 3

- 파이 IP 가 또 바뀜 (`.75` → `.93`) → PC `ROS_STATIC_PEERS` 는 `.93`, 파이 쪽 `ROS_STATIC_PEERS` 는 옛 PC 주소 (`10.2.15.136`) 라 `10.2.170.61` 로 바꿈
- 실물 지도는 규진님 SLAM 지도 `maps/map_6_arena.yaml` (waypoints 기준)

![실물 INSPECT 사진 5 장 (#4 는 벽 칸막이 밑인데 위에 찍힌 병 때문에 bottle 로 판별)](pic/real_inspect_1211.jpg)

| 잘 된 것 | 내용 |
|---|---|
| 집기 | pet · carton 첫 시도에 4 청크, 약 19 초 (시뮬은 약 50 초) |
| 직진 | 11 번 중 10 번 성공 |
| 실물 태그 DOCK | carton 칸에서 태그로 0.376 m 정확히 멈춤 |
| VLM | 진짜 물체는 can · bottle · carton 모두 1.00 |

- 문제
  - 벽 칸막이 밑 후보 (0.66, 1.10) 를 bottle 로 판별 → can + pet + pet 으로 세서 탐색이 일찍 끝남 (carton 은 SCAN 에서 다시 찾음)
  - can 이 보여야 하는 범위 안인데 1 초 동안 5 번 안 잡혀서 기억에서 지움 (왜 안 잡혔는지는 사진이 없어 확인 못 함)
  - 직진 뒤 목표 방향으로 제자리 150° 회전 → 벽이 0.19 ~ 0.21 m, 와플 뒤 모서리는 약 0.24 m 를 쓸어서 닿음 (회전 전 주변 확인이 없었음)
  - 마지막 can: 앞이 막혀 Nav2 로 넘겼지만 30 초 진척 없음 → 한 번 실패로 blacklisted → 집으로
  - pet DOCK 에서 LiDAR 가 처음부터 0.204 m (원인 확인 못 함)

## 3. 포기 없는 재시도 · 회전 전 확인

- 수거 단계 실패 (GOTO 실패, APPROACH 실패, PICK_FAILED, 놓기 실패) → `retry_later`: 5 초 (`RETRY_WAIT`) 뒤 다시, 시간 제한 없음
- 다시 갈 때는 다른 방향 자리부터 (`tries % 방향 수`), 고를 때는 (실패 횟수, 거리) 순
- 모두 대기 중이면 가장 빠른 것까지 기다림. `--give-up N` 을 주면 예전처럼 N 번 뒤 포기 (가짜 환경 시험용)
- `turn_clear()`: 돌기 전에 차체 둘레 0.26 m 안에 LiDAR 점이 있으면 안 돎 → 출발 전이면 Nav2 로, 도착 뒤면 회전 생략
- 움직이는 장애물: FSM 이 직접 주행할 때 막히면 멈추고 5 초 기다린 뒤, 안 비키면 Nav2 로

## 4. develop 과 비교해서 가져온 것

| 가져온 것 | 내용 |
|---|---|
| Spin 뺀 BT | `navigate_to_pose_no_spin.xml`, BackUp 만 |
| EKF | `ekf.yaml`, 파이 `robot.launch.py` 에 `odom_tf` 인자가 있어야 함 |
| 칸 정면 줄 + DOCK 0.30 m | 멈추는 거리는 develop 기준, LiDAR 가 inf 면 우리 태그 → odom 거리로 대신 |
| IK 놓기 | 팔 축에서 0.30 m 까지 닿음 (0.32 m 는 못 닿음), 새 SRDF (carry · drop · place_can_low) |
| 잡기 판정 | 2 단계 판정 + 선 병 무게 판정 + 그리퍼 닫기 −0.010 |

- develop `turn_clear` 와 이름이 겹쳐서 develop 것은 `turn_clear_by` 로 바꿈
- DOCK 보완: 남은 거리는 늘어나지 않게 (새 값이 "마지막 값 − odom 이동" 보다 크면 작은 쪽), 1.5 초 동안 5 mm 도 못 가면 닿은 걸로 보고 멈춤 (`DOCK_STALLED`)
- v8 다중 물체 VLM 은 가중치가 저장소 · PC 에 없어서 못 씀 (규진님께 받아야 함)
- 가짜 환경 9 개 시나리오 통과 (`check_fsm: OK`)

## 5. 오후 · 저녁 Isaac

- Isaac 에서 수거함을 밀어 버림: 정면 직진 마지막 구간에서 Isaac LiDAR 가 0.4 m 안을 못 봐서 → 위 DOCK 보완
- 페트가 캔 칸에 들어감: lora_v2 는 실물 사진으로 학습해서 Isaac 페트를 can 0.96, carton 1.00 으로 틀림
- 캔 칸 주차: 칸막이 앞까지 똑바로 간 뒤 팔만 −30° 돌려 넣는 방식으로 바꿈. 하지만 내가 생각한 측면 주차는 develop `side_dock` (−90° 로 서서 왼쪽 면을 칸막이에 나란히, 팔 +90°) 이었음
- 방해 상자 시험 (`sim_disturb_1211_1733`): 하나도 못 넣음
  - `fake:=ai` 는 집기를 가짜로 하는데 그리퍼 판정은 Isaac 진짜 그리퍼라 매번 빈손
  - 미션에 넣은 정답표 좌표가 실제 Isaac 배치 (`objects.json`) 와 달랐음 → 없는 곳에 물건이 있다고 뜸
  - `auto_confirm:=true` 라 컨펌 없이 집음, 방해 상자 하나는 경기장 밖에 놓임
- 다음 Isaac 환경: map_6 지도 (Isaac 벽과 89% 가 8 cm 안에서 겹침), 물체 3 개 무작위 (페트는 무늬 있음 · 없음 중 하나), P2 선반 상자 (`sim/assets/shelf`, 20.7 cm) 를 방해물로, 정답표는 `objects.json` 에서 자동으로, 진짜 VLA, 컨펌 직접
- 20:00 회차: 물체 3 개를 모두 맞는 종류로 알아보고 다 넣음

## 6. `mission_fsm.py` 정리

- 안 쓰는 것 지움: `stalled()` · `T_PROG` (포기 없음으로 늘 False), `move_joints()`, `laps` → 2,393 줄 → 2,359 줄
- 맨 위 설명을 지금 동작 (두 단계 흐름, 상태별 한 줄, 원칙) 으로 다시 쓰고, 상수 6 묶음 · 함수를 상태별 섹션으로 나눔
- docstring 이 없는 함수에 모두 짧은 설명을 넣음

## 7. RAG 를 어디에 쓸까

- RAG = 답하기 전에 비슷한 자료를 먼저 **검색**해서 같이 보여 주는 방식. LoRA 가 "모델 머리를 고치는 것" 이면 RAG 는 "참고서를 펴 주는 것"
- 우리 프로젝트에서 맞는 자리는 **INSPECT 종류 판별**: 정답 붙은 사진을 임베딩 (벡터) 으로 저장해 두고, 새 사진과 가장 비슷한 k 장의 정답으로 투표하거나 VLM 에 예시로 붙임
- 재료: `train_v2` 1,606 장 (can · carton · bottle 500 장씩 + none 106), 채점은 `eval_v2` 128 장. VLA 학습 데이터의 첫 프레임도 observe 각도라 좋은 재료 (원본은 받아 와야 함)
- 용량 · 속도는 전부 PC 쪽, 창고는 수 MB, 검색은 1 ms 안팎 (계산값). 먼저 오프라인으로 lora_v2 와 비교

## 다음 할 일

- [ ] 캔 칸을 develop `side_dock` 방식으로 바꿀지 정하기
- [ ] 물체 긴 축 기준 주차 (A: 옆에 주차하고 돌아서 집기 / B: 앞에서 수직으로 다가가기 먼저) 정하기
- [ ] Isaac 시험 환경 고치기 (map_6, 무작위 배치, 선반 상자, 정답표 자동, 진짜 VLA)
- [ ] RAG 오프라인 비교 (kNN · RAG + VLM · lora_v2)
- [ ] 실물로 DOCK · 태그 확인 · 장애물 대기 · 잡기 판정 확인
- [ ] 파이에 새 `robot.launch.py` 받기 (EKF)
- [ ] 벽 후보 중복 판별 (탐색 완료를 종류 3 가지로 세기), 기억 지우는 범위 줄이기
