date: 2026.12.29

# Turtle Ninja pa06 경기장 지도 · AMCL 주행 일지 (12/29)

> 작성: 김혜민 · 2026-12-29 (화)
> 강의 자료: [23강 미니과제 · 터틀봇 3대 편대 주행과 충전 후 복귀 (드라이브 PDF)](https://drive.google.com/file/d/1RVaVaEXzHmnwWq1p5cnc5qfEenlVwZRD/view)

오늘은 **경기장 지도를 0.05 로 새로 만들고, 그 지도 위에서 AMCL + MPPI 로 처음 달려 본 날**이에요.

- 어제는 Cartographer 로 지도를 새로 그리면서 달림 → 원래 하려던 건 "저장된 지도 + AMCL"
- Cartographer 를 이동량 (`odom`) 계산에만 쓰는 `odom.launch.py` 를 추가해 AMCL 을 쓸 수 있게 됨
- 기본 지도 `room1` 은 다른 장소였음. 경기장 지도 `arena_slam_005` 를 새로 저장 (0.05)
- 지도가 자꾸 밀린 유력한 원인은 대칭인 경기장에서 생긴 잘못된 루프 클로저. 설정 두 개를 바꾼 뒤 깨끗하게 나옴
- 첫 목표는 도착 (37 초), 두 번째 목표는 실패. AMCL 이 위치를 잃음
- 23강 미니과제 준비로 pa06 라즈베리파이 상태를 점검

<br>

## 1. 23강 미니과제와 팀 미션 (12/29 ~ 12/30)

- 과제: 터틀봇 3 대가 간격을 지키며 달리고, 배터리가 낮은 로봇만 빠져 충전 위치로 갔다가 다시 합류
- 꼭 지킬 조건: 주행 기능 (Cartographer · Nav2 · 간격 유지 · 배터리 감시) 은 모두 각 라즈베리파이에서, 노트북은 Open-RMF 관제만
- 관제 통신이 끊기면 라즈베리파이가 스스로 안전 정지
- 팀 미션: ① HW 구성 ② 라즈베리파이 SLAM · NAV 파라미터 ③ 네트워크 구성 협의

| 네트워크 | 장점 | 단점 |
|---|---|---|
| 별도 공유기 | IP 고정, 노트북을 꺼도 유지 | 공유기와 전원 필요 |
| 노트북 핫스팟 | 공유기가 필요 없음 | 노트북이 꺼지면 같이 끊김 |

- 와이파이 망과 인터넷은 별개. 주행 중 ROS 통신에는 망만 있으면 됨
- 인터넷이 없으면 파이 시계가 틀어질 수 있음 → 노트북을 시간 서버로

## 2. pa06 라즈베리파이 점검

| 항목 | 결과 |
|---|---|
| 모델 · OS | Pi 4 (4 GB), Ubuntu 26.04 |
| 저장 공간 | 15 GB 중 4.6 GB 남음, 스왑 0 |
| OpenCR · CP2102 (라이다로 추정) | 둘 다 인식 |
| Nav2 | 4 개만 있음 (`map-server` · `msgs` · `ros-common` · `util`) |
| Cartographer | 없음 |

- 주행에 필요한 Nav2 만 고르면 40 개, 약 94 MB. Cartographer 는 소스 빌드라 공간이 부족
- `sudo apt remove locales-all` 에서 `dpkg was interrupted` 에러. 12/8 자동 업데이트가 중간에 끊긴 게 남아 있던 것 → `sudo dpkg --configure -a` 로 마무리해야 함
- 파이 IP `10.2.170.81` → `10.2.170.69`

## 3. 저장된 지도 + AMCL 로 바꾸기

```
map ──(AMCL)──▶ odom ──(Cartographer, 이동량만)──▶ base_footprint
```

- pa06 은 바퀴 오도메트리를 안 내보내서 `odom` 을 만들어 줄 것이 필요
- 추가한 파일: `src/cartographer/config/odom.lua`, `src/cartographer/launch/odom.launch.py` (지도 발행과 루프 클로저를 끔)
- `cartographer.launch.py` 와 같이 켜면 안 됨. 둘 다 위치를 내보내 충돌
- 가상 로봇 시험: 달려온 방향 그대로 도착하면 15 초 · 오차 8.5 cm, 약 30° 다르면 0.2 m 옆에서 멈춤

## 4. 지도가 이상했던 이유: 다른 장소의 지도

라이다 모양을 저장된 지도들과 비교한 결과예요.

| 지도 | 해상도 | 벽과의 평균 차이 |
|---|---|---|
| `arena_1216_final` | 0.025 | **1.6 cm** |
| `arena_gazebo` | 0.05 | 2.3 cm |
| `arena_real` | 0.05 | 3.4 cm |
| `room1` | 0.05 | 13.1 cm |

- RViz 에 뜬 건 `room1`, 로봇이 있는 곳은 19강 경기장
- 어제 일지의 "지도는 이미 0.05" 는 `room1` 이야기. 경기장 지도는 0.025 였으니 1 단계는 오늘 끝난 것

## 5. 경기장 SLAM 다시 하기

- **네트워크 끊김:** 16:51 과 17:03 에 약 8 초씩 와이파이가 끊김. 파이의 우분투 자동 업데이트가 네트워크 프로그램을 재시작한 것으로 보임 (신호는 강하고, 평소 응답은 6 ms · 손실 0)
- **지도 밀림:** 처음 1 ~ 3 분은 30 cm 안쪽의 정상 보정 → 그 뒤 1 ~ 3 m 옮기는 보정이 섞임. 경기장 좌우가 거의 같아 반대편을 "왔던 곳" 으로 착각한 것이 유력

`src/cartographer/config/cartographer.lua`

```lua
POSE_GRAPH.constraint_builder.min_score = 0.75   -- 원래 0.65
POSE_GRAPH.constraint_builder.global_localization_min_score = 0.7   -- 그대로
POSE_GRAPH.constraint_builder.fast_correlative_scan_matcher.linear_search_window = 0.5   -- 원래 7 m
```

- 처음에 `0.0.75` 로 잘못 적음. 빌드는 파일을 복사만 해서 오타가 있어도 성공으로 나옴 → `grep` 으로 `install/` 쪽 확인
- Cartographer 와 Nav2 는 PC 에서 도니 PC 에서만 빌드. `bringup` 을 고쳤을 때만 파이에서도 빌드

![room1 · 기준 경기장 지도 · 오늘 만든 지도](pic/maps_1229.png)

| `arena_slam_005` 확인 | 결과 |
|---|---|
| 해상도 | 0.05 |
| 바깥 크기 | 약 4.6 × 3.95 m (기준 약 4.5 × 3.8 m) |
| 벽 위치 | 기준 지도와 보통 2.5 cm 차이, 99 % 가 10 cm 안 |

- 저장 직후 본 아쉬운 점: 오른쪽 위 짧은 벽이 거의 빠졌고, 오른쪽 아래에 작은 점이 있음
- 지도는 `~/ros2_ws_test/src/nav2/map/` 에 둠. `navigation.launch.py` 의 기본 지도도 `arena_slam_005.yaml` 로 바꾸고 `room1` 은 지움

```bash
source ~/ros2_ws_test/sensor-env.bash && ros2 run nav2_map_server map_saver_cli -f ~/ros2_ws_test/src/nav2/map/<새이름>
```

## 6. 저장된 지도로 켜는 순서 (탭마다 하나씩)

```bash
~/ros2_ws_test/sensors-pa06 lidar
```
```bash
cd ~/ros2_ws_test && source sensor-env.bash
source ~/workspaces/waffle-lyrical-slam/install/local_setup.bash
source install/local_setup.bash
ros2 launch pa06_cartographer odom.launch.py
```
```bash
~/ros2_ws_test/rviz-nav2
```
```bash
~/ros2_ws_test/nav2-pa06 slam:=false
```

- 지도가 뜨면 1 분 안에 `2D Pose Estimate` 로 시작 위치를 찍기. 늦으면 `Aborting bringup`
- 라이다 점이 벽과 겹치는지 본 뒤 `2D Goal Pose`

## 7. MPPI 주행 결과 (`batch_size` 150)

| 시각 | 일 |
|---|---|
| 17:28:31 | 첫 번째 목표 출발 → 17:29:08 도착 (37 초) |
| 17:29:16 | 두 번째 목표 출발 |
| 17:29:38 | 경로를 못 만들기 시작 → 회전 · 대기로 복구 시도 |
| 17:31:18 | 자기가 벽에 걸쳐 있다고 판단 → 포기 |

- 두 번째 목표가 벽에서 21 cm. 로봇 반지름이 22 cm 라 들어갈 수 없는 자리
- 멈췄을 때 로봇이 믿는 위치에서는 라이다 점의 43 % 만 벽과 맞음 → AMCL 이 위치를 잃음. 라이다로만 만든 `odom` 과 대칭인 경기장이 유력한 이유

## 8. 경로가 왔다 갔다 하는 문제

- Nav2 기본 규칙은 남은 경로가 4 m 보다 길면 매초 경로를 새로 계산
- 가운데 십자 벽을 왼쪽으로 도나 오른쪽으로 도나 거리가 비슷해서 최단 경로가 자꾸 바뀜
- 기준 4 m 를 100 m 로 늘려 한번 정한 경로를 유지하는 규칙을 가상 로봇으로 4 번씩 비교

| | 경로 계산 | 도는 방향이 바뀐 횟수 |
|---|---|---|
| 지금 규칙 | 13 ~ 14 번 | 3 ~ 5 번 |
| 경로 유지 | 3 ~ 4 번 | 0 ~ 1 번 |

- 아직 실제 설정에는 적용하지 않음
- 가상 시험 8 번 중 65 초 안에 도착이 확인된 건 1 번. 대부분 목표 10 ~ 30 cm 앞에서 머뭇거림

## 9. 그 밖에

- `.gitignore` = Git 에 올리지 않을 파일 목록. 암호화가 아니라 "올리지 마" 표시. 이미 커밋한 파일은 `git rm --cached` 로 추적을 끊어야 하고, 예전 커밋에는 남음
- `.gitkeep` = 빈 폴더를 올리려고 넣는 빈 파일. 기능은 없고 이름은 관습
- 키는 `.env` 에 두고, GitHub 에는 값을 비운 `.env.example` 만 올림
- [개인 프로젝트 VFP](../../../personal_project/VFP/README.md): 앞으로 `~/personal_prj` 에서 진행. `docs/dataset_guide.md` 의 1 ~ 5 번은 그대로 두고 6 ~ 11 번 (데이터셋 · Isaac 합성 · 채점 결과 · 어려운 조건 만들기 · 주차 계획 · 한계) 을 추가

## 다음 할 일

- [ ] 경로 유지 규칙을 `src/nav2/config` 에 적용
- [ ] AMCL 이 위치를 잃는 원인 찾기, 필요하면 바퀴 오도메트리 추가
- [ ] 목표는 벽에서 40 cm 이상 띄우기
- [ ] `batch_size` 150 · 1000 · 2000 에서 `/cmd_vel_nav` 주기 · CPU · 도착 시간 비교
- [ ] 파이의 `dpkg` 복구를 확인하고 Nav2 설치
- [ ] 라즈베리파이에서 Cartographer 를 돌릴 방법 정하기 (빌드 결과 복사 / USB / 큰 SD카드)
- [ ] 팀에서 로봇 3 대와 번호, 네트워크 방식 정하기
