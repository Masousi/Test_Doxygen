# stm32h7xx_hal_timebase_tim.c

📄 Back to [Index](../index.md)

---

### `htim6`

- Type: **variable**


#### Returns

TIM_HandleTypeDef

### `HAL_InitTick`

- Type: **function**

**Summary:** This function configures the TIM6 as a time base source. The time source is configured to have 1ms time base with a dedicated Tick interrupt priority.

#### Parameters

- **TickPriority** (uint32_t)

#### Returns

HAL_StatusTypeDef

**Details:**
This function is called automatically at the beginning of program after reset by HAL_Init() or at any time when clock is configured, by HAL_RCC_ClockConfig().     TickPriority   Tick interrupt priority.       HAL   status

### `HAL_SuspendTick`

- Type: **function**

**Summary:** Suspend Tick increment.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Disable the tick increment by disabling TIM6 update interrupt.     None         None

### `HAL_ResumeTick`

- Type: **function**

**Summary:** Resume Tick increment.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Enable the tick increment by Enabling TIM6 update interrupt.     None         None

