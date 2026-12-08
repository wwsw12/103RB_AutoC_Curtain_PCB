# 02. 펌웨어 (v1)와 테스트

v1 = 교육 4일 차에 동작시킨 코드입니다. 2026-12-08 시연 때 **상태 메시지 3줄을 추가하고, LIMIT로 가다가 시간 초과(에러)에 너무 빨리 걸려서 시간 초과를 5 s → 10 s로 늘렸습니다**(직접 수정). 처음에는 LIMIT 쪽만 바꿨고(아래 영상·로그는 이 빌드 = HOME 5 s / LIMIT 10 s), 이후 HOME·LIMIT를 상수 `MOVE_TIMEOUT_MS` 10 s 하나로 맞췄습니다. 동작 구조는 그대로입니다. 아래 "알려진 한계"는 교육이 끝난 뒤 직접 다시 읽으며 찾은 것이고, 구조 수정은 v2 계획입니다 → [03_next_steps.md](03_next_steps.md).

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
부팅  "시스템 시작 먼저 home으로 이동하겠습니다."
 └─ SearchHome()            모터 HOME 방향 → PB3 == 0 이면 정지, oldFlag = HOME(1)
while(1)
 └─ Check_CDS()
      cds = PB4
      cds != oldFlag ?
        ├─ cds == 1 (어두움) → "방이 어둡습니다 home으로 갑니다."  → SearchHome()  → oldFlag = HOME(1)
        └─ cds == 0 (밝음)   → "방이 밝습니다 limit으로 갑니다."  → SearchLimit() → oldFlag = LIMIT(0)  (PB5 == 0 이면 정지)

SearchHome / SearchLimit 공통
  모터 출발 → timeover = 0
  while(1):  센서 == 0 → "…에 도착했습니다" → break
             timeover ≥ MOVE_TIMEOUT_MS (10000 = 10 s, HOME·LIMIT 공통) → "시간이 초과되었습니다. 점검이 필요합니다." → break
  Motorstop()  (IN1 = IN2 = Low)
```

| 함수 | PB6 (IN1) | PC7 (IN2) | L298 동작 [L298 DS p.8 Table 5] |
|---|:---:|:---:|---|
| `MoveHome()` | 1 | 0 | 한 방향 회전 |
| `Movelimit()` | 0 | 1 | 반대 방향 회전 |
| `Motorstop()` | 0 | 0 | 정지 (C = D → fast motor stop) |

- CdS 모듈의 디지털 출력 값 자체를 "가야 할 위치"(1 = HOME, 0 = LIMIT)로 써서, 위치 상태 변수 하나(`oldFlag_Motor`)와 비교만 하는 단순한 구조입니다.
- CdS 모듈 DO가 1/0이 되는 기준: 모듈 안의 LM393 비교기가 CdS 분압 전압(AO)과 가변저항 전압을 비교. **어두우면 AO가 높아져 DO = High(풀업 5 V), 밝으면 DO = Low** [LM393(비교기_TI).pdf SLCS005AH p.19 7.2.2.1 / CdS모듈_회로도(배포처_SunFounder).png / CdS모듈_LM393_OKY3105(배포처_Okystar).pdf p.2 — 모듈 제조사 공식 문서는 찾지 못해 배포처 자료 사용]. 숫자 기준이 아니라 **가변저항으로 정한 전압**이 기준이고, 히스테리시스가 없어 경계 밝기에서 출력이 흔들릴 수 있음 (F4).
- 실물 확인 (2026-12-08): 모듈 핀은 **3개(VCC·GND·DO)**, 손으로 CdS를 가리면 **DO-LED가 꺼짐** → 배포처 회로도에서 DO-LED는 DO가 Low일 때 켜지므로 "어두움 = DO High"와 일치. 8핀 칩 각인은 확인하지 않음.
- 그래서 v1은 **어두우면 HOME, 밝으면 LIMIT**로 감 (시연 영상과 같음, 이 방향으로 유지).

## 3. 테스트

| # | 항목 | 방법 | 결과 |
|---|---|---|---|
| T1 | 부팅 후 HOME 복귀 | NUCLEO 리셋 → HOME 센서를 손으로 가림 | [실측] 리셋 후 약 3 s에 `home에 도착했습니다.` (로그 1~3줄) |
| T2 | 밝기 변화 → 이동 | CdS를 가렸다 뗌 → 도착 센서를 손으로 가림 | [실측] 밝음 → LIMIT 도착, 어두움 → HOME 도착을 2회 왕복 (로그 4~9줄) |
| T3 | 시간 초과 | 도착 센서를 가리지 않음 | [실측] (촬영 빌드: HOME 5 s / LIMIT 10 s) HOME 약 5.0 s 후 메시지·정지 (11줄). LIMIT은 코드 10 s, 녹화상 약 9.1 s (13줄) — 같은 녹화에서 연달아 출력된 1·2줄도 0.9 s 차이로 보여, 화면 녹화 시각 오차(약 1 s)로 판단. 타이머 정확도 측정에는 쓰지 않음 |
| T4 | 동작 영상 | 보드 + Tera Term 동시 녹화 | [실측] 아래 GIF |
| T5 | LIMIT 센서 출력 전압 | 멀티미터, 물체 없음 / 손 가까이 | 생략 — PCB rev2에서 핀 변경으로 해결 ([01 문서 3-2절](01_hardware.md)) |

2026-12-08 재현 환경: 12 V는 EVB 보드의 DC 잭을 거쳐 공급(무부하 12.3 V), NUCLEO는 USB 전원 → [01 문서 5절](01_hardware.md).
**커튼 기구 없이 책상 위에서 모터·센서만 연결한 벤치 시연**이라, HOME/LIMIT 센서는 손으로 가려 도착 신호를 줌.

| 보드 + Tera Term (두 영상을 리셋·손 동작 시각으로 맞춤, 약 ±0.5 s) | 전체 로그 |
|:---:|:---:|
| <img src="images/autoc_demo.gif" width="520"> | <img src="images/teraterm_log.png" width="300"> |

로그 원문과 각 줄 시각: [logs/teraterm_2026-12-08.txt](logs/teraterm_2026-12-08.txt)

- **11~12줄이 F3을 보여 줌**: HOME 시간 초과(센서 안 가림) 직후 HOME에 도착한 것으로 기록되고, 그 순간 방이 밝아서 **바로 LIMIT로 출발**함. 실제 커튼이었다면 위치를 모르는 채로 다음 동작을 한 것.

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
| F1 | `timeover`가 `volatile`이 아님 | `main.c` 26행 (`unsigned int timeover`), SysTick에서 증가 | 지금 빌드(-O0)에서는 동작하지만, 최적화 빌드에서는 컴파일러가 루프 안 값을 다시 읽지 않아 **시간 초과가 안 걸릴 수 있음** | `HAL_GetTick()` 사용 (HAL 내부 `uwTick`은 volatile) |
| F2 | 도착을 기다리는 동안 `while(1)`에 갇힘 | `SearchHome/SearchLimit` | 이동 중(최대 10 s) 다른 일을 못 함 — 버튼·표시기 추가 불가 | 상태 머신 + 메인 루프 폴링 |
| F3 | 시간 초과도 도착처럼 처리 (복구 코드 없음, 리셋만 가능) | 두 함수 모두 break 후 `oldFlag` 갱신 | 센서 고장·걸림이 있어도 다음 동작으로 넘어감 — 로그 11~12줄에서 확인 | FAULT 상태로 정지, "위치 모름" 기록, SETUP 버튼으로 HOME부터 재시작 |
| F4 | CdS를 한 번 읽고 즉시 이동 | `Check_CDS()` | 해 질 무렵·구름 등 경계 밝기에서 HOME↔LIMIT 왕복 가능 | 같은 값이 2초 유지될 때만 이동 |
| F5 | 시작 시 HOME 센서가 이미 0인지 따로 처리 안 함 | `SearchHome()` 시작 | 이미 HOME이면 바로 도착 처리되어 문제는 없으나, 센서 단선(항상 0)과 구분 불가 | 이동 시작 후 센서 변화 확인 |
| F6 | 하드웨어: LIMIT 입력 PB5가 FT 아님 | [01 문서 3-2절](01_hardware.md) | 센서 출력이 4.0 V를 넘으면 정격 위반 | PCB rev2에서 핀 변경 또는 분압 |
