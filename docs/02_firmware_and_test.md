# 02. 펌웨어 (v1)와 테스트

v1 = 교육 4일 차에 동작시킨 코드 그대로입니다. 아래 "알려진 한계"는 교육이 끝난 뒤 직접 다시 읽으며 찾은 것이고, v1 코드는 고치지 않았습니다 (수정은 v2 계획 → [03_next_steps.md](03_next_steps.md)).

## 1. 설정 (STM32CubeMX, `p118.Auto_C.ioc`)

| 항목 | 값 |
|---|---|
| 클럭 | HSI 8 MHz ÷ 2 × PLL 16 = **64 MHz** (`SystemClock_Config`) |
| 입력 | PB3 HOME, PB4 CdS, PB5 LIMIT, PB10 IR, PA8 SETUP — 모두 풀업/풀다운 없음 (센서 모듈이 출력을 직접 구동) |
| 출력 | PB6 = L298N IN1, PC7 = L298N IN2 (푸시풀, 초기값 Low = 정지) |
| UART | USART2 115200 8N1 → ST-LINK 가상 COM, `printf` 재지정 (`__io_putchar`, `\n` 앞에 `\r` 추가) |
| SysTick | 1 ms, 핸들러에서 `timeover++` (시간 초과 판단용) |
| 디버그 | JTAG 끔·SWD 유지 (`__HAL_AFIO_REMAP_SWJ_NOJTAG`) → PB3·PB4를 일반 입력으로 사용 |
| ADC1 | PA0 채널 0 설정만 있음 (실드에 연결 없음, 미사용) |

## 2. 동작 흐름

```
부팅
 └─ SearchHome()            모터 HOME 방향 → PB3 == 0 이면 정지, oldFlag = HOME(1)
while(1)
 └─ Check_CDS()
      cds = PB4
      cds != oldFlag ?
        ├─ cds == 1 → SearchHome()   → oldFlag = HOME(1)
        └─ cds == 0 → SearchLimit()  → oldFlag = LIMIT(0)  (PB5 == 0 이면 정지)

SearchHome / SearchLimit 공통
  모터 출발 → timeover = 0
  while(1):  센서 == 0 → "…에 도착했습니다" → break
             timeover ≥ 5000 (5 초) → "시간이 초과되었습니다. 점검이 필요합니다." → break
  Motorstop()  (IN1 = IN2 = Low)
```

| 함수 | PB6 (IN1) | PC7 (IN2) | L298 동작 [L298 DS p.8 Table 5] |
|---|:---:|:---:|---|
| `MoveHome()` | 1 | 0 | 한 방향 회전 |
| `Movelimit()` | 0 | 1 | 반대 방향 회전 |
| `Motorstop()` | 0 | 0 | 정지 (C = D → fast motor stop) |

- CdS 모듈의 디지털 출력 값 자체를 "가야 할 위치"(1 = HOME, 0 = LIMIT)로 써서, 위치 상태 변수 하나(`oldFlag_Motor`)와 비교만 하는 단순한 구조입니다.

## 3. 테스트

| # | 항목 | 방법 | 결과 |
|---|---|---|---|
| T1 | 부팅 후 HOME 복귀 | 전원 인가 → 모터가 HOME 센서까지 이동 후 정지 | 2026-12-08 재현 시 동작 정상 (사용자 확인) |
| T2 | 밝기 변화 → LIMIT 이동 | CdS 모듈 출력이 바뀌게 밝기 변화 → LIMIT 센서에서 정지 | 2026-12-08 동작 정상 (사용자 확인) |
| T3 | 시간 초과 | 센서를 막지 않고 5초 경과 → 메시지 후 정지 | [예정] Tera Term 로그 |
| T4 | 동작 영상 | HOME ↔ LIMIT 왕복 | [예정] |
| T5 | LIMIT 센서 출력 전압 | 멀티미터, 물체 없음 / 손 가까이 | [예정] — [01 문서 3-2절](01_hardware.md) |

2026-12-08 재현 환경: 12 V는 EVB 보드의 DC 잭을 거쳐 공급(무부하 12.3 V), NUCLEO는 USB 전원 → [01 문서 5절](01_hardware.md).

## 4. 수업 중 실험 — HAL 함수 vs 레지스터 직접 접근 (강사 따라 하기)

`stm32f1xx_it.c`의 SysTick 핸들러에 주석으로 남아 있는 실험입니다. 강사 시연을 따라 해 본 것이고, **아래 시간 값은 수업 중 적어 둔 주석 값이며 이번에 다시 측정하지는 않았습니다.**

| 방식 | 코드 | 주석에 적은 시간 |
|---|---|---|
| HAL | `HAL_GPIO_ReadPin` → `HAL_GPIO_WritePin` 으로 PB6 토글 | 1.7 µs |
| 레지스터 | `GPIOB->ODR & 0x40` 확인 → `GPIOB->BSRR = 1<<6` / `1<<22` | 0.55 µs |

- 코드 구조: 토글 코드 앞뒤로 PC7을 `BSRR`로 Set/Reset 해서 표식 펄스를 만듦 (이 펄스 폭으로 시간을 잰 것. 측정 화면은 남아 있지 않음).
- BSRR은 한 번의 쓰기로 Set(하위 16비트)·Reset(상위 16비트)을 하므로 읽기-수정-쓰기가 필요 없음 [RM0008 9.2.5 GPIOx_BSRR].
- 지금 v1 코드에서는 이 부분이 모두 주석 처리되어 있고, `timeover++`만 동작.

## 5. 알려진 한계 (교육 후 검토)

| # | 문제 | 위치 | 영향 | v2 해결 |
|---|---|---|---|---|
| F1 | `timeover`가 `volatile`이 아님 | `main.c` 26행 (`unsigned int timeover`), SysTick에서 증가 | 지금 빌드(-O0)에서는 동작하지만, 최적화 빌드에서는 컴파일러가 루프 안 값을 다시 읽지 않아 **5초 시간 초과가 안 걸릴 수 있음** | `HAL_GetTick()` 사용 (HAL 내부 `uwTick`은 volatile) |
| F2 | 도착을 기다리는 동안 `while(1)`에 갇힘 | `SearchHome/SearchLimit` | 이동 중(최대 5초) 다른 일을 못 함 — 버튼·표시기 추가 불가 | 상태 머신 + 메인 루프 폴링 |
| F3 | 시간 초과도 도착처럼 처리 | 두 함수 모두 break 후 `oldFlag` 갱신 | 센서 고장·걸림이 있어도 다음 동작으로 넘어감 | FAULT 상태로 정지, 재시도 조건 분리 |
| F4 | CdS를 한 번 읽고 즉시 이동 | `Check_CDS()` | 해 질 무렵·구름 등 경계 밝기에서 HOME↔LIMIT 왕복 가능 | 같은 값이 2초 유지될 때만 이동 |
| F5 | 시작 시 HOME 센서가 이미 0인지 따로 처리 안 함 | `SearchHome()` 시작 | 이미 HOME이면 바로 도착 처리되어 문제는 없으나, 센서 단선(항상 0)과 구분 불가 | 이동 시작 후 센서 변화 확인 |
| F6 | 하드웨어: LIMIT 입력 PB5가 FT 아님 | [01 문서 3-2절](01_hardware.md) | 센서 출력이 4.0 V를 넘으면 정격 위반 | PCB rev2에서 핀 변경 또는 분압 |
