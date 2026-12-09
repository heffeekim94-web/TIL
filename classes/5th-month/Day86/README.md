Date: 2026 Dec 7, Monday

## 오늘 배운 것
- 리더-팔로워 teleop: 리더 팔을 손으로 움직이면 팔로워 로봇 팔이 따라 하고, 그 관절값 + 카메라 영상을 VLA 학습 데이터로 녹화함. 종이팩도 세움 · 누움 · 찌그러짐을 따로 모아야 함
- 와이파이가 안 잡히는 파이는 SD 카드를 PC 에 꽂아 `/etc/netplan/50-cloud-init.yaml` 에 와이파이를 직접 추가하면 됨. netplan (networkd) 에는 와이파이 우선순위 설정이 없음
- `tmux new` 를 `ssh` 보다 먼저 치면 bringup 이 PC 에서 돎 → 어느 기계 터미널인지 먼저 확인
- 압축 영상 토픽 (`…/compressed`) 은 `image-transport-plugins` 가 있어야 나옴. QoS 가 best effort 면 `ros2 topic hz` 로는 숫자가 안 나옴
- VLM (이미지 + 질문 → 문장) 으로 물건 종류를 맞히게 할 수 있지만, 누운 캔은 페트병으로 자주 틀림. 평가 사진은 손 · 가림 없이, 기록 (자세) 까지 맞아야 쓸 수 있음



<br>

## 오늘 한 것 

- 강의 자료: [프로젝트 3 발제 (노션)](https://app.notion.com/p/teamsparta/3-4252dc3ef51480a1b27bf5191d5eae3e)
- [정책 · VLM · teleop 작업 일지 (12/07)](policy_log.md)
- 역할이 주행 → 정책으로 돌아옴, 남는 시간에 수용님 VLA · VLM 작업 돕기
- 파이 와이파이를 SD 카드로 직접 고쳐 KANT_15F 에 붙임 (10.2.151.2)
- 수용님 핸즈오프 3-1 ~ 3-5 (카메라 영상 PC 로 받기 · 사진 찍기 · VLM 채점) pa06 으로 통과
- VLM 평가 세트 eval_v1 캔 사진 촬영 · 채점 (50 장 중 33 장 정답)
- 정혁님과 리더-팔로워 teleop 으로 종이팩 (말차에몽) 누움 · 찌그러짐 버전 시범 녹화



<br>

## 문제점
- PC 는 KANT_15F, 파이는 PA 와이파이에 있어 파이를 못 찾음
- bringup 이 파이가 아니라 PC 에서 돌아 RealSense 를 못 찾음
- 압축 영상 토픽이 없음
- 1 차 사진 73 장: "캔 세움" 이 실제로는 페트병, 나머지는 손이 같이 찍힘
- 누운 캔 사진이 `upright` 로 잘못 기록됨
- teleop: 팔 설정 (`--robot team`) 이 틀려 과부하, 파이 저장 공간 0 으로 사진 누락 (팀 문서)
- 오후에 PC 가 PA 와이파이로 옮겨 가 다시 파이를 못 찾음, OpenCR 이 파이에서 빠져 있음



<br>

## 해결 방법

- SD 카드를 PC 에 꽂아 호스트 이름 · SSH 키로 우리 파이인지 확인 → netplan 에 KANT_15F 추가
- PC `~/.ssh/config` · `ROS_STATIC_PEERS` 를 새 IP 로 (백업 남김)
- `ssh pa06` 뒤에 tmux, 파이에 `ros-lyrical-image-transport-plugins` 설치
- 1 차 사진은 지우지 않고 `_excluded` 로 옮기고, 물건을 놓은 뒤 찍어 캔 51 장 다시 촬영
- 과부하 7 회 · 누락 3 회는 데이터에서 제외 (팀 문서)



<br>

## 결과

- 카메라 영상 PC 수신 15.1 Hz, 한 장 평균 21 KB
- VLM 캔 채점: 50 장 중 33 장 (66 %). 세운 캔 12/16, 누운 캔 21/34. 오답 7 장은 모두 누운 캔 → 페트병, 1 장 1.3 초
- teleop 시범 (말차 종이팩, 팀 문서 `docs/data/teleop_v3.md`): 세움 73 · 누움 69 · 세움 찌그러짐 75 · 누움 찌그러짐 76 회 사용 (전체 310 중 293)

![eval_v1 캔 사진 (다시 찍은 것)](pic/eval_v1_can_sheet.jpg)



<br>

## 느낀 점

- vlm이 이런 작업이었나 싶다. 결국엔 노가다. 아히 재밌네~ 하하



<br>

## 할 일

- OpenCR 을 파이에 다시 꽂고 IMU 보정이 남아 있는지 확인
- 파이 `ROS_STATIC_PEERS` 고치기, 파이 코드 develop 으로 받기
- eval_v1 나머지 (페트병 · 우유팩 · 빈 바닥) 촬영, 누운 캔 자세 기록 고치기 → 단계 2
