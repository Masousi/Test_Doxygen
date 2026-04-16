# GestCan.c

📄 Back to [Index](../index.md)

---

### `sG_Buffer_Emission_SJA1000`

- Type: **variable**


#### Returns

S_GESTIONBUFEMISRECEP

### `cG_Tab_Emission_SJA`

- Type: **variable**


#### Returns

OS_U8

### `sG_Sema_Buffer_Emission_SJA1000`

- Type: **variable**


#### Returns

OS_RSEMA

### `SECTION_SRAM1`

- Type: **variable**


#### Returns

OS_U8 sG_TableTraceCAN[TAILLE_TABLE_TRACE_CAN]

### `nG_IndexTableTraceCAN`

- Type: **variable**


#### Returns

OS_U16

### `Creation_SemaR_CAN`

- Type: **function**

**Summary:** cette fonction crée le sémaphore d'accès au controleur CAN


#### Returns

void

### `Configure_CAN`

- Type: **function**

**Summary:** cette fonction initialise les buffers CAN


#### Returns

void

### `Stocke_Trame_Buffer_Emission_SJA1000`

- Type: **function**

**Summary:** fonction permettant de stocker une trame dans le buffer d'émission

#### Parameters

- **c_trame** (OS_U8 *)

#### Returns

OS_U8

**Details:**
c_trame

### `Emet_Trame_CAN`

- Type: **function**


#### Returns

void

### `HAL_FDCAN_RxFifo0Callback`

- Type: **function**

#### Parameters

- **hfdcan** (FDCAN_HandleTypeDef *)
- **RxFifo0ITs** (uint32_t)

#### Returns

void

### `HAL_FDCAN_TxBufferCompleteCallback`

- Type: **function**

#### Parameters

- **hfdcan** (FDCAN_HandleTypeDef *)
- **BufferIndexes** (uint32_t)

#### Returns

void

### `Rec_Trame_CAN`

- Type: **function**


#### Returns

void

