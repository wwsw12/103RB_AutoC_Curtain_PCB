# 01. 하드웨어 — 회로도, 핀 연결, 데이터시트 검토, PCB

> 문서 종류 구분: **칩 데이터시트** = 제조사 권장 회로·전기 사양 / **보드 회로도** = 실제로 연결된 부품.
> "보드에 무엇이 연결돼 있는가"는 보드 회로도와 KiCad 넷리스트로 판단함.

| 약칭 | 파일 | 종류 |
|---|---|---|
| AutoC 회로도 | [hardware/AutoC_schematic.pdf](../hardware/AutoC_schematic.pdf) (KiCad 10, Rev V1.00, 2026-10-23) | 이 실드의 보드 회로도 (직접 그림) |
| MB1136 | MB1136-DEFAULT-C05 Board schematic.pdf | NUCLEO-F103RB 보드 회로도 (ST) |
| F103 DS | stm32f103rb (MCU정보).pdf (DS5319 Rev 20) | 칩 데이터시트 (ST) |
| RM0008 | STM32F10x 레퍼런스 매뉴얼 | 레퍼런스 매뉴얼 (ST) |
| L298 DS | L298 데이터시트 (DS0218 Rev 5, ST 공식 사이트) | 칩 데이터시트 (모터 드라이버) |

## 1. 구성

| 블록 | 부품 | 전원 |
|---|---|---|
| MCU | NUCLEO-F103RB (64 MHz, HSI/2 × 16 PLL) | USB 5 V |
| 센서 | 적외선 반사 모듈 ×2 (HOME·LIMIT), CdS 모듈(3핀: VCC·GND·DO, 아날로그 출력 AO 없음) — 모두 디지털 출력, 모듈의 가변저항으로 감도 조정 | +5 V (실드 J1~J3 pin 1) |
| 모터 | L298N 모듈 + 감속 DC 모터 | +12 V (J6 → J5 pin 1) |
| 기타 | SETUP 버튼 SW2, LED D1 + 330 Ω, IR 수신 커넥터 J4 | +3.3 V / — |

- 회로도 심볼 이름은 `MAGNET-HOME`, `MAGNET-LIMIT`이지만 실제 사용한 센서는 **적외선 반사 모듈**입니다 (`main.c` 주석 "pb3 home 빛반사 센서"와 일치).
- NUCLEO VIN은 실드에서 연결하지 않음 → 12 V와 MCU 전원이 분리되어 있고, GND만 공통.

| 사용한 센서·모터 | 만능기판 프로토타입 (위 / 아래) |
|:---:|:---:|
| <img src="images/sensors_ir_cds.jpg" width="300"><br><img src="images/motor_l298n.jpg" width="300"> | <img src="images/proto_top.jpg" width="260"> <img src="images/proto_bottom.jpg" width="260"> |
| 센서 케이블·커넥터 납땜 직접 | PCB 주문 전 만능기판으로 HOME·LIMIT·모터·SETUP·LED 연결을 먼저 만들어 봄 (아래 줄은 납땜 연습) |

## 2. 핀 연결 (넷리스트 → NUCLEO 핀)

근거: KiCad 넷리스트(`hardware/kicad`에서 kicad-cli로 추출), Arduino 핀 → STM32 핀은 [MB1136 p.5 CN5·CN9]

| 넷 | 실드 | Arduino | STM32 | 5 V 허용 [F103 DS p.29~32 핀 표] | 펌웨어 설정 |
|---|---|---|---|---|---|
| SS_HOME | J1 pin 2 | D3 | PB3 | FT | 입력, 풀업 없음 |
| SS_LIMIT | J2 pin 2 | D4 | **PB5** | **FT 아님** | 입력, 풀업 없음 |
| SS_CDS | J3 pin 2 | D5 | PB4 | FT | 입력, 풀업 없음 |
| IR-RC | J4 pin 2 | D6 | PB10 | FT | 입력 (미사용) |
| BTN-SETUP | SW2 | D7 | PA8 | FT | 입력 (미사용) |
| MOTOR-DIR | J5 pin 2 | D9 | PC7 | FT | 출력 (L298N IN2 역할) |
| MOTOR-CLK | J5 pin 3 | D10 | PB6 | FT | 출력 (L298N IN1 역할) |
| (LED D1) | R2 330 Ω | D13 | PA5 | — | 미사용 (NUCLEO LD2와 같은 핀) |

- PB3·PB4는 리셋 후 JTAG 핀(JTDO, NJTRST)이라 일반 입력으로 쓰려면 JTAG를 꺼야 함 → `stm32f1xx_hal_msp.c`의 `__HAL_AFIO_REMAP_SWJ_NOJTAG()` (SWD는 유지) [RM0008 9.3.5 JTAG/SWD 리맵, PDF p.176].
- 넷 이름 `MOTOR-DIR`, `MOTOR-CLK`는 실제 용도(L298N의 IN1·IN2)와 다릅니다 → rev2에서 `MOTOR-IN1/IN2`로 바꿀 예정.

## 3. 데이터시트 검토

### 3-1. L298 — 두 입력이 동시에 High여도 괜찮은가

[L298 DS p.8 Table 5] 한 채널의 입력 C·D 조합:

| C (IN1, PB6) | D (IN2, PC7) | 모터 | 코드 |
|:---:|:---:|---|---|
| H | L | 한 방향 | `MoveHome()` |
| L | H | 반대 방향 | `Movelimit()` |
| C = D | | Fast motor stop (브레이크) | `Motorstop()`은 L·L |

- **판단 변경**: 처음 점검표에는 "두 핀이 동시에 High가 되면 H-브리지 관통 전류" 우려를 적었으나, L298은 칩 내부 논리가 C = D를 브레이크로 처리하므로 **해당 없음** (근거: L298 DS p.8). 직접 트랜지스터로 만든 H-브리지였다면 유효한 우려.
- 입력 High 기준 V<sub>IH</sub> 최소 2.3 V [L298 DS p.5] < STM32 출력 3.3 V → 3.3 V로 직접 구동 가능.
- L298은 출력단 전압 강하(V<sub>CEsat</sub> 합계)가 1 A에서 최대 3.2 V [L298 DS p.5] → 12 V를 넣어도 모터에 걸리는 전압은 그만큼 낮아짐 (모터 단자 전압은 미측정).

### 3-2. LIMIT 센서가 5 V 허용이 아닌 PB5에 연결됨

- 센서 모듈 전원은 +5 V (J2 pin 1). 모듈 출력이 High일 때 5 V 가까이 나오면,
- PB5는 핀 표에서 FT 표시가 없는 일반 I/O [F103 DS p.32]. 입력 전압 절대 최대: FT 핀은 V<sub>DD</sub> + 4.0 V, **그 밖의 핀은 4.0 V** [F103 DS p.37 Table 6].
- 같은 실드의 HOME(PB3)·CdS(PB4)는 FT라서 문제없음 → LIMIT만 핀 배치 실수.
- **실측은 생략**: 센서 전원 5 V 상태에서 LIMIT 모듈 OUT – GND 전압을 재면 확정할 수 있음 (High가 4.0 V를 넘으면 정격 위반). 데이터시트상 사양 밖이라는 판단만으로도 고칠 이유가 충분해서, 측정 대신 PCB rev2에서 핀을 바꾸는 것으로 정리함.
- 개선안: PCB rev2에서 FT 핀(예: D8 = PA9, D2 = PA10 [F103 DS p.31])으로 옮기거나, 저항 분압으로 3.3 V 이하로 낮춤.

### 3-3. EXTI로 바꿀 때 충돌이 없는지 (v2 준비)

[RM0008 Figure 21 External interrupt/event GPIO mapping, PDF p.210] EXTI 라인은 핀 번호로 정해짐 → PB3 = EXTI3, PB4 = EXTI4, PB5 = EXTI5, PA8 = EXTI8. 번호가 모두 달라 **충돌 없음**. 단, EXTI5와 EXTI8은 `EXTI9_5_IRQHandler`를 같이 쓰므로 핸들러 안에서 어느 핀인지 구분해야 함.

## 4. PCB

| KiCad 3D (위) | KiCad 3D (아래) |
|:---:|:---:|
| <img src="images/pcb_3d_top.jpg" width="320"> | <img src="images/pcb_3d_bottom.jpg" width="320"> |

- 2층(F.Cu / B.Cu), 아두이노 UNO R3 실드 풋프린트, 센서·모터 커넥터 Molex KK 2.54 mm, SMD 0603 저항·커패시터 [hardware/AutoC_bom.csv]
- JLCPCB 주문용 거버: [hardware/fab/AutoC_gerber_20261023.zip](../hardware/fab/AutoC_gerber_20261023.zip)

### 4-1. 아두이노 헤더 거울상 — 원인 분석

| 빈 기판 실크 면 vs 실장 기판 | 빈 기판 뒷면 vs 실장 기판 |
|:---:|:---:|
| <img src="images/pcb_silk_side.jpg" width="300"> | <img src="images/pcb_back_side.jpg" width="300"> |

1. **증상**: 받은 PCB를 실크 면이 위로 오게 꽂으면 핀이 맞지 않음. 뒤집으면 맞음.
2. **확인 방법**: KiCad PCB 파일에서 `Module:Arduino_UNO_R3` 풋프린트(F.Cu, 회전 0) 패드 좌표를 읽음.
   - 전원·아날로그 헤더(NC~VIN, A0~A5)가 위쪽 y = 53.3 mm, 디지털 헤더(D13~D0)가 아래쪽 y = 101.6 mm, D13이 왼쪽.
   - 실제 NUCLEO/UNO를 위에서 보면 디지털 헤더가 위, 전원 헤더가 아래 → **상하 거울상**.
3. **거버 출력 실수인지 확인**: JLCPCB에 보낸 드릴 파일(`AutoC-PTH.drl`)과 현재 KiCad 파일에서 kicad-cli로 새로 뽑은 드릴 파일을 비교 → 구멍 83개 좌표가 같음. → 출력 과정이 아니라 **설계 단계의 배치 실수**.
4. **해결**: 스루홀 부품(핀헤더·커넥터·스위치)을 실크 반대면(B면)에 실장해서, 실드를 뒤집어 꽂았을 때 부품이 위로 오게 함. 납땜은 직접.

<img src="images/pcb_assembled_parts_side.jpg" width="360"><br><sub>실장한 기판 — 커넥터가 실크 반대면에 달려 있음</sub>

5. **다음에 막는 방법**: 주문 전 (a) 3D 뷰에서 실제 보드 모델 위에 실드를 겹쳐 보기, (b) 1:1로 인쇄해서 보드에 대 보고 핀 이름 확인, (c) 풋프린트를 F면 기준으로 배치했는지 체크리스트에 넣기.

## 5. 12 V 전원 (2026-12-08 재현 때)

- 교육 때는 벤치 파워 서플라이로 J6에 12 V를 공급.
- 재현 때는 서플라이가 없어, 갖고 있던 EVB 보드를 **DC 잭 → 12 V 단자 변환용**으로만 사용 (NUCLEO는 빼고 EVB 단독): 어댑터 → EVB DC 잭 → 다이오드 → VIN 핀 [NUCLEOEVB_v2 회로도 p.1]. 무부하 전압 **12.3 V** (멀티미터).
- 연결 전 확인 (멀티미터 도통): 12 V 선(노란선) = J6 pin 1(+12 V), 검은선 = GND, +12 V–GND 사이 쇼트 없음. → 연결 후 동작 정상.
