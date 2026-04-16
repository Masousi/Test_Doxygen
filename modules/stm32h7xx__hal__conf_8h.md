# stm32h7xx_hal_conf.h

📄 Back to [Index](../index.md)

---

### `HAL_MODULE_ENABLED`

- Type: **define**

**Summary:** This is the list of modules to be used in the HAL driver.

### `HAL_FDCAN_MODULE_ENABLED`

- Type: **define**

### `HAL_CRC_MODULE_ENABLED`

- Type: **define**

### `HAL_SRAM_MODULE_ENABLED`

- Type: **define**

### `HAL_SPI_MODULE_ENABLED`

- Type: **define**

### `HAL_TIM_MODULE_ENABLED`

- Type: **define**

### `HAL_UART_MODULE_ENABLED`

- Type: **define**

### `HAL_GPIO_MODULE_ENABLED`

- Type: **define**

### `HAL_DMA_MODULE_ENABLED`

- Type: **define**

### `HAL_MDMA_MODULE_ENABLED`

- Type: **define**

### `HAL_RCC_MODULE_ENABLED`

- Type: **define**

### `HAL_FLASH_MODULE_ENABLED`

- Type: **define**

### `HAL_EXTI_MODULE_ENABLED`

- Type: **define**

### `HAL_PWR_MODULE_ENABLED`

- Type: **define**

### `HAL_I2C_MODULE_ENABLED`

- Type: **define**

### `HAL_CORTEX_MODULE_ENABLED`

- Type: **define**

### `HAL_HSEM_MODULE_ENABLED`

- Type: **define**

### `HSE_VALUE`

- Type: **define**

**Summary:** Adjust the value of External High Speed oscillator (HSE) used in your application. This value is used by the RCC HAL module to compute the system frequency (when HSE is used as system clock source, directly or through the PLL).

**Details:**
Value of the External oscillator in Hz : FPGA case fixed to 60MHZ

### `HSE_STARTUP_TIMEOUT`

- Type: **define**

**Details:**
Time out for HSE start up, in ms

### `CSI_VALUE`

- Type: **define**

**Summary:** Internal oscillator (CSI) default value. This value is the default CSI value after Reset.

**Details:**
Value of the Internal oscillator in Hz

### `HSI_VALUE`

- Type: **define**

**Summary:** Internal High Speed oscillator (HSI) value. This value is used by the RCC HAL module to compute the system frequency (when HSI is used as system clock source, directly or through the PLL).

**Details:**
Value of the Internal oscillator in Hz

### `LSE_VALUE`

- Type: **define**

**Summary:** External Low Speed oscillator (LSE) value. This value is used by the UART, RTC HAL module to compute the system frequency.

**Details:**
Value of the External oscillator in Hz

### `LSE_STARTUP_TIMEOUT`

- Type: **define**

**Details:**
Time out for LSE start up, in ms

### `LSI_VALUE`

- Type: **define**

**Details:**
LSI Typical Value in Hz

### `EXTERNAL_CLOCK_VALUE`

- Type: **define**

**Summary:** External clock source for I2S peripheral This value is used by the I2S HAL module to compute the I2S clock source frequency, this source is inserted directly through I2S_CKIN pad.

**Details:**
< Value of the Internal Low Speed oscillator in Hz The real value may vary depending on the variations in voltage and temperature. Value of the External clock in Hz

### `VDD_VALUE`

- Type: **define**

**Summary:** This is the HAL system configuration section.

**Details:**
Value of VDD in mv

### `TICK_INT_PRIORITY`

- Type: **define**

**Details:**
tick interrupt priority

### `USE_RTOS`

- Type: **define**

### `USE_SD_TRANSCEIVER`

- Type: **define**

**Details:**
use uSD Transceiver

### `USE_SPI_CRC`

- Type: **define**

**Details:**
use CRC in SPI

### `USE_HAL_ADC_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_CEC_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_COMP_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_CORDIC_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_CRYP_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_DAC_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_DCMI_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_DFSDM_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_DMA2D_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_DSI_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_DTS_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_ETH_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_FDCAN_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_FMAC_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_NAND_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_NOR_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_SDRAM_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_SRAM_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_HASH_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_HCD_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_GFXMMU_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_HRTIM_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_I2C_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_I2S_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_IRDA_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_JPEG_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_LPTIM_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_LTDC_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_MDIOS_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_MMC_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_OPAMP_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_OSPI_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_OTFDEC_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_PCD_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_QSPI_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_RNG_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_RTC_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_SAI_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_SD_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_SMARTCARD_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_SPDIFRX_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_SMBUS_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_SPI_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_SWPMI_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_TIM_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_UART_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_USART_REGISTER_CALLBACKS`

- Type: **define**

### `USE_HAL_WWDG_REGISTER_CALLBACKS`

- Type: **define**

### `ETH_TX_DESC_CNT`

- Type: **define**

### `ETH_RX_DESC_CNT`

- Type: **define**

### `ETH_MAC_ADDR0`

- Type: **define**

### `ETH_MAC_ADDR1`

- Type: **define**

### `ETH_MAC_ADDR2`

- Type: **define**

### `ETH_MAC_ADDR3`

- Type: **define**

### `ETH_MAC_ADDR4`

- Type: **define**

### `ETH_MAC_ADDR5`

- Type: **define**

### `assert_param`

- Type: **define**

**Summary:** Uncomment the line below to expanse the "assert_param" macro in the HAL drivers code.

#### Parameters

- **** ()
**Details:**
Include module's header file

