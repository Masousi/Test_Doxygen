# GestProgAppliEmbarquee.c

📄 Back to [Index](../index.md)

---

### `lG_TailleAppliEmbarqueeRecueAFlasherMots16Bits`

- Type: **variable**


#### Returns

OS_U32

### `nG_CompteurBlocAppliEmbarqueeRecu`

- Type: **variable**


#### Returns

OS_U16

### `lG_ChecksumAppliEmbarquee`

- Type: **variable**


#### Returns

OS_U32

### `EraseInitStruct`

- Type: **variable**


#### Returns

FLASH_EraseInitTypeDef

### `GetSector`

- Type: **function**

**Summary:** cette fonction permet de renvoyer le secteur flash concerncé par une adresse

#### Parameters

- **Address** (OS_U32)

#### Returns

__RAM_FUNC OS_U32

**Details:**
Address

### `InitAvantEntreeModeProgFlashMicrocontroleur`

- Type: **function**

**Summary:** cette fonction permet d'initialiser avant d'entrer en mode programmation de la flash du microcontrôleur.

#### Parameters

- **** (void)

#### Returns

void

### `SequenceReprogrammationFlashEnRAM`

- Type: **function**

**Summary:** Cette fonction contient la séquence de reprogrammation de la flash du microcontrôleur en RAM.

#### Parameters

- **** (void)

#### Returns

void __RAM_FUNC

