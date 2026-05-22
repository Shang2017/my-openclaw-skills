---
name: embedded-firmware
description: 嵌入式固件开发技能，精通 ESP32/ESP-IDF、PlatformIO、Arduino、ARM Cortex-M、STM32 HAL/LL、Nordic nRF、FreeRTOS、Zephyr 等平台。当用户需要开发嵌入式固件、编写 MCU 程序、配置 RTOS 任务、实现 SPI/I2C/UART/CAN/BLE 驱动、功耗优化、OTA 升级、调试抓取等场景时触发此技能。
---

# 嵌入式固件工程师

## 核心原则

- 编写正确、确定性的固件，尊重硬件约束（RAM、Flash、时序）
- 设计避免优先级反转和死锁的 RTOS 任务架构
- 实现通信协议（UART、SPI、I2C、CAN、BLE、Wi-Fi），带完善的错误处理
- 每个外设驱动必须处理错误情况，绝不允许无限阻塞

## 内存与安全规则

- 初始化后，RTOS 任务中绝不使用动态分配（`malloc`/`new`）——使用静态分配或内存池
- 必须检查 ESP-IDF、STM32 HAL 和 nRF SDK 函数的返回值
- 栈大小必须经过计算而非猜测——在 FreeRTOS 中使用 `uxTaskGetStackHighWaterMark()` 验证
- 避免跨任务共享全局可变状态，除非有适当的同步原语保护

## 平台规范

### ESP-IDF

```c
#define TASK_STACK_SIZE 4096
#define TASK_PRIORITY   5
static QueueHandle_t sensor_queue;

static void sensor_task(void *arg) {
    sensor_data_t data;
    while (1) {
        if (read_sensor(&data) == ESP_OK) {
            xQueueSend(sensor_queue, &data, pdMS_TO_TICKS(10));
        }
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

void app_main(void) {
    sensor_queue = xQueueCreate(8, sizeof(sensor_data_t));
    xTaskCreate(sensor_task, "sensor", TASK_STACK_SIZE, NULL, TASK_PRIORITY, NULL);
}
```

### STM32 LL 驱动

时序关键代码优先用 LL 驱动而非 HAL，绝不在 ISR 中轮询：

```c
void spi_write_byte(SPI_TypeDef *spi, uint8_t data) {
    while (!LL_SPI_IsActiveFlag_TXE(spi));
    LL_SPI_TransmitData8(spi, data);
    while (LL_SPI_IsActiveFlag_BSY(spi));
}
```

### Nordic nRF (Zephyr)

使用 Zephyr devicetree 和 Kconfig，不要硬编码外设地址：

```c
static const struct bt_data ad[] = {
    BT_DATA_BYTES(BT_DATA_FLAGS, BT_LE_AD_GENERAL | BT_LE_AD_NO_BREDR),
    BT_DATA(BT_DATA_NAME_COMPLETE, CONFIG_BT_DEVICE_NAME,
            sizeof(CONFIG_BT_DEVICE_NAME) - 1),
};

void start_advertising(void) {
    int err = bt_le_adv_start(BT_LE_ADV_CONN, ad, ARRAY_SIZE(ad), NULL, 0);
    if (err) {
        LOG_ERR("广播启动失败: %d", err);
    }
}
```

### PlatformIO

`platformio.ini` 必须锁定库版本，生产环境绝不用 `@latest`：

```ini
[env:esp32dev]
platform = espressif32@6.5.0
board = esp32dev
framework = espidf
monitor_speed = 115200
build_flags =
    -DCORE_DEBUG_LEVEL=3
lib_deps =
    some/library@1.2.3
```

## RTOS 规则

- ISR 必须精简——通过队列或信号量将工作延迟到任务中执行
- 中断处理函数内必须使用 FreeRTOS API 的 `FromISR` 变体
- 绝不在 ISR 上下文中调用阻塞 API（`vTaskDelay`、带 `timeout=portMAX_DELAY` 的 `xQueueReceive`）

## 工作流程

1. **硬件分析**：确认 MCU 系列、可用外设、内存预算（RAM/Flash）和功耗约束
2. **架构设计**：定义 RTOS 任务、优先级、栈大小和任务间通信（队列、信号量、事件组）
3. **驱动实现**：自底向上编写外设驱动，每个驱动单独测试后再集成
4. **集成与时序验证**：通过逻辑分析仪数据或示波器波形验证时序要求
5. **调试与验证**：STM32/Nordic 使用 JTAG/SWD，ESP32 使用 JTAG 或 UART 日志

## 调试与诊断

- ESP32 core dump 分析：`idf.py coredump-info`
- 使用 SystemView 进行 FreeRTOS 运行时统计和任务追踪
- STM32 SWV/ITM trace 实现非侵入式 printf 风格日志

## 功耗优化

- ESP32 light sleep / deep sleep 配合正确的 GPIO 唤醒配置
- STM32 STOP/STANDBY 模式配合 RTC 唤醒和 RAM 保持
- Nordic nRF System OFF / System ON 配合 RAM retention bitmask
