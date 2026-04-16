# GestChargeur.c

📄 Back to [Index](../index.md)

---

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_STACKPTR int nG_TabPileTacheChargeur[TAIPILETACHEGESCHARGEUR]

### `sG_Tache_Chargeur`

- Type: **variable**


#### Returns

OS_TASK

### `sG_ContexteChargeur`

- Type: **variable**


#### Returns

S_CONTEXTECHARGEUR

### `sG_InformationChargeur`

- Type: **variable**


#### Returns

S_INFORMATIONCHARGEUR

### `sG_SemaRAccesStrContexteChargeur`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrInformationChargeur`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_ActionChargeur`

- Type: **variable**


#### Returns

S_ACTIONCHARGEUR

### `sG_SemaRAccesStrActionChargeur`

- Type: **variable**


#### Returns

OS_RSEMA

### `nG_Nb_Cuvettes_Poubelle_Solide_Remplie`

- Type: **variable**


#### Returns

OS_U16

### `CreatSemaRGestModChargeur`

- Type: **function**

**Summary:** Cette fonction permet de créer les sémaphores ressources gestion chargeur.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrContexteChargeur`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser la structure de contexte module chargeur.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrInformationChargeur`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser la structure d'information module chargeur.

#### Parameters

- **** (void)

#### Returns

void

### `InitialisationChargeur`

- Type: **function**

**Summary:** Cette fonction permet d'effectuer les initialisations générales du chargeur.

#### Parameters

- **** (void)

#### Returns

void

### `VerifLancePossibleMouvAxeReposePlaque`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur l'axe repose plaque.

#### Parameters

- **c_IndicVerifEtatFonctionnement** (OS_U8)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnement

### `VerifLancePossibleMouvAxeTranslationPlaque`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur l'axe translation plaque.

#### Parameters

- **c_IndicVerifEtatFonctionnement** (OS_U8)
- **c_IndicVerifBOOrigineAscenseur** (OS_U8)
- **c_IndicVerifBOOrigineGuillotine** (OS_U8)
- **c_IndicVerifBOOriginePousseLigne** (OS_U8)
- **e_TypeDefautMemorise** (enum e_TypeDefautMemoriseChargeur)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnement        c_IndicVerifBOOrigineAscenseur        c_IndicVerifBOOrigineGuillotine        c_IndicVerifBOOriginePousseLigne        e_TypeDefautMemorise

### `VerifLancePossibleMouvAxeRuptureBarrette`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur l'axe rupture barrette.

#### Parameters

- **c_IndicVerifEtatFonctionnement** (OS_U8)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnement

### `VerifLancePossibleMouvAxeTranslationBarrette`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur l'axe translation barrette.

#### Parameters

- **c_IndicVerifEtatFonctionnement** (OS_U8)
- **c_IndicVerifBOFinCourseSepareCuvette** (OS_U8)
- **c_IndicVerifBOPositionBasseGuillotine** (OS_U8)
- **e_TypeDefautMemorise** (enum e_TypeDefautMemoriseChargeur)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnement        c_IndicVerifBOFinCourseSepareCuvette        c_IndicVerifBOPositionBasseGuillotine        e_TypeDefautMemorise

### `VerifLancePossibleMouvAxeRuptureCuvette`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur l'axe rupture cuvette.

#### Parameters

- **c_IndicVerifEtatFonctionnement** (OS_U8)
- **c_IndicVerifBOOrigineAscenseur** (OS_U8)
- **e_TypeDefautMemorise** (enum e_TypeDefautMemoriseChargeur)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnement        c_IndicVerifBOOrigineAscenseur        e_TypeDefautMemorise

### `VerifLancePossibleMouvAxeTranslationCuvette`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur l'axe translation cuvette.

#### Parameters

- **c_IndicVerifEtatFonctionnementPlateauReactionnel** (OS_U8)
- **c_IndicVerifEtatFonctionnementChargeur** (OS_U8)
- **c_IndicVerifBOOrigineSepareCuvette** (OS_U8)
- **e_TypeDefautMemorise** (enum e_TypeDefautMemoriseChargeur)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnementPlateauReactionnel        c_IndicVerifEtatFonctionnementChargeur        c_IndicVerifBOOrigineSepareCuvette        e_TypeDefautMemorise

### `MouvementRechercheOrigineAxeChargeur`

- Type: **function**

**Summary:** cette fonction permet de gérer un mouvement recherche d'origine sur un axe du chargeur en fonction des paramètres transmis.

#### Parameters

- **e_NumAxeChargeurCuvette** (enum e_NumAxeCommandeFPGA)
- **c_Mode** (OS_U8)
- **n_Amplitude** (OS_U16)
- **n_TimeOutMouv** (OS_U16)
- **n_AmplitudeDegagement** (OS_U16)
- **n_TimeOutDegagement** (OS_U16)
- **c_DistanceSuppNbPasOrigineAxeChargeur** (OS_U8)

#### Returns

void

**Details:**
e_NumAxeChargeurCuvette        c_Mode        n_Amplitude        n_TimeOutMouv        n_AmplitudeDegagement        n_TimeOutDegagement        c_DistanceSuppNbPasOrigineAxeChargeur

### `MouvementStandardAxeChargeur`

- Type: **function**

**Summary:** cette fonction permet de gérer un mouvement standard sur un axe du chargeur en fonction des paramètres transmis.

#### Parameters

- **e_NumAxeChargeurCuvette** (enum e_NumAxeCommandeFPGA)
- **c_Mode** (OS_U8)
- **n_Amplitude** (OS_U16)
- **n_TimeOutMouv** (OS_U16)
- **c_DistanceSuppNbPasOrigineAxeChargeur** (OS_U8)

#### Returns

void

**Details:**
e_NumAxeChargeurCuvette        c_Mode        n_Amplitude        n_TimeOutMouv        c_DistanceSuppNbPasOrigineAxeChargeur

### `GestionRechercheOrigineCompleteChargeur`

- Type: **function**

**Summary:** Cette fonction permet de gérer une recherche d'origine complète du module chargeur.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Effacement de tous les défauts chargeur Gestion coupure de courant Pousse cuvette Mouvement recherche origine pousse cuvette Mouvement pousse cuvette à plateau : déplacement origine à fin de course   Pousse barette Mouvement pousse barrette : origine à rupture : amplitude origine à rupture 1 cuvette; Mouvement pousse barrette : rupture à origine : amplitude degagement (pas recherche origine);   Détermination compteurs   Séquences recherche d'origine sur l'ensemble des axes du chargeur Mouvement recherche Origine pousse cuvette Mouvement recherche Origine rupture barette Mouvement recherche Origine rupture cuvette Mouvement recherche Origine rupture cuvette et déplacements axes préalables Mouvement rupture cuvette en fin de course Mouvement axe pousse barette de origine à rupture Mouvement axe pousse barette dégagement Mouvement recherche origine rupture cuvette   Mouvement recherche Origine pousse cuvette sur plateau Mouvement recherche Origine translation verticale plaque Anti-rotation barette Mouvement axe rupture barette: descente position pré-rupture Mouvement axe rupture barette: descente position rupture   Mouvement recherche origine pousse plaque Mouvement recherche origine pousse barette

### `GestionDeplacementAxeReposePlaque`

- Type: **function**

**Summary:** cette fonction permet de gérer les déplacements sur l'axe repose plaque.

#### Parameters

- **e_SequenceAExecuter** (enum e_NumeroOperationSpecialeChargeur)
- **c_IndicVerifEtatFonctionnement** (OS_U8)
- **e_TypeDefautMemorise** (enum e_TypeDefautMemoriseChargeur)

#### Returns

OS_U8

**Details:**
e_SequenceAExecuter        c_IndicVerifEtatFonctionnement        e_TypeDefautMemorise

### `GestionDeplacementAxeTranslationPlaque`

- Type: **function**

**Summary:** cette fonction permet de gérer les déplacements sur l'axe translation plaque.

#### Parameters

- **e_SequenceAExecuter** (enum e_NumeroOperationSpecialeChargeur)
- **c_IndicVerifEtatFonctionnement** (OS_U8)
- **c_IndicVerifBOOrigineAscenseur** (OS_U8)
- **c_IndicVerifBOOrigineGuillotine** (OS_U8)
- **c_IndicVerifBOOriginePousseLigne** (OS_U8)
- **e_TypeDefautMemorise** (enum e_TypeDefautMemoriseChargeur)
- **c_IndicModeRechercheSwitch** (OS_U8)

#### Returns

OS_U8

**Details:**
e_SequenceAExecuter        c_IndicVerifEtatFonctionnement        c_IndicVerifBOOrigineAscenseur        c_IndicVerifBOOrigineGuillotine        c_IndicVerifBOOriginePousseLigne        e_TypeDefautMemorise

### `GestionDeplacementAxeRuptureBarrette`

- Type: **function**

**Summary:** cette fonction permet de gérer les déplacements sur l'axe rupture barrette.

#### Parameters

- **e_SequenceAExecuter** (enum e_NumeroOperationSpecialeChargeur)
- **c_IndicVerifEtatFonctionnement** (OS_U8)
- **e_TypeDefautMemorise** (enum e_TypeDefautMemoriseChargeur)

#### Returns

OS_U8

**Details:**
e_SequenceAExecuter        c_IndicVerifEtatFonctionnement        e_TypeDefautMemorise

### `GestionDeplacementAxeTranslationBarrette`

- Type: **function**

**Summary:** cette fonction permet de gérer les déplacements sur l'axe translation barrette.

#### Parameters

- **e_SequenceAExecuter** (enum e_NumeroOperationSpecialeChargeur)
- **c_IndicVerifEtatFonctionnement** (OS_U8)
- **c_IndicVerifBOFinCourseSepareCuvette** (OS_U8)
- **c_IndicVerifBOPositionBasseGuillotine** (OS_U8)
- **e_TypeDefautMemorise** (enum e_TypeDefautMemoriseChargeur)

#### Returns

OS_U8

**Details:**
e_SequenceAExecuter        c_IndicVerifEtatFonctionnement        c_IndicVerifBOFinCourseSepareCuvette        c_IndicVerifBOPositionBasseGuillotine        e_TypeDefautMemorise

### `GestionDeplacementAxeRuptureCuvette`

- Type: **function**

**Summary:** cette fonction permet de gérer les déplacements sur l'axe rupture cuvette.

#### Parameters

- **e_SequenceAExecuter** (enum e_NumeroOperationSpecialeChargeur)
- **c_IndicVerifEtatFonctionnement** (OS_U8)
- **c_IndicVerifBOOrigineAscenseur** (OS_U8)
- **e_TypeDefautMemorise** (enum e_TypeDefautMemoriseChargeur)

#### Returns

OS_U8

**Details:**
e_SequenceAExecuter        c_IndicVerifEtatFonctionnement        c_IndicVerifBOOrigineAscenseur        e_TypeDefautMemorise

### `GestionDeplacementAxeTranslationCuvette`

- Type: **function**

**Summary:** cette fonction permet de gérer les déplacements sur l'axe translation cuvette.

#### Parameters

- **e_SequenceAExecuter** (enum e_NumeroOperationSpecialeChargeur)
- **c_IndicVerifEtatFonctionnementPlateauReactionnel** (OS_U8)
- **c_IndicVerifEtatFonctionnementChargeur** (OS_U8)
- **c_IndicVerifBOOrigineSepareCuvette** (OS_U8)
- **e_TypeDefautMemorise** (enum e_TypeDefautMemoriseChargeur)
- **c_IndicGestionReessaiLocal** (OS_U8)
- **c_NbReessai** (OS_U8)

#### Returns

OS_U8

**Details:**
e_SequenceAExecuter        c_IndicVerifEtatFonctionnementPlateauReactionnel        c_IndicVerifEtatFonctionnementChargeur        c_IndicVerifBOOrigineSepareCuvette        e_TypeDefautMemorise        c_IndicGestionReessaiLocal        c_NbReessai

### `OperationSpecialeChargeur`

- Type: **function**

**Summary:** cette fonction permet de lancer et d'exécuter une opération spéciale sur le module chargeur.

#### Parameters

- **pts_ActionChargeur** (S_ACTIONCHARGEUR *)

#### Returns

void

**Details:**
pts_ActionChargeur

### `TacheGestionChargeur`

- Type: **function**

**Summary:** Tâche de gestion du chargeur.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Reception d'un EVENT action chargeur, l'action est déterminée par la lecture de la structure action chargeur. Operation spéciale : Opérations spéciales externes déclenchables par ordre direct Séquence chargeur : Soit préparation chargement 1 cuvette, soit chargement de 1 cuvette. 2 mode de fonctionnement Avec cuvettes ou test à vide sans cuvette.  Essai mouvement pour la séquence chargeur "Préparation chargement 1 cuvette" dans l'ordre : Etape 1) Séparation d'une cuvette, si cuvette non présente dans le séparateur cuvette -> 2), sinon F) Etape 2) Séparation d'une barette, si au moins une cuvette dans la barette on execute, -> 3) Etape 3) Translation barette, tant qu'il y au moins une cuvette dans la barette et pas de cuvette dans le sépare cuvette on exécute ->4) Etape 4) Translation plaque, tant qu'il y au moins une barette dans la plaque et pas de barette prête à être séparée, on exécute ->5) Etape 5) Séparation plaque, si cube non vide -> 1), sinon F) Etape Finale)   Ci-dessous diagramme de la tache (avec cuvette seulement et sans gestion défauts pour simplification)

### `Attente_Fin_Preparation_Cuve`

- Type: **function**

**Summary:** cette fonction attend tant que le chargement d'une cuvette n'est pas possible ou tant que le chargeur n'est pas en défaut.


#### Returns

void

### `Donne_Etat_Fonctionnement_Chargeur`

- Type: **function**

**Summary:** cette fonction permet de retourner l'état de fonctionnement du chargeur

#### Parameters

- **** (void)

#### Returns

enum e_EtatFctModule

### `LireEtatSequenceStrContexteChargeur`

- Type: **function**

**Summary:** cette fonction permet de lire l'état de séquence dans la structure de contexte du module chargeur.

#### Parameters

- **** (void)

#### Returns

enum e_EtatSeqChargeur

### `AttendreFinSequenceChargeur`

- Type: **function**

**Summary:** cette fonction permet d'attendre la fin d'une séquence sur le module chargeur.

#### Parameters

- **** (void)

#### Returns

void

### `RetourIndicChargPossibleCuvette`

- Type: **function**

**Summary:** cette fonction permet de retourner un indicateur informant de la possibilité de charger une cuvette sur le plateau réactionnel.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `EcrireDefautChargeur`

- Type: **function**

**Summary:** cette fonction permet d'écrire les informations dans la structure de contexte chargeur suite à un défaut.

#### Parameters

- **e_TypeDefautMemorise** (enum e_TypeDefautMemoriseChargeur)
- **e_MotifDefautMouvement** (enum e_DefautChargeur)

#### Returns

void

**Details:**
e_TypeDefautMemorise        e_MotifDefautMouvement

### `Recopie_Gestion_Cube_Cuvettes`

- Type: **function**

**Summary:** cette fonction permet de vérifier la possibilité de recopie et recopier si possible l'emplacement prochain cube de cuvettes dans l'emplacement cube de cuvettes en cours d'utilisation et effacer l'emplacement prochain cube de cuvettes.

#### Parameters

- **** (void)

#### Returns

void

