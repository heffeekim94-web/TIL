date: 2026.12.10

# Turtle Ninja 정책 · VLA v4 · 시뮬 시험 일지 (12/10)

> 작성: 김혜민 · 2026-12-10 (목)
> 강의 자료: [프로젝트 3 발제 (노션)](https://app.notion.com/p/teamsparta/3-4252dc3ef51480a1b27bf5191d5eae3e)

오늘은 **규진님 FSM (`feat/integration`) 을 실물로 돌려 보고, 물건을 밟지 않게 정책을 고치고, 수용님 VLA v4 로 실물 캔 집기에 처음 성공한 날**이에요.

- 오전 실물 (`fake:=none`, pa06): VLM 판정은 7 번 모두 정답 (신뢰도 0.999 ~ 1.0). 대신 로봇이 재활용품을 밟고 다니고, 좁은 틈에서 30 ~ 37 초씩 7 번 버팀
- 내 브랜치 `feat/policy-object-avoid` (규진님 `feat/integration` 에서 땀): 전역 costmap 0.28 / 10, 진척 없음 판정 15 초로 빨리 포기
- 수용님 VLA v4 (`teleop_v4_0_s20k`) 를 받아 pa06 에서 세운 캔 집기 3 / 3 성공 (무거운 캔은 무게 확인도 True) → 미션 `vla_node` 에 v4 방식을 옮김
- 오후 · 저녁 Isaac 시뮬 (VLM + VLA): 코너에서 맴돌기 · 위치 착각 · 수거함 앞 막힘을 보고 FSM · Nav2 를 계속 고침 (커밋 · 푸시는 내가)
- 20:08 시뮬 시험: 탐색 3 / 3 정답, 집기는 페트병 1 개만, 수거함에 넣기 0

<br>

## 1. 오전 실물 시험 (pa06, `fake:=none`)

- 아침에 파이 IP 가 바뀜 (`10.2.170.98` → `.75`) → PC `~/.bashrc` 의 `ROS_STATIC_PEERS` 고치고 창마다 `source ~/.bashrc`
- Nav2 가 `map` TF 를 못 받아 켜지다 멈춤 → bringup → `/scan` 확인 → Nav2 → bag → mission 순서로 다시 띄움
- 파이 URDF 가 12/4 것이라 joint3 아래 한계 (−0.94) 에 걸려 observe 자세가 안 됨 → 파이에서 `waffle_description` · `waffle_bringup` 다시 빌드
- 파이 시계가 9 월로 돌아가 GitHub SSL 이 실패 → `sudo date -s` 로 맞춤 (파이는 RTC 가 없고 chrony 를 씀)
- VLM 저장 (`~/vlm_runs/1210_1032`): 판정 7 번 모두 정답 (can 4, carton 2, bottle 1)
- bag `~/bags/integ_1210_1044`: costmap 이 두꺼우면 NO_PROGRESS 7 번, 고친 뒤 CONFIRM → APPROACH → PICK (VLA 없음) → RETURN_HOME → DONE 까지 감

## 2. 물건을 밟고 다니는 이유 → 정책 수정

- 재활용품을 피하는 장치가 **전역 지도에 작은 원 (반경 0.05) 하나 그리기** 뿐이었음
  - 로봇 0.30 m 안의 물체는 지도에서 빼고, 3 번 봐야 지도에 올리고, 5 번 못 보면 잊어버림
  - 지역 costmap 에는 물체 층이 없음, LiDAR (높이 12.8 cm) 는 물체 위로 지나감
- 원칙: **밟느니 차라리 돌아간다.** 지금 집으러 가는 물체만 APPROACH · PICK 동안 지도에서 뺌
- `nav2_params.yaml`: 전역 inflation 0.45 / 4.0 → **0.28 / 10.0**, `movement_time_allowance` 10 → 6, Smac `cost_travel_multiplier` 2 → 6
- `mission_fsm.py`: `NO_PROGRESS_S` 30 → 15 초
- costmap 그림 읽는 법: 하늘색 = `robot_radius` 0.17 (로봇 중심이 들어가면 몸이 벽에 닿음), 분홍 = inflation. 지역 inflation 은 제자리 회전 반경 0.264 m 보다 커야 해서 0.27 유지
- 내 실수: 처음에 다른 세션 값 (지역 0.12, 전역 0.1) 을 넣어 로봇이 멈춤 → 실행 중에 지역 0.27 / 20, 전역 0.30 / 8 로 바꿈

## 3. VLA v4 실물 집기 (pa06)

- 수용님이 준 가중치 `smolvla_teleop_v4_0_s20k_020000.zip` → `~/autobot_data/train/teleop_v4_0_s20k/checkpoints/020000/pretrained_model` (PC GPU 에서 돌림, 파이는 할 일 없음)
- v4 는 미션 `vla_node` (v3) 와 맞지 않음
  - 지시문: `pick up the {standing|lying} {can|bottle|carton}` (v3 는 `approach the ...`)
  - 관절 값에 OFFSET `[0.023, −0.014, 0.023, 0.056]` 을 빼서 넣고, 결과에 다시 더하고, 다듬기 (이동 평균 5) · 한계 검사 (어댑터 v1.2-4d)
  - 시작 자세 `[0, −0.46, −1.05, 2.04]` → observe 자세와 joint4 가 0.055 달라서 `--goto-start` 필요
- 드라이런 2 번은 놓인 물건과 지시문이 달라서 참고만 (can 지시문에 종이팩, carton 지시문에 캔)
- 실제 집기 (`--send --speed 0.5`): 빈 캔 성공 (무게 확인은 실패) → 위치 바꿔서 성공 → **무거운 캔 성공, 무게 확인도 True**
- 잡았는지 판단은 무게 대신 **그리퍼 힘 (effort)** 으로 하기로 (`HELD_A` 0.1 A)

![VLA v4 로 무거운 캔 집기 (손목 카메라, 청크 0 ~ 4)](pic/vla_v4_heavy_can.jpg)

- 미션 `vla_node.py` 에 v4 방식을 옮김: 청크 통째로 받아 앞 20 스텝만 실행, 시작 자세로 먼저 이동, 끝이 1.5 cm 안 움직이면 멈춤 (최대 6 청크), `adapter_v4.py` 는 수용님 브랜치에서 그대로 복사
- 실물 미션 (`policy_1210_1421`, `1429`) 은 배터리가 다 돼서 중간에 멈춤

## 4. 오후 Isaac 시뮬

- 순서: Isaac `run_virtual.py scene` → ▶ 재생 (`SIM READY`) → `start.sh mode:=virtual` (`BRINGUP READY`) → Nav2 → mission. 순서가 틀리면 `no OpenCR on /tmp/vopencr`
- 벽을 스치는 경로: 스무더가 얇은 안쪽 벽 끝을 잘라 먹음 → `w_data` 0.2 → 0.5
- 벽을 통과하려고 계속 후진: 스무더가 아니라 **로봇이 자기 위치를 크게 틀림** (AMCL 드리프트). Isaac LiDAR 는 0.4 m 안을 못 봄
- D435 깊이로 멈추기 (`depth guard`): localizer 가 PATROL · GOTO_OBJECT · RETURN_HOME 에서만 로봇 앞 상자 안 점을 `/perception/depth_obstacles` 로 보내고, collision_monitor 가 받음
- `fake:=ai` 는 가짜 인지 (`fake_servers`) 가 종류를 정해서, VLM 판정을 보려면 `fake:=none` 이어야 함
- 씬 물체가 3 개인데 `objects:=5` 로 띄워서 계속 돔 → `objects:=3`
- Isaac + VLM + VLA 를 같이 돌리면 GPU 가 바빠서 손목 카메라가 1.5 Hz 까지 떨어짐 (평소 약 17 Hz) → 물체를 놓치거나 잊음

## 5. 저녁 FSM 고치기 (시뮬 보면서)

| 본 것 | 고친 것 |
|---|---|
| 목표 직전 5 cm 맞추다 6 초 동안 10 cm 못 움직여 실패 | `GOTO_NEAR` 0.12 m 안이면 도착으로 봄, 실패하면 팔 들고 그 자리에서 확인 |
| 옆에 있는 물건을 두고 멀리 갔다 옴 | 로봇 0.6 m 안 후보는 한 번만 봐도 먼저 보러 감 (`NEARBY_R`) |
| 이동 중 물체를 못 봄 | 손목 카메라가 목표를 계속 바라보며 이동 (`gaze`), 가까우면 몸 대신 팔을 돌려 확인 |
| 수거함 앞 마지막 15 cm 에서 막힘 | 수거함 근처 (0.15 m) 까지만 가고, AMCL 로 0.10 m 넘게 벗어나면 0.30 m 물러났다 다시 들어감, joint1 을 칸 중심으로 돌려 내려놓음 (45° · 0.45 m 넘으면 바닥에 내려놓기) |
| 물체를 가까이서 지도에서 빼서 밟음 | `NEAR_ROBOT` 0.30 → 0.24 (0.22 아래면 `Start occupied`) |
| 벽 근처 물체를 벽으로 착각 | localizer `wall_clearance` 0.12 |
| 지나간 장애물 표시가 안 지워짐 | 지역 costmap 에 `depth_layer` 추가, localizer 가 바닥 점 (`/perception/depth_floor`) 도 보내 지우기 |
| VLA 접근이 덜 끝남 | `vla_chunks` 인자 추가 (기본 8) |

- 커밋: `3e2cdf2` · `d696fad` · `c356dbb` · `84a8ba7` · `8d26e5c` · `bdbd626` (feat: adjust mission)

## 6. 20:08 시뮬 시험 결과

- 탐색 3 / 3 정답: pet 0.99, can 1.00, carton 1.00
- 캔 집기 2 번 실패: GOTO 실패 뒤 "팔 들고 확인" 이 **수거 단계에서도** 켜져서 방향을 안 맞추고 APPROACH → 누운 캔이 손가락에 가로로 걸림
- 종이팩 집기 2 번 실패: 8 청크가 끝날 때도 VLA 가 7 ~ 8.5 cm 씩 움직이는 중
- 페트병: 두 번째에 집음 → 수거함 앞에서 물러났다 들어가기는 됐지만 `DOCK_FAILED bin back wall at inf` (Isaac LiDAR 가 0.4 m 안을 못 봄) → 바닥에 내려놓기
- 결과: 집기 1 / 3, 수거함 0, **이번 시험은 rosbag 이 없음**

## 7. lora_v2 세움 · 누움

- eval_v2 를 자세로 나눠 보면 종류는 세움 · 누움 모두 잘 맞힘 (틀린 2 장은 모두 nothing 으로 답함)
- 세웠다 · 누웠다를 **답하지는 못함**: 보기가 can · plastic bottle · carton · nothing 뿐
- 학습 사진 폴더 이름에 standing · lying 이 있어서 사진을 새로 찍지 않고 보기를 늘려 다시 학습할 수 있음
- 가중치 · 학습 데이터에 깊이 정보는 없음 (RGB 만)
- 사진 고르는 코드가 `carton_*` 4 폴더만 쓰고, `grid_carton_*` (정상 · 찌그러짐 × 세움 · 누움 × 초코 · 말차) 는 안 쓰고 있었음

## 다음 할 일

- [ ] "팔 들고 확인" 은 탐색 단계에서만
- [ ] DOCK: LiDAR 가 `inf` 면 AMCL 거리로 멈추기
- [ ] `vla_chunks:=12` 로 시험
- [ ] 위치 틀림 알아채기 (LiDAR-지도 겹침 · odom 대비 AMCL 튐) → 멈추고 다시 위치 잡기
- [ ] 실물로 depth guard · depth_layer 확인 (rosbag 꼭)
- [ ] lora 세움 · 누움 학습 (grid_carton 폴더 포함)
