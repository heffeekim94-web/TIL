Date: 2026 Dec 28, Monday

## 오늘 배운 것
- MPPI = 무작위 궤적을 많이 만들어 채점하고 가중 평균한 명령을 냄. 계산량은 `batch_size` × `time_steps` 가 가장 크게 좌우
- `model_dt` 는 제어 주기와 맞춰야 함 (10 Hz → 0.1 초). 예측 시간 = `time_steps` × `model_dt`
- 지도 resolution 은 한 칸의 크기. 숫자가 커질수록 거칠고 가벼움
- AMCL 은 `odom` 이 꼭 있어야 함. pa06 은 바퀴 오도메트리를 안 내보내서 지금은 Cartographer 로만 위치를 앎
- `/cmd_vel` 은 velocity_smoother 가 20 Hz 로 다시 내보낸 것. MPPI 의 주기는 `/cmd_vel_nav` 에서 재야 함
- 컨트롤러는 추정 위치를 믿고 달림 → 위치 추정이 틀리면 RViz 에서는 도착인데 실제로는 다른 곳
- 같은 이름의 패키지는 나중에 source 한 워크스페이스 것이 쓰임



<br>

## 오늘 한 것 

- [pa06 MPPI 일지 (12/28)](mppi_log.md)
- `room1` 지도가 어떻게 저장됐는지 확인 (이미 0.05)
- `controller.yaml` 을 RPP → MPPI 로 바꾸고 빌드
- 실제 pa06 에서 센서 · Cartographer · Nav2 · RViz 를 켜고 MPPI 로 주행
- `/cmd_vel` 주기 측정
- 파이 IP 갱신 (`10.2.170.66` → `10.2.170.81`)
- 클라우드 GPU 테스트 후보, 재난 구조 로봇 연구실 찾아보기



<br>

## 문제점
- `controller.yaml` 오타 (`CostraintCritic`, `batch size`), 저장 안 한 채 빌드
- `FollowPath.diff_drive` 의 `plugin` 이 없다며 Nav2 가 멈춤
- `slam:=false` 로 켜면 `odom` 이 없어 Nav2 가 안 켜짐 → AMCL 을 못 씀
- Cartographer 가 켜지자마자 죽음
- `Managed nodes are active` 가 끝까지 안 나옴
- 추정 위치가 실제와 약 1.5 m 어긋남



<br>

## 해결 방법

- 들어간 키를 출력해 확인하고, 저장 → 빌드 → `install/` 쪽 확인
- `diff_drive: plugin: mppi::DiffDriveMotionModel` 추가
- `slam:=true` 로 진행. AMCL 은 오도메트리를 만든 뒤에
- apt 버전 버그 → 직접 빌드한 `~/workspaces/waffle-lyrical-slam` 을 먼저 source
- 꺼져 있던 라이다 센서를 따로 켬
- 1.5 m 오차는 아직 해결 못 함. 오도메트리가 없는 게 유력한 원인



<br>

## 결과

| 오늘 목표 | 결과 |
|---|---|
| 지도 0.05 | 이미 되어 있었음 |
| MPPI 조정 | 실물 주행까지 (`batch_size` 150, 10 Hz), 값별 비교는 아직 |
| AMCL 줄이기 | 못 함 (`odom` 없음) |

- `/cmd_vel` 20.0 Hz (smoother 주기), 실제 최고 속도는 smoother 가 0.10 m/s 로 제한



<br>

## 느낀 점

- 어제는 rpp를 mppi로 파라미터 값을 바꿔서 진행해 봤다. 오차가 생각보다 너무 커서 놀라웠다. 몇 cm도 아닌 몇 m라니... 이런 것 하나하나 조절 하는 데에 재미가 붙었으면 좋겠다. 조금씩 귀찮아 지려하기도 하지만.. 현업에서 중요한 만큼 가르쳐 주신다고 확신하고 튜터님의 가르침을 잘 따르는게 중요하다고 생각된다. 



<br>

## 할 일

- `/cmd_vel_nav` 주기와 CPU 를 `batch_size` 별로 비교
- `odom` 만드는 방법과 AMCL 실습 환경 (실물 / 시뮬레이션) 튜터님께 묻기
- 위치가 언제 어긋나는지 RViz 로 확인
