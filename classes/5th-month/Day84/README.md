Date: 2026 Dec 3, Thursday

## 오늘 배운 것
- FSM (회의록 그림): INIT → PATROL → SCAN → GOTO_OBJECT → INSPECT → CONFIRM → APPROACH → PICK → NAV_TO_BIN → PLACE → VERIFY_PLACE → RETURN_HOME → DONE, 어디서든 WATCHDOG · ESTOP · FAULT. 바퀴가 움직이는 상태 (PATROL · GOTO_OBJECT · APPROACH · NAV_TO_BIN · RETURN_HOME) 가 전부 주행
- 팀 GitHub: `main` ← `develop` ← `feat/*` 를 PR 로. `ros_ws/src` 패키지 (bringup · description · hardware · navigation · perception · manipulation · mission · interfaces) 가 FSM 상태를 나눠 맡고, FSM 본체는 `mission`. 원격에 `feat/navigation` 이 있으면 `feat/navigation/xxx` 는 push 가 거부됨 (브랜치 이름은 폴더처럼 저장)
- 내 역할이 판단 → **주행 (경로 계획 · 제어 · MPPI)** 으로 바뀜. 주행 = ① 위치 추정 (AMCL) ② 전역 경로 (Smac 2D) ③ 지역 제어 (RPP / MPPI) ④ 코스트맵
- MPPI = 속도 명령 후보 수천 개를 뿌려 미리 굴려 보고, critic 벌점으로 가중 평균해서 맨 앞 명령만 보냄. 온도 λ · 후보 수 · 흔들기 σ · critic 가중치가 튜닝 값. RPP 는 경로 앞 한 점을 따라감
- Cartographer (SLAM) 는 **지도를 한 번 만들 때**, AMCL 은 **저장된 지도 위에서 위치만 찾을 때**. AMCL 만으로는 지도가 생기지 않음
- 정혁님 회전 보정 (`wheel_separation_multiplier` 1.12): 실험실 바닥에서 바퀴 odom 이 LiDAR 보다 12 % 더 돌던 것을 실물 모드에서만 보정 (시뮬은 1.0)
- ROS 2 는 서로를 방송 (multicast) 으로 찾는데 교실 와이파이에선 막힐 수 있음 → `ROS_STATIC_PEERS` 로 상대 IP 를 직접 줌. 또 PC 가 Nav2 를 켜면 DDS 탐색 · 재전송이 늘어 파이 내장 와이파이가 버티지 못함
- 와이파이로 압축 안 된 영상 (`image_raw`) 을 받으면 망이 막힘 → 영상은 꼭 `/compressed`



<br>

## 오늘 한 것 

- 강의 자료: [튜터님 멘토링: 공정 설계 검토 (팀 노션 회의록, 플로우차트 · FSM)](https://app.notion.com/p/teamsparta/1052dc3ef51483fd88d2810f8bfc2b83) · [팀 저장소 (GitHub autobot-smrt-rycl)](https://github.com/Gyujion/autobot-smrt-rycl/tree/develop)
- [주행 (Nav2 · MPPI) 작업 일지 (12/03)](navigation_log.md)
- 회의록 FSM 과 팀 GitHub 구성 이해, 역할 변경 (판단 → 주행) 에 맞춰 할 일 정리
- Nav2 설정 · 실행 파일, 순찰 스크립트, RPP vs MPPI 비교 도구, 주행 측정표를 만들어 PR 4개 merge (#11 · #14 · #17 · #19)
- 설치 도면으로 경기장 지도 (`arena.pgm/yaml`) 를 그리고 AMCL 시작 위치 · 수거함 웨이포인트 반영 → `feat/arena-map` push
- 라즈베리 파이 정리 (공간 2.7 → 3.6 GB), 깨진 저장소 다시 받기, 카메라 · 회전 보정 확인
- 실물 Nav2 시험 중 통신 문제 추적 (와이파이 변경 · `ROS_STATIC_PEERS` · RealSense · docker / tailscale)



<br>

## 문제점
- 시뮬 SLAM: 로봇 스택이 두 번 떠서 가상 보드 연결이 끊김, Cartographer 가 시뮬 시간 366 s 에서 멈춤
- 실물에서 rviz 가 비고 Nav2 가 `odom` 프레임 없음 에러 → PC 로 로봇 데이터가 안 옴
- `rqt_image_view` 로 RealSense 원본 영상을 받자 와이파이가 막힘
- 파이 `.git` 파일이 비어 있음 (배터리 방전으로 꺼진 것으로 추정), `camera_ros` 빌드 실패
- PC 에서 Nav2 를 켜면 PC → 와이파이 2.8 MB/s, 파이 왕복 1–3 s → 끊김. `planner_server` · `bt_navigator` 가 inactive 라 Nav2 Goal 무시
- controller_manager Overrun 경고 계속 (보드 읽기 17 ms + 쓰기 19 ms ≈ 37 ms, 100 Hz 못 맞춤)



<br>

## 해결 방법

- 로봇 스택은 한 번만, Cartographer 는 다시 켜서 초기화
- `ROS_STATIC_PEERS` 를 PC · 파이 `~/.bashrc` 에 서로의 IP 로, 영상 창은 닫고 `/compressed` 만
- 파이 저장소는 이름을 바꿔 두고 `develop` 을 새로 clone, `libcamera-dev` + `rosdep install --skip-keys="libcamera image_view"` 후 빌드 (5 패키지 성공)
- 파이 와이파이를 PA_Group1_5G 로 (`sudo netplan try`), PC 도 같은 곳으로. tailscale · docker 장치 끄기
- 하나씩 켜며 측정: 로봇만 켜면 왕복 10 ms · 파이 송신 6 KB/s (정상), PC Nav2 를 켜면 끊김 → 원인은 Nav2 의 망 사용. 오늘은 여기까지, 다음은 이더넷 선 또는 Nav2 를 파이에서 돌리기
- Overrun 은 보드 통신 쪽이라 정혁님께 공유할 내용으로 정리



<br>

## 결과

- 팀 저장소 merge: Nav2 설정 · 실행 (#11), 순찰 (#14), RPP / MPPI 비교 (#17), 측정표 · 거리 측정 (#19). `feat/arena-map` push (PR 전)
- 실물 확인: LiDAR 14.5 Hz · odom 24 Hz · RealSense 19 Hz · 파이 카메라 13.9 Hz, 회전 보정 1.12 적용
- 실물 Nav2 주행은 아직 못 함 (와이파이)

![설치 도면](pic/arena_layout.png)

![도면으로 그린 경기장 지도 (출발점 = 초록 삼각형)](pic/arena_map.png)

![실물 Nav2 rviz: 스캔이 지도와 어긋나고 코스트맵에 얼룩, Navigation inactive](pic/rviz_nav2_scan_mismatch.png)



<br>

## 느낀 점

- 다른 팀은 벌써 주행도 하고 학습도 시키고 있는데 뭔가 느린 느낌.. 내가 너무 느린가.. 그래도 남들 눈치보지 않고 견고하게만이라도 진행 하고싶다. 



<br>

## 할 일

- 이더넷 선으로 PC ↔ 파이 연결해서 Nav2 주행 → 2D Pose Estimate · Nav2 Goal · 순찰 1 바퀴
- 최종 시연은 선 없이 해야 하니 Nav2 를 파이에서 돌리는 구성 팀과 정하기 (규진님 · 정혁님)
- 실물 경기장 SLAM 지도 따기 → 지도 vs 줄자 거리 (측정표 1번), RPP vs MPPI 비교
- 정혁님께 공유: RealSense 켜면 와이파이 밀림 · Overrun (37 ms), 주행 시험용 카메라 끄기 옵션
- `feat/arena-map` PR 올리기 (제목 영어)
