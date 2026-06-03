# GD官方库

GD32F4xx / GD30AD3344 官方固件库、外设驱动例程及文档资料。

## 目录结构

```
├── 例程模板/                  # GD32F4xx 外设驱动例程
│   ├── 00-Project_Template/  # 工程模板
│   ├── 01_LED_driver/        # LED 驱动
│   ├── 02_KEY_driver/        # 按键驱动
│   ├── 03_EXTInterrupt/      # 外部中断
│   ├── 04-07_SerialPort/     # 串口通信（接收/发送/DMA/232）
│   ├── 08_ADC/               # ADC 驱动
│   ├── 09_DAC/               # DAC 驱动
│   ├── 10-16_Timer/          # 定时器（基础/PWM/脉冲/计数/频率测量）
│   ├── 17_Watchdog/          # 独立看门狗
│   ├── 18_RTC/               # 实时时钟
│   ├── 19_OLED/              # OLED 驱动
│   ├── 20_extFlash/          # 外部 Flash
│   ├── 21_fatfs/             # FatFS 文件系统
│   ├── 22-23_EEPROM/         # EEPROM
│   ├── 24-26_WakeUp/         # 低功耗唤醒（EXIT/UART/RTC）
│   └── 27-28_BootLoader/     # BootLoader（两级/三级）
│
├── GD30AD3344资料/            # GD30AD3344 数据手册及外设库
│   ├── *.PDF                 # 用户指南 & 数据手册
│   └── GD30AD3344_standard_peripheral/  # 标准外设库源码
│
└── GD30AD3344_EVB_DemoSuites/ # GD30AD3344 评估板官方示例
    ├── Doc/                  # 文档
    ├── GD30AD3344_Firmware_Library/  # 固件库
    ├── GD32F30x_AddOn/       # GD32F30x 附加库
    ├── Project/              # 示例工程
    └── Utilities/            # 工具代码
```

## 芯片型号

- **GD32F4xx** (Cortex-M4): GD32F405/407/425/427/450/470
- **GD30AD3344**: 高精度 ADC 芯片

## 开发环境

- Keil MDK-ARM
- IAR Embedded Workbench
