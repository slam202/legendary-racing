# Legendary Racing v2 Implementation Plan

> 실행: Native (동진님 지시: OK 후 바로 적용). Spec: docs/2026-12-20-legendary-racing-v2-design.md

**구조:** /home/user/work.html(대용량 에셋 3줄을 @@THREE@@/@@MUSIC@@/@@LINES@@ 자리표시) 편집 → build.py로 /home/user/LegendaryRacing_ApexGT_v2.html 생성. 검증: Playwright 헤드리스(콘솔 에러 0 + 상태 assert).

## Review Focus
- 결승 후 피트 예약 상태가 남아 결과가 안 뜨는 경우 → 마지막 랩은 무조건 결과
- localStorage 차단/손상 JSON → try/catch, 기본값
- 고스트 데이터 없음 → 고스트 미표시
- 패드 미연결/중간 분리 → 키보드 그대로 동작
- 재시작 시 sessionStorage 설정이 메뉴 단계에 남아 무한 자동시작 → 1회 소비 후 삭제

## Tasks
1. 무작위 그리드 + 슈퍼하드 베스트랩 HUD 수정 — 검증: cars[0] 출발 순위가 여러 로드에서 달라짐, level3에서 delta에 BEST 표시
2. 운전감: slide 강화(코너 한계 v²·bend 비교), yaw 연출 p.yaw, 스핀 p.spin(1s, v*0.3), 연석(|x| 7.7~9) 카메라 흔들림+럼블음 — 검증: 과속 코너에서 p.spin>0 발생
3. 선택형 피트: p.pitReq, Space/PIT버튼/패드A, 랩 경계에서 pitReq면 pitStart, 아니면 통과. 마모 1랩≈.45, grip 1-.35*wear. AI pitLap 1|2 무작위. 최종랩 → finish() 결과 — 검증: 피트 없이 3랩 완주 시 결과 표시, 예약 시 servicing 클래스
4. 결과 화면 + 재시작(sessionStorage 'lr_cfg', 메뉴 스킵) — 검증: 순위표 6행, 재시작 후 mode==='count'
5. 기록 저장(localStorage 'lr_rec_{track}_{kind}') + 서킷 메뉴/HUD 표시, 신기록 알림 — 검증: 완주 후 키 존재
6. 고스트: 랩 중 0.05s 샘플 [t,x] (s는 lap 기준), 베스트랩 갱신 시 저장, 반투명 차 재생, G키/버튼 토글
7. 시간대 단계(낮/석양/야간): 하늘 셰이더 uniform, 조명·안개, 야간 조명탑 발광 + 헤드라이트
8. 엔진 사운드: 차종별 파형/배음/필터, 변속 시 dip
9. 게임패드: Gamepad API 폴링 → keys/아날로그 입력
