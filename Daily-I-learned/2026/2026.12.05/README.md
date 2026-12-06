Date: 2026 Dec 5, Saturday

## 오늘 배운 것
- 파이는 USB-C 전원만으로는 모터가 안 돎 → 12 V 를 켜고 OpenCR 리셋 후 `start.sh`. 12 V 를 끄면 파이도 같이 꺼지므로 `sudo poweroff` 를 먼저
- `.bashrc` 통신 설정은 오타 하나 (`ROS_DOMIAN_ID`) 로 도메인 0 · SUBNET 으로 돌아감. 고친 뒤엔 `source ~/.bashrc` 한 새 터미널에서 실행해야 적용됨
- IMU 보정: 바닥에 두고 한 번, 180° 돌려 한 번 재서 평균 → 바닥 기울기를 빼고 오프셋 계산. 보정 전 z 10.299 → 후 9.812
- 그리퍼는 크랭크 구조라 닫히는 위치가 두 군데 → 활짝 연 (링크 수직) 상태에서 반대로 돌려 닫으면 값이 범위 밖으로 나옴. 서보 설정 (모드 · Homing Offset · 위치) 을 읽어 숫자로 확인
- 경로에 한글 (`바탕화면`) 이 있으면 map_server 가 지도를 못 읽음 → 영문 심볼릭 링크 (`~/autobot`)
- 와이파이 절전 (power_save) 만 꺼도 ping 손실 5 % → 0 %. 반 전체가 같은 5G 채널 (ch36) 을 씀
- 정혁님이 말한 "compose" = ROS 2 composition (Nav2 노드를 container 하나로 묶어 /tf · /scan 복제를 없앰)



<br>

## 오늘 한 것 

- [주행 · 로봇 세팅 작업 일지 (12/05)](navigation_log.md)
- 파이 · PC `.bashrc` 통신 설정을 직접 넣고, 12 V 켜고 bringup → 모터 7/7 · IMU · 라이다 · 카메라 · odom 확인
- IMU 보정값 (`-134 -99 818`) 을 넣어 OpenCR 펌웨어 2 차 업로드
- 그리퍼 범위 오류 원인 찾기 → 반대로 닫은 크랭크 되돌리고 Homing Offset 0 → −480
- 파이 IP 바뀜 (.120 → .54) 대응, 17:02 BRINGUP READY
- arena 지도 + Nav2 MPPI 주행 시도: 한글 경로 · fastdds 설정 · 와이파이 절전 · 배터리 문제 해결, container 버전 파일 (`~/nav2_tuning/`) 준비



<br>

## 문제점
- 파이 `.bashrc` 가 저장 안 됐고 오타 (`ROS_DOMIAN_ID`) 가 있어 PC 와 연결 안 됨
- 12 V 를 끄니 파이도 같이 꺼짐
- 그리퍼가 손가락을 붙여도 −0.0367 (하한 −0.0063) 으로 읽혀 gripper_controller 가 꺼짐
- 파이가 네트워크에서 사라짐, controller Overrun (200 초에 47 번)
- RViz 에 지도가 안 뜸, 파이 ping 이 가끔 0.2–2.4 초 · 손실 5 %
- 파이 bringup 중 `OpenCR feedback lost`
- 저녁엔 costmap · URDF · TF · odom 이 안 뜨고 파이 ping 100 % 손실



<br>

## 해결 방법

- nano 로 `.bashrc` 다시 저장 · 오타 수정 → `source ~/.bashrc` 후 다시 실행
- 그리퍼 크랭크를 원래 방향으로 되돌리고, Homing Offset −480 을 서보에 저장 (닫힌 위치 2645 → 2164)
- 바뀐 IP 로 PC `~/.ssh/config` · `STATIC_PEERS` 수정
- PC `.bashrc` 에 FASTDDS 설정 추가, `~/autobot` 링크로 한글 경로 피함
- 파이 · PC 와이파이 power_save off
- 배터리 교체 (원인: 팔 접는 동작 때 전압 떨어짐, 추정)



<br>

## 결과

- 펌웨어 2 차 업로드 (CRC OK), IMU z 9.812
- 17:02 BRINGUP READY: 컨트롤러 6 개 active, 그리퍼 −0.0059, PC 에서 /odom 50 · /imu 50 · /joint_states 62 Hz
- ping: power_save off 후 손실 0 %, 평균 97 ms → Nav2 끄면 평균 13 ms, 배터리 바꾼 뒤 평균 4 ms
- Nav2 MPPI 실제 주행은 아직 못 함, rosbag 없음

![그리퍼 (좌우 대칭 확인)](pic/gripper.jpg)



<br>

## 느낀 점

- 결국엔 원인이 모터 리셋이 안되어 있어서엿다니.. 집이 조금만 더 가까웠더라면 다 끝내 놨을건데 미치겠다..



<br>

## 할 일

- `~/nav2_tuning/` (container 버전) 으로 MPPI 주행 시험 + rosbag
- 파이 IP 고정, power_save 영구 설정
- rtprio (Overrun) 정혁님과 상의
