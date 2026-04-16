# GestCan.h

📄 Back to [Index](../index.md)

---

### `TAILLE_TABLE_TRACE_CAN`

- Type: **define**

### `TAILLE_MID`

- Type: **define**

### `TAILLE_DONNEES_SJA1000`

- Type: **define**

### `TAILLE_MESSAGE_SJA1000`

- Type: **define**

### `TAILLE_MESSAGE_BUFFER_EMISSION_SJA1000`

- Type: **define**

### `sG_TableTraceCAN`

- Type: **variable**


#### Returns

OS_U8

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

### `Rec_Trame_CAN`

- Type: **function**


#### Returns

void

