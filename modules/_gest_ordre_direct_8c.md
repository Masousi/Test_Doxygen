# GestOrdreDirect.c

📄 Back to [Index](../index.md)

---

### `TAILLE_CROD_PARAM_SPECIFIQUE_LCB_REACTIF`

- Type: **define**

### `OFFSET_INFO_SPECIFIQUE_LCB_REACTIF`

- Type: **define**

### `TAILLECROD_OFFSET_ADDITIONNEL_RESET_PARAMETRE`

- Type: **define**

### `OFFSET_ADDITIONNEL_REGULATION_TEMPERATURE`

- Type: **define**

### `OFFSET_OD_OFFSETADDITIONNEL_RESETPARAMETRE`

- Type: **define**

### `OFFSET_PRINCIPAL_REGULATION_RAZ`

- Type: **define**

### `TAILLECROD_SEQUENCEAMORCAGEDEGAZEUR`

- Type: **define**

### `OFFSET_INDICATEURACTIONIHM`

- Type: **define**

### `TAILLECROD_N_AMORCAGE_COMPLETS`

- Type: **define**

### `OFFSET_VAL_ECHEC_N_AMORCAGE_COMPLETS`

- Type: **define**

### `TAILLECROD_CALCULFACTEURSIGNALLUMINESCENCE`

- Type: **define**

### `OFFSET_SIGNALLUMINESCENCEMESURE`

- Type: **define**

### `OFFSET_FACTEURCORRECTION`

- Type: **define**

### `TEMPS_ATTENTE_CLEANING_AIGUILLE`

- Type: **define**

### `VOLUME_A_PRELEVER`

- Type: **define**

### `NB_CYCLES`

- Type: **define**

### `TAILLECRODACTIVATIONROTATIONPERIODIQUE`

- Type: **define**

### `OFFSETACTIVATIONROTATIONPERIODIQUE`

- Type: **define**

### `TAILLECRODGESTIONCARTOGRAPHIE`

- Type: **define**

### `OFFSETINDICATEURGESTIONCARTOGRAPHIE`

- Type: **define**

### `TAILLE_CROD_PARAM_SPECIFIQUE_LCB_REACTIF`

- Type: **define**

### `OFFSET_INFO_SPECIFIQUE_LCB_REACTIF`

- Type: **define**

### `TAILLECROD_TESTDEPLXYZ`

- Type: **define**

### `OFFSET_PXM`

- Type: **define**

### `OFFSET_PXP`

- Type: **define**

### `OFFSET_DXM`

- Type: **define**

### `OFFSET_DXP`

- Type: **define**

### `OFFSET_PYM`

- Type: **define**

### `OFFSET_PYP`

- Type: **define**

### `OFFSET_DYM`

- Type: **define**

### `OFFSET_DYP`

- Type: **define**

### `OFFSET_PZM`

- Type: **define**

### `OFFSET_PZP`

- Type: **define**

### `OFFSET_DZM`

- Type: **define**

### `OFFSET_DZP`

- Type: **define**

### `szG_CROD_Status`

- Type: **variable**


#### Returns

const char *

### `szG_CROD_Succes`

- Type: **variable**


#### Returns

const char *

### `szG_CROD_Echec`

- Type: **variable**


#### Returns

const char *

### `szG_CROD_MotifEchecAutre`

- Type: **variable**


#### Returns

const char *

### `szG_CROD_MotifEchecVide`

- Type: **variable**


#### Returns

const char *

### `szG_CROD_MotifEchecOuvrantNonFerme`

- Type: **variable**


#### Returns

const char *

### `sG_Tache_Ordre_Direct`

- Type: **variable**


#### Returns

OS_TASK

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_I16 szG_Pile_Tache_Ordre_Direct[TAILLE_PILE_TACHE_ORDRE_DIRECT]

### `ptG_Tab_Valeur_DO_Maintenance`

- Type: **variable**


#### Returns

OS_U16 *

### `sG_SemaR_Version_Diluteur`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_LectureEEPROMEstLectureTraceERPEtNumeroPage`

- Type: **variable**


#### Returns

OS_U8

### `sG_Protocole`

- Type: **variable**


#### Returns

S_GESTSTRUCTPROTOCOLE

### `SECTION_SRAM1`

- Type: **variable**


#### Returns

OS_U8 reg

### `CalculInfoMomentPrevFinCharge`

- Type: **function**

**Summary:** Cette fonction permet de calculer les informations nécessaires à calculer le moment prévisionnel de fin de la charge de travail.

#### Parameters

- **pts_Protocole** (S_GESTSTRUCTPROTOCOLE *)
- **n_IndexProtocoleBibliothequeTravail** (OS_U16)

#### Returns

void

**Details:**
pts_Protocole        n_IndexProtocoleBibliothequeTravail

### `Initialisation_Ordre_Direct`

- Type: **function**

**Summary:** fonction init ordre direct


#### Returns

void

### `Analyse_Ordre_Direct`

- Type: **function**

**Summary:** fonction analyse de l'ordre direct


#### Returns

void

### `Transfert_Element_Code`

- Type: **function**

**Summary:** (0x5006) OD qui permet de transférer et stocker un élément de code pour la programmation


#### Returns

void

### `Auto_Programmation_Appli`

- Type: **function**

**Summary:** (0x5007) OD permettant la reprogrammation de l'appli avec un soft enregistré en RAM reçu par ethernet


#### Returns

void

### `Sortie_Echec_OD_Invalide`

- Type: **function**

**Summary:** fonction générant une sortie en échec suite à un ordre direct invalide.

#### Parameters

- **** (void)

#### Returns

void

### `Reset_Automate`

- Type: **function**

**Summary:** (0x5000) OD Reset Micro


#### Returns

void

### `OD_Parametrage_ParDefaut_CAB_1`

- Type: **function**

**Summary:** (0x516F) OD qui permet d'envoyer au lecteur CAB la config usine par défaut


#### Returns

void

### `OD_Parametrage_ParDefaut_CAB_2`

- Type: **function**

**Summary:** (0x516E) OD qui permet d'envoyer au lecteur CAB la config usine par défaut


#### Returns

void

### `OD_Parametrage_ParDefaut_CAB_XPREP`

- Type: **function**

**Summary:** (0x5172) OD qui permet d'envoyer au lecteur CAB la config usine par défaut

#### Parameters

- **** (void)

#### Returns

void

### `OD_Parametrage_CAB_Avec_Chaine`

- Type: **function**


#### Returns

void

### `OD_OrigineZ`

- Type: **function**

**Summary:** (0x5151) OD Origine en Z


#### Returns

void

### `Config_Machine`

- Type: **function**

**Summary:** (0x501E) OD Config Machine


#### Returns

void

### `Test_Communication_Synchronisation`

- Type: **function**

**Summary:** (0x5005) OD Test_Communication_Synchronisation


#### Returns

void

### `OD_AjoutProtocole`

- Type: **function**

**Summary:** (0x5001) cet ordre direct permet l'ajout d'un protocole

#### Parameters

- **** (void)

#### Returns

void

### `Initialise_Structure_Protocole`

- Type: **function**

**Summary:** Initialisation par défaut de la structure globale du protocole.


#### Returns

void

### `Remplir_Structure_Homogeneisation_Avec_Buffer_Reception_ORD_5001`

- Type: **function**

**Summary:** remplissage d'une structure d'homogeneisation avec le buffer de recpetion global d'ordre direct

#### Parameters

- **pts_Homogeneisation** (S_PARAMETREHOMOGENEISATION *)

#### Returns

void

**Details:**
pts_Homogeneisation

### `Remplir_Structure_Parametres_Prelevement_Avec_Buffer_Reception_ORD_5001`

- Type: **function**

**Summary:** remplissage d'une structure de paramétrage de prélèvement avec le buffer de recpetion global d'ordre direct

#### Parameters

- **pts_ParametresPrelevement** (S_PARAMETREPRELEVEMENT *)

#### Returns

void

**Details:**
pts_ParametresPrelevement

### `OD_AjoutDemandeAnalyse`

- Type: **function**

**Summary:** (0x5002) cette fonction contient l'ordre direct permettant l'ajout d'une demande d'analyse

#### Parameters

- **** (void)

#### Returns

void

### `OD_SuppressionProtocoles`

- Type: **function**

**Summary:** (0x5003) cette fonction contient l'ordre direct permettant de supprimer l'ensemble des protocoles

#### Parameters

- **** (void)

#### Returns

void

### `OD_SupprDemandeAnalyse`

- Type: **function**

**Summary:** (0x5004) cette fonction contient l'ordre direct permettant de supprimer une demande d'analyse

#### Parameters

- **** (void)

#### Returns

void

### `OD_Recyclage_Demande_Analyse`

- Type: **function**

**Summary:** (0x500D) cette fonction contient l'ordre direct permettant de recycler une demande d'analyse

#### Parameters

- **** (void)

#### Returns

void

### `OD_ArretTotal`

- Type: **function**

**Summary:** (0x500E) cette fonction contient l'ordre direct permettant d'arrêter totalement les analyses

#### Parameters

- **** (void)

#### Returns

void

### `Mise_En_Route_Complete`

- Type: **function**

**Summary:** (0x5008) cette fonction contient l'ordre direct permettant d'effectuer une mise en route complète de l'automate


#### Returns

void

### `Execution_Amorcage`

- Type: **function**

**Summary:** cette fonction permet d'effectuer un amorçage

#### Parameters

- **c_amorcage_bras** (OS_U8)
- **c_amorcage_lumino** (OS_U8)
- **c_IndicDeclAmorcageLaveur** (OS_U8)
- **c_Tab_Laveur_A_Amorcer** (OS_U8)
- **c_IndicDeclAmorcageInjecteur** (OS_U8)
- **e_type_amorcage** (enum e_Type_Amorcage)
- **c_IndicOrigineBras** (OS_U8)
- **c_amorcage_DSORB** (OS_U8)

#### Returns

OS_U8

**Details:**
c_amorcage_bras        c_amorcage_lumino        c_IndicDeclAmorcageLaveur        c_Tab_Laveur_A_Amorcer        c_IndicDeclAmorcageInjecteur        e_type_amorcage        c_IndicOrigineBras        c_amorcage_DSORB

### `EvacEtPosPlateauDevantModule`

- Type: **function**

#### Parameters

- **c_NumeroCuvette** (OS_U8)
- **e_Type_Mvt** (enum e_CodeFonctionPlateau)

#### Returns

OS_U8

### `Chargement_Cuvettes_Plateau`

- Type: **function**

**Summary:** execute le chargement de n cuves sur le plateau à partir de la position m

#### Parameters

- **c_Nb_Cuve** (OS_U8)
- **c_Pos_Initiale** (OS_U8)
- **c_Nb_Reessai** (OS_U8)

#### Returns

OS_U8

**Details:**
c_Nb_Cuve        c_Pos_Initiale        c_Nb_Reessai

### `Mise_En_Veille`

- Type: **function**

**Summary:** (0x500F) cette fonction contient l'ordre direct permettant de mettre en veille l'automate


#### Returns

void

### `Passage_Mode_Automatique`

- Type: **function**

**Summary:** (0x5010) Passage_Mode_Automatique


#### Returns

void

### `Acquittement_Alarme_Consommable_Exterieur`

- Type: **function**

**Summary:** (0x500B) cette fonction contient l'ordre direct permettant d'acquitter une alarme consommable extérieur

#### Parameters

- **** (void)

#### Returns

void

### `Initialisation_Module`

- Type: **function**

**Summary:** (0x5013) Initialisation_Module


#### Returns

void

### `Execution_Autocontrole`

- Type: **function**

**Summary:** execute les autocontrole des différents modules selectionnés

#### Parameters

- **c_autocontrole_lecteur_DO** (OS_U8)

#### Returns

void

**Details:**
c_autocontrole_lecteur_DO        e_NumeroLecteur

### `Amorcage_Module`

- Type: **function**

**Summary:** (0x5014) Amorcage_Module


#### Returns

void

### `Auto_Controle_Module`

- Type: **function**

**Summary:** (0x5015) Auto_Controle_Module


#### Returns

void

### `Mesure_1_Volume`

- Type: **function**

**Summary:** (0x5016) Mesure_1_Volume


#### Returns

void

### `Programmation_Volume_Emplacement`

- Type: **function**

**Summary:** (0x5019) cette fonction contient l'ordre direct permettant de programmer un volume à un emplacement (0x5019)

#### Parameters

- **** (void)

#### Returns

void

### `Prog_Identification_Emplacement`

- Type: **function**

**Summary:** (0x5018) Programmation_Identification_Emplacement avec possibilité de forcage de présence


#### Returns

void

### `Association_Identification_Position`

- Type: **function**

**Summary:** (0x5017) Association_Identification_Position


#### Returns

void

### `Sortie_Mode_Automatique`

- Type: **function**

**Summary:** (0x501B) Sortie_Mode_Automatique


#### Returns

void

### `Prog_Code_Emplacement_Alternatif`

- Type: **function**

**Summary:** (0x501C) cette fonction contient l'ordre direct permettant programmer un code à barres alternatif pour un emplacement

#### Parameters

- **** (void)

#### Returns

void

### `OD_Rotation_1_Cuve`

- Type: **function**

**Summary:** (0x5102) rotation d'une cuve dans le sens horaire


#### Returns

void

### `OD_Lecture_DO`

- Type: **function**

**Summary:** (0x5107) renvoie une valeur de DO => à appeler en continu par le PC pour relecture permanente d'une valeur de DO


#### Returns

void

### `OD_Cycle_Rodage_Bras`

- Type: **function**

**Summary:** (0x5108) cette fonction contient l'ordre direct permettant de roder le bras

#### Parameters

- **** (void)

#### Returns

void

### `OD_RotationPlateauNLectureDO`

- Type: **function**

**Summary:** (0x510C) cette fonction contient l'ordre direct permettant de lancer une rotation position plateau réactionnel n en position lecture DO.

#### Parameters

- **** (void)

#### Returns

void

### `OD_ChargeDechargeNCuvettesPositionM`

- Type: **function**

**Summary:** (0x5112) cette fonction contient l'ordre direct de chargement/déchargement de n cuvettes à partir de la position m du plateau réactionnel

#### Parameters

- **** (void)

#### Returns

void

### `OD_LectureADCEtDOCuvetteEtFiltreCourant`

- Type: **function**

**Summary:** (0x5115) cette fonction contient l'ordre direct lecture de la valeur ADC brute et de la valeur DO en milliDO sur la cuvette en position de lecture pour le filtre courant

#### Parameters

- **** (void)

#### Returns

void

### `OD_OperationSpecialeChargeur`

- Type: **function**

**Summary:** (0x5FEE) cette fonction contient l'ordre direct exécution d'une opération spéciale chargeur

#### Parameters

- **** (void)

#### Returns

void

### `OD_FiabiliteChargeur`

- Type: **function**

**Summary:** (0x5FFE) cette fonction contient l'ordre direct fiabilité chargeur

#### Parameters

- **** (void)

#### Returns

void

### `OD_Aller_Position_XY`

- Type: **function**

**Summary:** (0x5020) Effectuer un deplacement XY vers un emplacement passé en paramètre. Cette fonction decode l'emplacement puis effectue directement l'appel à l'ordre direct de deplacement. Ceci suppose un XY référencé et une aiguille en position haute


#### Returns

void

### `OD_Detection_Niveau`

- Type: **function**

**Summary:** (0x5021) Effetuer un cycle répétitif en détection de niveau pour tester la sensibilité de celle ci, avec enregistrement de la hauteur de détection mini, maxi et le nombre de non détections


#### Returns

void

### `OD_OperationSpecialeLaveur`

- Type: **function**

**Summary:** (0x5116) cette fonction contient l'ordre direct permettant d'exécuter d'une opération spéciale laveur

#### Parameters

- **** (void)

#### Returns

void

### `OD_VerifVolumeTamponLaveurImmuno`

- Type: **function**

**Summary:** (0x5117) cette fonction contient l'ordre direct permettant de vérifier le volume de tampon de lavage distribué par un laveur immunologie

#### Parameters

- **** (void)

#### Returns

void

### `BlocCommunOrdreDirectAvecFluidiqueLaveurImmuno`

- Type: **function**

**Summary:** cette fonction contient le bloc commun des ordres directs avec fluidique laveur immunologie.

#### Parameters

- **e_NumeroLaveur** (enum e_NumeroLaveur)
- **c_NbCycleAspiDistrib** (OS_U8)
- **c_IndicAspiFinaleCycleAspiDistribAspiAvecMouv** (OS_U8)

#### Returns

OS_U8

**Details:**
e_NumeroLaveur        c_NbCycleAspiDistrib        c_IndicAspiFinaleCycleAspiDistribAspiAvecMouv

### `OD_VerifVolumeResiduelLaveurImmuno`

- Type: **function**

**Summary:** (0x5118) cette fonction contient l'ordre direct permettant de vérifier le volume résiduel de liquide dans une cuvette après aspiration par un laveur immunologie

#### Parameters

- **** (void)

#### Returns

void

### `OD_EcrireParamInfoSystemeEEPROM`

- Type: **function**

**Summary:** (0x5120) cette fonction contient l'ordre direct permettant d'écrire les paramètres et informations système en mémoire EEPROM

#### Parameters

- **** (void)

#### Returns

void

### `OD_LireParamInfoSystemeEEPROM`

- Type: **function**

**Summary:** (0x5121) cette fonction contient l'ordre direct permettant de lire les paramètres et informations système en mémoire EEPROM

#### Parameters

- **** (void)

#### Returns

void

### `OD_LiberationEmplacement`

- Type: **function**

**Summary:** (0x5127) cette fonction contient l'ordre direct permettant de libérer un emplacement

#### Parameters

- **** (void)

#### Returns

void

### `OD_FiabiliteLaveurLecteurImmuno`

- Type: **function**

**Summary:** (0x5129) cette fonction contient l'ordre direct fiabilité des laveurs et du lecteur immunologie avec ou sans cuvettes

#### Parameters

- **** (void)

#### Returns

void

### `EffaceInfoLiberationEmplacement`

- Type: **function**

**Summary:** cette fonction permet d'effacer les informations permettant de libérer une structure emplacement du plan des emplacements.

#### Parameters

- **e_Emplacement** (enum e_ZonesEmplacements)

#### Returns

void

**Details:**
e_Emplacement

### `Rotation_Vers_Module`

- Type: **function**

**Summary:** effectue une rotation du plateau vers une module

#### Parameters

- **n_num_cuve** (OS_U8)
- **e_Type_Mvt** (enum e_CodeFonctionPlateau)

#### Returns

OS_U8

**Details:**
n_num_cuve        e_Type_Mvt

### `OD_MacroTestLectureLumino`

- Type: **function**

**Summary:** (0x5FF6) cette fonction contient l'ordre direct macro test lecture luminomètre

#### Parameters

- **** (void)

#### Returns

void

### `OD_VerifVolumeH2O2Lumino`

- Type: **function**

**Summary:** (0x5FF7) cette fonction contient l'ordre direct vérification volume H2O2 luminomètre

#### Parameters

- **** (void)

#### Returns

void

### `OD_VerifVolumeNaOHLumino`

- Type: **function**

**Summary:** (0x5FF8) cette fonction contient l'ordre direct vérification volume NaOH luminomètre

#### Parameters

- **** (void)

#### Returns

void

### `OD_OperationSpecialeLumino`

- Type: **function**

**Summary:** (0x5FF9) cette fonction permet d'effectuer une opération spéciale du lumino


#### Returns

void

### `OD_Test_Etancheite_Lumino`

- Type: **function**

**Summary:** (0x5FFA) cette fonction permet de tester l'étanchéité du luminomètre


#### Returns

void

### `Test_Etancheite_Lumino`

- Type: **function**

**Summary:** cette fonction permet de tester l'étanchéité du luminomètre

#### Parameters

- **c_type_fermeture** (OS_U8)

#### Returns

void

**Details:**
c_type_fermeture

### `OD_MarcheArretLaveur`

- Type: **function**

**Summary:** (0x5130) cette fonction contient l'ordre direct permettant de commander (marche/arrêt) un laveur

#### Parameters

- **** (void)

#### Returns

void

### `OD_LireCompteurPlanCompteurs`

- Type: **function**

**Summary:** (0x5132) cette fonction contient l'ordre direct permettant de lire en EEPROM la valeur d'un compteur dans le plan des compteurs

#### Parameters

- **** (void)

#### Returns

void

### `OD_RAZCompteurOuEnsemblePlanCompteurs`

- Type: **function**

**Summary:** (0x5133) cette fonction contient l'ordre direct permettant de remettre à 0 un compteur ou l'ensemble des compteurs en EEPROM du plan des compteurs

#### Parameters

- **** (void)

#### Returns

void

### `OD_MarcheArretAgitationPortoirReactif`

- Type: **function**

**Summary:** (0x5136) cette fonction contient l'ordre direct permettant la mise en route ou l'arrêt du moteur d'agitation du portoir réactif

#### Parameters

- **** (void)

#### Returns

void

### `OD_MiseASecBras`

- Type: **function**

**Summary:** (0x5138) cette fonction contient l'ordre direct permettant la mise à sec du bras

#### Parameters

- **** (void)

#### Returns

void

### `OD_MesureDebitPompeDecontaminantSpecifique`

- Type: **function**

**Summary:** (0x5139) cette fonction contient l'ordre direct permettant de faire tourner la pompe de décontaminant pendant xx secondes spécifique

#### Parameters

- **** (void)

#### Returns

void

### `OD_Carrousel`

- Type: **function**

**Summary:** (0x5141) cette fonction contient l'ordre direct carrousel , permettant de qualifier la partie banc optique de la même manière que le LISA. Pour n cuvettes à partir de la position m (5 mesures de DO, avec mouvement du barillet à filtre entre la mesure sur chaque cuvette et mouvements plateau réactionnel dans les 2 sens entre chaque phase de mesure sur les n cuvettes).

#### Parameters

- **** (void)

#### Returns

void

### `OD_MarcheArretAspirationBolRincage`

- Type: **function**

**Summary:** (0x5143) cette fonction contient l'ordre direct permettant la mise en route ou l'arrêt de l'aspiration du bol de rinçage

#### Parameters

- **** (void)

#### Returns

void

### `OD_Parametrage_Mode_SAV`

- Type: **function**

**Summary:** (0x5025) cette fonction contient l'ordre direct permettant de configurer le mode SAV (ON/OFF)


#### Returns

void

### `BlocCommunChargNCuvettePositionM`

- Type: **function**

**Summary:** cette fonction contient le bloc commun chargement de n cuvettes à par partir de la position m sur le plateau réactionnel.

#### Parameters

- **c_NumCuvetteDepart** (OS_U8)
- **c_NbCuvetteACharger** (OS_U8)

#### Returns

OS_U8

**Details:**
c_NumCuvetteDepart        c_NbCuvetteACharger

### `OD_LireBOSwitchChargeur`

- Type: **function**

**Summary:** (0x5149) cette fonction contient l'ordre direct permettant de lire les états des BO et des switchs du chargeur

#### Parameters

- **** (void)

#### Returns

void

### `OD_VerifDetectionFinCourseChargeur`

- Type: **function**

**Summary:** (0x514A) cette fonction contient l'ordre direct permettant de vérifier la détection de fin de course sur un sous-module du chargeur

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Sur les axes translation barette; translation plaque et rupture barettes on effectue des arrêts sur évènements Sur les autres axes on va sur la BO avec 3 mouvements différents exécuté 3 fois : -5, 0, +5mm de la BO.

### `OD_Ecriture_Facteur_RLU`

- Type: **function**

**Summary:** (0x5030) cette fonction permet d'écrire et de relire le facteur RLU en EEPROM


#### Returns

void

### `OD_RodagePlateau`

- Type: **function**

**Summary:** (0x514E) cette fonction contient l'ordre direct de rodage du plateau réactionnel.

#### Parameters

- **** (void)

#### Returns

void

### `OD_Vibration`

- Type: **function**

**Summary:** (0x514C) cette fonction contient l'ordre direct permettant d'envoyer directement un ordre à la tete

#### Parameters

- **** (void)

#### Returns

void

### `OD_LectureFreqDetNiveau`

- Type: **function**

**Summary:** (0x514F) cette fonction permet de lire la fréquence de détection de niveau sur la nouvelle tete


#### Returns

void

### `OD_LectureTemperatures`

- Type: **function**

**Summary:** (0x5150) cette fonction permet de lire la température du pré chauffeur et l'ambiante sur la nouvelle tete


#### Returns

void

### `OD_Lecture_Version_Diluteur`

- Type: **function**

**Summary:** (0x5159) cette fonction contient l'ordre direct permettant de relire les versions des soft embarqués dans les diluteurs


#### Returns

void

### `OD_CommutLecEEPROMTraceERP`

- Type: **function**

**Summary:** (0x5163) Permet de commuter l'indicateur de lecture EEPROM ou TRACE ERP

#### Parameters

- **** (void)

#### Returns

void

### `OD_ParametrageFlexERP`

- Type: **function**

**Summary:** (0x5164) Permet de modifier les paramètres clés de l'ERP


#### Returns

void

### `OD_RodageComplet`

- Type: **function**

**Summary:** (0x5165) OD_RodageComplet


#### Returns

void

### `Retour_nb_Rack_Utile`

- Type: **function**

**Summary:** retourner le nombre de rack utile en fonction du nombre de tests et du nombre de dosage défini par rack

#### Parameters

- **n_nb_dosage** (OS_U16)
- **n_nb_dosage_par_rack** (OS_U16)

#### Returns

OS_U8

**Details:**
n_nb_dosage        n_nb_dosage_par_rack

### `OD_Test_Goutte`

- Type: **function**

**Summary:** (0x516A) cette fonction permet de tester la tenue d'une bulle en bout d'aiguille


#### Returns

void

### `OD_Reglage_XYZ`

- Type: **function**

**Summary:** (0x5034) cette fonction permet faire les réglages XYZ + planéité portoirs + volumes morts


#### Returns

void

### `Reglage_3_Points_XYZ`

- Type: **function**

**Summary:** Reglage_3_Points_XYZ.

#### Parameters

- **e_zone** (enum e_ZonesEmplacements)
- **e_PartieZoneSpecimens** (enum e_PartieZoneSpecimens)
- **sz_date** (OS_I8 *)

#### Returns

OS_U8

**Details:**
e_zone        sz_date

### `OD_Parametrage_CAB_1`

- Type: **function**

**Summary:** (0x516D) cette fonction permet de paramétrer le CAB 1


#### Returns

void

### `OD_Consultation_Reglage_XYZ`

- Type: **function**

**Summary:** (0x5035) cette fonction permet de retourner les réglages XYZ pour affichage


#### Returns

void

### `OD_CommandeLedEtatPortoirRackEchantillon`

- Type: **function**

**Summary:** (0x5179) cette fonction est utilisee pour synchroniser l'affichage de l'etat des racks de l'IHM avec l'affichage physique sur le module portoir echantillon


#### Returns

void

### `OD_Degagement_Bras_Et_Deverrouillage`

- Type: **function**

**Summary:** (0x517F) cette fonction dégage le bras en position maintien aiguille et déverouille la bulle


#### Returns

void

### `OD_Commande_Verrouillage`

- Type: **function**

**Summary:** (0x5180) cette fonction permet de commander le verrouillage


#### Returns

void

### `OD_Etat_Verrouillage_Et_Interlock`

- Type: **function**

**Summary:** (0x5181) cette fonction retourne l'état du verrou et du capteur de bulle


#### Returns

void

### `OD_EtalonnageTemperature1Point`

- Type: **function**

**Summary:** (0x5184) cette fonction contient l'ordre direct étalonnage température 1 point package thermique.

#### Parameters

- **** (void)

#### Returns

void

### `OD_OffsetAdditionnelRegulationOuResetParametre`

- Type: **function**

**Summary:** (0x5185) cette fonction contient l'ordre direct offset additionnel pour régulation en température couronne ou reset des paramètres thermiques.

#### Parameters

- **** (void)

#### Returns

void

### `OD_LectureParametresThermique1Point`

- Type: **function**

**Summary:** (0x5186) cette fonction contient l'ordre direct lecture des paramètres thermiques étalonnage

#### Parameters

- **** (void)

#### Returns

void

### `OD_AllumageLampeALed`

- Type: **function**

**Summary:** (0x5270) Permet d'envoyer une sequence d'allumage de la lampe a led

#### Parameters

- **** (void)

#### Returns

void

### `OD_ParametrageLampeLED`

- Type: **function**

**Summary:** (0x5271) permet de parametrer la lampe a LED

#### Parameters

- **** (void)

#### Returns

void

### `OD_Test_Platine_Fluidique`

- Type: **function**

**Summary:** (0x5272) Permet de tester les éléments Pompes et Electrovannes de la platine fluidique : sens gauche -> droite et haut -> bas


#### Returns

void

**Details:**
Le parametre "MOD" (1 caractère) permet de sélectionner le mode de test (0, 1, 2) : respectivement : pompe et EV, pompes uniquement ou EVs uniquement.

### `OD_SequenceAmorcageDegazeur`

- Type: **function**

**Summary:** (0x518B) cette fonction contient l'ordre direct séquence d'amorçage du module de dégazage

#### Parameters

- **** (void)

#### Returns

void

### `OD_NAmorcagesComplets`

- Type: **function**

**Summary:** (0x518D) cette fonction contient l'ordre direct exécution N amorçages complets

#### Parameters

- **** (void)

#### Returns

void

### `OD_CalculFacteurCorrectionSignalLuminescence`

- Type: **function**

**Summary:** (0x518C) cette fonction contient l'ordre direct calcul du facteur de correction du signal de luminescence

#### Parameters

- **** (void)

#### Returns

void

### `OD_Prelevement_Avec_Controle_Pression`

- Type: **function**

**Summary:** (0x5201) cette fonction permet de faire un prélèvement avec contrôle de la pression


#### Returns

void

### `OD_CalculCharge`

- Type: **function**

**Summary:** (0x5191) cette fonction contient l'ordre direct calcul de charge

#### Parameters

- **** (void)

#### Returns

void

### `OD_OperationSpecialePosteInjection`

- Type: **function**

**Summary:** (0x5202) cette fonction contient l'ordre direct permettant d'exécuter d'une opération spéciale laveur

#### Parameters

- **** (void)

#### Returns

void

### `OD_ConfigurationLongueurOndeSpectrophotometre`

- Type: **function**

**Summary:** (0x5204) Permet de configurer les longueurs d'ondes actives du spectrophotometre

#### Parameters

- **** (void)

#### Returns

void

### `OD_OperationSpeciale_Module_Sedimentation`

- Type: **function**

**Summary:** (0x5203) cette fonction contient l'ordre direct opérations spéciales module sédimentation

#### Parameters

- **** (void)

#### Returns

void

### `OD_Nettoyage_Laveur_DSORB`

- Type: **function**

**Summary:** (0x5192) cette fonction permet de lancer le nettoyage du DSORB


#### Returns

void

### `OD_Cleaning_Specifique`

- Type: **function**

**Summary:** (0x5207) cette fonction permet de lancer la séquence de cleaning spécifique


#### Returns

void

### `OD_Test_Etancheite_Lumino_Fermeture_Raccourcie`

- Type: **function**

**Summary:** (0x5FFB) cette fonction permet de tester l'étanchéité du luminomètre avec fermeture réduite


#### Returns

void

### `OD_ProgSensibiliteDetCaillot`

- Type: **function**

**Summary:** (0x5208) cette fonction contient l'ordre direct permettant de relire ou de programmer et relire la valeur EEPROM de sensibilité de la détection de caillot


#### Returns

void

### `OD_Etalonnage_Refrig_MARKII`

- Type: **function**

**Summary:** (0x5212) cette fonction contient l'ordre direct étalonnage réfrigération MARKII

#### Parameters

- **** (void)

#### Returns

void

### `OD_Etalonnage_Rechauffeur_Ligne_MARKII`

- Type: **function**

**Summary:** (0x5213) cette fonction contient l'ordre direct étalonnage réchauffeur ligne MARKII

#### Parameters

- **** (void)

#### Returns

void

### `OD_Reglage_Consigne_PotNum_Refrige`

- Type: **function**

**Summary:** (0x527C) fonction permettant de modifier la consigne du potentiometre numérique pour lecture temperature


#### Returns

void

### `OD_Fiabilite_detection_debordement`

- Type: **function**

**Summary:** (0x527B) cette fonction permet de tester la fiabilité de la detection de debordement


#### Returns

void

### `OD_TestQualiteOptiqueCuvette`

- Type: **function**

**Summary:** (0x5105) cette fonction contient l'ordre direct permettant de tester la qualité optique de chaque cuvette sur le plateau réactionnel en effectuant 5 mesures sur chaque cuvette (1 au centre et 4 décentrées) avec le filtre longueur d'onde 340 nm, sur une zone du plateau

#### Parameters

- **** (void)

#### Returns

void

### `OD_MarcheArretRefrigerationReactif`

- Type: **function**

**Summary:** (0x510D) cette fonction contient l'ordre direct permettant de commander (marche/arrêt) la réfrigération réactifs

#### Parameters

- **** (void)

#### Returns

void

### `OD_MarcheArretChauffageCouronneReaction`

- Type: **function**

**Summary:** (0x510E) cette fonction contient l'ordre direct permettant de commander (marche/arrêt) le chauffage couronne réactionnelle

#### Parameters

- **** (void)

#### Returns

void

### `OD_MarcheArretPrechauffage37AiguilleBras1`

- Type: **function**

**Summary:** (0x510F) cette fonction contient l'ordre direct permettant de commander (marche/arrêt) le préchauffage aiguille bras 1

#### Parameters

- **** (void)

#### Returns

void

### `OD_RafraichirDOAirLecteurDO`

- Type: **function**

**Summary:** (0x5114) cette fonction contient l'ordre direct permettant de rafraîchir les valeurs ADC DO sur l'air pour tous les filtres du barillet lecteur DO.

#### Parameters

- **** (void)

#### Returns

void

### `Association_Rack`

- Type: **function**

**Summary:** (0x5023) Cette fonction permet d'associer des données d'identification et type de l'IHM à une position détectée par l'automate


#### Returns

void

### `Prog_Identification_Et_Type_Rack`

- Type: **function**

**Summary:** (0x5024) Cette fonction permet un forcage direct d'un des éléments de la table des racks


#### Returns

void

### `OD_CycleLavageParamLaveurImmuno`

- Type: **function**

**Summary:** (0x5119) cette fonction contient l'ordre direct permettant d'effectuer un cycle de lavage paramétrable sur un laveur immunologie

#### Parameters

- **** (void)

#### Returns

void

### `OD_OperationSpecialeMiseAuDechet`

- Type: **function**

**Summary:** (0x5135) cette fonction contient l'ordre direct permettant de faire des opérations spéciales de la mise au déchet

#### Parameters

- **** (void)

#### Returns

void

### `OD_ConfigParametreRincageAiguilleBras`

- Type: **function**

**Summary:** (0x5137) cette fonction contient l'ordre direct permettant de configurer les paramètres rinçage aiguille bras

#### Parameters

- **** (void)

#### Returns

void

### `OD_VerificationCentrageCodeurSurOrigine`

- Type: **function**

**Summary:** (0x513B) cette fonction contient l'ordre direct permettant de vérifier le centrage du codeur sur l'origine

#### Parameters

- **** (void)

#### Returns

void

### `OD_TestPlaneite`

- Type: **function**

**Summary:** (0x513C) cette fonction contient l'ordre direct permettant de lancer un test de planéité

#### Parameters

- **** (void)

#### Returns

void

### `OD_LectureDesEntrees`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `OD_ConfigAdresseIPetMAC`

- Type: **function**

**Summary:** (0x514B) cette fonction contient l'ordre direct permettant de d'écrire l'adresse IP et MAC en EEPROM

#### Parameters

- **** (void)

#### Returns

void

### `OD_DecontaminationAiguillePrelevement`

- Type: **function**

**Summary:** (0x5152) cette fonction contient l'ordre direct permettant de décontaminer l'aiguille de prélèvement

#### Parameters

- **** (void)

#### Returns

void

### `OD_MarcheArretReactifAncillaireEtExterieur`

- Type: **function**

**Summary:** (0x5153) cette fonction contient l'ordre direct permettant marche/arrêt de la gestion d'absence et volume des réactifs ancillaires et extérieurs

#### Parameters

- **** (void)

#### Returns

void

### `OD_MarcheArretPompageAutomatique`

- Type: **function**

**Summary:** (0x5154) cette fonction contient l'ordre direct permettant marche/arrêt du pompage automatique

#### Parameters

- **** (void)

#### Returns

void

### `OD_TraceStatERP`

- Type: **function**

**Summary:** (0x5162) Envoyer des informations de trace sur l'ERP


#### Returns

void

### `OD_ForcageSortieModeAutomatique`

- Type: **function**

**Summary:** (0x5166) cette fonction permet de forcer la sortie du mode automatique en cas de défaut grave

#### Parameters

- **** (void)

#### Returns

void

### `OD_RodageLaveurBancDeTest`

- Type: **function**

**Summary:** (0x5167) cette fonction contient l'ordre direct rodage des modules laveurs sur banc de test

#### Parameters

- **** (void)

#### Returns

void

### `OD_LireBOLaveur`

- Type: **function**

**Summary:** (0x5168) cette fonction contient l'ordre direct permettant de lire les états des BO laveur

#### Parameters

- **** (void)

#### Returns

void

### `OD_Cycle_Prel_Distri_Trigger`

- Type: **function**

**Summary:** (0x5169) cette fonction permet de faire un nombre de cycle paramétrable de prel / distri sur les trigger


#### Returns

void

### `OD_DecontaminationAppareil`

- Type: **function**

**Summary:** (0x516B) OD_DecontaminationAppareil

#### Parameters

- **** (void)

#### Returns

void

### `OD_Prel_Distri_Volume_Param`

- Type: **function**

**Summary:** (0x516C) cette fonction permet de prélever et distribuer un volume paramétrable dans une cuve (chargement/ejection inclus)


#### Returns

void

### `OD_Controle_Volume_Mort`

- Type: **function**

**Summary:** (0x5175) cette fonction permet de mesurer un volume non exploitable dans un contenant


#### Returns

void

### `OD_Lecture_Positions_Basses`

- Type: **function**

**Summary:** (0x5114) cette fonction retourne la butée basse d'un contenant (<=> volume mort). Si le contenant peut être utilisé dans 2 zones, les 2 valeurs sont retournées


#### Returns

void

### `OD_Caracterisation_Contenant`

- Type: **function**

**Summary:** (0x5177) cette fonction permet de définir les caractéristiques d'un contenant


#### Returns

void

### `OD_BancTest_BlocRefrig`

- Type: **function**

**Summary:** (0x5036) cette fonction sert au banc de test du bloc refrigéré


#### Returns

void

### `OD_Verif_Positionnement_XY`

- Type: **function**

**Summary:** (0x5178) cette fonction sert à vérifier le positionnement XY : le bras va au dessus de l'emplacement et descend à la hauteur de la cible de réglage


#### Returns

void

### `OD_Lecture_Parametrage_CAB_1`

- Type: **function**

**Summary:** (0x517C) cette fonction contient l'ordre direct lecture paramétrage du lecteur de codes à barres rack ech


#### Returns

void

### `OD_Lecture_Parametrage_CAB_2`

- Type: **function**

**Summary:** (0x5173) cette fonction contient l'ordre direct lecture paramétrage du lecteur de codes à barres rack reactif


#### Returns

void

### `OD_Descente_Aiguille`

- Type: **function**

**Summary:** (0x517E) cette fonction permet de descendre l'aiguille à une hauteur donnée pour un emplacement donné


#### Returns

void

### `OD_ActivationRotationPeriodique`

- Type: **function**

**Summary:** (0x5187) cette fonction contient l'ordre direct activation des rotations périodiques homogénéisation température liquide cuvette package thermique

#### Parameters

- **** (void)

#### Returns

void

### `OD_GestionCartographieCouronneReactionnelle`

- Type: **function**

**Summary:** (0x5188) cette fonction contient l'ordre direct gestion fonctionnement pour cartographie en température de la couronne réactionnelle avec des solutions de Rouge de Crésol

#### Parameters

- **** (void)

#### Returns

void

### `OD_Rincage_Apres_Bouchage_Aiguille`

- Type: **function**

**Summary:** (0x5200) cette fonction permet d'effectuer un rinçage après un bouchage d'aiguille


#### Returns

void

### `OD_Detection_Caillot_Question`

- Type: **function**

**Summary:** (0x5189) cette fonction d'interroger le détecteur de caillot


#### Returns

void

### `OD_Maintenance_JAVEL`

- Type: **function**

**Summary:** (0x5275) fonction permettant de réaliser la maintenance spécifique JAVEL de la fluidique puit de rinçage

#### Parameters

- **** (void)

#### Returns

void

### `OD_Modification_Etat_Fonctionnement_Chaine`

- Type: **function**

**Summary:** (0x5279) Cette fonction modifie l'état de fonctionnement de la chaine

#### Parameters

- **** (void)

#### Returns

void

### `OD_Test_BO_Platine_Analytique_i10`

- Type: **function**

**Summary:** (0x527D) cette fonction permet de tester le positionnement des BO du plateau


#### Returns

void

### `OD_Test_Reglage_Spectro`

- Type: **function**

**Summary:** (0x527A) fonction permettant de réaliser un autocontrole sans rotation du plateau (utilisé uniquement en prod)

#### Parameters

- **** (void)

#### Returns

void

### `OD_Nettoyage_Auto_Aiguille`

- Type: **function**

**Summary:** (0x527E) cette fonction permet de lancer la séquence de cleaning spécifique

#### Parameters

- **** (void)

#### Returns

void

### `OD_Prog_Temps_Xprep`

- Type: **function**

**Summary:** (0x5301) permet de programmer les temps xprep

#### Parameters

- **** (void)

#### Returns

void

**Details:**
cette fonction contient l'ordre direct gestion enregistrement informations pour essais CEM.

### `OD_TestSpecifique`

- Type: **function**

**Summary:** (0x5EEE) OD de test CEM TODO : retirer après


#### Returns

void

### `OD_TestSpecifique_2`

- Type: **function**

**Summary:** (0x5EEA)


#### Returns

void

### `OD_Fiab_bras_i20`

- Type: **function**

**Summary:** (0x5EEF) OD de fiabilite du bras NM, fonctionne avec le client windows associé pour récupérer les valeurs en direct dans un csv


#### Returns

void

### `OD_CommandeSortieToutOuRien`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

**Details:**
OD 0x5280 Permet de commander les entrées sorties de l'automates Les pompes et Electrovannes en SPI Les Pompes et les switchs en Tout ou rien

### `OD_LectureDesTensionsAutomates`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `OD_LectureDesEtatsActionneursToR`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `OD_Activation_Traceur_CAN_Sync`

- Type: **function**

**Summary:** (Ox5302) Permet d'activer la synchro periodique avec le soft de trace CAN Permet d'activer les traces de detection de niveau sur la tete

#### Parameters

- **** (void)

#### Returns

void

### `OD_Activation_Traces_Caillot_IT`

- Type: **function**

**Summary:** (Ox5283) Permet d'activer et desactiver les traces de valeurs de pression reçues via IT

#### Parameters

- **** (void)

#### Returns

void

### `OD_Test_Capteur_Pression`

- Type: **function**

**Summary:** 0x5303 permet de tester le capteur de presion PBC500

#### Parameters

- **** (void)

#### Returns

void

### `OD_Reglage_Position_Faisceau_SPECTRO`

- Type: **function**

**Summary:** (Ox5305) Permet de règler la position du faisceau du spectro par rapport à la cuvette

#### Parameters

- **** (void)

#### Returns

void

### `OD_VerifVolumeTamponResiduelLaveurImmuno`

- Type: **function**

**Summary:** (0x5306) cette fonction contient l'ordre direct permettant d'injécter et d'aspirer afin de vérifier le volume résiduel de liquide par un laveur immunologie

#### Parameters

- **** (void)

#### Returns

void

### `OD_Version_Logiciel_LCB`

- Type: **function**

**Summary:** (0x5307) cette fonction contient l'ordre direct permettant de relire les versions des soft embarqués dans les LCB de Newland


#### Returns

void

### `OD_Parametrage_Specifique_LCB`

- Type: **function**

**Summary:** (0x5308) cette fonction permet de modifier un parametre sur LCB


#### Returns

void

**Details:**
Echantillon/Réactif Réactif XPREP

### `OD_Test_Positionnement_Bras_XYZ`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `OD_Test_Deplacement_Bras_XYZ`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `OD_Detection_Niveau_Configurable`

- Type: **function**


#### Returns

void

### `OD_DetectionBulleCuvette`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `OD_MiseEnEvidence_AgitationFolle`

- Type: **function**

**Summary:** (0x5FFF)


#### Returns

void

