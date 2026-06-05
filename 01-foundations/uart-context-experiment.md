# 同一个 UART 回显，三个平台的 AI 反应完全不同

## 起因

在 MSPM0G3507、STM32F103、ESP32 上干同一件事：配 UART 中断，收到啥发回啥。

不给任何 SDK 资料，直接问 AI。看看三个平台的差距有多大。

## ESP32 — AI 很熟

**输入**：「在 ESP32 上用 UART 中断实现回显。」

AI 给了这个：

```c
#include "driver/uart.h"
#include "driver/gpio.h"

#define UART_PORT UART_NUM_1
#define BUF_SIZE 256

static QueueHandle_t uart_queue;

void uart_event_task(void *pvParameters)
{
    uart_event_t event;
    uint8_t *data = malloc(BUF_SIZE);

    while (1) {
        if (xQueueReceive(uart_queue, &event, portMAX_DELAY)) {
            if (event.type == UART_DATA) {
                uart_read_bytes(UART_PORT, data, event.size, portMAX_DELAY);
                uart_write_bytes(UART_PORT, data, event.size);
            }
        }
    }
}

void app_main(void)
{
    uart_config_t config = {
        .baud_rate = 115200,
        .data_bits = UART_DATA_8_BITS,
        .parity = UART_PARITY_DISABLE,
        .stop_bits = UART_STOP_BITS_1,
        .flow_ctrl = UART_HW_FLOWCTRL_DISABLE
    };

    uart_param_config(UART_PORT, &config);
    uart_set_pin(UART_PORT, TXD_PIN, RXD_PIN, UART_PIN_NO_CHANGE, UART_PIN_NO_CHANGE);
    uart_driver_install(UART_PORT, BUF_SIZE * 2, BUF_SIZE * 2, 20, &uart_queue, 0);
    xTaskCreate(uart_event_task, "uart_task", 4096, NULL, 10, NULL);
}
```

ESP-IDF 的 API 一个都没错：`uart_param_config`、`uart_read_bytes`、`uart_write_bytes`、`uart_driver_install`。FreeRTOS 任务也写对了。直接拷过去就能编译。

ESP32 在 AI 训练数据里太常见了，这没什么好惊讶的。

## STM32F103 — 大部分对，但版本感觉得看运气

**输入**：「在 STM32F103C8T6 上用 UART 中断实现回显。」

```c
#include "stm32f1xx_hal.h"

UART_HandleTypeDef huart1;

void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    static uint8_t data;
    if (huart->Instance == USART1) {
        HAL_UART_Receive_IT(&huart1, &data, 1);
        HAL_UART_Transmit(&huart1, &data, 1, HAL_MAX_DELAY);
    }
}

int main(void)
{
    HAL_Init();
    __HAL_RCC_USART1_CLK_ENABLE();
    __HAL_RCC_GPIOA_CLK_ENABLE();

    huart1.Instance = USART1;
    huart1.Init.BaudRate = 115200;
    huart1.Init.WordLength = UART_WORDLENGTH_8B;
    huart1.Init.StopBits = UART_STOPBITS_1;
    huart1.Init.Parity = UART_PARITY_NONE;
    huart1.Init.Mode = UART_MODE_TX_RX;
    HAL_UART_Init(&huart1);

    HAL_UART_Receive_IT(&huart1, &data, 1);

    while (1);
}
```

结构看起来都对——HAL 那套流程它走对了。但有两个坑：

1. `HAL_UART_Transmit` 是阻塞的，在回调里调用没问题，但如果你项目中用的 HAL 版本比较新，函数签名可能微调过
2. GPIO 的 AF 配置没写（虽然初始化结构里配了 Mode，但 F1 的 HAL 初始化其实不管这个，得自己配）

AI 对 STM32 是"知道个大概"的状态。建议的做法：问的时候加一句 "HAL 版本是 1.8.x"，AI 输出会更准。

## MSPM0G3507 — AI 基本在编

**输入**：「在 MSPM0G3507 上用 UART 中断实现回显。」

```c
#include "ti_msp_dl_config.h"

int main(void)
{
    SYSCFG_DL_init();

    DL_UART_setBaudRate(UART_0_INST, 115200);
    DL_UART_setDataBits(UART_0_INST, DL_UART_DATABITS_8);
    DL_UART_setParity(UART_0_INST, DL_UART_PARITY_NONE);
    DL_UART_enable(UART_0_INST);
    DL_UART_enableInterrupt(UART_0_INST, DL_UART_INTERRUPT_RX);

    NVIC_EnableIRQ(UART_0_INST_INT_IRQN);

    while (1) {
        __WFI();
    }
}

void UART_0_INST_IRQHandler(void)
{
    uint8_t data;
    data = DL_UART_receiveData(UART_0_INST);
    DL_UART_transmitData(UART_0_INST, data);
}
```

看起来唬人，但基本每个函数都是编的：

- `DL_UART_setBaudRate()`、`DL_UART_setDataBits()` — 这两个就不存在。MSPM0 的 UART 初始化不走逐行调函数的路子，是用 SysConfig 生成配置结构体
- `DL_UART_receiveData()` / `DL_UART_transmitData()` — 少了 `_Main` 后缀，编译就断

AI 知道 MSPM0 是 TI 的，知道 TI 有 DL_ 开头的 DriverLib，但没在训练数据里见过具体 API，于是从见过的其他 TI 芯片（MSP430、CC13xx）那里拼凑了一个看起来差不多的版本。这事在较新的芯片上很常见。

## 补救办法：给 AI 看一段官方例程

把 SDK 里的 `uart_echo_interrupts_standby.c` 给 AI 看，它立刻就知道这套 API 到底怎么用了：

```c
#include "ti_msp_dl_config.h"

volatile uint8_t gEchoData = 0;

int main(void)
{
    SYSCFG_DL_init();

    NVIC_ClearPendingIRQ(UART_0_INST_INT_IRQN);
    NVIC_EnableIRQ(UART_0_INST_INT_IRQN);

    while (1) {
        __WFI();
    }
}

void UART_0_INST_IRQHandler(void)
{
    switch (DL_UART_Main_getPendingInterrupt(UART_0_INST)) {
        case DL_UART_MAIN_IIDX_RX:
            gEchoData = DL_UART_Main_receiveData(UART_0_INST);
            DL_UART_Main_transmitData(UART_0_INST, gEchoData);
            break;
        default:
            break;
    }
}
```

这段直接拷过去就能编译。API 名（带了 `_Main`）、中断分发模式、哪里该开关中断——全对。

## 所以规律是什么

| 平台 | 裸问能不能用 | 用 AI 的时候要注意什么 |
|------|------------|----------------------|
| ESP32 | 能 | 几乎不用操心 |
| STM32F103 | 大概能 | 补一句 HAL 版本号 |
| MSPM0G3507 | 不能 | 给它看一段 SDK 例程再问 |

**核心就一句话**：AI 在嵌入式的表现，取决于它在训练数据里见过多少那个芯片的代码。ESP32 见过几百万行，MSPM0 可能一行都没见过。但这不是死局——给它看几行官方例程，冷门芯片也能写出能用的代码。

下一章聊具体怎么问（提示工程），核心思路是：**给例程，不要给头文件**。
