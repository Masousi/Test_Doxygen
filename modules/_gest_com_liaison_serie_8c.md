# GestComLiaisonSerie.c

📄 Back to [Index](../index.md)

---

### `c_BufferUART4`

- Type: **variable**


#### Returns

OS_U8

### `c_BufferUART5`

- Type: **variable**


#### Returns

OS_U8

### `c_BufferUART7`

- Type: **variable**


#### Returns

OS_U8

### `HAL_UART_RxCpltCallback`

- Type: **function**

**Summary:** Callback d'interruption de réception uart.

#### Parameters

- **huart** (UART_HandleTypeDef *)

#### Returns

void

**Details:**
huart

### `HAL_UART_TxCpltCallback`

- Type: **function**

**Summary:** Callback d'interruption de fin d'émission uart.

#### Parameters

- **huart** (UART_HandleTypeDef *)

#### Returns

void

**Details:**
huart

### `ActivRecCanalSerie`

- Type: **function**

**Summary:** cette fonction permet d'activer la réception sous interruption sur un canal série du microcontrôleur.

#### Parameters

- **huart** (UART_HandleTypeDef *)

#### Returns

void

**Details:**
huart

### `DesacRecCanalSerie`

- Type: **function**

**Summary:** cette fonction permet de desactiver la réception sous interruption sur un canal série du microcontrôleur.

#### Parameters

- **huart** (UART_HandleTypeDef *)

#### Returns

void

**Details:**
huart

### `EmiCarCanalSerieDeclProcessIT`

- Type: **function**

**Summary:** cette fonction permet d'émettre un caractère situé dans un buffer tournant, sur un canal série du microcontrôleur. Cette fonction permet donc de forcer l'émission d'un premier caractère et déclencher le processus d'émission sous interruption de caractères situés dans un buffer tournant.

#### Parameters

- **huart** (UART_HandleTypeDef *)
- **pts_GestionBufEmi** (S_GESTIONBUFEMISRECEP *)

#### Returns

OS_U8

**Details:**
huart        pts_GestionBufEmi

### `IntEmiCaractUART`

- Type: **function**

**Summary:** cette fonction permet l'emission d'un caractere sous IT

#### Parameters

- **pts_GestionCtxtLCB** (S_GESTIONCTXTLCB *)
- **huart** (UART_HandleTypeDef *)

#### Returns

void

**Details:**
huart

### `IntRecCaractUART`

- Type: **function**

**Summary:** cette fonction permet la réception de caractères sous interruption pour un lecteur de codes à barres.

#### Parameters

- **pts_GestionCtxtLCB** (S_GESTIONCTXTLCB *)
- **ptc_RegistreReception** (OS_U8 *)
- **pt_TCBTacheEvtLCB** (OS_TASK *)

#### Returns

void

**Details:**
ptc_RegistreReception

### `MX_UART4_Init`

- Type: **function**

**Summary:** UART4 Initialization Function.

#### Parameters

- **ConfigDefaut** (OS_U8)

#### Returns

void

**Details:**
ConfigDefaut         None

### `MX_UART5_Init`

- Type: **function**

**Summary:** UART5 Initialization Function.

#### Parameters

- **ConfigDefaut** (OS_U8)

#### Returns

void

**Details:**
ConfigDefaut         None

### `MX_UART7_Init`

- Type: **function**

**Summary:** UART7 Initialization Function.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
None         None

