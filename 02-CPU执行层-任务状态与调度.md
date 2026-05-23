# 02 · CPU 执行层 —— 任务、状态机、调度器

> 本层回答:**只有一颗 CPU,凭什么看起来像在同时跑好几个程序?**
> 答案三件套:**任务(执行单元)+ 状态机(任务在哪个状态)+ 调度器(谁此刻拿 CPU)**。

---

## 2.1 进程、线程、任务 —— 三个常被混用的词

| 概念 | 出现的环境 | 关键属性 | 切换开销 |
|---|---|---|---|
| **进程 (Process)** | Linux / Windows | **独立的虚拟地址空间**、独立 PID、独立文件描述符表 | 大(要刷 TLB、换页表) |
| **线程 (Thread)** | Linux / Windows | 同一进程内**共享地址空间**,有独立的栈、TCB、寄存器现场 | 中(只换寄存器和栈) |
| **任务 (Task)** | RTOS(FreeRTOS / LiteOS) | RTOS 里只有"任务",**所有任务共享同一地址空间**,无 MMU | 小(就是 1.2 节那 100 cycle) |

### 2.1.1 三者关系一张图

```
  Linux 进程模型                       RTOS 任务模型
 ┌──────────────────────┐            ┌──────────────────────┐
 │ Process A            │            │ 物理 RAM(全局共享)  │
 │ ┌─Thread─┐ ┌─Thread─┐│            │ ┌Task1┐┌Task2┐┌Task3┐│
 │ │ stack  │ │ stack  ││            │ │stack││stack││stack││
 │ │  TCB   │ │  TCB   ││            │ │ TCB ││ TCB ││ TCB ││
 │ └────────┘ └────────┘│            │ └─────┘└─────┘└─────┘│
 │ ===共享虚拟地址空间== │            │ ===所有任务共享地址=== │
 │  heap / code / data  │            │  heap / code / data  │
 └──────────────────────┘            └──────────────────────┘
        ↑ MMU 翻译                          ↑ 没有 MMU,直接物理地址
```

### 2.1.2 写代码的体感差异

```c
// Linux 多线程
pthread_create(&tid, NULL, worker, arg);    // 同一进程,共享全局变量

// Linux 多进程
pid_t p = fork();                            // 子进程是父进程的副本,COW,变量不共享

// FreeRTOS 任务
xTaskCreate(worker, "wk", 256, arg, 5, &h);  // 所有任务共享全局变量,但每个任务有自己 256 字 stack

// LiteOS 任务
osal_task_create("wk", worker, arg, 0x1000, 0, 5);
```

> **新手最常混淆**:在 RTOS 里说"进程"是错的(没有进程概念,只有任务),说"线程"勉强可以(因为任务也是共享地址空间的)。**面试稳一点:RTOS 里说任务,Linux 里说线程/进程。**

---

## 2.2 任务状态机 (Task States)

### 2.2.1 五状态模型(FreeRTOS / LiteOS 通用)

```
            ┌────────────┐
            │  Created   │   xTaskCreate()
            └─────┬──────┘
                  │ 创建完毕,加入就绪队列
                  ▼
   时间片用完 ┌────────────┐  调度器选中
   或被抢占  │   Ready    │ ────────────►┌────────────┐
   ◄─────────┤ (就绪态)   │              │  Running   │
            └─────┬──────┘ ◄────────────┤ (运行态)   │
                  │       高优先级抢占   └─────┬──────┘
                  │                            │
                  │                            │ vTaskDelay()
                  │                            │ xSemaphoreTake() 等不到
                  │                            ▼
                  │ 等待事件发生            ┌────────────┐
                  └──────────────────────── │ Blocked    │
                                            │ (阻塞态)   │
                                            └─────┬──────┘
                                                  │ vTaskSuspend()
                                                  ▼
                                            ┌────────────┐
                                            │ Suspended  │
                                            │ (挂起态)   │
                                            └────────────┘
                                                  │ vTaskResume()
                                                  ▼
                                            (回到 Ready)
```

| 状态 | 含义 | 占 CPU 吗? | 占 RAM 吗?(TCB+栈) |
|---|---|---|---|
| Ready 就绪 | 万事俱备,只等 CPU | 不占 | 占 |
| Running 运行 | 正在用 CPU 执行 | 占 | 占 |
| Blocked 阻塞 | 等待具体事件(超时、信号量、消息) | 不占 | 占 |
| Suspended 挂起 | 被人为暂停,不响应任何事件 | 不占 | 占 |
| Deleted 删除 | TCB 已释放 | - | 不占 |

### 2.2.2 Blocked vs Suspended —— 一字之差

| 维度 | Blocked | Suspended |
|---|---|---|
| 触发方式 | 任务自己调用阻塞 API | 被别人或自己调 `vTaskSuspend()` |
| 唤醒条件 | 等待的事件发生 / 超时 | 必须有人调 `vTaskResume()`,不响应事件 |
| 典型场景 | 等待传感器数据、等待延时结束 | 用户按"暂停"键、低电量休眠 |

> **陷阱**:被 `vTaskSuspend` 的任务,即使你给它喂数据它也不会醒。 不要拿挂起当延时用。

### 2.2.3 在 LiteOS 里看状态码

`tskinfo.usTaskStatus` 是一个位域:

```c
#define OS_TASK_STATUS_READY        0x0001U
#define OS_TASK_STATUS_RUNNING      0x0010U
#define OS_TASK_STATUS_SUSPENDED    0x0200U
#define OS_TASK_STATUS_DELAY        0x0040U      // 在 vTaskDelay
#define OS_TASK_STATUS_PEND         0x0080U      // 等信号量/锁
#define OS_TASK_STATUS_PEND_TIME    0x0100U      // 带超时等待
```

一个任务可能**同时**是 PEND + DELAY(带超时等待),所以 LiteOS 用位域而不是枚举。这比 FreeRTOS 的 `eTaskState` 枚举更细。

---

## 2.3 调度器 (Scheduler)

调度器 = **决定下一个该跑谁的算法 + 数据结构**。

### 2.3.1 RTOS:抢占式严格优先级调度

**规则一句话**:**就绪队列里优先级最高的那一个,立刻得到 CPU。** 同优先级则按时间片轮转(可选)。

```
就绪队列(按优先级数字降序排列,FreeRTOS 用每优先级一个链表):

  优先级 10:[ taskA ]
  优先级  8:[ taskB ] → [ taskC ]
  优先级  5:[ taskD ]                   ← 当前运行(因为 A、B、C 都在 blocked)
  优先级  3:[ idle  ]
```

调度时机(=上一章的"何时会切换"):时间片到 / 任务自己阻塞 / 中断唤醒高优先级任务 / `taskYIELD()`。

**优势**:延迟可预测。 高优先级任务从就绪到 Running 的最坏延迟 = ISR 完成 + PendSV 切换 ≈ 几 µs。
**代价**:**优先级反转**(后面 §3 详述)、低优先级任务可能饿死。

### 2.3.2 Linux:完全公平调度器 (CFS)

> 这部分是 Linux 内核 2.6.23 之后的默认实现,RTOS 同学了解即可,面试常问"和 RTOS 调度有什么不同"。

CFS 的核心思想:**让每个任务实际占用的 CPU 时间正比于它的权重(由 nice 值决定)**。

数据结构是一棵**红黑树**,key = `vruntime`(虚拟运行时间,跑得越多 vruntime 累加越快、相对越靠后)。每次调度选 `vruntime` 最小的那个 —— 树的最左节点,O(log n)。

| 维度 | RTOS(优先级抢占) | Linux(CFS) |
|---|---|---|
| 选择策略 | 找优先级最高的就绪任务 | 找 vruntime 最小的就绪任务 |
| 同优先级处理 | 时间片轮转 | nice 值差异化时间片 |
| 数据结构 | 每优先级一个 FIFO 链表,O(1) | 红黑树,O(log n) |
| 实时性保证 | 强(优先级保证) | 弱(只能用 SCHED_FIFO/SCHED_RR 模拟) |
| 公平性 | 弱(高优先级可饿死低优先级) | 强(数学上可证明) |

> Linux 也保留了 `SCHED_FIFO` 和 `SCHED_RR` 两种"实时调度类"用于实时性需求,但即使如此,通用 Linux 也不能取代真正的 RTOS —— **不是调度算法慢,是中断响应路径就比 RTOS 长**。

### 2.3.3 调度器源码窥视(FreeRTOS `vTaskSwitchContext`)

```c
void vTaskSwitchContext(void) {
    if (uxSchedulerSuspended != pdFALSE) {
        xYieldPending = pdTRUE;  // 调度器被挂起,记一个待办
    } else {
        // 1. 把当前任务的 vruntime / 时间片信息更新
        taskCHECK_FOR_STACK_OVERFLOW();
        // 2. 从就绪表里选最高优先级的链表
        taskSELECT_HIGHEST_PRIORITY_TASK();  // 宏,展开后是位图查找 + 链表取首
    }
}
```

`taskSELECT_HIGHEST_PRIORITY_TASK` 用一个 `uxTopReadyPriority` 位图 + `__clz`(count leading zeros)指令一次性找到最高就绪优先级,Cortex-M3 上 **2 条指令** 完成,所以 RTOS 调度延迟极低。

### 2.3.4 空闲任务 (Idle Task)

调度器永远要有任务可跑,所以 RTOS 启动时自动创建一个**优先级最低**的 Idle 任务,死循环 + WFI(Wait For Interrupt)指令让 CPU 进低功耗。 写电池产品时,**Idle 钩子 `vApplicationIdleHook` 是接低功耗管理代码的标准位置**。

---

## 2.4 易混点 / 常被问到的细节

1. **"高优先级任务一直在运行,低优先级任务永远跑不到"**:正确 —— 这就是抢占式调度的代价。 如果你需要"保底跑一次",改成同优先级 + 时间片,或用消息队列限速。
2. **"vTaskDelay(0) 等于什么都不做?"**:不,`vTaskDelay(0)` 会触发一次重新调度,相当于 `taskYIELD()` —— 把 CPU 让给同优先级的其他任务。
3. **"任务函数能 return 吗?"**:**不能!** 任务函数必须是死循环。`return` 后栈被回收,行为未定义。 退出前要 `vTaskDelete(NULL)`。
4. **"两个任务用同一个全局变量怎么办?"**:这是第 3 层(协调层)要解决的问题。 简短答:加锁,或者根本不用全局变量改用消息队列传递。

---

## 2.5 在跌倒检测项目里的对应位置

跌倒检测工程的任务划分(简化版):

| 任务 | 优先级 | 状态变迁 |
|---|---|---|
| `mpu_read_task` | 8 | Blocked(等信号量)→ Running → Blocked |
| `fall_detect_task` | 7 | Blocked(等消息队列)→ Running → Blocked |
| `ble_send_task` | 5 | Blocked → Running → Blocked |
| `led_blink_task` | 3 | Ready ↔ Running ↔ Blocked(vTaskDelay) |
| `IDLE` | 0 | 永远 Ready,其他都阻塞时跑 |

> 注意:`mpu_read_task` 优先级 > `fall_detect_task`,因为读数据有硬实时性(MPU6050 内部 FIFO 64 字节,1 kHz 采样下 64 ms 就溢出);而算法可以稍微延迟,有时间填补。

## 2.6 思考题

1. 一个优先级 5 的任务正在跑,中断里把优先级 8 的任务从 Blocked 唤醒,这个 8 号任务**何时**进入 Running 状态?中间经历了什么?
2. 两个优先级都是 5 的任务 A、B,A 正在跑,你想让 B 也有机会跑,有几种办法?哪种最差?
3. `vTaskDelay(pdMS_TO_TICKS(100))` 真的延时 100 ms 吗?误差有多大?跟 tick 周期什么关系?

→ 下一章 [03 · 任务协调层:同步与通信](./03-任务协调层-同步与通信.md)
