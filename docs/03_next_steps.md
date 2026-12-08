# 03. 개선 설계안 (v2 · v3 · PCB rev2)

v1(교육 중 완성본)을 그대로 남기고, 아래 순서로 고칠 계획입니다. 이 문서는 피드백을 받기 위한 설계안입니다.

## v2 — 막힘 없는 펌웨어 (상태 머신)

### 상태와 전이

| 상태 | 하는 일 | 다음 상태로 가는 조건 |
|---|---|---|
| `IDLE` | 모터 정지, CdS 감시 | CdS 값이 현재 위치와 다르고 **2초 동안 유지** → `MOVING_HOME` 또는 `MOVING_LIMIT` |
| `MOVING_HOME` | IN1 = 1, IN2 = 0 | HOME 센서 = 0 → `IDLE` (위치 = HOME) / 시간 초과 → `FAULT` |
| `MOVING_LIMIT` | IN1 = 0, IN2 = 1 | LIMIT 센서 = 0 → `IDLE` (위치 = LIMIT) / 시간 초과 → `FAULT` |
| `FAULT` | 모터 정지, LED(PA5) 깜박임, UART 메시지 | SETUP 버튼(PA8) → HOME 찾기부터 다시 |

### 인터럽트와 폴링 나누기

| 신호 | 방식 | 이유 |
|---|---|---|
| HOME(PB3)·LIMIT(PB5) 센서 | **EXTI 하강 에지** → ISR에서 모터 즉시 정지 + 플래그 | 끝에 닿는 순간 바로 멈춰야 함 (메인 루프가 늦어도 안전) |
| CdS(PB4) | 메인 루프 폴링 + `HAL_GetTick()` 2초 유지 | 천천히 변하는 신호, 흔들림 걸러야 함 |
| 시간 초과 | `HAL_GetTick() - start ≥ MOVE_TIMEOUT_MS` (10 s) | `volatile` 문제(F1) 없이 1 ms 정밀도 |
| SETUP 버튼(PA8) | 폴링 + 디바운스 | 사람이 누르는 입력 |

- EXTI 번호 충돌 없음: PB3 = EXTI3, PB4 = EXTI4, PB5 = EXTI5, PA8 = EXTI8 [RM0008 Figure 21, PDF p.210]. EXTI5·EXTI8은 `EXTI9_5_IRQHandler`를 같이 씀.

### 그 밖에

- `printf`로 상태 전이 로그 (`IDLE → MOVING_LIMIT` 등) → Tera Term으로 테스트 기록
- 수업 때 따라 한 HAL vs BSRR 토글 시간을 오실로스코프로 직접 다시 측정해 주석 값(1.7 µs / 0.55 µs)과 비교

## v3 — 상태 표시 (TM1637 4자리)

- 표시: 현재 상태(`HOME` / `LIMT` / `Err`), 이동 중 남은 시간 등
- 연결 후보: 실드의 빈 FT 핀 **D8 = PA9, D2 = PA10** [F103 DS p.31] — TM1637 모듈이 5 V 풀업이라 FT 핀이 필요 (PA6·PA7은 FT 아님 [F103 DS p.29])
- 붙인 뒤 CLK·DIO 파형을 오실로스코프로 확인 (High 전압이 TM1637 입력 기준을 넘는지)

## PCB rev2

| 수정 | 이유 |
|---|---|
| 아두이노 헤더 풋프린트 방향 수정 + 주문 전 3D/1:1 인쇄 확인 | v1 거울상 실수 ([01 문서 4-1절](01_hardware.md)) |
| LIMIT 입력을 FT 핀으로 옮기거나 분압 | PB5 비-FT ([01 문서 3-2절](01_hardware.md)) |
| 넷 이름 `MOTOR-DIR/CLK` → `MOTOR-IN1/IN2`, 심볼 이름 `MAGNET-*` → `IR-*` | 실제 부품과 맞춤 |
| TM1637 커넥터 추가 | v3 |
