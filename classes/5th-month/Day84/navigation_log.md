date: 2026.12.03

# 분리수거 로봇 주행 (Nav2 · MPPI) 일지 (12/03)

> 작성: 김혜민 · 2026-12-03 (목)
> 강의 자료: [튜터님 멘토링: 공정 설계 검토 (팀 노션 회의록)](https://app.notion.com/p/teamsparta/1052dc3ef51483fd88d2810f8bfc2b83) · [팀 저장소 (GitHub autobot-smrt-rycl)](https://github.com/Gyujion/autobot-smrt-rycl/tree/develop)
> 폴더: 팀 저장소 `~/바탕화면/git/autobot-smrt-rycl` (`ros_ws/src/navigation`) · 초안 `~/바탕화면/git/project3-recycle-sim/nav2/`

오늘은 **역할이 주행으로 바뀌어 Nav2 설정 · 순찰 · 비교 · 측정 도구를 만들어 팀 저장소에 올리고, 실물 로봇에서 주행을 시험하다가 통신 문제를 추적한 날**이에요.

- 회의록 FSM · 팀 GitHub 구성 이해 → 역할 변경 (판단 → 주행: 경로 계획 · 제어 · MPPI)
- Nav2 파라미터 · 실행 파일, 순찰 스크립트, RPP vs MPPI 비교, 측정표 → PR 4개 merge
- 설치 도면으로 경기장 지도를 그리고 AMCL 시작 위치 · 수거함 웨이포인트 반영
- 파이 정리 · 다시 받기 · 빌드, 카메라 · 회전 보정 확인
- 실물 Nav2 는 아직: PC 에서 Nav2 를 켜면 파이 와이파이가 끊김

<br>

## 1. FSM 과 팀 GitHub

회의록 FSM 에서 바퀴가 움직이는 상태가 전부 주행이에요.

| 상태 | 하는 일 | 쓰는 것 |
|---|---|---|
| PATROL(k) | 웨이포인트 k 로 순찰 | Nav2 |
| GOTO_OBJECT | 후보 앞 0.35 m 로 가서 바라봄 | Nav2 (도착 자세 포함) |
| APPROACH | 집기 거리까지 정밀 접근, 15 cm 안 장애물이면 멈추고 5 s 대기 | P 제어 노드 (직접 작성) |
| NAV_TO_BIN | 종류별 수거함으로 | Nav2 |
| RETURN_HOME | 시작 위치로 | Nav2 |
| 실패 신호 | NAV_FAILED, APPROACH_BLOCKED | FSM 에 알림 |

- 발제에서 주행이 보여 줘야 할 것: SLAM 지도 vs 실제 거리, 장애물 정지 → 재계획 → 우회 → 재개
- 팀 GitHub: `develop` 에서 `feat/*` 를 따서 PR. 내 브랜치 이름은 `feat/drive` 처럼 작업 이름으로 (사람 이름 X)

<br>

## 2. 만든 것 (팀 저장소 `ros_ws/src/navigation`)

| 파일 | 내용 | PR |
|---|---|---|
| `config/nav2_params.yaml` | AMCL · 코스트맵 (로봇 0.29 × 0.32 m, 2.5 cm 격자, 여유 12 / 20 cm) · Smac 2D · RPP (기본) + MPPI 값 · collision_monitor · 속도 0.18 m/s | #11 |
| `launch/nav2.launch.py` | 지도 하나로 map_server + AMCL + Nav2 + lifecycle_manager | #11, #17 |
| `README.md` | 패키지 설명 · 알고리즘 표 | #11 |
| `scripts/patrol.py`, `config/waypoints.yaml` | 웨이포인트 순찰, 구간별 결과 · 시간 · 거리 · 복구 횟수 CSV | #14, #17 |
| `controller:=rpp\|mppi`, `scripts/compare.py` | 같은 설정으로 제어기만 바꿔 비교, tag 별 표 | #17 |
| `docs/nav_metrics.md`, `scripts/measure_points.py` | 측정표 (지도 vs 줄자 · 도착 오차 · 우회 10 회 · RPP vs MPPI), rviz 두 점 거리 | #19 |
| `maps/arena.*`, `scripts/make_arena_map.py` | 설치 도면 좌표로 그린 지도, AMCL 시작 (0.55, 0.55), 수거함 3 곳 웨이포인트 | `feat/arena-map` push |

- Lyrical 의 `localization_launch.py` · `navigation_launch.py` 는 노드만 띄우고 켜 주지 않아서 (unconfigured), lifecycle_manager 를 launch 에 직접 넣음
- 경기장 지도: 바깥 벽 · I1 · I2 · 기둥 14 · 수거함 3 만 그림 (수거 1 · 2 · 3 은 랜덤이라 뺌). 지도 좌표 = 도면 좌표 (mm / 1000)

![설치 도면](pic/arena_layout.png)

![도면으로 그린 지도](pic/arena_map.png)

<br>

## 3. 라즈베리 파이 (pa06)

- IP 가 바뀌어 SSH 설정 수정 (10.2.150.226 → .230 → PA_Group1_5G 로 옮긴 뒤 10.2.15.54)
- 공간 정리: 옛 실습 폴더 · VS Code 서버 옛 버전 · 로그 · 캐시 → 2.7 → 3.6 GB
- `.git` 파일이 비어 fetch 실패 → 이름 바꿔 두고 `develop` 새로 clone. `libcamera-dev` + `rosdep install --skip-keys="libcamera image_view"` → 5 패키지 빌드 성공 (apt `ros-lyrical-camera-ros` 는 깔면 안 됨, 정혁님 커밋)
- 실물 확인: LiDAR 14.5 Hz · odom 24 Hz · RealSense 19 Hz · 파이 카메라 13.9 Hz, `wheel_separation_multiplier` 1.12

<br>

## 4. 실물 Nav2 시험 중 통신 문제

| 증상 | 원인 | 한 일 |
|---|---|---|
| 카메라 화면이 시뮬 · 실물 번갈아 | PC 에 Isaac 이 켜져 같은 토픽 이름으로 발행 | Isaac 종료 |
| rviz 비고 `/scan` 안 옴 | `rqt_image_view` 가 RealSense 원본 영상 (약 17 MB/s) 을 받아 와이파이 막힘 | 창 닫기, 영상은 `/compressed` |
| 노드 이름은 보이는데 데이터 0 | 방송 탐색이 막힘 (보이던 건 옛 기록) | `ROS_STATIC_PEERS` 로 서로 IP 지정 → 5 Hz 수신 확인 |
| 왕복 1–3 s, Nav2 inactive | PC 에서 Nav2 를 켜면 PC 송신 2.8 MB/s → 파이 와이파이 한계 | 하나씩 켜며 측정 (아래) |

| 단계 | 왕복 | 데이터량 |
|---|---|---|
| 로봇만 켬 | 평균 10 ms | 파이 송신 6 KB/s |
| + PC Nav2 | 응답 없음 | PC 송신 2,800 KB/s |

- RealSense 를 빼면 한때 4–9 ms 로 돌아왔지만, Nav2 를 켜면 다시 끊김
- controller_manager Overrun (보드 읽기 17 ms + 쓰기 19 ms ≈ 37 ms) 은 RealSense 를 빼도 같음 → 보드 통신 쪽 (정혁님 담당)

![실물 Nav2 rviz](pic/rviz_nav2_scan_mismatch.png)

<br>

## 다음 할 일

- [ ] 이더넷 선으로 PC ↔ 파이 연결 (192.168.50.1 / .2) → Nav2 Goal · 순찰 1 바퀴
- [ ] Nav2 를 파이에서 돌리는 구성 팀과 정하기 (최종 시연은 무선)
- [ ] 실물 경기장 SLAM 지도 → 측정표 1번 (지도 vs 줄자), RPP vs MPPI 비교
- [ ] 정혁님께 RealSense · Overrun 공유, 카메라 끄기 옵션 요청
- [ ] `feat/arena-map` PR (영어 제목)
