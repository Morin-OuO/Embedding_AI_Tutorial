# 同一功能，AI 在不同封装层的表现

## 三个层次

嵌入式代码同一件事可以用三个深度来写：

1. **HAL / SDK 函数** — 一行调用，不管底层细节。AI 训练数据里这类代码最多。
2. **LL / DriverLib** — 薄封装，接近硬件但仍是函数。AI 见过一些，但不够多。
3. **寄存器直接操作** — 对着手册写地址。AI 基本靠背，背错就编。

## 用 GPIO 翻转看区别

最简单的操作：把 LED 亮一下灭一下。

**HAL / SDK 层：**

```
ESP32:      gpio_set_level(GPIO_NUM_2, 1);
STM32:      HAL_GPIO_WritePin(GPIOB, GPIO_PIN_0, GPIO_PIN_SET);
MSPM0:      DL_GPIO_setPins(GPIO_LEDS_PORT, GPIO_LEDS_USER_LED_1_PIN);
```

参数模式都很一致：port, pin, state。AI 在这个层次翻车最少。MSPM0 只要给了 SDK 上下文，也能写对。主要风险是实例名猜错（比如 `GPIOB` 写成了 `GPIOA`），不影响编译，但控制的是错的引脚。

**LL / DriverLib 层：**

```
STM32:      LL_GPIO_SetOutputPin(GPIOB, LL_GPIO_PIN_0);
MSPM0:      DL_GPIO_writePins(GPIO_LEDS_PORT, GPIO_LEDS_USER_LED_1_PIN, DL_GPIO_HIGH);
```

函数调用仍然清晰，但 LL 层在不同 MCU 家族之间的命名一致性比 HAL 差。AI 更容易把不同系列的 LL 风格混在一起。有时候 HAL 和 LL 的函数名也会串。

**寄存器层：**

```
ESP32:      GPIO.out_w1ts = BIT_2;
STM32:      GPIOB->BSRR = GPIO_PIN_0;
MSPM0:      GPIOA->DOUTTGL_BBC = GPIO_PIN_0;
```

全凭 AI 记不记得住寄存器名。`BSRR`、`BRR`、`w1ts`、`DOUTTGL_BBC` —— 见过就对，没见过就编。寄存器的地址偏移量也是高频出错的地方。另外 AI 经常只写了输出寄存器，忘了 GPIO 复用功能的配置。

## 什么情况下用哪层

不是"哪层最好"的问题，是你的上下文能支撑 AI 到哪一层：

- 手边有官方例程 → 让 AI 写 HAL/SDK 层，最稳
- 时间充裕可以多试几轮 → 可以试试 LL 层，性能好一点
- 你自己已经在手册上查到了寄存器地址 → 可以给 AI 寄存器层，但你得把寄存器名和偏移量提供给它，别让它自己背
- 对性能和代码大小有变态要求 → 寄存器层手写，别依赖 AI

## 按平台汇总

| 平台 | HAL/SDK 层 | LL 层 | 寄存器层 |
|------|-----------|-------|---------|
| ESP32 | 极少出错 | 少数宏名偏差 | 寄存器名可能混 |
| STM32F103 | 版本偏差偶发 | 命名混用概率较高 | BSRR/BRR 基本对（经典寄存器） |
| MSPM0G3507 | 需 SDK 上下文 | DriverLib 就是 LL，还好 | 基本不可靠 |

寄存器层最看"命"——其实就是这个芯片的寄存器设计在 AI 训练数据里出现了多少次。经典芯片的经典寄存器（STM32 的 BSRR）AI 基本能写对。新芯片的位操作寄存器，AI 基本在编。
