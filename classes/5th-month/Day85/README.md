Date: 2026 Dec 4, Friday

## 오늘 배운 것
- 교실 와이파이에서 ROS 2 가 막히는 이유는 데이터 양만이 아님: 파이 와이파이 **절전 모드**, 카메라 영상, 노드 탐색 (discovery) 패킷, 구독이 많은 rviz 가 각각 망을 먹음. 하나씩 끄면서 ping 으로 재야 원인이 보임
- Nav2 lifecycle 관리자는 노드가 "살아 있어" (bond) 신호를 4 초 못 보내면 전부 내림 → 바쁜 파이에선 `bond_timeout: 0.0`
- RPP 는 Goal 0.3 m 안에서 감속하고 최소 속도가 0.03 m/s → 바퀴가 0.1 m/s 이하를 못 따라가면 Goal 근처에서 멈춰 `Failed to make progress`. 명령 (`/cmd_vel`) 과 실제 (`/odom`) 를 같이 기록해 비교해야 "명령 문제 / 바퀴 문제" 를 가를 수 있음
- Nav2 노드를 한 프로세스로 묶으면 (composition) 탐색 · 통신 패킷이 크게 줄어듦 (1,500 → 168 패킷/s)
- 시험할 땐 rosbag 이 항상 있어야 함 → launch 에 녹화를 기본으로 넣음
- 도면으로 그린 지도는 SLAM 으로 인정 안 됨 (발제) → 실물 SLAM 지도가 필요
- 팀 저장소는 README (특히 `firmware/README.md`) 부터 읽어야 함 — 펌웨어를 안 올린 채로 바퀴 · Overrun 을 의심하고 있었음



<br>

## 오늘 한 것 

- 강의 자료: [프로젝트 3 발제 (노션)](https://app.notion.com/p/teamsparta/3-4252dc3ef51480a1b27bf5191d5eae3e)
- [주행 (Nav2 · MPPI) 작업 일지 (12/04)](navigation_log.md)
- 파이에서 Nav2 를 돌리며 와이파이 · 파이 문제 4 가지 (절전 · 카메라 · 탐색 패킷 · rviz) 를 찾아 끔 → ping 수 초 → 2–12 ms
- RPP 주행 끊김을 속도 명령 · odom 기록 3 번으로 분석, 파이용 RPP 설정 조정 → Goal 4 번 중 3 번 도착
- 튜터님 지시로 Nav2 를 PC 에서 다시 시험, Nav2 를 한 프로세스로 묶은 launch + rosbag 자동 녹화 추가
- 로봇 실행이 늦게 뜨던 원인 (실행 겹침 · Fast DDS 찌꺼기 · 다른 PC 접속) 확인
- 주행은 정혁님이 맡기로 함 → 파이 SD 새로 밀고 Ubuntu · ROS Lyrical · 팀 저장소 빌드, PC 에서 OpenCR 펌웨어 1 차 업로드



<br>

## 문제점
- PC 에서 Nav2 를 켜면 와이파이가 막혀 파이 ping 이 수 초 ~ 43 초
- Nav2 가 켜졌다가 스스로 다 꺼짐, rviz 를 켜면 파이 ping 실패
- RPP 주행이 뚝뚝 끊기고 Goal 근처에서 멈춤, 벽 · 수거함 근처에선 같은 명령에 바퀴가 1/4 만 돎
- PC 에서 묶은 launch 는 로봇 모델이 안 보임 (`/robot_description` 발행자 0), 한글 경로 (`바탕화면`) 가 깨져 map_server 실패
- 파이 IP 가 하루에 세 번 바뀜, `rosdep` 이 `ros-lyrical-libcamera` 를 깔아 버림
- 팀 `flash.sh` 에 Dynamixel2Arduino 라이브러리가 빠져 있음, bringup 에서 모터 0 개로 보임



<br>

## 해결 방법

- 파이 와이파이 절전 끔, 카메라 끈 launch, 파이 `ROS_STATIC_PEERS` 끔, 가벼운 rviz (`nav2_light.rviz`), `bond_timeout: 0.0`
- RPP 최소 접근 속도 0.03 → 0.08, 감속 구간 0.3 → 0.15 m, 진행 검사를 회전도 치는 `PoseProgressChecker` 로
- PC 가 로봇 고정 좌표를 직접 내고, 지도 경로는 `~/nav2_maps` 링크 · `allow_unicode` 로
- IP 가 바뀔 때마다 PC `~/.ssh/config` 수정 (백업 남김), `libcamera-dev` 로 `camera_ros` 다시 빌드
- PC 에 arduino-cli · OpenCR · Dynamixel2Arduino 설치 후 펌웨어 업로드



<br>

## 결과

- 파이 ping: 15:11 부터 1 분 평균 5–10 ms (그 전 수 초 ~ 43 초)
- 새 RPP 설정: Goal 4 번 중 3 번 도착, `Failed to make progress` 0 번. 넓은 곳에선 0.15 m/s 명령을 그대로 따라감
- Nav2 한 프로세스 묶음: PC 송신 1,500 → 168 패킷/s (파이 쪽 송신이 커서 ping 은 아직 0.5–2.5 s)
- 새 파이: Ubuntu Server 26.04 + ROS Lyrical, 팀 저장소 빌드 5 패키지 성공, OpenCR 펌웨어 1 차 업로드 성공
- 실물 Nav2 순찰 · MPPI 비교는 아직 못 함

![PC rviz: 도면 지도 위 AMCL 위치 후보 (초록 화살표) 와 Nav2 경로](pic/rviz_amcl_path.png)



<br>

## 느낀 점

- 인터넷이 생각보다 잘 위킹이 안된다.. 맘같아선 후루룩하고 프로젝트 끝내 놓는건데 맘처럼 안된다.. 갑자기 주행쪼그로 일을 맡게 되면서 준비도 안한 분야에 담그다가 지금은 좀 헤메는중.. 



<br>

## 할 일

- 12 V 켜고 OpenCR 리셋 → `start.sh` → IMU 측정 → 2 차 펌웨어 업로드
- 파이 `.bashrc` 통신 설정 · PC peers 새 IP, 와이파이 절전 끔 다시
- 실물 경기장 SLAM 지도 따기
- 팀에 제안: `flash.sh` · README 에 Dynamixel2Arduino, `develop` 에 들어간 `sim/` 등 정리
- 판단 (FSM 규칙) · VLA 라벨 중 맡을 일 정하기
