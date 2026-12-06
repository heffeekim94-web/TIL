date: 2026.12.05
# AUTOBOT 주행 · 로봇 세팅 일지 (12/05)
> 작성: 김혜민 · 2026-12-05 (토)

오늘은 **로봇을 처음부터 다시 띄우고 (통신 · IMU · 그리퍼) Nav2 MPPI 주행을 준비한 날**이에요.

- `.bashrc` 통신 설정을 직접 넣고 12 V 켜서 bringup
- IMU 보정 → 펌웨어 2 차 업로드, z 10.299 → 9.812
- 그리퍼 범위 오류: 크랭크를 반대로 닫았던 것 → 되돌리고 Homing Offset −480
- 파이 IP 바뀜 (.54) 대응 후 17:02 BRINGUP READY
- Nav2 MPPI: 한글 경로 · fastdds · 와이파이 절전 · 배터리 문제를 풀었지만 주행까지는 못 감

## 1. 통신 설정 · bringup (14:34–14:51)
- 파이 pa06 `10.2.15.120`, PC `10.2.15.136`, OpenCR `/dev/ttyACM0`
- 파이 `.bashrc` 4 줄 (직접 넣음): `source lyrical`, `ROS_DOMAIN_ID=63`, `ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST`, `ROS_STATIC_PEERS=…136`
- PC `STATIC_PEERS` 를 .162 → .120
- 파이가 USB-C 전원만 받고 있어 모터가 안 돎 → 12 V 켜고 OpenCR 리셋 → `start.sh`
- 결과 (파이): 모터 7/7 (79 Hz), IMU 80 Hz, /scan 10 Hz, 카메라 15 Hz, odom 70 Hz / PC: /odom 87, /imu 81, /tf 96 Hz
- gripper_controller 만 관절 한계 초과로 꺼짐 (값 0.035, URDF 최대 0.023)

## 2. IMU 보정 · 펌웨어 2 차 업로드 (14:55–15:28)
- 바닥에서 10 초 측정 (A: x −0.051, y −0.200, z 10.299), 180° 돌려 측정 (B: −0.110, 0.081, 10.294)
- 오프셋 −0.080, −0.059, 0.490 m/s² → count **−134 −99 818** (바닥 기울기 약 0.8°)
- `stop.sh` → 12 V 끔 → 그리퍼 손으로 닫음 → OpenCR USB 를 PC 로 → `IMU_ACC_BIAS="-134 -99 818" flash.sh` (CRC OK)
- 12 V 를 끄니 파이도 꺼짐 → 다음부터 `sudo poweroff` 먼저
- 파이용 (ARM) `opencr_ld` 가 없어 업로드는 USB 로만 가능
- 다시 띄운 뒤 **IMU z 9.812**

## 3. 통신 설정 오류 (15:28–15:45)
- 파이 `.bashrc` 가 저장 안 됐고 `ROS_DOMIAN_ID` 오타 → 도메인 0 · SUBNET 으로 돌고 있었음
- 다시 저장 후에도 예전 터미널에서 실행해 적용 안 됨 → `source ~/.bashrc` 후 재실행, 15:45 연결
- PC: /scan 10, /odom 49, /imu 50, /tf 65 Hz. 50 Hz 인 이유는 정혁님 PR #31 (controller_manager 100 → 50 Hz, OpenCR 읽기 7.9 ms + 쓰기 2.2 ms 가 10 ms 를 넘어서)

## 4. 그리퍼 범위 오류 (15:53–17:02)
- 손가락을 붙여도 −0.0367 (하한 −0.0063). 12 V 껐다 켜도 같음. 11/26 Day79 에도 같은 증상
- OpenCR 에 중계 펌웨어를 올려 서보 설정을 읽기만 함: ID11–14 모드 3 · Offset 0, **ID15 그리퍼 모드 5 · Offset 0 · 위치 3501**
- 손으로 열고 닫으며 위치 확인: 3572 → 5094 (열림) → 6741. 크랭크라 닫히는 위치가 두 군데
- 원인: 활짝 열어 링크가 수직일 때 원래와 반대 방향으로 돌려 닫았음 → 되돌림
- 되돌린 뒤 −0.017 (아직 범위 밖), 닫힌 위치 2645 vs 기대 2178 (−467 tick) → **Homing Offset 0 → −480** 저장, 닫힌 위치 2164. 팀 펌웨어 다시 올림

![그리퍼 (좌우 대칭 확인)](pic/gripper.jpg)

## 5. 파이 IP 변경 · BRINGUP READY (16:47–17:02)
- 파이가 네트워크에서 사라짐 → IP 가 **10.2.15.54** 로 바뀜
- PC `~/.ssh/config` (백업 `~/.ssh/config.bak-20261205`) · `STATIC_PEERS` 를 .54 로
- 12 V 켜진 상태에선 파이 USB-C 를 PC 에 꽂지 않기로 함
- **17:02 BRINGUP READY**: 그리퍼 −0.0059, 컨트롤러 6 개 active, PC /odom 50 · /imu 50 · /joint_states 62 Hz, IMU z 9.81
- Overrun 약 200 초에 47 번 (약 0.5 %), 읽기가 약 13 ms 로 튐. 원인은 파이 RT 우선순위 없음 (`ulimit -r 0`) · 카메라 부하로 추정

## 6. Nav2 MPPI 주행 시도 (17:05–18:50)
- SLAM 은 안 함 → develop `maps/arena.yaml` + MPPI (develop 기본은 rpp 라 `controller:=mppi`)
- PC 레포 pull · 빌드. RViz 에 지도가 안 뜸:
  1. PC 에 fastdds.xml 설정 없음 → `.bashrc` 에 FASTDDS 추가, `ros2 daemon stop`
  2. 한글 경로 `바탕화면` 이 깨져 map_server 실패 → `~/autobot` 링크
- 와이파이: 파이 신호 −39 dBm 인데 ping 0.2–2.4 초 · 손실 5 % → 파이 · PC power_save off → 손실 0 %, 평균 97 ms, 최대 443 ms. Nav2 끄면 평균 13 ms. 반 전체가 ch36 을 같이 씀
- 정혁님 `feat/nav2-tuning` (composition, MPPI 기본, develop 미머지) 으로 바꿔 빌드
- 파이 bringup 실패: torque on 후 약 25 초에 `OpenCR feedback lost` → 팔 접는 동작 때 배터리 전압 떨어짐 (추정) → 배터리 교체, ping 평균 4 ms. 파이 레포가 `feat/nav2-tuning` 이라 develop 으로 되돌림 → 18:39 파이 BRINGUP READY
- PC 도 develop 으로 되돌리고, container 버전 파일을 `~/nav2_tuning/` 에 따로 꺼내 둠 (레포는 그대로)
- 18:48 지도는 뜨지만 costmap · URDF · TF · odom 안 뜸, 파이 ping 100 % 손실 (실행 중인 건 develop nav2). container 버전 실행은 아직

## 다음 할 일
- [ ] `~/nav2_tuning/nav2.launch.py` (container) 로 MPPI 주행 시험 + rosbag
- [ ] 파이 IP 고정 여부
- [ ] power_save 영구 설정 (재부팅하면 다시 켜짐)
- [ ] Overrun → rtprio 설정 정혁님과 상의
