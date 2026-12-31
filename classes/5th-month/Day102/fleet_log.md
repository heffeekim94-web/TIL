date: 2026.12.30

# Turtle Ninja 편대 주행 미니과제 일지 (12/30)

> 작성: 김혜민 · 2026-12-30 (수)
> 강의 자료: [23강 미니과제 · 터틀봇 3대 편대 주행과 충전 후 복귀 (드라이브 PDF)](https://drive.google.com/file/d/1RVaVaEXzHmnwWq1p5cnc5qfEenlVwZRD/view)

오늘은 **팀 저장소 `turtlebot3_fleet` 으로 미니과제를 시작하고, pa06 차체 세팅을 끝낸 날**이에요.

- 팀 저장소를 살펴보고 내 브랜치 두 개를 만듦: PC · Sim 용 `feat/haemin_v1`, 파이용 `feat/haemin_pi1`
- 대시보드 · 모의 배터리 · 간격 유지 초안을 커밋 3 개로 나눠 push (셋 다 Claude 가 쓴 초안, Sim 에서만 확인)
- 코드보다 시나리오가 먼저 → 이탈 · 충전 · 복귀 · 합류 조건과 3호기의 행동 규칙을 정함
- pa06 에 Nav2 를 설치하고 팀 코드를 빌드 → `BRINGUP READY`, 바퀴도 명령대로 움직임
- Cartographer 를 Docker 로 빌드하려다 중단. 있는 지도에서 주행만 할 때는 필요 없음

<br>

## 1. 팀 저장소 `turtlebot3_fleet`

| 폴더 | 내용 |
|---|---|
| `ros_ws/` | 바퀴 · 라이다 · Nav2 를 켜는 `start.sh`, 끄는 `stop.sh` |
| `firmware/` | OpenCR 펌웨어와 업로드 스크립트 |
| `maps/` | 경기장 지도 |
| `sim/` (`develop` 만) | Isaac Sim 에서 로봇 3 대를 켜는 코드 (팀원 작성) |

- 도메인: waffle1 ~ 4 = 63 ~ 66, RMF = 32
- 처음에 없던 것: 간격 유지, 이탈 · 합류, 관제 통신이 끊기면 정지, Open-RMF 연결
- 배터리 토픽 `/battery_state` 는 팀원이 오늘 `pi` · `develop` 에 추가

| 내 브랜치 | 쓰는 곳 | 시작점 |
|---|---|---|
| `feat/haemin_v1` | PC (Sim · 대시보드) | `develop` |
| `feat/haemin_pi1` | pa06 (실제 주행) | `pi` |

- `sim/` 은 브랜치가 아니라 `develop` 안의 폴더. `main` 에서 브랜치를 따면 없음
- 새 브랜치의 첫 push 는 `git push --set-upstream origin <브랜치>`

## 2. Sim 용 초안 3 가지

| 커밋 | 내용 |
|---|---|
| `a072c2e` | 대시보드: 연결 상태 · 배터리 · 위치 · 앞 로봇과의 간격, 0.5 초마다 CSV 기록 |
| `f9091f9` | 모의 배터리 `sim/battery.py`: 달리면 줄고 토픽으로 값을 바꿀 수 있음 |
| `fd88ebb` | 간격 유지 `turtlebot3_formation` |

간격 유지가 하는 일:

- 로봇마다 자기 위치를 `/fleet/state` 로 1 초에 10 번 알리고, 뒤 로봇이 직접 들음 (노트북을 거치지 않음)
- 앞 로봇이 지나간 길 (Trail) 을 그대로 따라감. 똑바로 향하면 코너에서 벽 쪽으로 질러가기 때문
- 앞 로봇 속도 + 간격 오차 × 0.8 로 속도를 정함
- 속도는 `cmd_vel_nav` 로 보내 Nav2 의 충돌 감시를 거치게 함

`ros_ws/src/turtlebot3_formation/config/formation.yaml`

| 값 | 설정 | 뜻 |
|---|---|---|
| `target_gap` | 0.60 m | 유지할 간격 |
| `min_safe_gap` | 0.42 m | 이보다 가까우면 정지 |
| `front_timeout` | 0.5 초 | 앞 로봇 소식이 끊기면 정지 |
| `leader_speed` / `max_speed` | 0.15 / 0.24 m/s | 선두 / 뒤 로봇 최고 속도 |

- 정지와 간격 계산은 충돌하지 않음. 너무 가까운지 먼저 보고, 아닐 때만 간격을 계산
- 남은 문제: 선두가 크게 방향을 틀면 뒤 로봇과 0.36 m 까지 가까워짐
- 앞으로 코드는 내가 직접 쓰고, Claude 에게는 이유와 방법을 안내받기로 함

## 3. 전체 그림: 아래가 안 되면 위도 안 됨

| 단계 | 질문 |
|---|---|
| 1. 로봇 한 대 | 바퀴와 센서가 살아 있나 |
| 2. 통신 | 로봇과 노트북이 서로 보이나 |
| 3. 위치 | 로봇이 자기 위치를 아나 |
| 4. 주행 | 혼자 목표까지 가나 |
| 5. 편대 | 여러 대가 간격을 지키나 |
| 6. 운영 | 누가 빠지고 돌아오나 |

`cmd_vel` = 로봇 몸 전체의 속도 명령

```
플래너 (길) → 컨트롤러 → cmd_vel_nav → 속도 다듬기 → 충돌 감시 → cmd_vel → 바퀴 컨트롤러 → OpenCR
```

- `linear.x` = 앞으로 가는 속도, `angular.z` = 도는 속도 (+ 가 왼쪽)
- 제자리 왼쪽 회전은 왼쪽 바퀴가 뒤로, 오른쪽 바퀴가 앞으로. 휘어 갈 때는 바깥쪽 바퀴가 더 빠름
- 라즈베리파이 = SBC (OS 를 돌리는 상위 제어기), OpenCR = MCU 보드 (펌웨어가 도는 하위 제어기)

## 4. 운영 시나리오

| 넘어가는 순간 | 조건 | 누가 판단 |
|---|---|---|
| 대열 주행 → 이탈 | 배터리가 기준 (예: 30 %) 아래 | 파이 |
| 이탈 → 충전 중 | 충전소 도착 + 충전 시작 확인 | 파이 |
| 충전 중 → 복귀 | 완충하면 자동 복귀 | 파이 |
| 충전 중 → 복귀 | 완충 전이라도 관제의 복귀 명령 | 노트북 (RMF) |
| 복귀 → 맨 뒤 합류 | 맨 뒤 로봇 뒤에 도착 + 목표 간격에 들어옴 | 파이 |

- 순서: `1 → 2 → 3` → 2호기가 빠지면 `1 → 3` → 돌아오면 `1 → 3 → 2`
- 복귀할 때 대열 뒤까지는 Nav2, 붙은 뒤에는 간격 유지. 한 번에 하나만 바퀴에 명령
- 모의 신호 = 진짜 센서 대신 보내는 가짜 값. 과제에서 허용하지만 썼다고 밝혀야 함

3호기의 행동 규칙:

| 상황 | 행동 |
|---|---|
| 2호기가 "나 빠질게" | 속도를 줄이고 기다리다가 "다 빠졌어" 를 들으면 1호기를 따라감 |
| 2호기 소식이 갑자기 끊김 | 멈춤 → 라이다나 RMF 로 확인 → 다시 출발 |
| 노트북 소식이 끊김 | 멈춤 → 연결되면 다시 출발 |

- 공통 원칙은 "모르면 멈춘다". "빠진다" 는 말을 들은 것과 갑자기 조용해진 것은 다름

## 5. pa06 차체 세팅

1. 파이 IP `10.2.170.69` → `10.2.170.85`
2. Nav2 설치: 새 패키지 490 개, 약 2.2 GB. 전에 있던 4 개도 1.5.4 로 버전을 맞춤

```bash
sudo apt install --no-install-recommends ros-lyrical-nav2-bringup
```

3. `~/.bashrc` 에서 옛 `waffle_mpx` 설정을 끄고 `export WAFFLE_NAME=waffle4` 추가
4. 팀 코드 빌드 (메모리 4 GB · 스왑 없음이라 하나씩)

```bash
cd ~/turtlebot3_fleet/ros_ws && MAKEFLAGS=-j2 colcon build --executor sequential
```

5. Nav2 없이 켜서 부품 확인 → `==== BRINGUP READY ====`

```bash
./start.sh map:=none
```

6. `/cmd_vel` 을 직접 보내 전진 · 왼쪽 회전 · 자동 정지 확인. 배터리 12.06 V, 87 %

| 막힌 것 | 원인 | 해결 |
|---|---|---|
| `.bashrc` 에 고칠 줄이 없음 | PC 의 `.bashrc` 를 연 것으로 보임 | `hostname` 으로 `pa06` 인지 확인 |
| 고쳤는데 옛 설정이 나옴 | 전에 열어 둔 VS Code 터미널 | PC 일반 터미널에서 `ssh pa06` 새로 접속 |
| 빌드에 `waffle_mpx` 가 섞임 | 옛 설정이 남은 터미널에서 빌드 | `build install log` 를 지우고 새 터미널에서 다시 빌드 |
| 파이에 `sim/` 까지 받음 | `feat/haemin_v1` 을 받음 | `pi` 에서 딴 `feat/haemin_pi1` 로 교체 |

## 6. Cartographer 와 Docker

- 파이에는 빌드할 공간이 부족 → PC 에서 파이 환경을 흉내 내 빌드해 옮기는 방법을 시도
- Docker = OS 를 맞춘 독립된 작업실, QEMU = 다른 CPU 를 통역. PC 는 `x86_64`, 파이는 `aarch64`

```bash
docker run --rm --platform linux/arm64 ros:lyrical-ros-base bash -c "uname -m; grep PRETTY /etc/os-release"
```

- `aarch64` · `Ubuntu 26.04.1` 이 나와 환경이 열리는 것까지 확인
- 있는 지도에서 주행하는 데는 Nav2 (AMCL) 만 있으면 됨 → 빌드 전에 멈추고 컨테이너 · 이미지 정리
- 과제에는 파이에서 Cartographer 를 돌리는 항목이 있어 필수인지 확인 필요

## 7. 그 밖에

- `set -euo pipefail` = 스크립트에서 하나라도 실패하면 바로 멈춤. 펌웨어를 잘못 굽지 않게 하는 안전장치
- `.h` 는 무엇이 있는지 알리는 선언, `.cpp` 는 실제 구현. 선언을 못 찾으면 `not declared`, 구현을 못 찾으면 `undefined reference`
- `protocol.cpp` (Dynamixel2Arduino) = 모터와 주고받는 통신 패킷을 만들고 해석하는 파일
- path 는 지나갈 위치, trajectory 는 위치 + 시간
- VLA 가 동작을 내는 방식: 토큰으로 하나씩 (OpenVLA) / flow matching 으로 여러 동작을 한꺼번에 (GR00T · π0)

## 다음 할 일

- [ ] 빈자리 메우기 규칙: 2호기가 빠진 뒤 1호기와 3호기의 속도를 어떻게 정할지
- [ ] 이탈 · 복귀 규칙을 Sim 에서 구현
- [ ] `follow()` 를 직접 써 보기
- [ ] 파이에서 Nav2 를 짧게 켜 보고 Pi 4 가 버티는지 확인
- [ ] pa06 이 몇 호기인지, 공유기를 쓸지 팀에서 정하기
- [ ] 파이에서 Cartographer 실행이 필수인지 튜터님께 묻기
