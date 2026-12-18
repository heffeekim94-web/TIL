Date: 2026 Dec 11, Friday

## 오늘 배운 것
- AprilTag (tag36h11) 는 OpenCV aruco + solvePnP 로 카메라에서 태그까지 거리를 잴 수 있음. 회색 벽 위 흰 테두리처럼 바깥 사각이 먼저 잡히면 태그를 버려서 `minMarkerDistanceRate` 를 낮춰야 했음
- Isaac LiDAR 는 0.4 m 안을 못 봄 (inf), 실물 LDS-03 은 0.1 m 까지 봄 → 시뮬에서는 태그 · odom 거리로 대신
- 와플은 회전 중심이 뒤쪽이라 제자리에서 돌면 뒤 모서리가 약 0.24 m 를 쓸어 냄 → 돌기 전에 주변 확인이 필요
- `fake:=ai` 는 집기를 가짜로 하고, `fake_objects` 좌표에 가짜 후보를 띄움. 그리퍼 판정은 진짜라 Isaac 에서는 늘 빈손
- 실물 사진으로 학습한 VLM (lora_v2) 은 Isaac 에서 그린 페트를 잘 못 알아봄
- RAG = 답하기 전에 비슷한 자료를 검색해서 같이 보여 주는 방식. 우리한테는 정답 붙은 사진을 벡터로 저장해 두고 비슷한 사진으로 종류를 투표하는 INSPECT 보강이 맞음
- 다른 브랜치 기능을 가져올 때는 함수 단위로 충돌 (이름 겹침, 전제 조건) 을 먼저 맞춰 봐야 함



<br>

## 오늘 한 것 

- 강의 자료: [프로젝트 3 발제 (노션)](https://app.notion.com/p/teamsparta/3-4252dc3ef51480a1b27bf5191d5eae3e)
- [미션 FSM · 수거함 DOCK · develop 합치기 일지 (12/11)](mission_log.md)
- FSM 직진 주행 · 파이카메라 AprilTag DOCK · VLA 1.0 배속 → Isaac 회차 3 / 3 (bag `~/bags/sim_1211_1033`)
- 실물 pa06 회차 2 / 3 (bag `~/bags/real_1211_1111`), bag 으로 실패 원인 분석
- 수거 단계 포기 없는 재시도, 돌기 전 주변 확인
- develop 과 비교해 5 가지 (Spin 뺀 BT, EKF, 칸 정면 줄 + DOCK 0.30 m, IK 놓기, 잡기 판정) 가져오기
- Isaac 방해 상자 시험, `mission_fsm.py` 정리 (안 쓰는 코드 삭제, 섹션 · docstring)
- RAG 를 VLM 종류 판별에 쓰는 방법 정리
- 커밋 · 푸시 (`feat/policy-object-avoid`): `be8f5ab`, `844cb4d`, `6689e76`



<br>

## 문제점
- 파이 IP 가 또 바뀌고 (`.75` → `.93`), 파이 쪽 `ROS_STATIC_PEERS` 는 옛 PC 주소였음
- 실물: 벽 밑 후보를 bottle 로 판별해 탐색이 일찍 끝남, can 기억이 지워짐, 직진 뒤 제자리 회전에서 벽에 닿음, 마지막 can 을 한 번 실패로 포기
- Isaac: 수거함을 밀어 버림, 페트를 can 으로 판별해 캔 칸에 넣음
- 캔 칸 주차가 내가 생각한 측면 주차 (develop `side_dock`) 와 다름
- 방해 상자 시험: `fake:=ai` 라 집기가 늘 빈손, 정답표 좌표가 실제 배치와 다름, 컨펌 없이 집음, 상자가 경기장 밖에 놓임



<br>

## 해결 방법

- PC · 파이 양쪽 `ROS_STATIC_PEERS` 를 오늘 주소로 바꿈 (백업 후)
- 수거 단계 실패는 5 초 뒤 다른 방향 자리에서 다시, 시간 제한 없음 (`retry_later`)
- 돌기 전 `turn_clear()` 로 차체 둘레 0.26 m 확인, 좁으면 Nav2 로 넘기거나 회전 생략
- DOCK: 거리 원천 LiDAR → 태그 → odom, 남은 거리는 늘어나지 않게, 밀어도 안 나가면 멈춤 (`DOCK_STALLED`)
- develop 기능은 함수 단위로 합치고 이름이 겹치는 것은 `turn_clear_by` 로 바꿈, 가짜 환경 9 개 시나리오 통과
- 다음 Isaac 시험은 정답표를 `objects.json` 에서 자동으로, 진짜 VLA, 컨펌 직접



<br>

## 결과

- Isaac 3 / 3 (약 13 분 30 초), 실물 2 / 3 (5 분 36 초, 집기는 첫 시도에 약 19 초)

![실물 INSPECT 사진 5 장 (#4 는 벽 칸막이 밑인데 위에 찍힌 병 때문에 bottle 로 판별)](pic/real_inspect_1211.jpg)

- 실물 carton 칸에서 태그로 0.376 m 정확히 멈춤 (실물 수거함에도 태그가 있음을 확인)
- `mission_fsm.py` 2,393 줄 → 2,359 줄, 모든 함수에 docstring
- 20:00 Isaac 회차: 물체 3 개를 모두 맞게 알아보고 다 넣음



<br>

## 느낀 점

- 어찌어찌 프로젝트 끝. 여기서도 내가 한건 별로 없고.. 매번 이런식으로 뒤처진다면.. 난 무얼 할 수 있을까.. 



<br>

## 할 일

- 캔 칸을 develop `side_dock` 방식으로 바꿀지 정하기
- 물체 긴 축 기준 주차 방식 (A / B) 정하기
- Isaac 시험 환경 고치기 (map_6, 무작위 배치, 선반 상자, 정답표 자동, 진짜 VLA)
- RAG 오프라인 비교 (kNN · RAG + VLM · lora_v2)
- 실물로 DOCK · 장애물 대기 · 잡기 판정 확인, 파이에 새 `robot.launch.py` 받기
- 탐색 완료를 종류 3 가지로 세기, 기억 지우는 범위 줄이기
