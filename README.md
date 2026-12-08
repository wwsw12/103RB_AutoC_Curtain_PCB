# AutoC 자동 커튼 — 회로도·PCB부터 펌웨어까지 (v1)

**CdS 센서로 밝기를 읽어 DC 모터로 커튼을 HOME ↔ LIMIT 위치로 움직이는 NUCLEO-F103RB 실드 — KiCad로 회로도·PCB를 그려 JLCPCB에 주문하고, 직접 실장·납땜해 동작시킨 프로젝트. 아두이노 헤더 풋프린트를 거울상으로 그린 실수를 반대면 실장으로 살려낸 과정과, 교육 후 다시 검토한 회로·펌웨어 문제를 함께 정리**

출처: 4일 실습 교육(2026-10-23 ~ 27, "자동 커튼 제작 실습") 중 1인 프로젝트입니다.
교육 과정 제공: 주제, 4일 커리큘럼, 강사 안내 · 직접 한 것: 회로도·PCB 설계(강사 안내에 따라), JLCPCB 주문, 센서 케이블·PCB 실장·납땜, HAL 펌웨어(`main.c`) · 강사를 따라 해 본 것: 레지스터 직접 접근(BSRR) 시간 비교 · 교육 후 혼자 한 것: 회로·펌웨어 재검토와 v2 계획

![MCU](https://img.shields.io/badge/MCU-STM32F103RB-03234B)
![Board](https://img.shields.io/badge/Board-NUCLEO--F103RB_+_AutoC_shield-03234B)
![Language](https://img.shields.io/badge/Language-C-555555)
![HAL](https://img.shields.io/badge/STM32Cube-HAL-1f6feb)
![KiCad](https://img.shields.io/badge/KiCad-10-314CB0)
![PCB](https://img.shields.io/badge/PCB-JLCPCB_2--layer-2ea043)
![Motor](https://img.shields.io/badge/Motor-L298N_+_DC-2ea043)

<table>
<tr><td colspan="2"><img src="docs/images/bench_setup.jpg" width="100%"><br><sub>벤치 시연 구성 — NUCLEO-F103RB + AutoC 실드, L298N 모터 드라이버, 감속 DC 모터, 적외선 반사 센서 ×2(HOME·LIMIT), CdS 센서</sub></td></tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/setup_shield_on_nucleo.jpg" width="100%"><br><sub>NUCLEO-F103RB 위에 AutoC 실드를 꽂은 모습</sub></td>
<td width="50%" valign="top"><img src="docs/images/pcb_3d_top.jpg" width="100%"><br><sub>KiCad 3D 렌더 (위)</sub></td>
</tr>
<tr>
<td valign="top"><img src="docs/images/pcb_silk_side.jpg" width="100%"><br><sub>JLCPCB 기판 — 왼쪽 빈 기판, 오른쪽 직접 실장한 기판 (실크 면)</sub></td>
<td valign="top"><img src="docs/images/sensors_ir_cds.jpg" width="100%"><br><sub>사용한 센서: 적외선 반사 모듈 ×2(HOME·LIMIT), CdS 모듈 — 케이블 납땜 직접</sub></td>
</tr>
</table>

<p align="center"><img src="docs/images/autoc_demo.gif" width="640"><br><sub>보드와 Tera Term 동시 녹화 (2026-12-08) — 커튼 기구 없이 책상 위 벤치 시연, HOME/LIMIT 센서는 손으로 가려 도착 신호를 줌</sub></p>

| 센서 | 출력 | 설계한 PCB | 펌웨어 |
|:---:|:---:|:---:|:---:|
| **적외선 반사 ×2 · CdS** | **L298N → DC 모터** | **2층, 아두이노 실드형** | **HAL, 폴링 (v1)** |

---

## 동작

1. 부팅 → `SearchHome()`: 모터를 HOME 방향으로 돌리다 HOME 센서(PB3)가 0이 되면 정지
2. 메인 루프 → `Check_CDS()`: CdS 모듈 디지털 출력(PB4)이 지난번 위치와 다르면
   - 1 → HOME 방향으로 이동, 0 → LIMIT 방향으로 이동 (LIMIT 센서 PB5가 0이면 정지)
3. 10 s(HOME·LIMIT 공통 `MOVE_TIMEOUT_MS`) 안에 센서가 안 걸리면 "시간이 초과되었습니다" 출력 후 정지 (USART2 115200 bps, ST-LINK 가상 COM)
4. CdS 모듈은 LM393 비교기 출력이라 **어두우면 1, 밝으면 0** → v1은 어두우면 HOME, 밝으면 LIMIT로 감

| 로그로 확인한 것 (2026-12-08) | 결과 |
|---|---|
| 부팅 → HOME 복귀 | 정상 |
| 밝음 → LIMIT, 어두움 → HOME | 2회 왕복 정상 |
| 도착 센서가 안 걸릴 때 | 시간 초과 메시지 후 정지 — 단, **도착으로 기록되어 바로 다음 이동을 시작** (복구 코드 없음 → v2 FAULT 상태) |

→ 흐름도, 코드 설명, 알려진 한계: [02_firmware_and_test.md](docs/02_firmware_and_test.md)

## 하드웨어

![회로도](docs/images/schematic.png)

| 기능 | 실드 커넥터 | Arduino 핀 | STM32 핀 | 비고 |
|---|---|---|---|---|
| HOME 센서 | J1 | D3 | PB3 | 5 V 허용(FT) |
| LIMIT 센서 | J2 | D4 | **PB5** | **FT 아님** → 아래 검토 결과 2 |
| CdS 센서 | J3 | D5 | PB4 | FT |
| IR 리모컨 수신 | J4 | D6 | PB10 | 회로·PCB에만 있음, 시간 부족으로 미장착 |
| SETUP 버튼 | SW2 (4.7 kΩ 풀업, 100 nF) | D7 | PA8 | 회로에만 있음, 펌웨어 미사용 |
| 모터 IN1 / IN2 | J5 pin 3 / pin 2 | D10 / D9 | PB6 / PC7 | L298N 입력 |
| 모터 전원 | J6 (12 V, C2 100 µF/24 V) | — | — | J5 pin 1로 L298N에 전달 |

→ 핀 근거, 5 V 허용 검토, L298 논리표, PCB 거울상 원인 분석: [01_hardware.md](docs/01_hardware.md)

## PCB 실수와 해결 — 아두이노 헤더를 거울상으로 그림

| 빈 기판 뒷면 vs 실장 기판 | 부품을 반대면에 실장한 기판 |
|:---:|:---:|
| <img src="docs/images/pcb_back_side.jpg" width="320"> | <img src="docs/images/pcb_assembled_parts_side.jpg" width="320"> |

- **증상**: 주문한 PCB가 NUCLEO에 바로 꽂히지 않음 — 실드를 뒤집어야 핀이 맞음
- **원인**: KiCad PCB에서 `Arduino_UNO_R3` 풋프린트의 전원·아날로그 헤더가 위(y = 53.3 mm), 디지털 헤더가 아래(y = 101.6 mm)에 놓여, 위에서 본 실제 보드 배치와 **상하 거울상**. JLCPCB에 보낸 드릴 파일과 지금 파일에서 다시 뽑은 드릴 파일의 구멍 83개 좌표가 같음 → 거버 출력 실수가 아니라 **설계 단계의 배치 실수**
- **해결**: 스루홀 부품(아두이노 핀헤더·센서 커넥터·SETUP 스위치)을 실크가 없는 반대면(B면)에 실장하고 실드를 뒤집어 꽂아 동작시킴
- **배운 점**: 실드형 PCB는 주문 전 3D 뷰에서 실제 보드 모델과 겹쳐 보거나, 1:1 출력물을 보드에 대 보고 핀 순서를 확인해야 함

## 교육 후 다시 검토한 결과

| # | 내용 | 근거 | 상태 |
|---|---|---|---|
| 1 | 모터 입력 두 핀이 동시에 High여도 관통 전류 없음 (L298은 C = D면 "Fast motor stop") | L298 데이터시트 p.8 Table 5 | 확인 (처음 우려를 철회) |
| 2 | LIMIT 센서(5 V 전원)가 FT가 아닌 PB5에 연결 — 비-FT 핀 입력 절대 최대 4.0 V | F103 데이터시트 p.32 핀 표, p.37 Table 6 | PCB rev2에서 FT 핀으로 옮기거나 분압 |
| 3 | `timeover`가 SysTick 인터럽트에서 바뀌는데 `volatile`이 아님 | `main.c` 26행, `stm32f1xx_it.c` 217행 | 최적화 빌드에서 시간 초과가 안 걸릴 수 있음 → v2에서 수정 |
| 4 | `SearchHome/Limit`이 `while(1)` 안에서 최대 10 s 멈춤, 시간 초과도 도착처럼 처리 (복구 코드 없음 — 로그 11~12줄) | `main.c` 92~140행 | v2 상태 머신으로 개선 |
| 5 | CdS를 한 번만 읽고 바로 이동 → 밝기 경계에서 왕복 가능 | `main.c` 142~159행 | v2에서 2초 유지 조건 추가 |

## 개선 설계안 (v2 · v3 · PCB rev2)

- **v2 펌웨어**: 상태 머신(IDLE / MOVING_HOME / MOVING_LIMIT / FAULT) + `HAL_GetTick()` 비교로 막힘 없는 루프, HOME·LIMIT는 EXTI 인터럽트로 즉시 정지, CdS 2초 유지 후 이동, SETUP 버튼·LED 사용
- **v3**: TM1637 4자리 표시기로 상태·밝기 표시 (5 V 허용 핀 PA9/PA10 후보)
- **PCB rev2**: 헤더 방향 수정, LIMIT를 FT 핀으로 옮기거나 분압

→ 자세한 계획: [03_next_steps.md](docs/03_next_steps.md)

## 폴더 구조

```
Core/                펌웨어 (STM32CubeIDE, HAL)  — 직접 작성: Core/Src/main.c USER CODE
hardware/kicad/      KiCad 10 회로도·PCB 원본
hardware/fab/        JLCPCB에 보낸 거버 (2026-10-23)
hardware/            회로도 PDF, BOM
docs/                하드웨어 분석, 펌웨어·테스트, 개선 설계안
```

## 개발 환경

STM32CubeIDE · STM32CubeMX (HAL) · KiCad 10 · JLCPCB · Tera Term · 멀티미터
