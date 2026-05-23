# 05 · 外设层 —— 设备驱动与 HAL

> 本层回答:**应用代码怎么以"统一姿势"操作千差万别的外设?同一段算法换块开发板怎么少改动?**
> 答案分两层:**统一接口由"设备驱动模型"提供;硬件差异由"HAL/BSP"吸收**。

---

## 5.1 设备驱动架构 (Device Driver Architecture)

### 5.1.1 核心思想:用一组**统一的接口**屏蔽设备差异

如果没有驱动模型,你的代码会变成这样:

```c
// 没驱动模型的写法
mpu6050_read(&data);
aht20_read(&temp);
ds18b20_read(&temp2);
ble_send_uart(buf, len);
spi_flash_read(addr, buf, len);
```

每多一个外设就多一套 API,业务代码跟硬件死耦合。 **设备驱动模型** 把所有外设抽象成"实现了一组统一函数指针"的对象,业务代码只看接口、不看实现:

```c
// 有驱动模型的写法(Linux 风格)
int fd = open("/dev/imu0", O_RDONLY);
read(fd, &data, sizeof(data));
close(fd);
```

底层是 IMU、热敏电阻、蓝牙、Flash 都无所谓 —— 只要它们各自实现了 `open / read / write / close`,业务代码就一样写。

### 5.1.2 Linux 三大设备类(强烈推荐背)

| 类别 | 特征 | 例子 | 上层 API |
|---|---|---|---|
| **字符设备 (Character Device)** | 按字节流访问,无固定块大小,不能随机寻址 | 串口、键盘、传感器 | `open/read/write/close/ioctl` |
| **块设备 (Block Device)** | 按块(常 512B / 4KB)访问,可随机寻址 | 硬盘、SSD、SD 卡 | 上面再叠一层文件系统(ext4/FAT) |
| **网络设备 (Network Device)** | 收发包队列,无文件系统视图 | 网卡、WiFi | socket / sk_buff |

> 跌倒检测项目里 MPU6050 / AHT20 / 蓝牙 都属于字符设备模型。

### 5.1.3 `file_operations` —— Linux 字符驱动的脊梁

```c
struct file_operations {
    struct module *owner;
    loff_t   (*llseek) (struct file *, loff_t, int);
    ssize_t  (*read)   (struct file *, char __user *, size_t, loff_t *);
    ssize_t  (*write)  (struct file *, const char __user *, size_t, loff_t *);
    long     (*unlocked_ioctl) (struct file *, unsigned int, unsigned long);
    int      (*open)   (struct inode *, struct file *);
    int      (*release)(struct inode *, struct file *);
    __poll_t (*poll)   (struct file *, struct poll_table_struct *);
    int      (*mmap)   (struct file *, struct vm_area_struct *);
    /* ... 还有很多 ... */
};
```

写一个 Linux 字符驱动 = 填这张表 + 注册到内核。 调用 `read(fd, buf, n)` 时,内核根据 `fd` 找到 `struct file`,再找到挂在 inode 上的 `file_operations`,**调用 `->read()` 指针**。这是教科书级的**多态**。

### 5.1.4 RTOS 怎么做? —— 简化版的"设备驱动框架"

RTOS 也有类似的抽象,但通常更轻量:

| RTOS | 抽象方式 |
|---|---|
| **FreeRTOS** | 不提供,自己写 |
| **RT-Thread** | `rt_device_t`,带 `init/open/read/write/control/close` |
| **LiteOS** | 通过 OSAL 提供 `osal_xxx`,具体外设由 BSP 实现 |
| **Zephyr** | Device Tree + `DEVICE_DEFINE` 宏,接近 Linux 风格 |

WS63 的 OSAL(操作系统抽象层)就是这种思路 —— **业务代码调 `osal_xxx`,不直接调底层 HAL**。

### 5.1.5 阻塞 IO / 非阻塞 IO / 异步 IO(面试高频)

| 模式 | 行为 | 示例 |
|---|---|---|
| 阻塞 IO | 读不到就睡,直到有数据 | `read(fd, buf, n)`(默认) |
| 非阻塞 IO | 读不到立刻返回 `-EAGAIN` | `fcntl(fd, F_SETFL, O_NONBLOCK); read(...)` |
| 多路复用 | 一个线程等多个 fd | `select` / `poll` / `epoll` |
| 异步 IO | 启动后立刻返回,完成时回调 | `aio_read`,或 io_uring |

跑算法的任务里,**默认推荐阻塞 IO + 多任务模型**(每个外设一个任务,谁有数据谁醒),比 `select` 那套简单且实时性更好 —— **RTOS 编程的常规思路**。

---

## 5.2 硬件抽象层 (HAL - Hardware Abstraction Layer)

### 5.2.1 为什么需要 HAL?

设想没有 HAL,你要在两块芯片之间移植代码:

```c
// STM32F4
GPIOA->ODR |= (1 << 5);     // 点亮 LED

// GD32F303
GPIO_BOP(GPIOA) = GPIO_PIN_5;  // 寄存器名都换了

// 海思 hi3861
hi_gpio_set_output_val(HI_IO_NAME_GPIO_9, HI_GPIO_VALUE1);  // 完全另一套
```

**每换一块板子,所有这种代码全改一遍**,这就是没有 HAL 的世界。

加上 HAL 后:

```c
hal_gpio_write(LED_PIN, 1);   // 业务代码不变
```

不同的 HAL 实现把 `hal_gpio_write` 翻译成各自的寄存器操作。

### 5.2.2 HAL / BSP / 驱动 三层关系

```
 ┌────────────────────────────────────────┐
 │  应用层:跌倒检测算法 / 蓝牙发送     │
 ├────────────────────────────────────────┤
 │  设备驱动层:mpu6050.c, ble.c,          │ ← 调 HAL API,不直接碰寄存器
 │    用 hal_i2c_read 等                  │
 ├────────────────────────────────────────┤
 │  HAL (Hardware Abstraction Layer):     │ ← 统一 API,屏蔽寄存器差异
 │    hal_i2c_read / hal_gpio_set / ...   │
 ├────────────────────────────────────────┤
 │  BSP (Board Support Package):          │ ← 跟具体板子绑定:PIN 分配、时钟树、外设链路
 │    board_init.c, pin_config.h          │
 ├────────────────────────────────────────┤
 │  芯片寄存器层(.h 里的 #define)        │
 └────────────────────────────────────────┘
            ▲
            │ 直接读写
            ▼
        物理芯片
```

| 层 | 跟谁绑定 | 换板子改什么 |
|---|---|---|
| BSP | **板子**(PIN、时钟、外设连接) | 必须改 |
| HAL | **芯片**(API 统一,实现因芯片而异) | 换芯片才改 |
| Driver | **外设型号** | 换外设型号才改 |
| App | 业务 | 几乎不变 |

> 这套四层划分是嵌入式工程的标准范式。 STM32 的 CubeMX 帮你生成 BSP + HAL,海思 SDK 也是同款架构。 **看清这个分层,你做任何嵌入式工程都不会迷路。**

### 5.2.3 HAL 设计的哲学:接口稳定 > 实现优雅

HAL 接口一旦定下来,**改它的代价非常大**(所有 driver 都要跟着改)。 所以好的 HAL 设计需要:

- **接口最小完备**:能用最少几个函数表达所有场景(I2C 4 个、SPI 3 个、UART 4 个差不多)
- **错误码标准**:不要每个 HAL 一套返回值
- **回调统一**:中断、DMA 完成都以函数指针注册
- **配置参数用 struct**:留扩展空间

### 5.2.4 实战:HAL 改造一段裸写寄存器代码

改造前(STM32 裸写):

```c
void i2c_init_raw(void) {
    RCC->APB1ENR |= RCC_APB1ENR_I2C1EN;
    I2C1->CR2 = 36;           // 36 MHz
    I2C1->CCR = 180;          // 100 kHz
    I2C1->TRISE = 37;
    I2C1->CR1 |= I2C_CR1_PE;
}
```

改造后(HAL 调用):

```c
void i2c_init_hal(void) {
    hal_i2c_config_t cfg = {
        .speed = HAL_I2C_SPEED_100K,
        .addr_mode = HAL_I2C_ADDR_7BIT,
    };
    hal_i2c_init(HAL_I2C_BUS_1, &cfg);
}
```

业务代码一行不变。 移植到 GD32 / hi3861 只需要换 `hal_i2c.c` 的实现。

---

## 5.3 RTOS vs Linux 驱动模型差异

| 维度 | RTOS | Linux |
|---|---|---|
| 抽象方式 | 直接调函数指针 / OSAL | VFS + file_operations |
| 设备命名 | 自定义(`/dev/imu0` 是 Linux 风格,RTOS 通常用枚举) | `/dev/xxx` 节点 |
| 设备发现 | 编译期写死,或主动探测 | Device Tree / ACPI 描述,内核自动 probe |
| 驱动加载 | 编译进固件,启动时 init | 可动态加载 `insmod xxx.ko` |
| 用户/内核态 | 没区分,所有代码都"特权" | 严格区分,驱动跑内核态 |
| 接口稳定性 | 自己说了算 | POSIX 几十年不变 |

---

## 5.4 在跌倒检测项目里的对应位置

- **HAL 层**:`drivers/chip/hal_i2c.c` 提供 `hal_i2c_master_write` / `hal_i2c_master_read`,接口统一
- **BSP 层**:`bsp/board.c` 配 PIN(I2C SDA = GPIO_9, SCL = GPIO_10),`bsp/pin_config.h`
- **驱动层**:`drivers/sensor/mpu6050.c` 调 HAL,提供 `mpu6050_init / mpu6050_read`
- **应用层**:`apps/fall_detect/main.c` 只调 `mpu6050_read`,不知道下面是哪块板子

> 想换 ICM-42688P 替代 MPU6050?**只新增 `drivers/sensor/icm42688.c`,接口签名跟 mpu6050.c 一致,应用层无感。**

## 5.5 思考题

1. 为什么 Linux 把鼠标、串口、传感器都叫"字符设备",硬盘叫"块设备"?差别在哪?
2. 写 Linux 驱动时为什么要分 user-space buffer 和 kernel-space buffer?直接 `memcpy` 会怎样?
3. 把 BSP 和 HAL 合在一层、不分开,会出什么具体问题?

→ 下一章 [06 · 全流程串讲](./06-全流程串讲-一次中断的完整旅程.md)
