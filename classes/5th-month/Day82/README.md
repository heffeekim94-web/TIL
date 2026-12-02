Date: 2026 Dec 1, Tuesday

## 오늘 배운 것
- 정책은 로봇에 직접 명령하지 않는다. 관측 (설명 · 점수 · 높이 · 행동 후보) 을 받아 execute / hold / reobserve 만 정하고, 실행은 Trial 과 actions.py 가 한다
- 물건을 눕히기도 하면 기준 높이가 하나로는 안 된다 → 종류마다 세움 · 눕힘 구간 두 개
- 쓰레기끼리 1~2 cm 로 붙어 있으면 자른 사진에 옆 물건이 같이 들어가 VLM 설명이 옆 물건 이야기가 될 수 있다
- 가짜 (순간이동 · 고정 행동값 · 정답 확인) 로 먼저 흐름을 끝까지 돌리고, 하나씩 진짜로 바꾼다
- 정답과 비교해 보니 깊이 높이는 ±2 mm 로 정확했다. 그런데 높이 감점 폭 1.5 cm 는 그보다 훨씬 넓어서, 높이로 가릴 수 있던 세운 병을 못 막았다
- MARGIN 은 판단 모델 점수 크기에 맞춰야 한다. SmolVLM2 점수 차는 0.12~1.9 인데 MARGIN 2.0 이라 1등이 맞아도 거의 다 다시 보기가 됐다
- 실제 이동은 순간이동이 아니라 SLAM (Cartographer) 으로 지도를 만들고 Nav2 NavigateToPose 로 간다. zone · 수거함 좌표도 그 지도 기준으로 다시 정해야 한다



<br>

## 오늘 한 것 

- 강의 자료: [분리수거 미션 실습 가이드 (드라이브 PPT)](https://drive.google.com/file/d/1k4r-39kdOHZAh3WzW0jv6dn3ulfBkljO/view) · [실습 저장소 (GitHub project3-recycling-policy-lab)](https://github.com/SpartaPA/project3-recycling-policy-lab)
- [분리수거 정책 시뮬 시험 일지 (12/01)](recycle_policy_sim_log.md)
- 시뮬 연습장을 튜터님 교안 5쪽 구조로 새로 시작 (chat · mission · perception · policy · actions)
- 환경 변경: 받침대 → 바닥 pickup zone (노란 테이프, zone 마다 쓰레기 1~3개)
- 판단 정책 VERSION 1 (노션 예시안 + 세움 · 눕힘 높이 구간) 과 전체 흐름 그림
- 가상 환경에서 한 회차 test run
- 시뮬 로봇을 새 xacro (RM-X52 팔 · LDS-03) 로 교체, 회차마다 `runs/<월일>_<시분>_layout_seed/` 기록 폴더
- 회차 분석 → 노션 프로젝트 노트에 기록
- 실제 흐름 (SLAM + Nav2) 과 지금 시뮬 차이 정리
- 실제 로봇 실행 확인 (진행 중)



<br>

## 문제점
- 선 병을 SmolVLM2 가 "a yellow cube" 로 설명 → 종이팩 수거함에 넣음
- 캔 · 눕힌 물건은 설명이 애매해서 다시 봐도 점수 차가 작음 → 보류 3
- 눕힌 병 "gray cylinder" 를 낱말 목록이 캔으로 읽음
- 시뮬이 11/27 에 바꾼 xacro 가 아니라 11/26 로봇 모델을 쓰고 있었음
- 회차 기록이 덮어써져서 병을 잘못 본 장면 사진이 남지 않음



<br>

## 해결 방법

- (추정) 자른 사진 여백 · 옆 물건 겹침부터 확인하기로 함
- 애매하면 다시 보기 2번 → 그래도 애매하면 `hold` 로 잘못 넣는 것보다 멈추게 둠
- 정책 VERSION 2 후보: 높이 감점 폭 좁히기 (예: 0.005 m), MARGIN 낮추기 (아직 안 함)
- `sim/make_robot.py` 로 새 xacro 에서 로봇을 만들어 `scene.py` 에 연결
- 회차마다 폴더를 따로 만들어 관측 사진 · 판단 결과를 남기게 함



<br>

## 결과

- 한 회차: 집음 2 · 보류 3 · 실패 1 (이동 · 집기 · SmolVLA · 확인은 아직 가짜)
- 정답 비교: 높이 최대 −2 mm, 위치 1~3 cm, 개수 모두 맞음, SmolVLM2 1등 = 정답 11/14, 66초 중 perception 약 53초

![전체 흐름 (policy VERSION 1)](pic/plan_v1.png)



<br>

## 느낀 점

- 어려울 것 같았던 데이타, 정책 역할이 그닥 어렵게 느껴지지 않는다. 이게 리뷰의 힘인가. 알아보면 할 수 있다. 이 자신감을 가지고 마무리할 수 있었으면 좋겠다. 



<br>

## 할 일

- 실제 로봇에서 실행 확인
- 정책 VERSION 2 (감점 폭 · MARGIN), 자른 사진 깊이 마스크, 낱말 매핑 고치기
- 시뮬을 ROS 에 연결해 SLAM · Nav2 로 `travel()` 바꾸기 → 실물에서 같은 명령
- 가짜 → 진짜 (SmolVLA · 팔 집기 · 재관측)
- 12/2 정식 발제 반영
