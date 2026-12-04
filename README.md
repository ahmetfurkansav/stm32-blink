# STM32 Blink — STM32F103C8T6 (Blue Pill)

![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-F103C8T6-03234B?logo=stmicroelectronics&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?logo=cmake&logoColor=white)

Gömülü Sistemler dersi için hazırlanan ilk STM32 uygulaması. Kart üzerindeki **PC13** LED'i HAL kütüphanesi ile 500 ms aralıklarla yakıp söndürülür.

*First STM32 bring-up project: toggles the on-board PC13 LED every 500 ms using STM32 HAL.*

## Donanım
| Bileşen | Değer |
|---|---|
| MCU | STM32F103C8T6 (Cortex-M3) |
| Saat | HSI 8 MHz, PLL kapalı |
| Çıkış | PC13 — on-board LED (active-low) |
| Giriş | PA0 (yapılandırılmış, ileriki ödevler için) |

## Proje Yapısı
```
Core/Src/main.c        → uygulama mantığı (HAL_GPIO_TogglePin + HAL_Delay)
Core/Inc/              → başlık dosyaları
Drivers/               → CMSIS + STM32F1 HAL
Blinkk.ioc             → STM32CubeMX yapılandırması
CMakeLists.txt         → CMake build (arm-none-eabi-gcc)
STM32F103XX_FLASH.ld   → linker script
```

## Derleme ve Yükleme
```bash
cmake --preset Debug
cmake --build build/Debug
# ST-Link ile yükleme
st-flash write build/Debug/Blinkk.bin 0x08000000
```
VS Code + STM32Cube eklentisi ya da STM32CubeIDE ile de açılabilir.

## İlgili Proje
Bu projenin devamı niteliğindeki FSM + timer kesmesi + Flash bellek ödevi: [stm32-fsm-timer-flash](https://github.com/ahmetfurkansav/stm32-fsm-timer-flash)

---
Ahmet Furkan SAV · Bartın Üniversitesi Bilgisayar Mühendisliği · BSM313 Gömülü Sistemler
