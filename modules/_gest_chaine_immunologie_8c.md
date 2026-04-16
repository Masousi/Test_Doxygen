# GestChaineImmunologie.c

📄 Back to [Index](../index.md)

---

### `sG_Tache_Lumino`

- Type: **variable**


#### Returns

OS_TASK

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16 szG_Pile_Tache_Lumino[TAILLE_PILE_TACHE_LUMINO]

### `sG_TacheLectureLumino`

- Type: **variable**


#### Returns

OS_TASK

### `sG_ContexteLecteurImmunologie`

- Type: **variable**


#### Returns

S_CONTEXTELECTEURIMMUNOLOGIE

### `sG_InformationLecteurImmunologie`

- Type: **variable**


#### Returns

S_INFORMATIONLECTEURIMMUNOLOGIE

### `sG_Analyse_Lumino`

- Type: **variable**


#### Returns

S_ANALYSE_LUMINO

### `sG_Retour_Lumino`

- Type: **variable**


#### Returns

S_RETOUR_LUMINO

### `sG_Sema_Action_Lumino`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Sema_Retour_Lumino`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrContexteLecteurImmunologie`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrInformationLecteurImmunologie`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_Tab_Emission_Lumino`

- Type: **variable**


#### Returns

OS_U8

### `cG_Tab_Reception_Lumino`

- Type: **variable**


#### Returns

OS_U8

### `sG_Sema_Lecture_Lumino`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Contexte_Lumino`

- Type: **variable**


#### Returns

S_GESTION_CTXT_LUMINO

### `nG_Duree_Mesure_Lumino`

- Type: **variable**


#### Returns

OS_U16

### `SECTION_SRAM1`

- Type: **variable**


#### Returns

OS_U8 sG_TableTraceCommLecteurImmuno[TAILLE_TABLE_TRACE_COMMLECTEURIMMUNO]

### `nG_IndexTableCommLecteurImmuno`

- Type: **variable**


#### Returns

OS_U16

### `lG_Tab_Mesure_Lumino`

- Type: **variable**


#### Returns

OS_U32

### `nG_Index_Ecr_Tab_Mesure_Lumino`

- Type: **variable**


#### Returns

OS_U16

### `sG_TCBTache_Module_Sedimentation`

- Type: **variable**


#### Returns

OS_TASK

### `sG_Contexte_Module_Sedimentation`

- Type: **variable**


#### Returns

S_CONTEXTE_MODULE_SEDIMENTATION

### `sG_Action_Module_Sedimentation`

- Type: **variable**


#### Returns

S_ACTION_MODULE_SEDIMENTATION

### `sG_SemaR_AccesStrContexte_Module_Sedimentation`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaR_Action_Module_Sedimentation`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_LectureBlancMacroTestLectureLuminometre`

- Type: **variable**


#### Returns

S_RETOUR_LUMINO

### `sG_LectureFinaleMacroTestLectureLuminometre`

- Type: **variable**


#### Returns

S_RETOUR_LUMINO

### `Creation_SemaR_Lumino`

- Type: **function**

**Summary:** cette fonction permet d'initialiser les sémaphores


#### Returns

void

### `InitStrContexteLecteurImmunologie`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de contexte module lecteur immunologie.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrInformationLecteurImmunologie`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure d'information module lecteur immunologie.

#### Parameters

- **** (void)

#### Returns

void

### `InitialisationLumino`

- Type: **function**

**Summary:** cette fonction initialise la tache luminomètre


#### Returns

void

### `Tache_Lumino`

- Type: **function**

**Summary:** fonction de la tache luminometre


#### Returns

void

### `OrigineAxeRadialLumino`

- Type: **function**

**Summary:** cette fonction permet d'effectuer une recherche d'origine sur l'axe radial luminometre.


#### Returns

void

### `OrigineAxeZLumino`

- Type: **function**

**Summary:** cette fonction permet d'effectuer une recherche d'origine sur l'axe vertical luminomètre.


#### Returns

void

### `Extrait_Cuve_du_Plateau`

- Type: **function**

**Summary:** extrait la cuve du plateau et la positionne sous le luminometre


#### Returns

void

### `Retour_Plateau`

- Type: **function**

**Summary:** renvoie le chariot dans le plateau


#### Returns

void

### `Ejection_Cuvette`

- Type: **function**

**Summary:** sort le chariot jusqu'au bout du lumino pour ejecter le cuvette


#### Returns

void

### `Ouverture_Chambre`

- Type: **function**

**Summary:** ouvre la chambre du luminometre

#### Parameters

- **c_decalage** (OS_U8)

#### Returns

void

**Details:**
c_decalage

### `Fermeture_Chambre`

- Type: **function**

**Summary:** ferme la chambre du luminometre

#### Parameters

- **c_decalage** (OS_U8)

#### Returns

void

**Details:**
c_decalage

### `Ordre_Direct_Lumino`

- Type: **function**

**Summary:** execute un ordre direct propre au luminometre

#### Parameters

- **s_analyse_lumino** (S_ANALYSE_LUMINO *)

#### Returns

void

**Details:**
s_analyse_lumino

### `Initialisation_Comm_Luminometre`

- Type: **function**

**Summary:** initialise la communication avec le luminometre


#### Returns

void

### `DemarrageMesureLuminescence`

- Type: **function**

**Summary:** cette fonction permet de lancer le démarrage de la mesure de luminescence.

#### Parameters

- **n_tps_integration** (OS_U16)

#### Returns

void

**Details:**
n_tps_integration

### `ArretMesureLuminescence`

- Type: **function**

**Summary:** cette fonction permet d'arreter la mesure de luminescence.

#### Parameters

- **** (void)

#### Returns

void

### `Lecture_Luminescence`

- Type: **function**

**Summary:** cette fonction permet de gérer la lecture de la mesure de luminescence.

#### Parameters

- **n_tps_integration** (OS_U16)
- **c_IndicArretMesureApresLecture** (OS_U8)
- **c_IndicVerifFonctionnementLumino** (OS_U8)

#### Returns

void

**Details:**
n_tps_integration        c_IndicArretMesureApresLecture        c_IndicVerifFonctionnementLumino

### `DistributionH2O2`

- Type: **function**

**Summary:** cette fonction permet d'effectuer la distribution d'eau oxygene.

#### Parameters

- **c_AttenteFinDistribution** (OS_U8)

#### Returns

void

**Details:**
c_AttenteFinDistribution

### `DistributionH2O2_Volume_Max`

- Type: **function**

**Summary:** cette fonction permet d'effectuer la distribution de 1 ml de trigger A


#### Returns

void

### `DistributionNaOH`

- Type: **function**

**Summary:** cette fonction permet d'effectuer la distribution de soude.

#### Parameters

- **c_AttenteFinDistribution** (OS_U8)

#### Returns

void

**Details:**
c_AttenteFinDistribution

### `DistributionNaOH_Volume_Max`

- Type: **function**

**Summary:** cette fonction permet d'effectuer la distribution de 1 ml de trigger B


#### Returns

void

### `AmorcageH2O2NaOHLumino`

- Type: **function**

**Summary:** cette fonction permet d'effectuer l'amorcage H2O2 et NaOH du luminomètre.

#### Parameters

- **s_analyse_lumino** (S_ANALYSE_LUMINO *)

#### Returns

void

**Details:**
s_analyse_lumino

### `Donne_Etat_Fonctionnement_Lumino`

- Type: **function**

**Summary:** cette fonction permet de retourner l'etat de fonctionnement du lumino

#### Parameters

- **** (void)

#### Returns

enum e_EtatFctModule

### `Donne_Etat_Sequence_Lumino`

- Type: **function**

**Summary:** cette fonction permet de retourner l'etat de séquence du lumino

#### Parameters

- **** (void)

#### Returns

enum e_EtatSeqLecteurImmuno

### `Attente_Fin_Sequence_Lumino`

- Type: **function**

**Summary:** cette fonction attend la fin d'une execution du luminometre


#### Returns

void

### `Donne_Defaut_Motorisation_Lumino`

- Type: **function**

**Summary:** cette fonction retourne tous les defauts en cours du a la motorisation (0 si pas de défaut)


#### Returns

enum e_DefautLecteurImmuno

### `LireEtatActivationStrContexteLecteurImmuno`

- Type: **function**

**Summary:** cette fonction permet de lire l'etat d'activation dans la structure de contexte du module lecteur immunologie.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `Donne_Etat_Indicateur_Amorcage_TriggerA`

- Type: **function**

**Summary:** cette fonction permet de retourner l'etat de l'indicateur d'amorcage du trigger A


#### Returns

OS_U8

### `Donne_Etat_Indicateur_Amorcage_TriggerB`

- Type: **function**

**Summary:** cette fonction permet de retourner l'etat de l'indicateur d'amorcage du trigger B


#### Returns

OS_U8

### `AjouterTraceLecteurImmunologie`

- Type: **function**

**Summary:** cette fonction permet d'ajouter une trace concernant le lecteur immunologie.

#### Parameters

- **c_IndicTypeDeTrace** (OS_U8)
- **n_TempsIntegration** (OS_U16)

#### Returns

void

**Details:**
c_IndicTypeDeTrace        n_TempsIntegration

### `AjouterTraceCommLecteurImmuno`

- Type: **function**

**Summary:** cette fonction permet d'ajouter une trace concernant la communication avec le lecteur immunologie.

#### Parameters

- **c_type_message** (OS_U8)
- **ptc_Message** (OS_U8 *)
- **c_TailleMessage** (OS_U8)
- **l_valeur** (OS_U32)

#### Returns

void

**Details:**
c_type_message        ptc_Message        c_TailleMessage        l_valeur

### `TacheLectureLumino`

- Type: **function**

**Summary:** fonction principale de la tache lecture lumino


#### Returns

void

### `CreatSemaRGest_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet de creer les semaphores ressources gestion du module sedimentation .

#### Parameters

- **** (void)

#### Returns

void

### `InitStrContexte_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de contexte module sedimentation.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrAction_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure action module sedimentation.

#### Parameters

- **** (void)

#### Returns

void

### `Initialisation_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet d'effectuer les initialisations generales du module sedimentation.

#### Parameters

- **** (void)

#### Returns

void

### `LireEtatActivation_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet de lire l'etat d'activation dans la structure de contexte du module sedimentation.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `LireEtatFonctionnement_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet de lire l'etat de fonctionnement dans la structure de contexte

#### Parameters

- **** (void)

#### Returns

enum e_EtatFctModule

### `AttendreFinSequence_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet d'attendre la fin d'une sequence sur le module sédimentation.

#### Parameters

- **** (void)

#### Returns

void

### `VerifLancePossible_MouvAxeRadial_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur l'axe radial module sédimentation.

#### Parameters

- **c_IndicVerifEtatFct_PlateauReactionnel** (OS_U8)
- **c_IndicVerifEtatFct_Module_Sedimentation** (OS_U8)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFct_PlateauReactionnel        c_IndicVerifEtatFct_Module_Sedimentation

### `MvtRechercheOrigine_AxeRadial_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet de gerer un mouvement recherche d'origine sur l'axe radial module sédimentation.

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

### `MvtStandard_AxeRadial_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet de gerer un mouvement standard sur l'axe radial module sedimentation.

#### Parameters

- **c_Mode** (OS_U8)
- **n_Amplitude** (OS_U16)
- **n_TimeOutMouv** (OS_U16)

#### Returns

void

**Details:**
c_Mode        n_Amplitude        n_TimeOutMouv

### `RechercheOrigine_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet de gerer une recherche d'origine du module sedimentation.

#### Parameters

- **** (void)

#### Returns

void

### `Deplacement_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet de gerer les deplacements sur l'axe radial module sedimentation.

#### Parameters

- **e_SequenceAExecuter** (enum e_Numero_OperationSpeciale_Module_Sedimentation)
- **c_IndicVerifEtatFct_PlateauReactionnel** (OS_U8)
- **c_IndicVerifEtatFct_Module_Sedimentation** (OS_U8)

#### Returns

OS_U8

**Details:**
e_SequenceAExecuter        c_IndicVerifEtatFct_PlateauReactionnel        c_IndicVerifEtatFct_Module_Sedimentation

### `OperationSpeciale_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet de lancer et d'exécuter une operation speciale sur le module sedimentation.

#### Parameters

- **pts_Action_Module_Sedimentation** (S_ACTION_MODULE_SEDIMENTATION *)

#### Returns

void

**Details:**
pts_Action_Module_Sedimentation

### `Tache_Gestion_Module_Sedimentation`

- Type: **function**

**Summary:** tache de gestion du module sedimentation.

#### Parameters

- **** (void)

#### Returns

void

