# stm32h7xx_hal_msp.c

📄 Back to [Index](../index.md)

---

### `FMC_Initialized`

- Type: **variable**


#### Returns

uint32_t

### `FMC_DeInitialized`

- Type: **variable**


#### Returns

uint32_t

### `HAL_MspInit`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Initializes the Global MSP.

### `HAL_CRC_MspInit`

- Type: **function**

**Summary:** CRC MSP Initialization This function configures the hardware resources used in this example.

#### Parameters

- **hcrc** (CRC_HandleTypeDef *)

#### Returns

void

**Details:**
hcrc   CRC handle pointer       None

### `HAL_CRC_MspDeInit`

- Type: **function**

**Summary:** CRC MSP De-Initialization This function freeze the hardware resources used in this example.

#### Parameters

- **hcrc** (CRC_HandleTypeDef *)

#### Returns

void

**Details:**
hcrc   CRC handle pointer       None

### `HAL_FDCAN_MspInit`

- Type: **function**

**Summary:** FDCAN MSP Initialization This function configures the hardware resources used in this example.

#### Parameters

- **hfdcan** (FDCAN_HandleTypeDef *)

#### Returns

void

**Details:**
hfdcan   FDCAN handle pointer       None

### `HAL_FDCAN_MspDeInit`

- Type: **function**

**Summary:** FDCAN MSP De-Initialization This function freeze the hardware resources used in this example.

#### Parameters

- **hfdcan** (FDCAN_HandleTypeDef *)

#### Returns

void

**Details:**
hfdcan   FDCAN handle pointer       None

### `HAL_I2C_MspInit`

- Type: **function**

**Summary:** I2C MSP Initialization This function configures the hardware resources used in this example.

#### Parameters

- **hi2c** (I2C_HandleTypeDef *)

#### Returns

void

**Details:**
hi2c   I2C handle pointer       None

### `HAL_I2C_MspDeInit`

- Type: **function**

**Summary:** I2C MSP De-Initialization This function freeze the hardware resources used in this example.

#### Parameters

- **hi2c** (I2C_HandleTypeDef *)

#### Returns

void

**Details:**
hi2c   I2C handle pointer       None

### `HAL_SPI_MspInit`

- Type: **function**

**Summary:** SPI MSP Initialization This function configures the hardware resources used in this example.

#### Parameters

- **hspi** (SPI_HandleTypeDef *)

#### Returns

void

**Details:**
hspi   SPI handle pointer       None

### `HAL_SPI_MspDeInit`

- Type: **function**

**Summary:** SPI MSP De-Initialization This function freeze the hardware resources used in this example.

#### Parameters

- **hspi** (SPI_HandleTypeDef *)

#### Returns

void

**Details:**
hspi   SPI handle pointer       None

### `HAL_UART_MspInit`

- Type: **function**

**Summary:** UART MSP Initialization This function configures the hardware resources used in this example.

#### Parameters

- **huart** (UART_HandleTypeDef *)

#### Returns

void

**Details:**
huart   UART handle pointer       None

### `HAL_UART_MspDeInit`

- Type: **function**

**Summary:** UART MSP De-Initialization This function freeze the hardware resources used in this example.

#### Parameters

- **huart** (UART_HandleTypeDef *)

#### Returns

void

**Details:**
huart   UART handle pointer       None

### `HAL_FMC_MspInit`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `HAL_SRAM_MspInit`

- Type: **function**

#### Parameters

- **hsram** (SRAM_HandleTypeDef *)

#### Returns

void

### `HAL_FMC_MspDeInit`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `HAL_SRAM_MspDeInit`

- Type: **function**

#### Parameters

- **hsram** (SRAM_HandleTypeDef *)

#### Returns

void

