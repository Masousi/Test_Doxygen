# GestPosteInjection.c

📄 Back to [Index](../index.md)

---

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_STACKPTR int nG_TabPileTacheGestionPosteInjection[TAILLEPILETACHEGESTIONPOSTEINJECTION]

### `sG_TacheGestionPosteInjection`

- Type: **variable**


#### Returns

OS_TASK

### `sG_ContextePosteInjection`

- Type: **variable**


#### Returns

S_CONTEXTEPOSTEINJECTION

### `sG_InformationPosteInjection`

- Type: **variable**


#### Returns

S_INFORMATIONPOSTEINJECTION

### `sG_ActionPosteInjection`

- Type: **variable**


#### Returns

S_ACTIONPOSTEINJECTION

### `sG_SemaRAccesStrContextePosteInjection`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrInformationPosteInjection`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrActionPosteInjection`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_IndicateurGestionPosteInjection`

- Type: **variable**


#### Returns

S_INDICATEURGESTIONLAVEURIMMUNO

### `sG_TamponIndicateurGestionPosteInjection`

- Type: **variable**


#### Returns

S_TAMPONINDICATEURGESTIONLAVEURIMMUNO

### `sG_SemaRAccesStrIndicateurGestionPosteInjection`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrTamponIndicateurGestionPosteInjection`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_Commande_Injection_Substrat`

- Type: **variable**


#### Returns

OS_U8

### `cG_Commande_AirGap_Substrat`

- Type: **variable**


#### Returns

OS_U8

### `CreatSemaRGestPosteInjection`

- Type: **function**

**Summary:** cette fonction permet de créer les sémaphores ressources pour le poste injection

#### Parameters

- **** (void)

#### Returns

void

### `InitStrContextePosteInjection`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de contexte


#### Returns

void

### `InitStrInformationPosteInjection`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure d'information


#### Returns

void

### `InitStrIndicateurGestionPosteInjection`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure indicateurs de gestion


#### Returns

void

### `InitPartieSpecifiquePosteInjectionStrActionPosteInjection`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure préparation action


#### Returns

void

### `InitGeneralePosteInjection`

- Type: **function**

**Summary:** cette fonction permet d'effectuer l'initialisation générale

#### Parameters

- **** (void)

#### Returns

void

### `LectureMotifCodeurPosteInjection`

- Type: **function**

**Summary:** cette fonction permet de lire le motif codeur


#### Returns

enum e_ZoneRemarquableLaveurImmuno

### `VerifLancePossibleActionPosteInjection`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer une action

#### Parameters

- **c_IndicVerifEtatFonctionnementPosteInjection** (OS_U8)
- **c_IndicVerifDefautFluidique** (OS_U8)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnementPosteInjection        c_IndicVerifDefautFluidique

### `VerifLancePossibleMouvAxeRadialPosteInjection`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur l'axe radial

#### Parameters

- **c_IndicVerifEtatFonctionnementPlateauReactionnel** (OS_U8)
- **c_IndicVerifEtatFonctionnementPosteInjection** (OS_U8)
- **c_IndicVerifBOOrigineVerticalPosteInjection** (OS_U8)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnementPlateauReactionnel        c_IndicVerifEtatFonctionnementPosteInjection        c_IndicVerifBOOrigineVerticalPosteInjection

### `VerifLancePossibleMouvAxeVerticalPosteInjection`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur un axe vertical

#### Parameters

- **c_IndicVerifEtatFonctionnementPosteInjection** (OS_U8)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnementPosteInjection

### `MouvementRechercheOrigineAxePosteInjection`

- Type: **function**

**Summary:** cette fonction permet de gérer un mouvement recherche d'origine sur un axe

#### Parameters

- **e_NumAxePosteInjection** (enum e_NumAxeCommandeFPGA)
- **c_Mode** (OS_U8)
- **n_Amplitude** (OS_U16)
- **n_TimeOutMouv** (OS_U16)
- **n_AmplitudeDegagement** (OS_U16)
- **n_TimeOutDegagement** (OS_U16)

#### Returns

void

**Details:**
e_NumAxePosteInjection        c_Mode        n_Amplitude        n_TimeOutMouv        n_AmplitudeDegagement        n_TimeOutDegagement

### `MouvementStandardAxePosteInjection`

- Type: **function**

**Summary:** cette fonction permet de gérer un mouvement standard sur un axe

#### Parameters

- **e_NumAxePosteInjection** (enum e_NumAxeCommandeFPGA)
- **c_Mode** (OS_U8)
- **n_Amplitude** (OS_U16)
- **n_TimeOutMouv** (OS_U16)

#### Returns

void

**Details:**
e_NumAxePosteInjection        c_Mode        n_Amplitude        n_TimeOutMouv

### `GestionRechercheOrigineCompletePosteInjection`

- Type: **function**

**Summary:** cette fonction permet de gérer une recherche d'origine complète


#### Returns

void

### `GestionDeplacementAxeRadialPosteInjection`

- Type: **function**

**Summary:** cette fonction permet de gérer les déplacements sur l'axe radial

#### Parameters

- **e_SequenceAExecuter** (enum e_NumeroOperationSpecialePosteInjection)
- **c_IndicVerifEtatFonctionnementPlateauReactionnel** (OS_U8)
- **c_IndicVerifEtatFonctionnementPosteInjection** (OS_U8)
- **c_IndicVerifBOOrigineVerticalPosteInjection** (OS_U8)

#### Returns

OS_U8

**Details:**
e_SequenceAExecuter        c_IndicVerifEtatFonctionnementPlateauReactionnel        c_IndicVerifEtatFonctionnementPosteInjection        c_IndicVerifBOOrigineVerticalPosteInjection

### `GestionDeplacementAxeVerticalPosteInjection`

- Type: **function**

**Summary:** cette fonction permet de gérer les déplacements sur un axe vertical

#### Parameters

- **e_SequenceAExecuter** (enum e_NumeroOperationSpecialePosteInjection)
- **c_IndicVerifEtatFonctionnementPosteInjection** (OS_U8)

#### Returns

OS_U8

**Details:**
e_SequenceAExecuter        c_IndicVerifEtatFonctionnementPosteInjection

### `LireEtatActivationStrContextePosteInjection`

- Type: **function**

**Summary:** cette fonction permet de lire l'état d'activation dans la structure de contexte


#### Returns

OS_U8

### `LireEtatFonctionnementStrContextePosteInjection`

- Type: **function**

**Summary:** cette fonction permet de lire l'état de fonctionnement dans la structure de contexte


#### Returns

enum e_EtatFctModule

### `LireEtatSequenceStrContextePosteInjection`

- Type: **function**

**Summary:** cette fonction permet de lire l'état de séquence dans la structure de contexte


#### Returns

enum e_EtatSeqPosteInjection

### `LireMotifDefautStrContextePosteInjection`

- Type: **function**

**Summary:** cette fonction permet de lire le motif de défaut dans la structure de contexte


#### Returns

enum e_DefautPosteInjection

### `LireEtatAmorcageNecessairePosteInjection`

- Type: **function**

**Summary:** cette fonction permet de lire si un amorçage est nécessaire


#### Returns

OS_U8

### `AttendreFinSequencePosteInjection`

- Type: **function**

**Summary:** cette fonction permet d'attendre la fin d'une séquence


#### Returns

void

### `OperationSpecialePosteInjection`

- Type: **function**

**Summary:** cette fonction permet de lancer une opération spéciale

#### Parameters

- **pts_ActionPosteInjection** (S_ACTIONPOSTEINJECTION *)

#### Returns

void

**Details:**
pts_ActionPosteInjection

### `TacheGestionPosteInjection`

- Type: **function**

**Summary:** tâche de gestion du module poste injection

#### Parameters

- **** (void)

#### Returns

void

### `Fonction_Tache_Poste_Injection`

- Type: **function**

**Summary:** cette fonction contient le fonctionnement principal de la tâche

#### Parameters

- **s_ActionPosteInjection** (S_ACTIONPOSTEINJECTION *)
- **c_masque_evenement** (OS_U8 *)

#### Returns

void

**Details:**
s_ActionPosteInjection        c_masque_evenement

### `Tache_Mouvement_PBC1000`

- Type: **function**

**Summary:** tâche de gestion de mouvements sur la pompe PBC1000.

#### Parameters

- **** (void)

#### Returns

void

