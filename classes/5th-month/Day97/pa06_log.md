date: 2026.12.22

# Turtle Ninja pa06 패키지 · 21 · 22강 일지 (12/22)

> 작성: 김혜민 · 2026-12-22 (화)
> 강의 자료: [21강 부하 분산과 재배정 (드라이브 PPT)](https://drive.google.com/file/d/11BYduseyDDik3xr7IWNIycVck953_Vzd/view) · [22강 V2V 상태 공유 프로토콜 (드라이브 PPT)](https://docs.google.com/presentation/d/1OpjRYiRSLWmy51TvDM3ymhbY1BxsMipkmWsAXObIEYA/edit)

오늘은 **21강 비교표를 채우고, 22강 V2V 준비를 마치고, TurtleBot3 패키지 없이 만든 pa06 조종 · 지도 패키지를 다듬은 날**이에요.

- 21강 student 회차: 마지막 완료 82.4 → 39.1 초
- 22강 설치 검사 13 개 ok (starter 를 또 고쳤던 것 바로잡기)
- pa06 조종: 가다 서다 · 느림 → 타임아웃 · 속도 바꿔 Pi 에 교체
- `pa06_cartographer` 패키지로 실제 라이다 `/map` 확인, 움직여도 지도가 안 바뀌는 원인은 내일
- kTLS 보안 조치, 원격 데스크톱 오프라인 원인 (컴퓨터 이름 변경)

<br>

## 1. 21강 student 회차

- 처음 켠 실행기 (`runs/20261222-100104-...`) 가 `"domain": 19` → `report.py` 가 `No tasks observed`. `gazebo.bash` 뒤 `64` 를 빼먹으면 기본값 19
- 끄고 64 로 다시 → `runs/20261222-101214-769310-gazebo` 4 / 4 완료
- `results.py` 비교

| 항목 | keep | student |
|---|---|---|
| J17 담당 / 마지막 도착 | waffle1 / waffle1 | waffle4 / waffle1 |
| 완료 · 마지막 완료 | 4/4, 82.4 초 | 4/4, 39.1 초 |
| 가장 늦은 − 가장 빠른 완료 | 45.1 초 (82.4 − 37.3) | 2.9 초 (39.1 − 36.2) |
| WAIT 합계 · 총 이동 거리 | 19.5 초, 24.08 m | 18.0 초, 14.07 m |
| Nav2 전송 · 성공 · 취소 | 25 / 25 / 0 | 15 / 15 / 0 |

- student 의 마지막 도착이 waffle1 인 이유: J17 을 waffle4 가 가져가서 waffle4 의 J20 (goal4) 을 waffle1 이 받음 → J20 이 39.1 초로 가장 늦게 끝남
- 예상 vs 실제: keep J17 (waffle1) 53.5 → 82.4 초, student J17 (waffle4) 23.4 → 36.2 초

## 2. 22강 V2V 준비

- `check_setup.bash: command not found`: ① `bash` 없이 이름만 씀 ② 22강은 그 파일이 아님 → `bash run.bash check 64` (README 의 61 은 1팀, 4팀은 64)
- `test_starter_baseline` 실패: `starter/22.py` 를 직접 고쳐서 4 / 4 가 나와 버림 (원본은 1 / 4 여야 정상)
  1. `python3 lab.py 22` → 고친 starter 가 `work/22.py` 로 복사
  2. `grep -n 'frame !=' work/22.py` → `14: if frame !="map":`
  3. `git restore starter/22.py`
  4. `bash run.bash check 64` → 13 개 ok
- 넣은 검사: 좌표계 `map`, 지연 0 ~ 500 ms, 순번, `last` 갱신
- 주행 순서 (아직 안 함): A `run.bash start 64` → B `run.bash share 64 --starter` (상태판 http://localhost:3022/) → C `run.bash drive 64`, 2회차는 `work/22.py`

## 3. pa06 조종 패키지 (`~/ros2_ws_test`)

- 어제 ChatGPT 와 만든 패키지를 점검: 300 ms 끊기면 정지, 최고 0.08 m/s · 0.5 rad/s 제한, 출발 전 펌웨어 · 정지 상태 확인
- SLAM · Nav2 로 가려면 빠진 것: `/odom` · TF · IMU · `joint_states` 없음, URDF · STL 0 바이트, `pa06_drive` 가 OpenCR 포트를 독점
- 가다 서다: 키 반복 시작 0.5 초 > 정지 타임아웃 0.3 초

| | 전 | 후 |
|---|---|---|
| 입력이 끊긴 뒤 정지 | 0.3 초 | 0.6 초 |
| 전진 속도 | 0.05 m/s | 0.15 m/s (상한 0.20) |
| 회전 속도 | 0.3 rad/s | 0.5 rad/s (상한 0.8) |

- 조종 프로그램을 끈 뒤 Pi 의 파일 두 개를 PC 새 버전으로 교체. 대신 키를 놓은 뒤 약 9 cm 더 감 (`k` 로 바로 정지)
- 실행: `cd ~/ros2_ws_test && ./teleop-pa06` (`i` 전진, `,` 후진, `j`/`l` 회전, `k` 정지, `q`/`z` 10 % 빠르게 / 느리게)

## 4. `pa06_cartographer` 패키지

```
~/ros2_ws_test/src/cartographer/
├── package.xml
├── CMakeLists.txt
├── launch/cartographer.launch.py
└── config/cartographer.lua
```

- 패키지 이름은 `pa06_cartographer` (설치된 원본과 겹치지 않게)
- apt 의 `cartographer_node` 는 켜자마자 죽음 → 예전에 빌드한 `~/workspaces/waffle-lyrical-slam` 을 source
- 오도메트리 없이 라이다만으로 위치 추정, 라이다 위치는 Waffle Pi 모델 값

| 시험 | 결과 |
|---|---|
| 가상 방 6 m 주행 | 위치 오차 평균 3 cm · 최대 6 cm, 방향 평균 0.6° · 최대 8° |
| 실제 라이다 약 25 초 | 지도 생성, 추정 위치 흔들림 3 cm 이내 |

- 움직였는데 지도가 안 바뀜: 스캔 10 Hz · `/map` 1 초마다 정상, 추정 움직임은 앞 18 cm · 왼쪽 15° 뿐
  - 후보: 실제로 조금만 움직임 / 라이다 오른쪽 32 ~ 41 cm 물체가 로봇 부품이라 같이 움직임 / 바퀴를 띄워 둠
- 끌 때는 `ssh -t pa06 'sudo poweroff'` 후 스위치

## 5. 그 밖에

- kTLS (CVE 공지): 튜터님 공지대로 `/etc/modprobe.d/disable-ktls.conf` 에 `install tls /bin/false`. 커널 업데이트 후 지우면 되돌릴 수 있음
- 쪽지시험 복습 노트 사이트 (12/16 공지방) 찾음, 처음 로그인은 튜터님 DM 개인 링크로
- 파이 IP `10.2.170.75` → `10.2.170.66` (`config.bak-20261222`), PC `ROS_STATIC_PEERS` 도 바꿔야 함
- 크롬 원격 데스크톱: 11/19 에 컴퓨터 이름이 바뀌어 12/12 부팅 때 호스트가 1 초 만에 꺼진 뒤 계속 꺼져 있었음 (인터넷은 정상)

## 다음 할 일

- [ ] 21강 "달라진 이유" 쓰기
- [ ] 22강 starter · work 두 회차 비교
- [ ] Cartographer: TF 켜고 실제 이동 비교 → 방 지도 저장 → 오도메트리
- [ ] 원격 데스크톱 설정 새 이름으로 복사 · 다시 켜기
