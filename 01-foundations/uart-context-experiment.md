# 实验：上下文如何决定 AI 输出质量

## 实验设定

- **任务**：在 MCU 上用 UART 中断实现回显（收到什么发回什么）
- **目标**：展示同一个任务，不同平台对上下文的依赖程度完全不同
- **核心论点**：平台越热门 → 训练数据越密 → 你对 AI 的上下文投入可以越少

## 裸问对比：三个平台，同一个问题

**输入**：

> "在 [平台] 上用 UART 中断实现回显功能。"

不给任何 SDK 资料，只看 AI 训练数据中的已有知识。

### ESP32 — 🟢 高数据密度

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
    uart_driver_install(UART_PORT, BUF_SIZE, 0, 20, &uart_queue, 0);
    xTaskCreate(uart_event_task, "uart_task", 4096, NULL, 10, NULL);
}
```

**点评**：ESP-IDF 的 UART API (`uart_param_config`、`uart_read_bytes`、`uart_write_bytes`、`uart_driver_install`) 全对，FreeRTOS 任务结构也正确。AI 见过大量 ESP32 代码，裸问即可产出**可直接编译的代码**。

---

### STM32F103C8T6 — 🟡 中等数据密度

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

**点评**：HAL 库的整体结构是对的——`HAL_UART_Init()`、`HAL_UART_Receive_IT()`、`HAL_UART_Transmit()` 都是真实 API。但**需要警惕版本幻觉**：F1 系列的标准 HAL 库在较新版本中可能已经调整了某些参数结构体。裸问能写出**看起来对的代码**，实际编译时可能需要微调头文件路径或宏定义。

---

### MSPM0G3507 — 🔴 低数据密度

```c
#include "ti_msp_dl_config.h"

int main(void)
{
    SYSCFG_DL_init();
    
    // AI 编造的 API — 看起来像 TI 风格，但不存在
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
    data = DL_UART_receiveData(UART_0_INST);    // ← 少了 _Main 后缀
    DL_UART_transmitData(UART_0_INST, data);    // ← 少了 _Main 后缀
}
```

**点评**：AI 猜对了 `SYSCFG_DL_init()` 和中断函数名，但编造了大量不存在 API（`DL_UART_setBaudRate()`、`DL_UART_setDataBits()`）。MSPM0 的 UART 初始化是通过 **SysConfig 生成的配置结构体**完成，不对外开放逐行配置函数。`_Main` 后缀的缺失会让链接失败。裸问对此平台**不可用**。

---

## 带上下文后：MSPM0 的补救

给 AI 提供 SDK 头文件 API 签名和例程骨架后重新提问：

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

**点评**：API 名全部正确，中断分发模式与官方例程一致。配上 SDK 上下文后，MSPM0 的 AI 输出质量从"不可用"提升到"直接编译"——和 ESP32 裸问的质量相当。

---

## 结论

| 平台 | 裸问质量 | 需要多少上下文才能用好？ |
|------|---------|-----------------------|
| **ESP32** | ✅ 直接可用 | 几乎不需要——AI 训练数据已经够了 |
| **STM32F103** | ⚠️ 结构对，版本可能有偏差 | 指明 HAL 版本即可 |
| **MSPM0G3507** | ❌ 编造 API | 需要提供 SDK 头文件 / 例程片段 |

**核心规律**：

> AI 在嵌入式场景下的代码质量，取决于**平台的训练数据密度**。但这不是死局——通过提供正确的本地上下文（头文件、例程结构），即使是数据稀疏的平台，AI 输出也能达到数据密集平台裸问的水平。

**学到了什么**：拿到一个 MCU 时，先问自己——"这芯片在 AI 训练数据里浓度够吗？" 浓度高 → 直接问。浓度低 → 准备好 SDK 上下文再问。这就是**嵌入式 AI 协作的第一条思维工具**。

下一章（02-prompt）会深入：上下文具体怎么给？给头文件还是给例程？给到什么粒度效果最好？
