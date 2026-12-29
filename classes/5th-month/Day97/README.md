Date: 2026 Dec 22, Tuesday

## 오늘 배운 것
- 21강: J17 을 가까운 waffle4 에 넘기면 (인계 포함) 마지막 완료가 82.4 초 → 39.1 초. 한 로봇에 몰리지 않고 이동 거리 · Nav2 요청도 줄어듦
- 06-06 의 epoch = 제어권이 넘어갈 때마다 1 씩 오르는 "세대 번호". 옛 세대 번호가 붙은 명령 (좀비 명령) 을 걸러 냄. 머신러닝 epoch 와 다른 뜻
- 22강 V2V: 로봇끼리 위치 메시지를 주고받을 때 지연 · 끊김 · 중복 · 순서 뒤바뀜 · 좌표계 바꿔치기가 생김 → 좌표계 `map` · 지연 0 ~ 500 ms · 순번 검사로 거름
- 지금 폴더의 스크립트도 이름만 쓰면 안 돌아감 (`command not found`) → `bash 파일` 또는 `./파일`
- 수동 조종 정지 타임아웃이 키 반복 시작 (0.5 초) 보다 짧으면 (0.3 초) 가다 서다 반복
- Cartographer 지도는 같은 공간에서 조금 움직이면 거의 그대로. 안 보이던 곳으로 1 ~ 2 m 가야 넓어짐. 로봇에 붙은 부품이 라이다에 잡히면 "안 움직였다" 고 착각할 수 있음
- kTLS = TLS 데이터 암호화를 커널이 대신 하는 기능. 일반 사용자도 켤 수 있는 커널 코드라 버그가 root 탈취로 이어짐. `install tls /bin/false` 로 모듈 로드를 막음



<br>

## 오늘 한 것 

- 강의 자료: [21강 부하 분산과 재배정 (드라이브 PPT)](https://drive.google.com/file/d/11BYduseyDDik3xr7IWNIycVck953_Vzd/view) · [22강 V2V 상태 공유 프로토콜 (드라이브 PPT)](https://docs.google.com/presentation/d/1OpjRYiRSLWmy51TvDM3ymhbY1BxsMipkmWsAXObIEYA/edit)
- [pa06 패키지 · 21 · 22강 일지 (12/22)](pa06_log.md)
- 21강 student 회차 → keep 과 비교표 채우기
- 22강 V2V 실습 준비 (`run.bash check 64` 13 개 ok)
- 어제 만든 pa06 조종 패키지 점검 · 고치기, `pa06_cartographer` 패키지 만들기
- kTLS 보안 공지 조치 (튜터님 공지대로 진행) · 뜻 알아보기
- 쪽지시험 복습 노트 사이트 찾기, 파이 IP 갱신 (`10.2.170.75` → `10.2.170.66`)
- 크롬 원격 데스크톱이 오프라인인 원인 찾기
- 개인 프로젝트 시작 → [VFP Day01](../../../personal_project/VFP/Day01/README.md)



<br>

## 문제점
- 21강 2회차 실행기가 도메인 19 로 떠서 `report.py` 가 `No tasks observed`
- 22강 `check_setup.bash: command not found`
- 22강 설치 검사에서 `test_starter_baseline` 실패
- pa06 조종: 전진 키를 누르면 가다 서다 하고 너무 느림
- Cartographer 를 켜고 움직였는데 RViz 지도가 안 바뀜
- 크롬 원격 데스크톱이 "인터넷 연결 안 됨" 으로 나옴



<br>

## 해결 방법

- `gazebo.bash` 뒤에 `64` 를 빼먹어 기본값 19 → 끄고 `bash ../20-task-allocation/gazebo.bash 64` 로 다시
- 22강은 `check_setup` 이 아니라 `cd ~/waffle_mpx/src/lessons/22-v2v && bash run.bash check 64`
- 21강처럼 `starter/22.py` 를 고쳤던 것 → `python3 lab.py 22` 로 work 에 복사 → `grep` 확인 → `git restore starter/22.py`
- 정지 타임아웃 0.3 → 0.6 초, 전진 0.05 → 0.15 m/s, 회전 0.3 → 0.5 rad/s 로 바꾸고 Pi 에 교체 (조종 프로그램을 끈 뒤)
- 지도: 스캔 10 Hz · `/map` 1 초마다 정상, 추정 움직임이 18 cm · 15° 뿐 → 실제 이동과 비교하는 법 (RViz TF, `i` 5 초) 은 내일
- 원격 데스크톱: 인터넷 문제가 아니라 컴퓨터 이름이 바뀌어 (`haeminkim-Legion-Pro-5-16IAX10` → `haeminkim`) 호스트가 설정 파일을 못 찾고 꺼져 있었음



<br>

## 결과

| 항목 | keep | student |
|---|---|---|
| J17 담당 / 마지막 도착 | waffle1 / waffle1 | waffle4 / waffle1 |
| 완료 · 마지막 완료 | 4/4, 82.4 초 | 4/4, 39.1 초 |
| 가장 늦은 − 가장 빠른 완료 | 45.1 초 | 2.9 초 |
| WAIT 합계 · 총 이동 거리 | 19.5 초, 24.08 m | 18.0 초, 14.07 m |
| Nav2 전송 · 성공 · 취소 | 25 / 25 / 0 | 15 / 15 / 0 |

- `pa06_cartographer`: 가상 방 6 m 주행 위치 오차 평균 3 cm (최대 6 cm), 실제 라이다 약 25 초 지도 생성
- 22강은 설치 검사까지, 주행 회차는 아직



<br>

## 느낀 점

- 이제 그룹 프로젝트를 하면 내 개인 프로젝트를 못하니 지금밖에 시간이 안난다. 튜터님이 추천해주신 내용대로 인지쪽을 해보려 하는데 포지션적으로는 data collection에 가깝다. 흠.. 과연 이 일을 하는게 맞는지 조금은 조심스럽고 시간 낭비일까 하지만 그래도 도전해보고싶다. 



<br>

## 할 일

- 21강 "달라진 이유" 직접 쓰기 (예상 vs 실제: keep 53.5 → 82.4 초, student 23.4 → 36.2 초)
- 22강 1회차 (`--starter`) · 2회차 (`work/22.py`) 주행 비교
- Cartographer: 실제 이동 거리와 화면 비교, 로봇 오른쪽 30 ~ 40 cm 물체 확인 → 방 지도 저장 → 오도메트리 추가
- 원격 데스크톱 설정을 새 이름으로 복사해 다시 켜기
