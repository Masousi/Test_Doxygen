# GestMemEEPROMParInfoSys.c

📄 Back to [Index](../index.md)

---

### `sG_SemaRAccesEEPROM`

- Type: **variable**


#### Returns

OS_RSEMA

### `CreatSemaRAccesEEPROM`

- Type: **function**

**Summary:** ette fonction permet de créer le sémaphore ressource accès à la mémoire EEPROM paramètres et informations système.

#### Parameters

- **** (void)

#### Returns

void

### `InitGestEEPROM`

- Type: **function**

**Summary:** cette fonction permet d'effectuer les initialisations concernant la gestion de la mémoire EEPROM paramètres et informations système.

#### Parameters

- **** (void)

#### Returns

void

### `InitParDefautParamInfoSystemeEEPROM`

- Type: **function**

**Summary:** cette fonction permet d'effectuer une initialisation par défauts des paramètres et informations système en mémoire EEPROM.

#### Parameters

- **pts_reglage** (S_PARAMETRE_REGLAGE *)

#### Returns

void

**Details:**
pts_reglage        pts_Decalage_Module_Sedimentation

### `InitParamInfoSystemeEEPROM`

- Type: **function**

**Summary:** cette fonction permet d'initialiser les paramètres et informations système en mémoire EEPROM

#### Parameters

- **** (void)

#### Returns

OS_U8

### `AttenteMinimum500ns`

- Type: **function**

**Summary:** Cette fonction permet d'attente minimum 500ns qui correspond à la durée minimum de désactivation du CS/ pour l'EEPROM 25LC640.

#### Parameters

- **** (void)

#### Returns

void

### `LecRegEtatEEPROM`

- Type: **function**

**Summary:** cette fonction permet de lire et retourner la valeur du registre d'état de l'EEPROM.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `EcrRegEtatEEPROM`

- Type: **function**

**Summary:** cette fonction permet d'écrire une valeur dans le registre d'état de l'EEPROM.

#### Parameters

- **c_ValAEcrRegEtat** (OS_U8)

#### Returns

void

**Details:**
c_ValAEcrRegEtat

### `EcrComEEPROM`

- Type: **function**

**Summary:** cette fonction permet d'écrire une commande dans l'EEPROM. La liste des commandes est la suivante pour l'EEPROM 25LC640 :

#### Parameters

- **c_ValComAEcr** (OS_U8)

#### Returns

void

**Details:**
WREN (0x06) : activation de l'opération d'écriture. WRDI (0x04) : désactivation de l'opération d'écriture.     c_ValComAEcr

### `LecDonMultiPageEEPROM`

- Type: **function**

**Summary:** Cette fonction permet de lire des données multipages en EEPROM et de les stocker dans un tableau.

#### Parameters

- **n_AdrPremDonALire** (OS_U16)
- **ptc_TabStoDonLue** (OS_U8 *)
- **n_NbOctetDonALire** (OS_U16)

#### Returns

OS_U8

**Details:**
n_AdrPremDonALire        ptc_TabStoDonLue        n_NbOctetDonALire

### `EcrDonMultiPageEEPROM`

- Type: **function**

**Summary:** cette fonction permet d'écrire des données multipages en EEPROM, à partir de données situées dans un tableau.

#### Parameters

- **n_AdrPremDonAEcr** (OS_U16)
- **ptc_TabDonAEcr** (OS_U8 *)
- **n_NbOctetDonAEcr** (OS_U16)

#### Returns

OS_U8

**Details:**
n_AdrPremDonAEcr        ptc_TabDonAEcr        n_NbOctetDonAEcr

