# GestSequencePeriodique.h

📄 Back to [Index](../index.md)

---

### `TAILLEPILETACHEGESTIONSEQUENCEPERIODIQUE`

- Type: **define**

### `EVT_TACHE_AGITATION_POUBELLE_SOLIDE`

- Type: **define**

### `DELAISUSPENSIONTACHEGESTIONSEQUENCEPERIODIQUE`

- Type: **define**

### `NBMESSMAXMBMESSAGEDUREEALLUMAGEBUZZER`

- Type: **define**

### `INITCOMPTEURAGITATIONPOUBELLESOLIDE`

- Type: **define**

### `INITCOMPTEURLECTURETEMPERATURES`

- Type: **define**

### `INITCOMPTEURALLUMAGELEDSICOMABSENTE`

- Type: **define**

### `INITCOMPTEUR_AUTRE_REMPLISSAGE_RESERVE_INTERNE`

- Type: **define**

### `INITCOMPTEUR_PREMIER_REMPLISSAGE_RESERVE_INTERNE`

- Type: **define**

### `INITCOMPTEURPROGRAMMATIONCONSIGNETEMPERATUREINCUBATION`

- Type: **define**

### `INIT_CPT_PROG_CONSIGNE_REFRIG_MARKII`

- Type: **define**

### `INIT_CPT_PROG_CONSIGNE_RECHAUF_LIGNE_MARKII`

- Type: **define**

### `INIT_CPT_CALCUL_CRENEAUX_AMORCAGE_MARKII`

- Type: **define**

### `TEMPS_ACTIVATION_POMPE_RECIRCULATION`

- Type: **define**

### `TEMPS_INTERPOMPAGE_POMPE_RECIRCULATION`

- Type: **define**

### `NB_MESSAGE_MB_COMMANDE_POMPE`

- Type: **define**

### `NB_MESSAGE_MB_COMMANDE_POUBELLE_SOLIDE`

- Type: **define**

### `INITCOMPTEURPREPARATIONCHARGEMENTCUVETTE`

- Type: **define**

### `INITCPTGESTIONEXTINCTIONPRECHAUFFAGETYPE1`

- Type: **define**

### `INITCPTGESTIONEXTINCTIONPRECHAUFFAGETYPE2`

- Type: **define**

### `INITCOMPTEURCALCULNOMBREELEMENTSSTOCKES`

- Type: **define**

### `INIT_COMPTEUR_MAJ_FLAG`

- Type: **define**

### `COMPTEUR_MAJ_FLAG_VALEUR_SEUIL_ATTENTE_APRES_REDEMARRAGE_AGIT_TR`

- Type: **define**

### `TIMEOUTTIROIRECH`

- Type: **define**

### `TIMEOUTTIROIRREAC`

- Type: **define**

### `INITCPTACQCONSOMMABLESOUSCAPOTETTAMPONIMMUNO`

- Type: **define**

### `DECOMPTE_DEBUT_VENTILATION_COURONNE`

- Type: **define**

### `TEMPERATURE_MINI_INCUBATION`

- Type: **define**

### `TEMPERATURE_MAXI_INCUBATION`

- Type: **define**

### `TEMPERATURE_TRAVAIL_MAXI_REFRIG`

- Type: **define**

### `TEMPERATURE_TRAVAIL_MINI_REFRIG`

- Type: **define**

### `DECOMPTE_ALLUMAGE_LAMPE_AVANT_UTILISATION`

- Type: **define**

### `DECOMPTE_TEMPS_CHAUFFE_LAMPE_LED`

- Type: **define**

### `DECOMPTE_ALLUMAGE_PM_AVANT_UTILISATION`

- Type: **define**

### `INITCPTACQPOSITIONSPECIALEOUVIHM`

- Type: **define**

### `INITCPTMAJCHARGEMENTCONTINU`

- Type: **define**

### `INITCPTENGESTRIMENTANCILLAIRES`

- Type: **define**

### `FREQUENCEAGITATIONPOUBELLEBASSE`

- Type: **define**

### `FREQUENCEAGITATIONPOUBELLEHAUTE`

- Type: **define**

### `LIMITEAGITATIONPOUBELLE`

- Type: **define**

### `NBMESSAGECOMMANDEPOMPEDECONTAMINANTSPEC`

- Type: **define**

### `DUREEALLUMAGEPOMPEDECONTAMINANTSPEC`

- Type: **define**

### `DUREEALLUMAGEPOMPEDECONTAMINANTSPECSEQUENCEPERIODIQUE`

- Type: **define**

### `REMISEANIVEAUDECONTAMINANTSPEC`

- Type: **define**

### `NOMBREITERATIONDETECTIONDECONTAMINANTSPECIFIQUE`

- Type: **define**

### `SECTIONPUITSDECONTAMINANTSPECIFIQUE`

- Type: **define**

### `NBBOUCLEALLUMAGEBUZZERPREPARATIONBRAS`

- Type: **define**

### `NBBOUCLEEXTINCTIONBUZZERPREPARATIONBRAS`

- Type: **define**

### `NBBOUCLEALLUMAGELEDVERTPREPARATIONBRAS`

- Type: **define**

### `NBBOUCLEALLUMAGELEDROUGEPREPARATIONBRAS`

- Type: **define**

### `SEUIL_VOLUME_DECLENCHANT_REMPLISSAGE_RESERV_INTERM`

- Type: **define**

### `SEUILDETECTIONPROBLEMEDETECTEURRESERVEINTERNE`

- Type: **define**

### `VALEUR_INIT_VOLUME_DECLENCHANT_REMPLISSAGE_RESERV_INTERM`

- Type: **define**

### `VALEUR_FINALE_COMPTE_A_REBOURS_REMPLISSAGE`

- Type: **define**

### `VALEUR_DEPART_COMPTE_A_REBOURS_REMPLISSAGE`

- Type: **define**

### `EcartMaxDeclenchementRuptureConnexionIhmAutomate`

- Type: **define**

### `INIT_DECOMPTEUR_POMPE_A_VIDE_MST`

- Type: **define**

### `INIT_DECOMPTEUR_POMPE_A_VIDE_ARRET`

- Type: **define**

### `INIT_DECOMPTEUR_POMPE_A_VIDE_MARCHE`

- Type: **define**

### `INIT_DECOMPTEUR_GEST_DEFAUT_VIDE_DEGAZAGE`

- Type: **define**

### `INIT_DECOMPTEUR_GEST_PB_EXTINC_LCB_FACADE`

- Type: **define**

### `INIT_CPT_PROG_MONITORING_TENSION`

- Type: **define**

### `INIT_CPT_SYNC_TRACEUR_CAN`

- Type: **define**

### `TAILLEPILETACHE_ENREG_INFOS_ESSAIS_CEM`

- Type: **define**

### `NBMESSMAXMBMESSAGE_ENREG_INFOS_ESSAIS_CEM`

- Type: **define**

### `TAILLE_TAB_ENREG_INFOS_ESSAIS_CEM`

- Type: **define**

### `e_TypePrechauffageAiguilleBras`

- Type: **enum**


#### Returns



### `e_CouleurLEDTiroir`

- Type: **enum**


#### Returns



### `e_SequenceGestionPompeAVideDegazeur`

- Type: **enum**


#### Returns



### `nG_TabPileTachePeriodiqueGestionSequencePeriodique`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16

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

### `sG_Sema_Indic_Pompe_Aspiration_Desorb_Allume`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Sema_Agitation_Poubelle_Solide`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_Indic_Agitation_Poubelle_Solide_allumee`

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

