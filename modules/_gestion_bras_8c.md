# GestionBras.c

📄 Back to [Index](../index.md)

---

### `CONSIGNE_TEMPERATURE_PAR_DEFAUT`

- Type: **define**

### `Tab_Emplacement_Pos_Speciale_MK2`

- Type: **variable**


#### Returns

const OS_U16

### `Tab_Emplacement_Pos_Speciale_i20`

- Type: **variable**


#### Returns

const OS_U16

### `Tab_Contenant`

- Type: **variable**


#### Returns

S_CONTENANT

### `n_Tab_Intervalle_Inter_Rack_MK2`

- Type: **variable**


#### Returns

const OS_U16

### `sG_Reception_Travail_Bras`

- Type: **variable**


#### Returns

S_ANALYSE_BRAS

### `sG_Retour_Redemarrage_Bras`

- Type: **variable**


#### Returns

S_RETOUR_REDEMARRAGE_BRAS

### `sG_Retour_Bras`

- Type: **variable**


#### Returns

S_RETOUR_BRAS

### `sG_Sema_TableTraceCommune`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_ContexteBras`

- Type: **variable**


#### Returns

S_CONTEXTEBRAS

### `sG_InformationBras`

- Type: **variable**


#### Returns

S_INFORMATIONBRAS

### `sG_ContexteChaine`

- Type: **variable**


#### Returns

S_CONTEXTECHAINE

### `sG_Tache_Bras`

- Type: **variable**


#### Returns

OS_TASK

### `sG_Tache_Mvt_X`

- Type: **variable**


#### Returns

OS_TASK

### `sG_Tache_Mvt_Y`

- Type: **variable**


#### Returns

OS_TASK

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16 szG_Pile_Tache_Bras[TAILLE_PILE_TACHE_BRAS]

### `sG_Sema_Reception_Travail_Bras`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrContexteBras`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrInformationBras`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesTransitionEchantillonChaine`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Sema_Indic_Pompe_Aspiration_Puits_Allume`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Sema_Redemarrage_Bras`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Sema_Retour_Bras`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRPompeDecontaminantSpec`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrContexteChaine`

- Type: **variable**


#### Returns

OS_RSEMA

### `SECTION_SRAM2`

- Type: **variable**


#### Returns

S_PARAMETRESRINCAGEAIGUILLEBRAS sG_TabParametresRincageAiguilleBras[NBRINCAGEPARAMETRABLEAIGUILLEBRAS]

### `SECTION_BACKUP_RAM`

- Type: **variable**


#### Returns

S_PARAMETRESRINCAGEAIGUILLEBRAS sG_TabParametresRincageAiguilleBras_sauvegarde[NBRINCAGEPARAMETRABLEAIGUILLEBRAS]

### `sG_SemaRAccesTabParametresRincageAiguilleBras`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_IndicateurDil1EnCours`

- Type: **variable**


#### Returns

OS_U8

### `cG_IndicateurDil2EnCours`

- Type: **variable**


#### Returns

OS_U8

### `cG_IndicPrepaEffectueeAvantDistrib`

- Type: **variable**


#### Returns

OS_U8

### `cG_IndicPrelCuvetteEffectueAvantDistrib`

- Type: **variable**


#### Returns

OS_U8

### `cG_IndicPriseFlushEffectueeAvantDistrib`

- Type: **variable**


#### Returns

OS_U8

### `sG_Retour_Bras_Via_Plateau_Pour_Dilution`

- Type: **variable**


#### Returns

S_INDICATEUR_RETOUR_PIPETAGE

### `sG_Parametre_Reglage`

- Type: **variable**


#### Returns

S_PARAMETRE_REGLAGE

### `sG_Parametre_Decalage_Module_Sedimentation`

- Type: **variable**


#### Returns

S_PARAMETRE_DECALAGE_MODULE_SEDIMENTATION

### `cG_IndicateurBouclerConnexionChaine`

- Type: **variable**


#### Returns

OS_U8

### `cG_IndicateurDemandePrelevementEchantillonChaine`

- Type: **variable**


#### Returns

OS_U8

### `cG_Indic_Ecriture_Souhaitee_Info_Prelevement`

- Type: **variable**


#### Returns

OS_U8

### `cG_Memo_Type_Trace_Info_Prelevement`

- Type: **variable**


#### Returns

OS_U8

### `sG_SemaRAcces_Str_Gestion_Position_Bulle_Air`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Gestion_Position_Bulle_Air`

- Type: **variable**


#### Returns

S_GESTION_POSITION_BULLE_AIR

### `sG_SemaRAcces_Str_Gestion_Modulation_Bulle_Avant_Prel_Ech`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Gestion_Modulation_Bulle_Avant_Prel_Ech`

- Type: **variable**


#### Returns

S_GESTION_MODULATION_BULLE_AVANT_PREL_ECH

### `sG_Version_Soft_Tete`

- Type: **variable**


#### Returns

VERSION_SOFT_TETE

### `sG_SemaRAcces_Str_Version_Soft_Tete`

- Type: **variable**


#### Returns

OS_RSEMA

### `g_amplitude_x`

- Type: **variable**


#### Returns

OS_U16

### `g_amplitude_y`

- Type: **variable**


#### Returns

OS_U16

### `Creation_SemaR_Bras`

- Type: **function**

**Summary:** Cette fonction permet de crÃ©er les sÃ©maphores pour le bras.


#### Returns

void

### `InitStrContexteBras`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de contexte module bras.

#### Parameters

- **** (void)

#### Returns

void

### `InitContexteBrasAucunDefaut`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de contexte module bras si aucun dÃ©faut.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrInformationBras`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure d'information module bras.

#### Parameters

- **** (void)

#### Returns

void

### `InitParametresRincageAiguilleBras`

- Type: **function**

**Summary:** cette fonction permet d'initialiser une structure paramÃ¨tres rinÃ§age aiguille bras.

#### Parameters

- **e_NumeroRincageExploite** (enum e_Type_Rincage)

#### Returns

void

**Details:**
e_NumeroRincageExploite

### `InitStrContexteChaine`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de contexte de la chaine.

#### Parameters

- **** (void)

#### Returns

void

### `RetourEtatChaine`

- Type: **function**

**Summary:** cette fonction permet de rÃ©cupÃ©rer l'Ã©tat de fonctionnement la chaine

#### Parameters

- **** (void)

#### Returns

enum e_EtatFctModule

### `RetourPresenceChaine`

- Type: **function**

**Summary:** cette fonction retourne VRAI si l'automate est chaine, FAUX sinon.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `InitialisationBras`

- Type: **function**

**Summary:** permet l'initialisation du module bras


#### Returns

void

### `Lance_Ordre_Mouvement_Z`

- Type: **function**

**Summary:** place le message dans la queue du mouvement Z et attand sa rÃ©ponse. La fonction modifie la structure d'Ã©tat du bras ainsi que la structure d'information Bras

#### Parameters

- **s_message_Z** (S_MESSAGE_TO_DILUTEUR *)

#### Returns

OS_U8

**Details:**
s_message_Z

### `Recuperation_Version_Soft_Tete`

- Type: **function**

**Summary:** cette fonction permet de rÃ©cuperer la version soft du bras. cette version est enregistrÃ©e dans la structure globale VERSION_SOFT_TETE sG_Version_soft_tete. La rÃ©cupÃ©ration de la version soft ne se met Ã  jour qu'une fois si les valeurs de version et rÃ©vision sont Ã  0.

#### Parameters

- **** (void)

#### Returns

void

### `agiterParVibration`

- Type: **function**

**Summary:** paramÃ¨tre la distance Ã  parcourir par vibration

#### Parameters

- **l_cible** (OS_U32)
- **n_vitesse** (OS_U16)
- **n_acceleretation** (OS_U16)

#### Returns

void

**Details:**
l_cible        n_vitesse        n_acceleretation

### `AllerPosition_Z`

- Type: **function**

**Summary:** paramÃ¨tre le mvt z (mode, amplitude, dÃ©tection niveau...) et dÃ©clenche les mvts. Elle attend ensuite la fin de mvt

#### Parameters

- **n_altitude_cible** (OS_U16)
- **n_altitude_debut_detection** (OS_U16)
- **n_detection_liquide** (OS_U8)
- **n_hauteur_detection** (OS_U16 *)
- **n_vitesse** (OS_U16)
- **n_frequence_basse** (OS_U16)
- **n_SeuilSensibiliteEntree** (OS_U16)
- **n_SeuilSensibiliteSortie** (OS_U16)

#### Returns

void

**Details:**
n_altitude_cible        n_altitude_debut_detection        n_detection_liquide        n_hauteur_detection        n_vitesse        n_frequence_basse        n_SeuilSensibiliteEntree        n_SeuilSensibiliteSortie

### `Mvt_Bras_Autorise_Avec_Capot`

- Type: **function**

**Summary:** cette fonction indique si un mvt du bras peut Ãªtre effectuÃ© par rapport Ã  l'Ã©tat du capot et du mode SAV


#### Returns

OS_U8

### `OrigineTete`

- Type: **function**

**Summary:** permet de lancer l'origine Z puis l'origine agitateur Z puis la regulation Ã  42Â°C

#### Parameters

- **** (void)

#### Returns

void

### `OrigineAgitation`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `ChauffageAiguille`

- Type: **function**

**Summary:** cette fonction programme la tÃªte avec une consigne fixe par dÃ©faut ou coupe le pre chauffage.

#### Parameters

- **c_MarcheArret** (OS_U8)
- **n_Consigne** (OS_U16)

#### Returns

void

**Details:**
c_MarcheArret        n_Consigne

### `Init_Apres_Desactivation_Courant_Moteur`

- Type: **function**

**Summary:** cette fonction permet de faire une sequence d'init si la bulle a Ã©tÃ© ouverte pour un appareil avec verrouillage


#### Returns

void

### `Donne_Etat_Fonctionnement_Bras`

- Type: **function**

**Summary:** cette fonction permet de retourner l'Ã©tat de fonctionnement bras.

#### Parameters

- **** (void)

#### Returns

enum e_EtatFctModule

### `Donne_Etat_Sequence_Bras`

- Type: **function**

**Summary:** cette fonction permet de retourner l'Ã©tat de sÃ©quence du bras.

#### Parameters

- **** (void)

#### Returns

enum e_EtatSeqBras

### `Origine`

- Type: **function**

**Summary:** effectue une recherche d'origine pour les axes x et y


#### Returns

void

### `Ordre_Direct_Bras`

- Type: **function**

**Summary:** Lance un ordre direct bras.

#### Parameters

- **s_analyse_bras** (S_ANALYSE_BRAS *)

#### Returns

void

**Details:**
s_analyse_bras

### `Attente_Fin_Sequence_Bras`

- Type: **function**

**Summary:** cette fonction attend la fin d'une execution du bras


#### Returns

void

### `Donne_Defaut_Axe_X`

- Type: **function**

**Summary:** cette fonction retourne les dÃ©fauts en cours sur l'axe X (0 si pas de dÃ©faut)


#### Returns

enum e_DefautBras

### `Donne_Defaut_Axe_Y`

- Type: **function**

**Summary:** cette fonction retourne les dÃ©fauts en cours sur l'axe Y (0 si pas de dÃ©faut)


#### Returns

enum e_DefautBras

### `Donne_Defaut_Axe_Z`

- Type: **function**

**Summary:** cette fonction retourne les dÃ©fauts en cours sur l'axe Z (0 si pas de dÃ©faut)


#### Returns

enum e_DefautBras

### `Donne_Defaut_Diluteur`

- Type: **function**

**Summary:** cette fonction retourne les dÃ©fauts diluteurs (0 si pas de dÃ©faut)


#### Returns

enum e_DefautBras

### `DonneMotifDefautBras`

- Type: **function**

**Summary:** cette fonction retourne les motifs de dÃ©faut du bras (0 si pas de dÃ©faut).

#### Parameters

- **** (void)

#### Returns

enum e_DefautBras

### `Donne_Freq_Basse_Z_Standard`

- Type: **function**

**Summary:** cette fonction retourne la freq basse standard Z


#### Returns

OS_U16

### `Donne_Freq_Basse_Z_Echantillon`

- Type: **function**

**Summary:** cette fonction retourne la freq basse du mvt Z pour le prel d'un Ã©chantillon


#### Returns

OS_U16

### `AspirerBulleApresRincage`

- Type: **function**

**Summary:** Aspiration d'une bulle apres le rincage en debut de cycle du bras.

#### Parameters

- **n_VolumeBulle** (OS_U16)

#### Returns

void

**Details:**
n_VolumeBulle

### `Attend_Reponse_Diluteur`

- Type: **function**

**Summary:** Attend la rÃ©ponse diluteur (lancÃ© par la fonction lance_ordre_diluteur. La fonction modifie la structure d'Ã©tat du bras.

#### Parameters

- **c_AttendreDIl1** (OS_U8)
- **c_AttendreDil2** (OS_U8)

#### Returns

void

**Details:**
c_AttendreDIl1        c_AttendreDil2

### `Lance_Ordre_Diluteur`

- Type: **function**

**Summary:** place le message dans la queue du diluteur

#### Parameters

- **s_message_dil1** (S_MESSAGE_TO_DILUTEUR *)
- **s_message_dil2** (S_MESSAGE_TO_DILUTEUR *)

#### Returns

void

**Details:**
s_message_dil1        s_message_dil2

### `AllerPosition_XY`

- Type: **function**

**Summary:** paramÃ¨tre les mvts x et y (mode, amplitude, correction...) et dÃ©clenche les mvts. Elle attend ensuite les fins de mvts

#### Parameters

- **n_emplacement** (OS_U16)
- **n_DecalageY** (OS_U8)
- **n_DecalageX** (OS_I16)

#### Returns

void

**Details:**
n_emplacement        n_DecalageY        n_DecalageX

### `Init_Codeur`

- Type: **function**

**Summary:** cette fonction permet d'initialiser le composant codeur

#### Parameters

- **e_Axe_Bras** (enum e_NumAxeCommandeFPGA)

#### Returns

void

**Details:**
e_Axe_Bras

### `Verifie_Coherence_Position_Avec_Valeur_Codeur`

- Type: **function**

**Summary:** cette fonction permet de vÃ©rifier la position thÃ©orique du bras par rapport Ã  la position codeur Permet un temps de stabilisation de 20ms et une tolÃ©rance de positionnement de TOLERANCE_DEFAUT_CODEUR Une trace est ajoutÃ©e si un dÃ©faut est detectÃ©. EntrÃ©es :


#### Returns

void

### `Verifie_Position_Codeur_et_Modifie`

- Type: **function**

**Summary:** cette fonction vÃ©rifie la valeur du codeur et modifie si nÃ©cessaire la position X et Y du bras


#### Returns

void

### `ConvertitIndex_PosXY`

- Type: **function**

**Summary:** cette fonction permet de convertir l'index de position x y

#### Parameters

- **n_index** (OS_U16)
- **n_x** (OS_U16 *)
- **n_y** (OS_U16 *)

#### Returns

void

**Details:**
n_index        n_x        n_y

### `ConvertitIndex_PosXY_MK2`

- Type: **function**

**Summary:** cette fonction convertit l'index des positions pour i10

#### Parameters

- **n_index** (OS_U16)
- **n_x** (OS_U16 *)
- **n_y** (OS_U16 *)

#### Returns

void

**Details:**
n_index        n_x        n_y

### `ConvertitIndex_PosXY_i20`

- Type: **function**

**Summary:** cette fonction convertit l'index des positions pour l'i20

#### Parameters

- **n_index** (OS_U16)
- **n_x** (OS_U16 *)
- **n_y** (OS_U16 *)

#### Returns

void

**Details:**
n_index        n_x        n_y

### `Ajuste_Volume_Avec_Planeite_Portoir_Reactif`

- Type: **function**

**Summary:** cette fonction permet d'ajuster le niveau du volume mort en fonction de la planÃ©itÃ© du portoir rÃ©actif 1

#### Parameters

- **n_emplacement** (OS_U16)
- **n_niveau** (OS_U16 *)

#### Returns

void

**Details:**
n_emplacement        n_niveau

### `Ajuste_Volume_Avec_Planeite_Portoir2_Reactif`

- Type: **function**

**Summary:** Cette fonction permet d'ajuster le niveau du volume mort en fonction de la planÃ©itÃ© du portoir rÃ©actif 2.

#### Parameters

- **n_emplacement** (OS_U16)
- **n_niveau** (OS_U16 *)

#### Returns

void

**Details:**
Uniquement i20   n_emplacement        n_niveau

### `Attente_Fermeture_Tiroir_Reactif_Et_Verrouillage`

- Type: **function**

**Summary:** cette fonction attend la fermeture du tiroir rÃ©actif et le verrouille


#### Returns

void

### `Amorcage`

- Type: **function**

**Summary:** rÃ©alise l'amorÃ§age du bras par les diluteurs

#### Parameters

- **c_IndicAmorcageDesorb** (OS_U8)
- **c_Indic_Verif_Pres_Liq_Systeme** (OS_U8)
- **c_Indic_Forcage_Demande_Amorcage** (OS_U8)

#### Returns

void

**Details:**
c_IndicAmorcageDesorb        c_Indic_Verif_Pres_Liq_Systeme        c_Indic_Forcage_Demande_Amorcage

### `Redemarrage_Bras`

- Type: **function**

**Summary:** permet de rÃ©dÃ©marrer le bras aprÃ¨s un dÃ©faut


#### Returns

void

### `Lance_Ordre_Diluteur_Et_Attend_Reponse`

- Type: **function**

**Summary:** place le message dans la queue du diluteur et attand sa rÃ©ponse. La fonction modifie la structure d'Ã©tat du bras

#### Parameters

- **s_message_dil1** (S_MESSAGE_TO_DILUTEUR *)
- **s_message_dil2** (S_MESSAGE_TO_DILUTEUR *)

#### Returns

void

**Details:**
s_message_dil1        s_message_dil2

### `AspirerPuisEjecterContenuPSR`

- Type: **function**

**Summary:** Aspirer et ejecter le contenu des PSR.

#### Parameters

- **** (void)

#### Returns

void

### `Preleve_Echantillon`

- Type: **function**

**Summary:** gÃ¨re le prÃ©lÃ¨vement d'un Ã©chantillon

#### Parameters

- **s_pipetage_ech** (S_PARAM_PIPETAGE_BRAS *)
- **s_indic_pipetage** (S_INDICATEUR_RETOUR_PIPETAGE *)
- **c_IndicateurPipetageLentISE** (OS_U8)
- **n_VolumeAPrelever** (OS_U16)
- **n_VolumeExtraBulle** (OS_U16)

#### Returns

void

**Details:**
s_pipetage_ech        s_indic_pipetage        c_IndicateurPipetageLentISE        n_VolumeAPrelever        n_VolumeExtraBulle

### `Calcul_Volume_Contenant`

- Type: **function**

**Summary:** permet de calculer le volume dans un contenant

#### Parameters

- **n_hauteur_detection** (OS_U16)
- **e_index_contenant** (enum e_Contenant)
- **n_volume_mort** (OS_U16)

#### Returns

OS_U32

**Details:**
n_hauteur_detection        e_index_contenant        n_volume_mort

### `Donne_Vitesse_Avec_Selecteur_Aspiration`

- Type: **function**

**Summary:** Cette fonction retourne une vitesse en fonction du selecteur de vitesse.

#### Parameters

- **e_Selecteur** (enum e_SelecteurVitessePrelevement)

#### Returns

OS_U16

**Details:**
e_Selecteur

### `Donne_Seuil_Pression_Prelevement`

- Type: **function**

**Summary:** cette fonction retourne les seuils de pression pour un prel avec detection de caillot

#### Parameters

- **e_Selecteur** (enum e_SelecteurVitessePrelevement)
- **n_Volume** (OS_U16)
- **n_seuil_absolu** (OS_I16 *)
- **n_seuil_moyenne** (OS_I16 *)

#### Returns

void

**Details:**
e_Selecteur        n_Volume        n_seuil_absolu        n_seuil_moyenne

### `MAJ_Info_Bras_Indicateur_Pression`

- Type: **function**

**Summary:** cette fonction met Ã  jour les champs de la structure d'information avec les donnÃ©es de pression IMPORTANT : le sÃ©maphore est Ã  prendre par la tache appelante


#### Returns

void

### `InjectionCuve`

- Type: **function**

**Summary:** injecte la solution dans la cuve

#### Parameters

- **n_emplacement** (OS_U16)
- **n_VolumeAInjecter** (OS_U16)
- **pts_TravailBras** (S_ANALYSE_BRAS *)
- **n_Volume_Derniere_Bulle_Avant_Distri** (OS_U16)

#### Returns

void

**Details:**
n_emplacement        n_VolumeAInjecter        pts_TravailBras        n_Volume_Derniere_Bulle_Avant_Distri

### `Donne_Vitesse_Avec_Selecteur_Distribution`

- Type: **function**

**Summary:** Cette fonction retourne une vitesse en fonction du selecteur de vitesse.

#### Parameters

- **e_Selecteur** (enum e_SelecteurVitessePrelevement)

#### Returns

OS_U16

**Details:**
e_Selecteur

### `Donne_Seuil_Pression_Distribution`

- Type: **function**

**Summary:** cette fonction retourne les seuils de pression pour une distri avec controle de la pression

#### Parameters

- **e_Selecteur** (enum e_SelecteurVitessePrelevement)
- **n_Volume** (OS_U16)
- **n_seuil_absolu** (OS_I16 *)
- **n_seuil_moyenne** (OS_I16 *)
- **n_Volume_Derniere_Bulle_Avant_Distri** (OS_U16)

#### Returns

void

**Details:**
e_Selecteur        n_Volume        n_seuil_absolu        n_seuil_moyenne        n_Volume_Derniere_Bulle_Avant_Distri

### `Calcul_Modulation_Volume_Bulle_Air_Avant_Prel_Echantillon`

- Type: **function**

**Summary:** cette fonction permet de calculer la modulation volume bulle d'air avant prÃ©lÃ¨vement Ã©chantillon en fonction des positions critiques partie haute bulle d'air en haut du raccord aiguille et partie basse bulle d'air en bas du rÃ©chauffeur. Il est impÃ©ratif que le volume de la bulle d'air initiale soit au-delÃ  de 6 ÂµL.

#### Parameters

- **ptc_Volume_Bulle_Avant_Prel_Echantillon** (OS_U8 *)

#### Returns

void

**Details:**
ptc_Volume_Bulle_Avant_Prel_Echantillon

### `Rincage`

- Type: **function**

**Summary:** cette fonction permet d'effectuer le rinÃ§age appropriÃ© de l'aiguille de du bras.

#### Parameters

- **e_type_rincage** (enum e_Type_Rincage)
- **n_VolumeDecontaminantSpecifiqueCalcule** (OS_U16)
- **n_TamponAirApresRincage** (OS_U16)
- **c_indic_desorb_prerincage** (OS_U8 *)

#### Returns

void

**Details:**
e_type_rincage        n_VolumeDecontaminantSpecifiqueCalcule        n_TamponAirApresRincage        c_indic_desorb_prerincage

### `RincageNormalParametrable`

- Type: **function**

**Summary:** cette fonction permet d'effectuer un rinÃ§age normal paramÃ©trable.

#### Parameters

- **c_IndicRincageFinal** (OS_U8)
- **c_IndicMouvPositionBrasDansPuit** (OS_U8)
- **c_NbPulseRincage** (OS_U8)
- **n_TamponAirApresRincage** (OS_U16)

#### Returns

OS_U8

**Details:**
c_IndicRincageFinal        c_IndicMouvPositionBrasDansPuit        c_NbPulseRincage        n_TamponAirApresRincage

### `Tache_Bras`

- Type: **function**

**Summary:** fonction principale de la tÃ¢che bras ; en attente d'evt


#### Returns

void

### `Prise_Flush`

- Type: **function**

**Summary:** cette fonction permet de pÃ©lever du flush

#### Parameters

- **n_volume_flush** (OS_U16)
- **n_volume_extrabulle** (OS_U16)

#### Returns

void

**Details:**
n_volume_flush        n_volume_extrabulle

### `Prelevement_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet de prÃ©lever un volume d'Ã©chantillon extrait dans le module sÃ©dimentation.

#### Parameters

- **pts_Travail_Bras** (S_ANALYSE_BRAS *)
- **pts_indic_pipetage** (S_INDICATEUR_RETOUR_PIPETAGE *)
- **c_Indic_Verif_Info_Cuvette** (OS_U8)
- **n_VolumeAPrelever** (OS_U16)
- **n_VolumeExtraBulle** (OS_U16)

#### Returns

void

**Details:**
pts_Travail_Bras        pts_indic_pipetage        c_Indic_Verif_Info_Cuvette        n_VolumeAPrelever        n_VolumeExtraBulle

### `PrelevementCuve`

- Type: **function**

**Summary:** effectue le prÃ©lÃ¨vement d'un volume de solution dans la cuve

#### Parameters

- **n_volume** (OS_U16)
- **n_emplacement** (OS_U16)
- **s_indic_pipetage** (S_INDICATEUR_RETOUR_PIPETAGE *)
- **c_IndicateurPipetageLentISE** (OS_U8)
- **c_code_barres_ech** (OS_I8 *)
- **c_code_barres_dil** (OS_I8 *)
- **c_IndicateurVerifInfoDilution** (OS_U8)
- **n_VolumeEchDilutionCuvetteSource** (OS_U16)
- **n_VolumeDiluantDilutionCuvetteSource** (OS_U16)
- **n_VolumeEchDilutionCuvetteCourante** (OS_U16)
- **n_VolumeDiluantDilutionCuvetteCourante** (OS_U16)
- **n_NumeroCuveDilution** (OS_U16)
- **e_NatureDiluant** (enum e_GestStructProtocoleNatureDiluant)
- **e_TypeProduit** (enum e_GestStructTypeProduit)
- **n_VolumeExtraBulle** (OS_U16)
- **e_SelecteurVitesse** (enum e_SelecteurVitessePrelevement)

#### Returns

void

**Details:**
n_volume        n_emplacement        s_indic_pipetage        c_IndicateurPipetageLentISE        c_code_barres_ech        c_code_barres_dil        c_IndicateurVerifInfoDilution        n_VolumeEchDilutionCuvetteSource        n_VolumeDiluantDilutionCuvetteSource        n_VolumeEchDilutionCuvetteCourante        n_VolumeDiluantDilutionCuvetteCourante        n_NumeroCuveDilution        e_NatureDiluant        e_TypeProduit        n_VolumeExtraBulle        e_SelecteurVitesse

### `EtablirOrdreLiquideAPreleverPipetageBras`

- Type: **function**

**Summary:** cette fonction permet d'Ã©tablir l'ordre des liquides Ã  prÃ©lever lors d'une phase de pipetage du bras.

#### Parameters

- **pts_TabOrdreLiquideAPrelever** (S_ORDRELIQUIDEAPRELEVER *)
- **c_NbMaximumLiquideAPrelever** (OS_U8)
- **pts_ParamActionBras** (S_ANALYSE_BRAS *)

#### Returns

OS_U8

**Details:**
pts_TabOrdreLiquideAPrelever        c_NbMaximumLiquideAPrelever        pts_ParamActionBras

### `Preleve_Reactif`

- Type: **function**

**Summary:** gÃ¨re le prÃ©lÃ¨vement d'un rÃ©actif

#### Parameters

- **s_pipetage_reactif** (S_PARAM_PIPETAGE_BRAS *)
- **n_VolumeAPrelever** (OS_U16)
- **n_VolumeExtraBulle** (OS_U16)
- **s_indic_pipetage** (S_INDICATEUR_RETOUR_PIPETAGE *)
- **c_Volume_Bulle_Apres_Reactif** (OS_U8)

#### Returns

void

**Details:**
s_pipetage_reactif        n_VolumeAPrelever        n_VolumeExtraBulle        s_indic_pipetage        c_Volume_Bulle_Apres_Reactif

### `LirePresenceLiquide`

- Type: **function**

**Summary:** cette fonction relit la valeur de l'indicateur de prÃ©sence dans de liquide qui est stockÃ© dans la structure

#### Parameters

- **** (void)

#### Returns

void

### `Donne_Etat_Indicateur_Amorcage_LiqSyst_Bras`

- Type: **function**

**Summary:** cette fonction permet de retourner l'Ã©tat de l'indicateur d'amorÃ§age


#### Returns

OS_U8

### `Donne_Etat_Indicateur_Amorcage_DSORB_Bras`

- Type: **function**

**Summary:** cette fonction permet de retourner l'Ã©tat de l'indicateur d'amorÃ§age


#### Returns

OS_U8

### `Donne_Parametres_Rincage_Fonction_Type_Rincage`

- Type: **function**

**Summary:** cette fonction permet de recuperer les parametres d'un rincage en fonction de son type

#### Parameters

- **s_ParametresRincage** (S_PARAMETRESRINCAGEAIGUILLEBRAS *)
- **e_type_rincage** (enum e_Type_Rincage)

#### Returns

void

**Details:**
s_ParametresRincage        e_type_rincage

### `InitParamMelangeBiochimie`

- Type: **function**

**Summary:** cette fonction permet d'initialiser les paramÃ¨tres par dÃ©faut de mÃ©lange en cuvette pour la biochimie.

#### Parameters

- **pts_ParametreHomogeneisation** (S_PARAMETREHOMOGENEISATION *)
- **n_VolumeAspirationRejet** (OS_U16)

#### Returns

void

**Details:**
pts_ParametreHomogeneisation        n_VolumeAspirationRejet

### `Mouvement_X`

- Type: **function**

**Summary:** fonction principale de la tache mvt x ; lance le mvt en x et traite la structure de fin de mvt


#### Returns

void

### `Mouvement_Y`

- Type: **function**

**Summary:** fonction principale de la tache mvt y ; lance le mvt en y et traite la structure de fin de mvt


#### Returns

void

### `NettoyerLaveursDsorb`

- Type: **function**

**Summary:** cette fonction lance l'opÃ©ration de nettoyage des laveurs au DSORB

#### Parameters

- **** (void)

#### Returns

void

### `PreleverDsorbAvecBras`

- Type: **function**

**Summary:** cette fonction permet de prelever x ÂµL de DSORB a l'aide du bras.

#### Parameters

- **c_indic_desorb_prerincage** (OS_U8 *)

#### Returns

void

**Details:**
c_indic_desorb_prerincage

### `AjouterTraceBras`

- Type: **function**

**Summary:** Cette fonction permet d'ajouter les info bras dans le tableau commun de traces.

#### Parameters

- **c_IndicTypeDeTrace** (OS_U8)
- **n_Argument1** (OS_U16)
- **n_Argument2** (OS_U16)
- **n_Argument3** (OS_U16)
- **n_Argument4** (OS_U16)

#### Returns

void

**Details:**
cG_Indic_Ecriture_Souhaitee_Info_Prelevement Ã  VRAI Optimie la taille des infos prÃ©lÃ¨vement   c_IndicTypeDeTrace        n_Argument1        n_Argument2        n_Argument3        n_Argument4

### `Envoi_base_de_temps_Traceur_CAN`

- Type: **function**

**Summary:** envoie la base de temps courante au soft traceur CAN


#### Returns

void

### `Activation_Traces_Det_Niv_Tete`

- Type: **function**

**Summary:** active les traces de detection de la tete Necessite un renvoi de cette commande a chaque reset de la tete pour garder les traces actives car pas de mÃ©moire non volatile dans la tete


#### Returns

void

