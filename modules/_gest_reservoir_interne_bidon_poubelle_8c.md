# GestReservoirInterneBidonPoubelle.c

📄 Back to [Index](../index.md)

---

### `sG_ContexteMiseAuDechet`

- Type: **variable**


#### Returns

S_CONTEXTEMISEAUDECHET

### `sG_InformationMiseAuDechet`

- Type: **variable**


#### Returns

S_INFORMATIONMISEAUDECHET

### `sG_ActionMiseAuDechet`

- Type: **variable**


#### Returns

S_ACTIONMISEAUDECHET

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_STACKPTR int nG_TabPileTacheMiseAuDechet[TAIPILETACHEGESMISEAUDECHET]

### `sG_TCBTacheMiseAuDechet`

- Type: **variable**


#### Returns

OS_TASK

### `sG_SemaRAccesStrContexteMiseAuDechet`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrInformationMiseAuDechet`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRActionMiseAuDechet`

- Type: **variable**


#### Returns

OS_RSEMA

### `CreatSemaRGestModMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet de créer les sémaphores ressources gestion du module mise au déchet.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrContexteMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de contexte module mise au déchet.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrInformationMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure d'information module mise au déchet.

#### Parameters

- **** (void)

#### Returns

void

### `InitialisationMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet d'effectuer les initialisations générales du module mise au déchet.

#### Parameters

- **** (void)

#### Returns

void

### `LireEtatActivationStrContexteMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet de lire l'état d'activation dans la structure de contexte du module mise au déchet.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `LireEtatFonctionnementStrContexteMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet de lire l'état de fonctionnement dans la structure de contexte du module mise au déchet.

#### Parameters

- **** (void)

#### Returns

enum e_EtatFctModule

### `LireEtatSequenceStrContexteMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet de lire l'état de séquence dans la structure de contexte du module mise au déchet.

#### Parameters

- **** (void)

#### Returns

enum e_EtatSeqMiseAuDechet

### `AttendreFinSequenceMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet d'attendre la fin d'une séquence sur le module mise au déchet.

#### Parameters

- **** (void)

#### Returns

void

### `VerifLancePossibleMouvAxeRadialMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur l'axe radial mise au déchet.

#### Parameters

- **c_IndicVerifEtatFonctionnementPlateauReactionnel** (OS_U8)
- **c_IndicVerifEtatFonctionnementMiseAuDechet** (OS_U8)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnementPlateauReactionnel        c_IndicVerifEtatFonctionnementMiseAuDechet

### `MouvementRechercheOrigineAxeRadialMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet de gérer un mouvement recherche d'origine sur l'axe radial mise au déchet.

#### Parameters

- **c_Mode** (OS_U8)
- **n_Amplitude** (OS_U16)
- **n_TimeOutMouv** (OS_U16)
- **n_AmplitudeDegagement** (OS_U16)
- **n_TimeOutDegagement** (OS_U16)

#### Returns

void

**Details:**
c_Mode        n_Amplitude        n_TimeOutMouv        n_AmplitudeDegagement        n_TimeOutDegagement

### `MouvementStandardAxeRadialMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet de gérer un mouvement standard sur l'axe radial mise au déchet.

#### Parameters

- **c_Mode** (OS_U8)
- **n_Amplitude** (OS_U16)
- **n_TimeOutMouv** (OS_U16)

#### Returns

void

**Details:**
c_Mode        n_Amplitude        n_TimeOutMouv

### `GestionRechercheOrigineMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet de gérer une recherche d'origine du module mise au déchet.

#### Parameters

- **** (void)

#### Returns

void

### `GestionDeplacementAxeRadialMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet de gérer les déplacements sur l'axe radial mise au déchet.

#### Parameters

- **e_SequenceAExecuter** (enum e_NumeroOperationSpecialeMiseAuDechet)
- **c_IndicVerifEtatFonctionnementPlateauReactionnel** (OS_U8)
- **c_IndicVerifEtatFonctionnementMiseAuDechet** (OS_U8)

#### Returns

OS_U8

**Details:**
e_SequenceAExecuter        c_IndicVerifEtatFonctionnementPlateauReactionnel        c_IndicVerifEtatFonctionnementMiseAuDechet

### `OperationSpecialeMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet de lancer et d'exécuter une opération spéciale sur le module mise au déchet.

#### Parameters

- **pts_ActionMiseAuDechet** (S_ACTIONMISEAUDECHET *)

#### Returns

void

**Details:**
pts_ActionMiseAuDechet

### `TacheGestionMiseAuDechet`

- Type: **function**

**Summary:** tâche de gestion du module mise au déchet.

#### Parameters

- **** (void)

#### Returns

void

