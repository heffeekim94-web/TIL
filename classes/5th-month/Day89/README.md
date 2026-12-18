Date: 2026 Dec 10, Thursday

## 오늘 배운 것
- 띄우는 순서가 중요함: 실물은 파이 bringup → `/scan` 확인 → Nav2 → bag → mission, 시뮬은 Isaac ▶ 재생 (`SIM READY`) → `start.sh mode:=virtual` → Nav2 → mission. Nav2 가 TF 보다 먼저 뜨면 목표를 거절함
- costmap 색: 하늘색 = `robot_radius` (로봇 중심이 들어가면 몸이 닿음), 분홍 = inflation. inflation 은 제자리 회전 반경 (0.264 m) 보다 커야 함
- 파이는 RTC 가 없어서 배터리로 껐다 켜면 시계가 돌아감 → GitHub SSL · ROS 시간이 깨짐 (`sudo date -s`, chrony)
- VLA v4 는 지시문 (`pick up the ...`), 관절 OFFSET, 시작 자세가 v3 와 달라서 미션 `vla_node` 를 그대로 못 씀. 드라이런 = 안 움직이고 출력만 확인
- 잡았는지는 무게보다 그리퍼 힘 (effort) 으로 보는 게 맞음 (빈 캔은 무게 확인이 안 됨)
- `fake:=ai` 는 가짜 인지가 종류를 정함 → VLM 판정을 보려면 `fake:=none`
- Isaac + VLM + VLA 를 같이 돌리면 GPU 가 바빠서 카메라가 1.5 Hz 까지 떨어짐, Isaac LiDAR 는 0.4 m 안을 못 봄
- Nav2 ObstacleLayer 는 시간으로 지우는 기능이 없어서, 바닥 점으로 raytrace 해서 지움
- VLM (SmolVLM2) 은 RGB 만 봄. 가중치에 깊이 정보는 없음



<br>

## 오늘 한 것 

- 강의 자료: [프로젝트 3 발제 (노션)](https://app.notion.com/p/teamsparta/3-4252dc3ef51480a1b27bf5191d5eae3e)
- [정책 · VLA v4 · 시뮬 시험 일지 (12/10)](policy_log.md)
- 규진님 `feat/integration` FSM 을 pa06 로 `fake:=none` 주행 (bag `~/bags/integ_1210_1044`), VLM 판정 7 / 7 정답
- bag 분석 → 재활용품을 밟는 이유 정리, `feat/policy-object-avoid` 브랜치에서 costmap · 진척 없음 판정 고침
- 수용님 VLA v4 (`teleop_v4_0_s20k`) 로 pa06 실물 캔 집기 3 / 3, 미션 `vla_node` 에 v4 방식 옮김
- Isaac 시뮬로 미션 전체 (VLM + VLA) 를 돌리며 FSM · Nav2 · localizer 고침 (스무더, depth guard, gaze, 수거함 조준, depth_layer)
- lora_v2 가 세움 · 누움을 구분하는지 확인
- 커밋 · 푸시 (`feat/policy-object-avoid`): `9f24ee4`, `5ff3caa`, `aad1048`, `fb82ea3`, `3e2cdf2` ~ `bdbd626`



<br>

## 문제점
- 아침에 파이 IP 가 또 바뀜 (`.98` → `.75`), Nav2 가 `map` TF 없이 켜져 멈춤
- 파이 URDF 가 옛것이라 observe 자세가 안 됨, 파이 시계가 틀려 `git pull` 이 SSL 오류
- 로봇이 재활용품을 밟고 다니고, 좁은 틈에서 30 ~ 37 초씩 버팀 (NO_PROGRESS 7 번)
- 처음엔 PC 에 VLA 모델이 없었고, v4 는 미션 `vla_node` (v3) 와 맞지 않음
- 실물 미션 중 배터리 방전
- 시뮬: 벽을 스치는 경로, 위치 착각으로 후진 반복, 코너에서 맴돌기, 옆 물건을 두고 멀리 감, 수거함 앞 15 cm 에서 막힘
- 20:08 시험: 집기 1 / 3, 수거함 0, rosbag 안 켬



<br>

## 해결 방법

- `~/.bashrc` 의 `ROS_STATIC_PEERS` 수정 후 창마다 `source ~/.bashrc`, 순서대로 다시 띄움
- 파이에서 로봇 쪽 패키지만 다시 빌드, `sudo date -s` 로 시계 맞춤
- 원칙 "밟느니 돌아간다": 전역 inflation 0.45 / 4 → 0.28 / 10, `movement_time_allowance` 6, `NO_PROGRESS_S` 15 초
- v4 실행 방식 (청크 통째로 · OFFSET · 다듬기 · 어댑터 검사 · 시작 자세) 을 `vla_node.py` 에 옮김, 잡기 판단은 effort
- 스무더 `w_data` 0.5, D435 깊이로 멈추기 (`/perception/depth_obstacles` → collision_monitor)
- FSM: 목표 0.12 m 안이면 도착, 0.6 m 안 후보 먼저, 카메라가 목표를 보며 이동, 수거함은 근처에서 팔로 조준, `NEAR_ROBOT` 0.24
- 지역 costmap 에 `depth_layer` + 바닥 점으로 지우기, `vla_chunks` 인자 추가



<br>

## 결과

- 실물 VLM 판정 7 / 7, 시뮬 탐색 3 / 3 정답
- VLA v4 실물 캔 집기 3 / 3 (무거운 캔은 무게 확인도 True)

![VLA v4 로 무거운 캔 집기 (손목 카메라, 청크 0 ~ 4)](pic/vla_v4_heavy_can.jpg)

- 20:08 시뮬: 페트병만 집음 (1 / 3), 수거함 0. 원인은 수거 단계에서도 켜진 "팔 들고 확인", 8 청크로 모자란 VLA 접근, Isaac LiDAR 0.4 m 사각지대 (`DOCK_FAILED`)
- lora_v2 는 세움 · 누움 모두 종류는 맞히지만 자세는 답하지 못함 (보기에 없음)



<br>

## 느낀 점

- 그래도 제일 의미이쓴ㄴ 일.. 노가다지만 이것이야말로 정확한 짚음을 행동할 수 있는 길. 그래도 이런거라도 있어야 몸이 좀 움직이지 않나?



<br>

## 할 일

- "팔 들고 확인" 은 탐색 단계에서만
- DOCK: LiDAR 가 `inf` 면 AMCL 거리로 멈추기
- `vla_chunks:=12` 로 시험
- 위치가 틀렸을 때 알아채고 멈춘 뒤 다시 위치 잡기
- 실물로 depth guard · depth_layer 확인 (rosbag 꼭)
- lora 세움 · 누움 학습 (grid_carton 폴더 포함)
