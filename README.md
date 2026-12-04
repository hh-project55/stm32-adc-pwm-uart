# STM32 ADC-PWM-UART 밝기 제어 시스템

> 아날로그 입력 전압을 ADC로 1 kHz마다 읽어 LED 밝기(PWM 20 kHz 듀티)를 바꾸고, 동작 상태를 UART로 출력하는 STM32F103RB 시스템

## 1. 스펙

| 구분 | 장치 | 핀 | 핵심 설정 |
| --- | --- | --- | --- |
| 필수 | ADC1 | PA0 (IN0) | 1채널, TIM3 TRGO 트리거로 **1 kHz** 샘플링, ADC 클럭 12 MHz, 샘플링 타임 55.5 cycles |
| 필수 | TIM1 PWM | PA8 (CH1) | **20 kHz**, PSC = 0, ARR = 3599, PWM mode 1 |
| 필수 | USART2 | PA2 (TX) / PA3 (RX) | **115200 bps, 8N1** |
| 후보 ① | GPIO | PB0 (출력), PB1 (입력) | PB0: 샘플링 시점 토글 / PB1: 버튼(내부 풀업)으로 AUTO↔HOLD 전환 |
| 후보 ③ | DMA | DMA1 Channel 1 | ADC → 메모리, Circular, Half Word, 10샘플 버퍼 |
| 보조 | TIM3 | (내부) | PSC = 71, ARR = 999 → 1 kHz Update 이벤트(TRGO) + 인터럽트 |

- MCU: STM32F103RB (Nucleo-F103RB), 시뮬레이션은 STM32F103C8 (Proteus)
- 클럭: HSE 8 MHz → PLL ×9 → SYSCLK 72 MHz, APB1 36 MHz (타이머 72 MHz), APB2 72 MHz
- 사용 주변장치: 필수 3종(ADC, PWM, UART) + 후보 2종(GPIO, DMA)

## 2. 동작 요약

```mermaid
flowchart LR
    IN["아날로그 입력<br/>AD2 Wavegen / 가변저항<br/>0 ~ 3.3 V"] --> ADC["ADC1 (PA0)"]
    TIM3["TIM3<br/>1 kHz TRGO"] -->|변환 트리거| ADC
    ADC -->|DMA1 Ch1 순환 버퍼| CPU["CPU<br/>10샘플 평균<br/>CCR 계산"]
    BTN["버튼 (PB1)"] -->|AUTO / HOLD| CPU
    CPU -->|CCR 갱신| PWM["TIM1 PWM 20 kHz (PA8)"]
    PWM --> LED["LED 밝기"]
    CPU -->|0.2 s마다 상태| UART["USART2 115200 8N1"]
    TIM3 -->|인터럽트마다 토글| PB0["PB0 샘플링 표시"]
```

1. **TIM3**가 1 ms마다 Update 이벤트(TRGO)를 내서 **ADC1**이 PA0을 한 번 변환한다. 같은 시점에 TIM3 인터럽트에서 **PB0**을 토글해, 샘플링 주기를 핀으로 측정할 수 있게 했다.
2. **DMA**가 변환 결과를 CPU 개입 없이 10칸짜리 순환 버퍼에 채운다. 버퍼가 다 차면(10 ms마다) 완료 콜백이 플래그를 세운다.
3. 메인 루프가 10샘플 평균을 구해 **PWM 듀티**(CCR)로 바꾼다. 입력 전압이 높을수록 듀티가 커지고 LED가 밝아진다.
   - CCR = ADC평균 × (ARR + 1) / 4096 = ADC평균 × 3600 / 4096
4. **버튼**(PB1)을 누를 때마다 모드가 바뀐다.
   - **AUTO**: 입력을 따라 밝기가 계속 바뀜
   - **HOLD**: 누른 순간의 밝기로 고정 (입력은 계속 측정됨)
5. **UART**로 0.2초마다 상태를 출력한다.
   ```
   ADC=2064  V=1663 mV  DUTY= 50.3%  MODE=AUTO
   ```

## 3. 시연 동영상

- YouTube: (업로드 후 링크 추가)
- 공개 방식: (전체 공개 / 비공개 + 공유 중 선택)

## 4. 계산 요약

| 항목 | 식 | 대입 | 결과 | 설정값 |
| --- | --- | --- | --- | --- |
| PWM 주파수 | f = f_TIM / ((PSC+1)(ARR+1)) | 72 MHz / (1 × 3600) | **20 kHz** | TIM1 PSC = 0, ARR = 3599 |
| PWM 분해능 | 1 / (ARR+1) | 1 / 3600 | 약 11.8 bit | — |
| 샘플링 주기 | f = f_TIM / ((PSC+1)(ARR+1)) | 72 MHz / (72 × 1000) | **1 kHz** | TIM3 PSC = 71, ARR = 999, TRGO = Update |
| ADC 클럭 | f_ADC = APB2 / 분주 | 72 MHz / 6 | 12 MHz (최대 14 MHz 이하) | ADC Prescaler = /6 |
| ADC 변환 시간 | (샘플링 + 12.5) / f_ADC | (55.5 + 12.5) / 12 MHz | 5.67 µs (< 1 ms) | Sampling Time = 55.5 cycles |
| UART 분주 | USARTDIV = f_PCLK1 / (16 × baud) | 36 MHz / (16 × 115200) | 19.53 → BRR = 0x138 | 실제 115385 bps, 오차 +0.16 % |
| 듀티 변환 | CCR = ADC × 3600 / 4096 | ADC 2047 (1.65 V) | CCR 1799 → 50.0 % | — |

TIM1은 고급 타이머라서 BDTR의 MOE 비트가 켜져야 출력된다. `HAL_TIM_PWM_Start()`가 MOE를 켜 준다.

## 5. 측정 결과 (계산값 vs 시뮬레이션 vs 실보드)

| 항목 | 계산값 | Proteus (C8) | 실보드 (AD2) |
| --- | --- | --- | --- |
| PWM 주파수 | 20 kHz | 주기 50.00 µs (20.0 kHz) | 20.000 kHz |
| 듀티 @ 0.5 V | 15.1 % | (반전 표시, 아래 참고) | 15.414 % |
| 듀티 @ 1.65 V | 50.0 % | (반전 표시) | 50.220 % |
| 듀티 @ 2.8 V | 84.8 % | (반전 표시) | 85.051 % |
| 샘플링 간격 (PB0) | 1 ms | 토글 동작 확인 | 1.0000 ms (500.00 Hz 토글) |
| UART | 115200 8N1 | 가상 터미널 정상 출력 | PC 터미널 정상 출력 |

- 듀티 계산값은 입력 전압이 정확할 때의 값이다 (예: 2.8 V → ADC 3474 → CCR 3053 → 84.8 %).
- 실측이 0.2 ~ 0.3 %p 높은 것은 Wavegen 출력과 ADC 오차가 합쳐진 결과다. 1.65 V 입력에서 ADC가 1661 ~ 1663 mV로 읽혔고, 2.8 V 입력에서는 2814 mV(ADC 3492)로 읽혀 펌웨어 계산 듀티가 85.2 %였다.

측정 화면은 [`docs/img/`](docs/img)에 있다.

## 6. 시뮬레이션과 실보드의 차이

| 항목 | 시뮬레이션 (Proteus) | 실보드 |
| --- | --- | --- |
| MCU | STM32F103C8 (48핀) | STM32F103RB (64핀, Nucleo) |
| HSE | Crystal 8 MHz | BYPASS (ST-LINK MCO 8 MHz) |
| 펌웨어 | `firmware/sim_c8` | `firmware/nucleo_rb` |
| 핀 매핑 | PA0, PA2, PA3, PA8, PB0, PB1 (두 칩 모두 있는 핀만 사용해 동일) | 동일 |
| 입력 | 가변저항 (POT-HG) | AD2 Wavegen W1 |
| 버튼 | BUTTON 부품 | AD2 Static I/O DIO 8 (Push/Pull) |
| LED | PA8 → 330 Ω → LED | LED 대신 AD2 Scope로 PA8 듀티 측정 |

**시뮬레이션 한계**
- **TIM1 PWM 출력 반전**: Proteus에서 PA8 파형의 High 비율이 (100 − 듀티)로 보인다. 같은 설정(OCMode = PWM1, OCPolarity = HIGH)이 실보드에서는 정상 동작하므로 Proteus 모델의 차이로 판단했다. 듀티 검증은 실보드 측정을 기준으로 했다.
- **시뮬레이션 속도**: 72 MHz 모델이 실시간보다 느리게 동작해 가상 터미널 출력이 입력 변화보다 몇 줄 늦게 따라온다.

## 7. 빌드와 실행

**펌웨어 빌드** (VS Code + PlatformIO)
1. `firmware/nucleo_rb` (실보드) 또는 `firmware/sim_c8` (Proteus) 폴더를 연다.
2. PlatformIO Build → `.pio/build/<env>/firmware.bin`, `firmware.elf` 생성

**실보드**
- `firmware.bin`을 Nucleo 드라이브(NOD_F103RB)에 끌어다 놓고 RESET
- PC 터미널 115200 8N1로 출력 확인

**Proteus**
- `proteus/sim_c8_adc_pwm.pdsprj`를 연다. 같은 폴더의 `sim_c8.elf`를 MCU가 불러온다.
- 회로도: [`schematic/sim_c8_circuit.pdf`](schematic/sim_c8_circuit.pdf)

## 8. 폴더 구성

```
├─ firmware/
│  ├─ nucleo_rb/   실보드용 CubeMX(.ioc) + 소스 + platformio.ini
│  └─ sim_c8/      Proteus용 CubeMX(.ioc) + 소스 + platformio.ini
├─ proteus/        Proteus 프로젝트(.pdsprj) + 시뮬레이션용 펌웨어(.elf)
├─ schematic/      회로도 PDF
└─ docs/img/       측정·시뮬레이션·디버깅 캡처
```

## 9. 알려진 한계

- Proteus TIM1 PWM 출력 반전 (6절)
- AD2 로직 분석기로 UART 디코딩을 시도했으나 PA2 핀 위치를 확정하지 못해, UART 프레임은 PC 터미널로 확인했다.
- 실보드에는 실물 LED와 버튼 대신 AD2 Scope와 Static I/O를 사용했다.
