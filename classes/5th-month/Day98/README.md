Date: 2026 Dec 23, Wednesday

## 오늘 배운 것
- 라이다 범위를 줄이고 (0.12 ~ 3.5 m) 샘플링을 줄이면 SLAM CPU 가 약 26 % 줄어듦. 대신 `pose_publish_period_sec` 0.2 면 위치 갱신이 5 Hz 로 느려져 Nav2 와 같이 쓰기엔 부족
- 코드는 **실행되는 기기의 것**이 적용됨. Cartographer · teleop 은 PC, 라이다 범위 · 팔 속도는 Pi → PC 에서 바꾼 건 rsync 후 Pi 의 `~/waffle_mpx` 에서 빌드해야 함
- Gazebo 에서 지도가 틀어지는 건 odom 오차 (최대 93 cm · 29°) 탓일 수 있음. 실물에서는 오히려 잘 나옴 (벽 97 % 가 10 cm 안)
- Nav2 는 2 단: 플래너 (Dijkstra · A* · Hybrid A*, 어느 길로) + 컨트롤러 (DWB · RPP · MPPI, 지금 속도). AMCL 은 위치. Nav2 자체는 창이 없고 RViz 로 봄
- DWB = 낼 수 있는 속도 후보마다 궤적을 굴려 보고 critic 점수가 가장 낮은 것을 고름. 튜닝은 속도 · 가속 한계와 critic 가중치
- Dijkstra 경로 모양은 플래너보다 global costmap 의 inflation 이 더 크게 바꿈
- 키 반복 시작 전 빈 시간 (0.5 초) 때문에 텔레옵이 멈칫함 → 끊기는 시간을 0.05 초로



<br>

## 오늘 한 것 

- 강의 자료: [주행 성능 최적화 (노션)](https://app.notion.com/p/43d79696939580daa1f8dcbcaa3a73e6?v=b6879696939582caa7ca8867d3aee2e8)
- [SLAM 최적화 · pa06 Nav2 일지 (12/23)](nav2_log.md)
- Cartographer 설정 변경 효과를 Gazebo bag 재생으로 비교
- Gazebo 경기장 (`arena_1216_final`) 월드에서 SLAM, 지도 저장
- PC 코드를 Pi 에 맞추고 (백업 → rsync → 빌드) 실제 경기장 SLAM, 지도 저장
- `tools/teleop` 멈칫 · 너무 빠름 고침
- 팀 미션 (DWB + Dijkstra 튜닝) 이해, 노션 페이지 내용 정리
- `pa06_nav2` 패키지 만들기, 실제 pa06 자율주행
- 플래너 × 컨트롤러 9 개 조합표 만들기
- 파일 앱이 안 열리는 문제 해결



<br>

## 문제점
- Gazebo 경기장 자동 주행에서 지도가 오른쪽 위부터 틀어짐
- Gazebo 텔레옵에서 `w` 를 눌러도 안 감
- Pi 빌드가 아무것도 안 됨 (설정은 새것, 프로그램은 12/17 것)
- 실물 SLAM 을 켰는데 RViz 창이 안 뜸
- 텔레옵이 누르면 갔다 멈췄다 하고 너무 빠름
- Nav2 창이 안 뜸, 목표를 찍어도 반응 없음
- 파일 앱이 `Failed to open display` 로 꺼짐



<br>

## 해결 방법

- odom 오차가 유력 → 회전은 짧게 끊고 벽에 안 닿게 직접 조종해서 저장
- 텔레옵 터미널 클릭 · 영문 · Caps Lock 끄기, 한 번에 1 cm/s 씩이라 여러 번 누르기. 느리면 `gui:=false`
- 빌드를 홈 폴더에서 했던 것 → `cd ~/waffle_mpx` 후 6 개 패키지만 다시 빌드
- 터미널이 `ros2 topic hz /scan` 에 머물러 있었음 → `Ctrl+C` 후 `cartographer.launch.py start_rviz:=true`
- 키 반복 빈 시간을 메워 끊김 0.05 초, 기본 속도 절반, `Q`/`E` 단계 추가
- Nav2 는 RViz 로 조작 (`./rviz-nav2`). 반응 없던 건 Nav2 터미널에 `Ctrl+C` 가 들어가 꺼져 있었던 것 → 다시 켜고 계속 켜 두기
- `dbus-update-activation-environment --systemd DISPLAY=:1 XAUTHORITY=/run/user/1000/gdm/Xauthority`



<br>

## 결과

| 항목 | 변경 전 | 변경 후 |
|---|---|---|
| SLAM CPU 시간 (46 초 bag) | 4.10 / 4.23 초 | 3.13 / 3.05 초 |
| 위치 갱신 | 약 200 Hz | 5 Hz |

- 실제 경기장 지도 `arena_real`: 그려진 벽 97 % 가 원본 10 cm 안 (중앙값 2 cm), 원본 벽 86 % 가 새 지도 10 cm 안

![왼쪽 Gazebo 경기장 지도, 오른쪽 실제 경기장 지도](pic/arena_maps_1223.png)

- `pa06_nav2`: 가상 상자 피해 2.3 m 4 번 모두 도착 (오차 11 ~ 14 cm), 실제 pa06 RViz 목표 4 번 모두 도착



<br>

## 느낀 점

- 오늘은 송년회. 오늘도 복습과 보충수업의 반복이었지만 그래도 하나하나 nav2, cartographer를 하나씩 자세히 보게 되면서 최적화 과정을 밟으니 재밌다. 과연 어떻게 더 최적화 하게 될지 궁금하다. 



<br>

## 할 일

- `pa06_drive` 오도메트리 추가, 종료할 때 정지 명령 못 보내는 버그 고치기
- 9 개 조합 가상 비교 → DWB + Dijkstra 튜닝
- 회색으로 남은 안쪽 벽 보강, 고친 teleop 실물 확인
