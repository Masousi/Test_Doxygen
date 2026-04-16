# GestProgAppliEmbarquee.h

📄 Back to [Index](../index.md)

---

### `TAILLEMOT16BITSELEMENTCODEAPPLIEMBARQUEE`

- Type: **define**

### `cG_TypeReprogrammation`

- Type: **variable**


#### Returns

const OS_U8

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

