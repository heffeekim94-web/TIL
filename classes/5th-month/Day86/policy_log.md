date: 2026.12.07
# AUTOBOT 정책 · VLM · teleop 일지 (12/07)
> 작성: 김혜민 · 2026-12-07 (월)
> 강의 자료: [프로젝트 3 발제 (노션)](https://app.notion.com/p/teamsparta/3-4252dc3ef51480a1b27bf5191d5eae3e)

오늘은 **역할이 정책으로 돌아와 수용님 VLM 준비 단계를 이어 받고, 종이팩 teleop 시범을 같이 녹화한 날**이에요.

- 역할: 주행 → 정책, 남는 시간에 수용님 돕기
- 파이 와이파이를 SD 카드로 직접 고쳐 KANT_15F 에 붙임
- 핸즈오프 3-1 ~ 3-5 pa06 으로 통과 (영상 15.1 Hz, VLM 채점 프로그램 동작)
- eval_v1 캔 50 장 채점: 33 장 정답 (66 %), 틀린 건 모두 누운 캔
- 정혁님과 리더-팔로워 teleop 으로 종이팩 누움 · 찌그러짐 녹화

## 1. 파이 와이파이 · 연결 (12:37–13:35)
- PC 는 KANT_15F (10.2.150.159), 파이는 옛 주소 (10.2.15.54) 에서 안 보임 → PA_Group1_5G 에 붙어 있던 것으로 추정 (멀고 접속자 많음, 랜선 없음)
- SD 카드를 PC 에 꽂아 호스트 이름 pa06 · SSH 키로 우리 파이 확인 → `/etc/netplan/50-cloud-init.yaml` 에 KANT_15F 를 nano 로 직접 추가
- 다시 꽂으니 **10.2.151.2** 로 붙음 → PC `~/.ssh/config` (백업 `config.bak-20261207`) · `~/.bashrc` `ROS_STATIC_PEERS` (백업 `.bashrc.bak-20261207`) 수정
- netplan (networkd) 에는 와이파이 우선순위 설정이 없음

## 2. 핸즈오프 3-1 ~ 3-5 (14:43–15:12)
- bringup 이 PC 에서 돎 (`tmux new` 를 `ssh pa06` 보다 먼저 침) → "No RealSense devices were found". 파이에서 다시 실행 → 14:51 BRINGUP READY
- `/camera/color/image_raw/compressed` 없음 → 파이에 `ros-lyrical-image-transport-plugins` 설치 (재설치 때 빠진 것으로 추정)
- 3-3: 15.1 Hz, 한 장 평균 21 KB. QoS best effort 라 `ros2 topic hz` 대신 best effort 로 직접 받아 잼
- 3-4: `capture_wrist.py` 시험 사진 3 장 (실제로는 페트병) → VLM 3 장 모두 plastic bottle (0.70–0.74), 한 장 1.3–1.9 초
- 3-5: 채점 프로그램 끝까지 돎 → 준비 단계 통과

## 3. VLM 평가 세트 eval_v1 — 캔 (15:15–15:39)
- 1 차 73 장 모두 제외 (`_excluded` 로 옮김): "캔 세움" 16 장은 실제로 페트병, 나머지는 손이 같이 찍힘 (물건을 옮기는 도중에 찍은 것으로 추정)
- 다시 찍은 캔 51 장 (손 없음): 세움 16, 누움 35. 가려진 사진 5 장 · 빈 사진 1 장, 누움이 `--pose upright` 로 기록됨. 캔은 코카콜라 1 종
- 채점 (50 장):

| 구분 | 장수 | 정답 | 페트병으로 오답 | unknown | 정답률 |
|---|---|---|---|---|---|
| 세운 캔 | 16 | 12 | 0 | 4 | 75 % |
| 누운 캔 | 34 | 21 | 7 | 6 | 62 % |
| 합계 | 50 | 33 | 7 | 10 | 66 % |

![eval_v1 캔 사진 (다시 찍은 것)](pic/eval_v1_can_sheet.jpg)

## 4. 리더-팔로워 teleop — 종이팩 누움 · 찌그러짐
- 정혁님과 teleop 으로 로봇 팔을 종이팩 (말차에몽) 이 평평하게 누운 자리로 가게 하는 시범, 찌그러진 버전도 똑같이 진행
- 내 쪽 기록은 없고, 결과는 팀 문서 `docs/data/teleop_v3.md` (수용님 작성, 12/8 커밋 `f8121d8` → PR #38 로 develop 머지) 에 있음
- 구성: 팔로워 pa24 + 카메라 + 녹화, 리더는 상대 조 로봇 (logicat-teleop), 10 fps, 시작 자세 `0 -0.446 -1.072 1.985`, 명령문 `pick up the {upright|lying} paper pack` (찌그러짐도 같은 문장)

| 폴더 | 전체 | 사용 |
|---|---|---|
| `v3_paper_upright` | 79 | 73 |
| `v3_paper_lying_matcha` | 76 | 69 |
| `v3_paper_upright_matcha_crushed` | 79 | 75 |
| `v3_paper_lying_matcha_crushed` | 76 | 76 |
| 합계 | 310 | 293 |

- 문제 (팀 문서): `--robot team` 설정이 틀려 팔이 돌고 손목이 눌려 과부하 → 7 회 제외, 파이 저장 공간 0 → 사진 누락 3 회 제외
- 정혁님 12/7 커밋은 없음 (GitHub 확인). 12/7 커밋은 fps 10 통일 (`a2dc81d`) 하나

## 5. 다시 파이 찾기 (15:58–16:34)
- PC 가 PA_Group1_5G (10.2.15.136) 로 옮겨 가 파이와 안 통함 → KANT 로 다시 옮기니 같은 10.2.151.2 로 찾음
- 파이 `.bashrc` `ROS_STATIC_PEERS` 는 옛 값 (10.2.15.136) 그대로
- OpenCR 이 15:45 이후 파이에서 빠져 있음. 다른 팀이 펌웨어를 올렸다면 IMU 보정이 빠졌을 수 있음 (확인 안 됨)

## 다음 할 일
- [ ] OpenCR 다시 꽂고 IMU 보정 남아 있는지 확인
- [ ] 파이 `ROS_STATIC_PEERS` 고치기, 파이 코드 develop 으로 받기
- [ ] eval_v1 나머지 (페트병 · 우유팩 · 빈 바닥) 촬영, 누운 캔 자세 기록 고치기
- [ ] 단계 2 설정 비교
