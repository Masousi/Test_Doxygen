# GestionPlateau.c

📄 Back to [Index](../index.md)

---

### `sG_Analyse_Plateau`

- Type: **variable**


#### Returns

S_ANALYSE_PLATEAU

### `sG_InformationLecteurDO`

- Type: **variable**


#### Returns

S_INFORMATIONLECTEURDO

### `sG_ContextePlateauReaction`

- Type: **variable**


#### Returns

S_CONTEXTEPLATEAUREACTION

### `sG_ContexteLecteurDO`

- Type: **variable**


#### Returns

S_CONTEXTELECTEURDO

### `sG_InformationPlateauReaction`

- Type: **variable**


#### Returns

S_INFORMATIONPLATEAUREACTION

### `sG_Tache_Plateau`

- Type: **variable**


#### Returns

OS_TASK

### `sG_Tache_Mvt_Plateau`

- Type: **variable**


#### Returns

OS_TASK

### `sG_Tache_Mvt_Barillet`

- Type: **variable**


#### Returns

OS_TASK

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16 szG_Pile_Tache_Plateau[TAILLE_PILE_TACHE_PLATEAU]

### `sG_Sema_Action_Plateau`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrContextePlateauReaction`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrContexteLecteurDO`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrInformationPlateauReaction`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrInformationLecteurDO`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesFPGALampeALed`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_Stop_Rotation_Plateau`

- Type: **variable**


#### Returns

OS_U8

### `sG_GestMBMessageSynchroActionneurPeriph`

- Type: **variable**


#### Returns

OS_MAILBOX

### `sG_MBMessageSynchroActionneurPeriph`

- Type: **variable**


#### Returns

S_MESSAGESYNCHROACTIONNEURPERIPH

### `sG_SemaRAccesPlateauRotationPeriodique`

- Type: **variable**


#### Returns

OS_RSEMA

### `nG_Facteur_Acceleration_Mouvement_Plateau_Rapide`

- Type: **variable**


#### Returns

OS_U16

### `nG_Courant_Actif_Axe_Plateau`

- Type: **variable**


#### Returns

OS_U16

### `nG_Frequence_Basse_Mouvement_Plateau_Rapide`

- Type: **variable**


#### Returns

OS_U16

### `nG_Frequence_Haute_Mouvement_Plateau_Rapide`

- Type: **variable**


#### Returns

OS_U16

### `lG_Memo_Moment_Fin_Mvt_Plateau`

- Type: **variable**


#### Returns

OS_U32

### `sG_SemaR_Acces_Memo_Moment_Fin_Mvt_Plateau`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaR_Autocontrole_Plateau`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_Autocontrole_gestion_plateau`

- Type: **variable**


#### Returns

OS_U8

### `cG_decalage_en_cours`

- Type: **variable**


#### Returns

OS_U8

### `cG_decalage_necessaire`

- Type: **variable**


#### Returns

OS_U8

### `cG_Test_BO_CT_En_Cours`

- Type: **variable**


#### Returns

OS_U8

### `nG_nbPasDecalagePlateauSpectro`

- Type: **variable**


#### Returns

OS_U8

### `Creation_SemaR_Plateau`

- Type: **function**

**Summary:** cette fonction permet de créer l'ensemble des sémaphores ressources utiles pour le plateau réactionnel, le lecteur DO.

#### Parameters

- **** (void)

#### Returns

void

### `CreatMailBoxPlateauReaction`

- Type: **function**

**Summary:** Cette fonction permet de créer les Mails Boxes plateau réactionnel.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrContextePlateauReaction`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de contexte du module plateau réactionnel.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrContexteLecteurDO`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de contexte du module lecteur DO.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrInformationPlateauReaction`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure d'information du module plateau réactionnel.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrInformationLecteurDO`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure d'information du module lecteur DO.

#### Parameters

- **** (void)

#### Returns

void

### `InitialisationPlateau`

- Type: **function**

**Summary:** cette fonction permet l'initialisation générale purement logicielle des modules plateau réactionnel, lecteur DO.

#### Parameters

- **** (void)

#### Returns

void

### `CorrLongueurOndeNumeroFiltreBarilletLecteurDO`

- Type: **function**

**Summary:** cette fonction permet de retourner la longueur d'onde correspondant à un numéro de filtre barillet filtre lecteur DO.

#### Parameters

- **e_NumeroFiltre** (enum e_GestStructCodesFiltres)

#### Returns

OS_U16

**Details:**
e_NumeroFiltre

### `CorrNumeroFiltreLongueurOnde`

- Type: **function**

**Summary:** cette fonction permet de retourner le numéro de filtre correspondant a une longueur d'onde correspondant

#### Parameters

- **n_LongueurOnde** (OS_U16)

#### Returns

enum e_GestStructCodesFiltres

**Details:**
n_LongueurOnde

### `RetourNombreDeLongueurOndeDefautLecteurDO`

- Type: **function**

**Summary:** cette fonction permet de retourner le nombre de longueurs d'ondes en défaut pour un lecteur DO.

#### Parameters

- **pts_ContexteLecteurDO** (S_CONTEXTELECTEURDO *)
- **pts_SemaRAccesStrContexteLecteurDO** (OS_RSEMA *)

#### Returns

OS_U8

**Details:**
pts_ContexteLecteurDO        pts_SemaRAccesStrContexteLecteurDO

### `VerifLancePossibleMouvPlateauReaction`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur le plateau réactionnel.

#### Parameters

- **c_IndicVerifEtatFonctionnementPlateau** (OS_U8)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnementPlateau

### `VerifLancePossibleMouvBarilletFiltre`

- Type: **function**

**Summary:** cette fonction permet de vérifier et de retourner un indicateur informant de la possibilité ou non de lancer un mouvement sur le barillet à filtres lecteur DO.

#### Parameters

- **c_IndicVerifEtatFonctionnementLecteurDO** (OS_U8)

#### Returns

OS_U8

**Details:**
c_IndicVerifEtatFonctionnementLecteurDO

### `RafraichirDOAirLecteurDO`

- Type: **function**

**Summary:** cette fonction permet de rafraîchir les valeurs ADC DO sur l'air pour tous les filtres du barillet lecteur DO.

#### Parameters

- **** (void)

#### Returns

void

### `RafraichirDOAirLecteurDO_RecepteurV2`

- Type: **function**

**Summary:** cette fonction permet de rafraîchir les valeurs ADC DO sur l'air pour toutes les LED du recepteur V2 du spectro du barillet lecteur DO.

#### Parameters

- **** (void)

#### Returns

void

### `CalculDOTrajetOptique10mm`

- Type: **function**

**Summary:** cette fonction permet de calculer la mesure de DO pour un trajet optique de 10 mm, à partir de la valeur ADC mesure DO et de la valeur ADC sur l'air.

#### Parameters

- **n_ValeurADCMesureDO** (OS_U16)
- **n_ValeurADCAir** (OS_U16)
- **n_CoeffCorrespondancePointADC1000mDO** (OS_U16)

#### Returns

OS_U16

**Details:**
n_ValeurADCMesureDO        n_ValeurADCAir        n_CoeffCorrespondancePointADC1000mDO

### `Action_Plateau`

- Type: **function**

**Summary:** tâche de gestion du module plateau réactionnel.

#### Parameters

- **** (void)

#### Returns

void

### `Action_Plateau_Rotation`

- Type: **function**

**Summary:** cette fonction permet de préparer et de lancer un mouvement de rotation sur le plateau réactionnel, en fonction du type de mouvement.

#### Parameters

- **s_analyse_plateau** (S_ANALYSE_PLATEAU *)

#### Returns

void

**Details:**
s_analyse_plateau

### `Action_Plateau_Rotation_Lire_DO_MK2`

- Type: **function**

**Summary:** cette fonction permet de préparer et de lancer un mouvement de rotation sur le plateau réactionnel MK2 avec lecture DO.

#### Parameters

- **s_analyse_plateau** (S_ANALYSE_PLATEAU *)

#### Returns

void

**Details:**
s_analyse_plateau

### `Action_Plateau_Rotation_Lire_DO_MK2_RecepteurV2`

- Type: **function**

**Summary:** cette fonction permet de préparer et de lancer un mouvement de rotation sur le plateau réactionnel MK2 avec lecture DO.

#### Parameters

- **s_analyse_plateau** (S_ANALYSE_PLATEAU *)

#### Returns

void

**Details:**
s_analyse_plateau

### `Rotation_Plateau`

- Type: **function**

**Summary:** cette fonction permet de calculer les paramètres et de déclencher la tâche de gestion de mouvements sur le plateau réactionnel pour effectuer un déplacement standard.

#### Parameters

- **n_amplitude** (OS_U16)
- **n_sens** (OS_U8)
- **n_mvt_rapide** (OS_U8)

#### Returns

void

**Details:**
n_amplitude        n_sens        n_mvt_rapide

### `Rotation_Origine_Plateau`

- Type: **function**

**Summary:** cette fonction permet de stocker les paramètres et de déclencher la tâche de gestion de mouvements sur le plateau réactionnel pour effectuer une recherche d'origine dans le sens horaire.

#### Parameters

- **** (void)

#### Returns

void

### `Mouvement_Plateau`

- Type: **function**

**Summary:** tâche de gestion de mouvements sur le plateau réactionnel.

#### Parameters

- **** (void)

#### Returns

void

### `Recherche_Rotation_Plateau_Optimale`

- Type: **function**

**Summary:** cette fonction permet de rechercher l'amplitude et le sens d'un mouvement pour un déplacement optimal du plateau réactionnel.

#### Parameters

- **c_amplitude** (OS_U8 *)
- **c_sens** (OS_U8 *)
- **c_cuve_active** (OS_U8)
- **c_cuve_destination** (OS_U8)

#### Returns

void

**Details:**
c_amplitude        c_sens        c_cuve_active        c_cuve_destination

### `Recherche_Rotation_Barillet_Optimale`

- Type: **function**

**Summary:** cette fonction permet de rechercher l'amplitude et le sens d'un mouvement pour un déplacement optimal du barillet à filtres lecteur DO.

#### Parameters

- **c_amplitude** (OS_U8 *)
- **c_sens** (OS_U8 *)
- **c_filtre_actif** (OS_U8)
- **c_filtre_destination** (OS_U8)

#### Returns

void

**Details:**
c_amplitude        c_sens        c_filtre_actif        c_filtre_destination

### `Operation_Speciale_Plateau`

- Type: **function**

**Summary:** cette fonction permet de lancer et d'exécuter une opération spéciale sur le module plateau réactionnel.

#### Parameters

- **s_analyse_plateau** (S_ANALYSE_PLATEAU *)

#### Returns

void

**Details:**
s_analyse_plateau

### `Convertit_CuveActionneurToCuveSpectro`

- Type: **function**

**Summary:** cette fonction permet de calculer le numéro de la cuvette située devant le lecteur DO correspondant au numéro de la cuvette située devant un actionneur.

#### Parameters

- **n_cuve_actionneur** (OS_U8)
- **n_decalage** (OS_U8)

#### Returns

OS_U8

**Details:**
n_cuve_actionneur        n_decalage

### `TestQualiteOptiqueCuvette`

- Type: **function**

**Summary:** cette fonction permet de tester la qualité optique de chaque cuvette sur le plateau réactionnel en effectuant 5 mesures sur chaque cuvette (1 au centre et 4 décentrées) avec le filtre longueur d'onde 340 nm, pour chaque moitié du plateau.

#### Parameters

- **pts_ActionPlateau** (S_ANALYSE_PLATEAU *)

#### Returns

void

**Details:**
pts_ActionPlateau

### `Rotation_1_Cuve`

- Type: **function**

**Summary:** cette fonction permet de lancer la rotation d'une cuvette plateau réactionnel dans le sens horaire avec attente fin de mouvement.

#### Parameters

- **** (void)

#### Returns

void

### `Rotation_n_Cuvettes`

- Type: **function**

**Summary:** cette fonction permet de lancer la rotation de n cuvettes (maximum 90) sur le plateau réactionnel dans le sens horaire avec attente fin de mouvement.

#### Parameters

- **pts_analyse_plateau** (S_ANALYSE_PLATEAU *)

#### Returns

void

**Details:**
pts_analyse_plateau

### `Rotation_n_Cuvettes_1TourPlateau_20s`

- Type: **function**

**Summary:** cette fonction permet de lancer la rotation de n cuvettes (maximum 90) sur le plateau réactionnel dans le sens horaire avec attente fin de mouvement, 1 tour plateau en 20 s.

#### Parameters

- **pts_analyse_plateau** (S_ANALYSE_PLATEAU *)

#### Returns

void

**Details:**
pts_analyse_plateau

### `Rotation_Cuve_x_Filtre_y`

- Type: **function**

**Summary:** cette fonction permet de lancer la rotation du plateau réactionnel vers un numéro de cuvette paramétrable et de lancer la rotation barillet lecteur DO vers un numéro de filtre paramétrable. Les rotations plateau et barillet sont optimales.

#### Parameters

- **c_numero_cuve** (OS_U8)
- **e_filtre** (enum e_GestStructCodesFiltres)

#### Returns

void

**Details:**
c_numero_cuve        e_filtre

### `Rotation_Cuve_x`

- Type: **function**

**Summary:** cette fonction permet de lancer la rotation du plateau réactionnel vers un numéro de cuvette paramétrable. La rotation est optimale.

#### Parameters

- **c_numero_cuve** (OS_U8)

#### Returns

void

**Details:**
c_numero_cuve

### `RotationNPasPlateau2Sens`

- Type: **function**

**Summary:** cette fonction permet de lancer la rotation du plateau réactionnel de n pas dans les 2 sens de rotation.

#### Parameters

- **n_NbPasDeplacementPlateau** (OS_U16)
- **c_IndicDeplacementPlateauSensHoraire** (OS_U8)

#### Returns

void

**Details:**
n_NbPasDeplacementPlateau        c_IndicDeplacementPlateauSensHoraire

### `Donne_Etat_Fonctionnement_Plateau`

- Type: **function**

**Summary:** cette fonction permet de retourner l'état de fonctionnement du plateau

#### Parameters

- **** (void)

#### Returns

enum e_EtatFctModule

### `LireEtatSequenceStrContextePlateauReaction`

- Type: **function**

**Summary:** cette fonction permet de lire l'état de séquence dans la structure de contexte du module plateau réactionnel.

#### Parameters

- **** (void)

#### Returns

enum e_EtatSeqPlateauReaction

### `AttendreFinSequencePlateauReaction`

- Type: **function**

**Summary:** cette fonction permet d'attendre la fin d'une séquence sur le module plateau réactionnel.

#### Parameters

- **** (void)

#### Returns

void

### `LireEtatActivationStrContexteLecteurDO`

- Type: **function**

**Summary:** cette fonction permet de lire l'état d'activation dans la structure de contexte

#### Parameters

- **** (void)

#### Returns

OS_U8

### `LireEtatFonctionnementStrContexteLecteurDO`

- Type: **function**

**Summary:** cette fonction permet de lire l'état de fonctionnement dans la structure de contexte du module lecteur DO.

#### Parameters

- **** (void)

#### Returns

enum e_EtatFctModule

### `AttendreFinSequenceLecteurDO`

- Type: **function**

**Summary:** cette fonction permet d'attendre la fin d'une séquence sur le module lecteur DO.

#### Parameters

- **** (void)

#### Returns

void

### `LectureDONCuvettePositionM`

- Type: **function**

**Summary:** cette fonction permet de lire la DO sur n cuvettes à partir de la position m.

#### Parameters

- **pts_ActionPlateau** (S_ANALYSE_PLATEAU *)

#### Returns

void

**Details:**
pts_ActionPlateau

### `LireEtatFonctionnementLongueurOndeLecteurDO`

- Type: **function**

**Summary:** cette fonction permet de lire l'état de fonctionnement pour une longueur d'onde dans la structure de contexte du module lecteur DO.

#### Parameters

- **e_CodeFiltre** (enum e_GestStructCodesFiltres)

#### Returns

enum e_EtatFctModule

**Details:**
e_CodeFiltre

### `LancementMiseAuDechetSynchoActionneur`

- Type: **function**

**Summary:** cette fonction permet de gérer le lancement de la mise au déchet d'une cuvette avec synchronisation plateau réactionnel actionneur périphérique.

#### Parameters

- **pts_analyse_plateau** (S_ANALYSE_PLATEAU *)

#### Returns

void

**Details:**
pts_analyse_plateau

### `AttenteEtGestionEvtActionPeriph`

- Type: **function**

**Summary:** cette fonction permet d'attendre et de gérer la réception ou non d'un événement action terminée sur actionneur périphérique.

#### Parameters

- **n_TimeOutActionPeriph** (OS_I16)
- **pts_MsgFinActionExecAuto** (S_EXECAUTOMSGFINOPERATION *)

#### Returns

void

**Details:**
n_TimeOutActionPeriph        pts_MsgFinActionExecAuto

### `AjouterTracePlateau`

- Type: **function**

**Summary:** cette fonction permet d'ajouter une trace concernant le plateau dans la trace actionneur

#### Parameters

- **c_IndicTypeDeTrace** (OS_U8)
- **n_Argument1** (OS_U16)
- **n_Argument2** (OS_U16)

#### Returns

void

**Details:**
c_IndicTypeDeTrace        n_Argument1        n_Argument2

### `InitialiserLampeALED`

- Type: **function**

**Summary:** cette fonction permet d'initialiser les DAC de commande de la lampe a led.


#### Returns

void

### `AllumerLED`

- Type: **function**

**Summary:** cette fonction permet d'allumer une LED

#### Parameters

- **c_NumeroDeLed** (OS_U8)

#### Returns

void

**Details:**
c_NumeroDeLed

### `EteindreLED`

- Type: **function**

**Summary:** Cette fonction permet de selectionner une LED et de l'éteindre.

#### Parameters

- **c_NumeroDeLed** (OS_U8)

#### Returns

void

**Details:**
c_NumeroDeLed

### `AllumerToutesLesLED`

- Type: **function**

**Summary:** cette fonction permet d'allumer toutes les LED selon 2 modes ; allumage de toutes les LED ou allumage des LED requises pour les tests en cours. Seule les LED activé sont allumés

#### Parameters

- **c_ModeAllumageEnCycle** (OS_U8)

#### Returns

void

**Details:**
c_ModeAllumageEnCycle

### `EteindreToutesLesLED`

- Type: **function**

**Summary:** cette fonction permet d'eteindre toutes les LED.

#### Parameters

- **** (void)

#### Returns

void

### `EnvoiSequenceAllumageLED`

- Type: **function**

**Summary:** cette fonction permet d'envoyer la séquence d'allumage de la lampe à leds.

#### Parameters

- **** (void)

#### Returns

void

### `GestionAllumageLedPendantCycle`

- Type: **function**

**Summary:** cette fonction permet la gestion de l'allumage des led pendant un cycle de travail.

#### Parameters

- **** (void)

#### Returns

void

### `CalculerValeursDeCorrectionMesureLED`

- Type: **function**

**Summary:** cette fonction permet de calculer les coefficients de correction lors d'une mesure avec lampe a LED.

#### Parameters

- **c_NumeroDeLed** (OS_U8)

#### Returns

void

**Details:**
c_NumeroDeLed

### `Autocontrole_Numerique_Spectro`

- Type: **function**

**Summary:** Regle la mesure spectrophotometrique MKII.

#### Parameters

- **** (void)

#### Returns

void

### `Lecture_Spectro_MKII`

- Type: **function**

**Summary:** cette fonction permet de gérer la lecture de la mesure du spectrophotometre sur MKII.

#### Parameters

- **c_tps_integration** (OS_U8)

#### Returns

OS_U32

**Details:**
c_tps_integration

### `CalculDOTrajetOptique10mm_SpectroMK2`

- Type: **function**

**Summary:** cette fonction permet de calculer la mesure de DO pour un trajet optique de 10 mm, à partir de la valeur ADC mesure DO et de la valeur ADC sur l'air.

#### Parameters

- **n_ValeurLogMesure** (OS_U16)
- **n_ValeurMesureAir** (OS_U16)
- **n_NumeroFiltreActuellementExploite** (enum e_GestStructCodesFiltres)

#### Returns

OS_U16

**Details:**
n_ValeurLogMesure        n_ValeurMesureAir        n_NumeroFiltreActuellementExploite

### `Calculateur_Absorbance`

- Type: **function**

**Summary:** cette fonction permet de calculer l'absorbance en mDO d'une valeur du spectro par rapport à . la reference 0xFFFFF (Valeur maxi du convertisseur 20 bits de mesure du spectro mk2)

#### Parameters

- **l_ValeurACalculer** (OS_U32)

#### Returns

OS_U16

**Details:**
l_ValeurACalculer

### `AjouterTraceSpectro`

- Type: **function**

**Summary:** cette fonction permet d'ajouter une trace concernant le spectro dans la trace actionneur

#### Parameters

- **c_IndicTypeDeTrace** (OS_U8)
- **n_Argument1** (OS_U32)
- **n_Argument2** (OS_U32)

#### Returns

void

**Details:**
c_IndicTypeDeTrace        n_Argument1        n_Argument2

### `Memorise_Derniere_Rotation_Plateau`

- Type: **function**

**Summary:** cette fonction permet de mémoriser la dernière position

#### Parameters

- **e_rotation** (enum e_CodeFonctionPlateau)

#### Returns

void

**Details:**
e_rotation

### `Autocontrole_Spectro_DAC`

- Type: **function**

**Summary:** cette fonction regle les valeurs DAC du spectro

#### Parameters

- **c_Led_a_tester** (OS_U8)

#### Returns

void

**Details:**
c_Led_a_tester

### `Autocontrole_Spectro_RecepteurV2`

- Type: **function**

**Summary:** Autocontrôle du Spectro avec Récepteur V2.

#### Parameters

- **c_Led_a_tester** (OS_U8)

#### Returns

void

**Details:**
c_Led_a_tester

### `Modif_controle_plateau`

- Type: **function**

**Summary:** cette fonction regle la valeur de la variable globale de controle plateau

#### Parameters

- **c_Valeur** (OS_U8)

#### Returns

void

**Details:**
c_Valeur

### `Test_Bo_Plateau`

- Type: **function**

**Summary:** cette fonction réalise un tour complet de plateau pour verifier la cohérence de la BO plateau


#### Returns

void

