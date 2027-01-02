date: 2026.12.31

# Turtle Ninja 매니퓰레이터 일지 (12/31)

> 작성: 김혜민 · 2026-12-31 (목)

오늘은 **문어 다리형 엔드 이펙터를 구상하고, MoveIt 2 패키지를 만들어 모의 로봇을 움직인 날**이에요.

- SpiRob 을 참고한 40 cm 문어 팔의 하드웨어 제안서 · 견적 · 3D 개념 모델을 만듦
- OpenManipulator-X 용 MoveIt 2 패키지 `blood` 를 만들고 빌드함
- Execute 를 눌러도 안 움직이던 문제를 고쳐 팔과 그리퍼가 모두 움직임
- `move_group` 종료 오류를 재현하고 이슈 글을 준비함. 등록은 아직
- 코드와 문서는 Codex 에게 요청해서 만듦

<br>

## 1. Blood 설치

- Blood 는 PC 에 설치하는 프로그래밍 언어. 0.0.28 과 Clang 18 을 설치하고 `blood test` · `blood run` 확인
- 아직 pre-alpha 라 편대 과제는 Python 으로 계속하기로 함
- 연습으로 "비싸요" GIF 이모티콘을 Python 과 Blood 로 각각 만듦 (약 246 KB / 138 KB)

## 2. 문어 다리형 엔드 이펙터 (OCTO-400)

![문어 팔 3D 개념 모델: 조립 모습과 내부 와이어](pic/octo_arm.png)

| 항목 | 내용 |
|---|---|
| 길이 · 시험 하중 | 40 cm · 1 kg (목표값) |
| 몸체 | 16 분절, PLA 골격 + TPU 95A |
| 구동 | 모터 2 개 (XM430-W350-R) 가 와이어를 당김, 6:1 감속 |
| 제어 | ESP32 + U2D2, 로드셀로 장력 측정 |

팔을 수평으로 끝까지 뻗고 1 kg 을 들 때의 계산 (팔 무게 400 g 으로 가정):

- 뿌리에 걸리는 힘 (모멘트) 4.71 N·m
- 설계 와이어 장력 246 N, 모터 토크 0.547 N·m

| 단계 | 예상 비용 |
|---|---|
| 손으로 당겨 보는 시제품 | 140,000 원 |
| 모터까지 전부 | 1,395,880 원 |
| 예비비 10 % 포함 | 1,535,468 원 |

- 모터와 통신 기판은 판매처 가격, 나머지는 추정 견적
- 구조를 보여 주는 개념 모델이고 제작용 CAD 는 아님. 실물 검증도 아직
- 파일: `~/octo-proposal/` (제안서 `OCTO-400.pdf`, 3D 모델 `assembly/OCTO-3D.html`)

## 3. MoveIt 2 패키지

위치: `~/ros2_ws_test/src/moveit2` (패키지 이름 `blood`). 이름만 `blood` 이고 코드는 Python 과 CMake.

| 노드 | 하는 일 |
|---|---|
| `sense_monitor` | 관절 값이 잘 들어오는지 확인 |
| `kinematics_monitor` | FK / IK 계산 |
| `planning_server` | 경로 생성 (MoveIt 의 `move_group`, OMPL RRTConnect) |
| `trajectory_server` | 경로가 장애물과 부딪히는지 검사 |
| `rviz2` | 로봇과 경로를 화면에 표시 |

- 설정 파일: `planner.yaml` · `joint_limit.yaml` · `kinematics.yaml` · `mock_controllers.yaml`
- FK / IK 성공, 경로의 점 17 개가 충돌 검사를 통과, 가상 장애물을 넣으면 충돌을 감지

```bash
cd ~/ros2_ws_test
source /opt/ros/lyrical/setup.bash
source install/setup.bash
ros2 launch blood blood.launch.py
```

## 4. Plan 은 되는데 Execute 가 안 됨

| 원인 | 고친 것 |
|---|---|
| MoveIt 에서 실행 기능이 꺼져 있음 | 켬 |
| 경로를 받아 움직일 컨트롤러가 없음 | `ros2_control` 모의 컨트롤러 추가 |
| 관절 값을 고정해서 보냄 | 움직임에 따라 바뀌게 함 |
| RViz 가 미리보기를 계속 반복 | 한 번만 재생 |

- 고친 뒤 팔과 그리퍼가 모두 목표 위치에 도착
- 모의 로봇에서만 확인. 실제 모터 구동과 3D 센서 장애물 인식은 아직 (`moveit_ros_perception` 필요)

## 5. `move_group` 종료 오류

- `move_group` 만 켰다가 끄는 코드로도 3 번 중 3 번 Segmentation Fault → 내 패키지 설정 때문은 아닌 것으로 보임
- 환경: ROS 2 Lyrical, MoveIt 2.15.2
- 비슷한 이슈: [moveit2#1597](https://github.com/moveit/moveit2/issues/1597) (Humble, 닫힘), [moveit2#3680](https://github.com/moveit/moveit2/issues/3680) (Jazzy, 열림). 원인이 같은지는 모름
- 이슈 등록은 권한 오류 (403) 로 실패. 글은 `~/ros2_ws_test/moveit2-lyrical-issue.md` 에 준비해 둠

## 다음 할 일

- [ ] MoveIt 2 이슈 글을 읽어 보고 직접 올릴지 정하기
- [ ] 패키지의 launch 파일과 설정을 직접 읽고 이해하기
- [ ] 문어 팔: 수동 시제품부터 만들지 정하기
