# main.c

📄 Back to [Index](../index.md)

---

### `hcrc`

- Type: **variable**


#### Returns

CRC_HandleTypeDef

### `hfdcan1`

- Type: **variable**


#### Returns

FDCAN_HandleTypeDef

### `hi2c1`

- Type: **variable**


#### Returns

I2C_HandleTypeDef

### `hspi1`

- Type: **variable**


#### Returns

SPI_HandleTypeDef

### `huart4`

- Type: **variable**


#### Returns

UART_HandleTypeDef

### `huart5`

- Type: **variable**


#### Returns

UART_HandleTypeDef

### `huart7`

- Type: **variable**


#### Returns

UART_HandleTypeDef

### `hsram1`

- Type: **variable**


#### Returns

SRAM_HandleTypeDef

### `hsram2`

- Type: **variable**


#### Returns

SRAM_HandleTypeDef

### `hsram3`

- Type: **variable**


#### Returns

SRAM_HandleTypeDef

### `hsram4`

- Type: **variable**


#### Returns

SRAM_HandleTypeDef

### `sConfigPVD`

- Type: **variable**


#### Returns

PWR_PVDTypeDef

### `sG_TacheDemarrageAppliEmbarquee`

- Type: **variable**


#### Returns

OS_TASK

### `PileTacheDemarrageAppliEmbarquee`

- Type: **variable**


#### Returns

OS_STACKPTR OS_INT

### `eG_TypeAppareil`

- Type: **variable**


#### Returns

enum e_TypeAppareil

### `SystemClock_Config`

- Type: **function**

**Summary:** System Clock Configuration.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
None

### `MX_CRC_Init`

- Type: **function**

**Summary:** CRC Initialization Function.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
None         None

### `MX_GPIO_Init`

- Type: **function**

**Summary:** GPIO Initialization Function.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
None         None

### `MX_FMC_Init`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `MX_SPI1_Init`

- Type: **function**

**Summary:** SPI1 Initialization Function.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
None         None

### `MX_FDCAN1_Init`

- Type: **function**

**Summary:** FDCAN1 Initialization Function.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
None         None

### `MX_I2C1_Init`

- Type: **function**

**Summary:** I2C1 Initialization Function.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
None         None

### `MPU_Config`

- Type: **function**

**Summary:** Memory Protection Unit Configuration.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
On l'utilise ici pour désactiver les optimisatiosn mémoire sur certaines zones :The Cortex-M7 implements the speculative prefetch feature, which allows speculative accesses to normal memory locations (for example: FMC, Quad-SPI devices)   None         None

### `PVD_Config`

- Type: **function**

**Summary:** PVD : Programmable Voltage Detector Configuration Ici configuré pour détecter une exctinction de l'automate Registre.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
None         None

### `main`

- Type: **function**

**Summary:** The application entry point.

#### Parameters

- **** (void)

#### Returns

int

**Details:**
int

### `TacheDemarrageApplicationEmbarquee`

- Type: **function**

**Summary:** tache de démarrage de l'application embarquée

#### Parameters

- **** (void)

#### Returns

void

**Details:**
None         None

### `HAL_TIM_PeriodElapsedCallback`

- Type: **function**

**Summary:** Period elapsed callback in non blocking mode.

#### Parameters

- **htim** (TIM_HandleTypeDef *)

#### Returns

void

**Details:**
This function is called when TIM6 interrupt took place, inside HAL_TIM_IRQHandler(). It makes a direct call to HAL_IncTick() to increment a global variable "uwTick" used as application time base.     htim   : TIM handle       None

### `HAL_PWR_PVDCallback`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `Error_Handler`

- Type: **function**

**Summary:** This function is executed in case of error occurrence.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
None

