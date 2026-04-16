# GestSequencePeriodique.c

📄 Back to [Index](../index.md)

---

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16 nG_TabPileTachePeriodiqueGestionSequencePeriodique[TAILLEPILETACHEGESTIONSEQUENCEPERIODIQUE]

### `sG_TCBTachePeriodiqueGestionSequencePeriodique`

- Type: **variable**


#### Returns

OS_TASK

### `sG_GestMBMessageDureeAllumageBuzzer`

- Type: **variable**


#### Returns

OS_MAILBOX

### `sG_MBMessageDureeAllumageBuzzer`

- Type: **variable**


#### Returns

S_MESSAGEDUREEALLUMAGEBUZZER

### `sG_GestMBMessageDureeAllumagePompePuits`

- Type: **variable**


#### Returns

OS_MAILBOX

### `nG_Tab_Message_Pompe_Puits`

- Type: **variable**


#### Returns

OS_U16

### `cG_Indic_Pompe_Puits_Allume`

- Type: **variable**


#### Returns

OS_U8

### `cG_Indic_Pompe_Decontaminant_Allume`

- Type: **variable**


#### Returns

OS_U8

### `sG_SemaRAccesGestionExtinctionPrechauffage`

- Type: **variable**


#### Returns

OS_RSEMA

### `nG_CompteurGestionExtinctionPrechauffage`

- Type: **variable**


#### Returns

OS_U16

### `cG_IndicGestionCoupurePrechauffage`

- Type: **variable**


#### Returns

OS_U8

### `cG_NumeroTypePrechauffage`

- Type: **variable**


#### Returns

OS_U8

### `sG_GestionReservoirInterneLiquideSysteme`

- Type: **variable**


#### Returns

S_GESTIONREMPLISSAGERESERVOIRINTERNE

### `sG_SemaRAccesStrGestionReservoirInterneLiquideSysteme`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_GestMBMessageDureeAllumagePompeDecontaminantSpec`

- Type: **variable**


#### Returns

OS_MAILBOX

### `nG_TabMessageDureeAllumagePompeDecontaminantSpec`

- Type: **variable**


#### Returns

S_GESTIONPOMPEDECONTAMINANTSPEC

### `sG_GestionBuzzer`

- Type: **variable**


#### Returns

S_GESTIONBUZZER

### `sG_SemaRAccesStrGestionBuzzer`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_VerrouillageLEDTiroirReactif`

- Type: **variable**


#### Returns

S_GESTIONVERROUILLAGELED

### `sG_SemaRAccesStrVerrouillageLEDTiroirReactif`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_VerrouillageLEDTiroirEchantillon`

- Type: **variable**


#### Returns

S_GESTIONVERROUILLAGELED

### `sG_SemaRAccesStrVerrouillageLEDTiroirEchantillon`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesTableauNombreDeTestsABordChaqueRackEchantillon`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Sema_Indic_Pompe_Aspiration_Desorb_Allume`

- Type: **variable**


#### Returns

OS_RSEMA

### `nG_TableauNombreDeTestsABordChaqueRackEchantillon`

- Type: **variable**


#### Returns

OS_U16

### `cG_Activation_Sync_Traceur_CAN`

- Type: **variable**


#### Returns

OS_U8

### `CreatSemaRGestModSequencePeriodique`

- Type: **function**

**Summary:** cette fonction permet de créer les sémaphores ressources gestion des séquences périodiques.

#### Parameters

- **** (void)

#### Returns

void

### `CreatMailBoxGestionSequencePeriodique`

- Type: **function**

**Summary:** cette fonction permet de créer les Mails Boxes gestion des séquences périodiques.

#### Parameters

- **** (void)

#### Returns

void

### `InitialisationGestionSequencePeriodique`

- Type: **function**

**Summary:** cette fonction permet d'effectuer les initialisations pour la gestion des séquences périodiques.

#### Parameters

- **** (void)

#### Returns

void

### `TachePeriodiqueGestionSequencePeriodique`

- Type: **function**

**Summary:** tâche périodique gestion des séquences périodiques.

#### Parameters

- **** (void)

#### Returns

void

