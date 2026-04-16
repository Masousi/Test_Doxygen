# GestCommuneAxes.h

📄 Back to [Index](../index.md)

---

### `TAILLE_PILE_TACHE_COURANT`

- Type: **define**

### `EVT_COURANT_REPOS`

- Type: **define**

### `EVT_COURANT_MOUV`

- Type: **define**

### `TIMEOUT_COURANTFORT_MS`

- Type: **define**

### `FREQUENCECOMMANDEACTIONNEURPERIPH`

- Type: **define**

### `FREQUENCECOMMANDESPECACTIONNEURPERIPH`

- Type: **define**

### `FREQUENCECOMMANDESPECLENTEACTIONNEURPERIPH`

- Type: **define**

### `INITEVTTCBTACHELANCEMOUVAXE`

- Type: **define**

### `INITPTTCBTACHELANCEMOUVAXE`

- Type: **define**

### `INITAMPLITUDEAXE`

- Type: **define**

### `INITFBAXE`

- Type: **define**

### `INITFHAXE`

- Type: **define**

### `INITNBDECELERAXE`

- Type: **define**

### `INITACCELERATIONAXE`

- Type: **define**

### `INITMODEAXE`

- Type: **define**

### `INITPOINTCORRPENETRATIONAXE`

- Type: **define**

### `INITECRDIRECTECNAAXE`

- Type: **define**

### `INITTIMEOUTMOUVAXE`

- Type: **define**

### `INITCOURANTREPOS`

- Type: **define**

### `INITCOURANTACTIF`

- Type: **define**

### `INITETATAXE`

- Type: **define**

### `INITAMPLITUDERESTANTEAXE`

- Type: **define**

### `INITVALACTUELLECNAAXE`

- Type: **define**

### `INITAMPLITUDEDEGAGEMENTAXE`

- Type: **define**

### `INITTIMEOUTDEGAGEMENTAXE`

- Type: **define**

### `COEFFMULTIMEOUTMOUVAXEMS`

- Type: **define**

### `COEFFCALCULMVTDIZAINEMS`

- Type: **define**

### `CALCULTIMEOUTMVTPROFILRECTANGULAIRESANSMARGE`

- Type: **define**

#### Parameters

- **** ()
- **** ()
### `CALCULTIMEOUTMVTPROFILRECTANGULAIREAVECMARGE`

- Type: **define**

#### Parameters

- **** ()
- **** ()
### `CALCULTIMEOUTMVTPROFILRECTANGULAIREAVECMARGE50POUR100`

- Type: **define**

#### Parameters

- **** ()
- **** ()
### `ATTENTEINTERMOUVEMENTRECHERCHEORIGINE`

- Type: **define**

### `MOUVEMENTRECHERCHEORIGINE`

- Type: **define**

### `MOUVEMENTSTANDARD`

- Type: **define**

### `e_EtatDeroulMouvementAxe`

- Type: **enum**


#### Returns



### `e_TypeRampeAxe`

- Type: **enum**


#### Returns



### `sG_TabEvtPtTCBTacheLanceMouvAxe`

- Type: **variable**


#### Returns

S_EVTPTTCBTACHEGENEVT

### `sG_TabGestMouvStandardAxe`

- Type: **variable**


#### Returns

S_GESTMOUVSTANDARDAXE

### `sG_TabGestMouvRechOrigAxe`

- Type: **variable**


#### Returns

S_GESTMOUVRECHORIGAXE

### `sG_Tache_Courant_X`

- Type: **variable**


#### Returns

OS_TASK

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16 szG_Pile_Tache_Courant_X[TAILLE_PILE_TACHE_COURANT]

### `sG_Tache_Courant_Y`

- Type: **variable**


#### Returns

OS_TASK

### `sG_Tache_Courant_P`

- Type: **variable**


#### Returns

OS_TASK

### `sG_Tache_Courant_Dil_Pre`

- Type: **variable**


#### Returns

OS_TASK

### `n_lastamplitudeGlobalex`

- Type: **variable**


#### Returns

OS_U16

### `n_lastamplitudeGlobaley`

- Type: **variable**


#### Returns

OS_U16

### `sG_config_courant_Xprep`

- Type: **variable**


#### Returns

S_CONFIGCOURANTAXE_XPREP

### `cG_ModeXStabLongue`

- Type: **variable**


#### Returns

OS_U8

### `InitStrEvtPtTCBTacheLanceMouvAxe`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure événement et pointeur sur le TCB (Task Control Block) des tâches associées au lancement de mouvements sur les axes.

#### Parameters

- **pts_EvtPtTCBTacheLanceMouvAxe** (S_EVTPTTCBTACHEGENEVT *)

#### Returns

void

**Details:**
pts_EvtPtTCBTacheLanceMouvAxe

### `InitStrParamMouvStandardAxe`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser une structure de paramètres mouvement standard sur un axe.

#### Parameters

- **pts_ParamMouvStandardAxe** (S_PARAMMOUVSTANDARDAXE *)
- **c_itera** (OS_U8)

#### Returns

void

**Details:**
pts_ParamMouvStandardAxe

### `InitStrParamRetourMouvAxe`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser une structure de paramètres en retour mouvement sur un axe.

#### Parameters

- **pts_ParamRetourMouvAxe** (S_PARAMRETOURMOUVAXE *)

#### Returns

void

**Details:**
pts_ParamRetourMouvAxe

### `InitStrGestMouvStandardAxe`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser une structure de gestion d'un mouvement standard sur un axe.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)
- **c_itera** (OS_U8)

#### Returns

void

**Details:**
pts_GestMouvStandardAxe

### `InitStrConfDriver`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser une structure de configuration SPI.

#### Parameters

- **pts_ParamMouvStandardAxe** (S_PARAMMOUVSTANDARDAXE *)

#### Returns

void

**Details:**
pts_ParamMouvStandardAxe

### `InitStrGestMouvRechOrigineAxe`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser une structure de gestion d'un mouvement de recherche origine sur un axe.

#### Parameters

- **pts_GestMouvRechOrigineAxe** (S_GESTMOUVRECHORIGAXE *)
- **c_itera** (OS_U8)

#### Returns

void

**Details:**
pts_GestMouvRechOrigineAxe

### `InitGestCommuneAxes`

- Type: **function**

**Summary:** Cette fonction permet d'effectuer les initialisations concernant la gestion commune des axes.

#### Parameters

- **** (void)

#### Returns

void

### `ConfCourantReposLaveurInjection`

- Type: **function**

**Summary:** Permet de configurer le courant de repos des laveurs ou de l'injecteur (nul ou maintient).

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Permet d'empécher une descente du laveur

### `RempliStrParamMouvRechOrigineAxe`

- Type: **function**

**Summary:** cette fonction permet de remplir une structure de paramètres mouvements recherche origine axe.

#### Parameters

- **pts_GestMouvRechOrigineAxe** (S_GESTMOUVRECHORIGAXE *)
- **e_NumAxe** (enum e_NumAxeCommandeFPGA)
- **n_Amplitude** (OS_U16)
- **n_FB** (OS_U16)
- **n_FH** (OS_U16)
- **n_NbDeceler** (OS_U16)
- **n_Acceleration** (OS_U16)
- **c_Mode** (OS_U8)
- **n_PointCorrPenetration** (OS_U16)
- **n_EcrDirecteCNA** (OS_U16)
- **n_TimeOutMouv** (OS_U16)
- **n_AmplitudeDegagement** (OS_U16)
- **n_TimeOutDegagement** (OS_U16)
- **n_CourantRepos** (OS_U16)
- **n_CourantActif** (OS_U16)

#### Returns

void

**Details:**
pts_GestMouvRechOrigineAxe        e_NumAxe        n_Amplitude        n_FB        n_FH        n_NbDeceler        n_Acceleration        c_Mode        n_PointCorrPenetration        n_EcrDirecteCNA        n_TimeOutMouv        n_AmplitudeDegagement        n_TimeOutDegagement        n_CourantRepos        n_CourantActif

### `RempliStrParamMouvRechOrigineAxeTMC`

- Type: **function**

**Summary:** cette fonction permet de remplir une structure de paramètres mouvements recherche origine axe pour driver TMC.

#### Parameters

- **pts_GestMouvRechOrigineAxe** (S_GESTMOUVRECHORIGAXE *)
- **e_NumAxe** (enum e_NumAxeCommandeFPGA)
- **n_Amplitude** (OS_U16)
- **n_FB** (OS_U16)
- **n_FH** (OS_U16)
- **n_NbDeceler** (OS_U16)
- **n_Acceleration** (OS_U16)
- **c_Mode** (OS_U8)
- **n_PointCorrPenetration** (OS_U16)
- **n_EcrDirecteCNA** (OS_U16)
- **n_TimeOutMouv** (OS_U16)
- **n_AmplitudeDegagement** (OS_U16)
- **n_TimeOutDegagement** (OS_U16)
- **l_TmcRegDRVCTRL** (OS_U32)
- **l_TmcRegSMARTEN** (OS_U32)
- **l_TmcRegCHOPCONF** (OS_U32)
- **l_TmcRegDRVCONF** (OS_U32)
- **l_TmcRegSGCSCONF_Repos** (OS_U32)
- **l_TmcRegSGCSCONF_Actif** (OS_U32)

#### Returns

void

**Details:**
pts_GestMouvRechOrigineAxe        e_NumAxe        n_Amplitude        n_FB        n_FH        n_NbDeceler        n_Acceleration        c_Mode        n_PointCorrPenetration        n_EcrDirecteCNA        n_TimeOutMouv        n_AmplitudeDegagement        n_TimeOutDegagement        l_TmcRegDRVCTRL   Gère les microsteps      l_TmcRegSMARTEN   Gère COOLSTEP      l_TmcRegCHOPCONF   Gestion du courant (hystereris, blanking time etc..)      l_TmcRegDRVCONF   Configuration des erreurs matérielles (court-circuit, surchauffe)      l_TmcRegSGCSCONF_Repos   Configuration du courant (max jusqu'à 1/32 )      l_TmcRegSGCSCONF_Actif   Configuration du courant (max jusqu'à 1/32 à 32)

### `RempliStrParamMouvStandardAxe`

- Type: **function**

**Summary:** cette fonction permet de remplir une structure de paramètres mouvement standard sur un axe.

#### Parameters

- **pts_ParamMouvStandardAxe** (S_PARAMMOUVSTANDARDAXE *)
- **e_NumAxe** (enum e_NumAxeCommandeFPGA)
- **n_Amplitude** (OS_U16)
- **n_FB** (OS_U16)
- **n_FH** (OS_U16)
- **n_NbDeceler** (OS_U16)
- **n_Acceleration** (OS_U16)
- **c_Mode** (OS_U8)
- **n_PointCorrPenetration** (OS_U16)
- **n_EcrDirecteCNA** (OS_U16)
- **n_TimeOutMouv** (OS_U16)

#### Returns

void

**Details:**
pts_ParamMouvStandardAxe        e_NumAxe        n_Amplitude        n_FB        n_FH        n_NbDeceler        n_Acceleration        c_Mode        n_PointCorrPenetration        n_EcrDirecteCNA        n_TimeOutMouv        n_CourantRepos        n_CourantActif

### `RempliStrParamMouvStandardAxeTMC`

- Type: **function**

**Summary:** cette fonction permet de remplir une structure de paramètres mouvement standard sur un axe.

#### Parameters

- **pts_ParamMouvStandardAxe** (S_PARAMMOUVSTANDARDAXE *)
- **e_NumAxe** (enum e_NumAxeCommandeFPGA)
- **n_Amplitude** (OS_U16)
- **n_FB** (OS_U16)
- **n_FH** (OS_U16)
- **n_NbDeceler** (OS_U16)
- **n_Acceleration** (OS_U16)
- **c_Mode** (OS_U8)
- **n_PointCorrPenetration** (OS_U16)
- **n_EcrDirecteCNA** (OS_U16)
- **n_TimeOutMouv** (OS_U16)
- **l_TmcRegDRVCTRL** (OS_U32)
- **l_TmcRegSMARTEN** (OS_U32)
- **l_TmcRegCHOPCONF** (OS_U32)
- **l_TmcRegDRVCONF** (OS_U32)
- **l_TmcRegSGCSCONF_Repos** (OS_U32)
- **l_TmcRegSGCSCONF_Actif** (OS_U32)

#### Returns

void

**Details:**
pts_ParamMouvStandardAxe        e_NumAxe        n_Amplitude        n_FB        n_FH        n_NbDeceler        n_Acceleration        c_Mode        n_PointCorrPenetration        n_EcrDirecteCNA        n_TimeOutMouv        l_TmcRegDRVCTRL   Gère les microsteps      l_TmcRegSMARTEN   Gère COOLSTEP      l_TmcRegCHOPCONF   Gestion du courant (hystereris, blanking time etc..)      l_TmcRegDRVCONF   Configuration des erreurs matérielles (court-circuit, surchauffe)      l_TmcRegSGCSCONF_Repos   Configuration du courant (max jusqu'à 1/32 )      l_TmcRegSGCSCONF_Actif   Configuration du courant (max jusqu'à 1/32 à 32)

### `CalculPointDecelerationMouvStandardAxe`

- Type: **function**

**Summary:** cette fonction permet de calculer le point de décélération pour un mouvement standard sur un axe.

#### Parameters

- **n_Amplitude** (OS_U16)
- **n_FB** (OS_U16)
- **n_FH** (OS_U16)
- **n_Acceleration** (OS_U16)
- **c_Mode** (OS_U8)
- **e_TypeRampe** (enum e_TypeRampeAxe)

#### Returns

OS_U16

**Details:**
n_Amplitude        n_FB        n_FH        n_Acceleration        c_Mode        e_TypeRampe

### `LecRegAmplitudeRestanteAxe`

- Type: **function**

**Summary:** Cette fonction permet de retourner la valeur du registre d'AmplitudeRestante associé à un axe.

#### Parameters

- **e_NumAxe** (enum e_NumAxeCommandeFPGA)

#### Returns

OS_U16

**Details:**
e_NumAxe       OS_U16 : valeur du registre d'AmplitudeRestante

### `LanceVerifMouvStandardAxe`

- Type: **function**

**Summary:** cette fonction permet de lancer et vérifier un mouvement standard sur un axe.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)
- **pts_EvtPtTCBTacheLanceMouvAxe** (S_EVTPTTCBTACHEGENEVT *)

#### Returns

void

**Details:**
pts_GestMouvStandardAxe        pts_EvtPtTCBTacheLanceMouvAxe

### `LanceVerifMouvRechOrigineAxe`

- Type: **function**

**Summary:** cette fonction permet de lancer et vérifier un mouvement recherche origine sur un axe.

#### Parameters

- **pts_GestMouvRechOrigineAxe** (S_GESTMOUVRECHORIGAXE *)
- **pts_EvtPtTCBTacheLanceMouvAxe** (S_EVTPTTCBTACHEGENEVT *)

#### Returns

void

**Details:**
pts_GestMouvRechOrigineAxe        pts_EvtPtTCBTacheLanceMouvAxe

### `Tache_Courant_X`

- Type: **function**

**Summary:** fonction principale de la tâche courant repos X Le courant est géré de cette façon : si pas de mouvement pendant TIMEOUT_COURANTFORT_MS on applique un courant de repos sur l'axe


#### Returns

void

### `Tache_Courant_Y`

- Type: **function**

**Summary:** fonction principale de la tâche courant repos Y Le courant est géré de cette façon : si pas de mouvement pendant TIMEOUT_COURANTFORT_MS on applique un courant de repos sur l'axe


#### Returns

void

### `Tache_Courant_P`

- Type: **function**

**Summary:** Tâche courant repos Le courant est géré de cette façon : si pas de mouvement pendant TIMEOUT_COURANTFORT_MS on applique un courant de repos sur l'axe.


#### Returns

void

### `Tache_Courant_Dil_Pre`

- Type: **function**

**Summary:** Tâche courant repos Le courant est géré de cette façon : si pas de mouvement pendant TIMEOUT_COURANTFORT_MS on applique un courant de repos sur l'axe.


#### Returns

void

### `LecValActuelleCNAAxe`

- Type: **function**

#### Parameters

- **e_NumAxe** (enum e_NumAxeCommandeFPGA)

#### Returns

OS_U16

### `LecRegEtatAxe`

- Type: **function**

**Summary:** Cette fonction permet de retourner la valeur du registre d'état associé à un axe.

#### Parameters

- **e_NumAxe** (enum e_NumAxeCommandeFPGA)

#### Returns

OS_U8

**Details:**
e_NumAxe       OS_U8 : valeur du registre d'état.

### `ArretMouvResetDriverAxe`

- Type: **function**

#### Parameters

- **e_NumAxe** (enum e_NumAxeCommandeFPGA)

#### Returns

void

**Details:**
cette fonction permet d'arrêter un mouvement et de couper le driver de puissance sur un axe.

### `DesactiverTousLesDrivers`

- Type: **function**

**Summary:** desactive tous les drivers de la machine à la mise en veille


#### Returns

void

### `DesactiverDriversAxesM`

- Type: **function**

**Summary:** cette fonction permet de desactiver tous les drivers d'une SPI axes Multiples pour mise en veille

#### Parameters

- **c_numSpiActionneur** (OS_U8)

#### Returns

void

### `ConfigInitDriversTMC`

- Type: **function**


#### Returns

void

**Details:**
cette fonction permet de réactiver les drivers de puissance

### `EcrRegAmplAxe`

- Type: **function**

**Summary:** Cette fonction permet de programmer l'amplitude d'un axe.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)

#### Returns

void

**Details:**
pts_GestMouvStandardAxe

### `EcrRegFreqBasseAxe`

- Type: **function**

**Summary:** Cette fonction permet de programmer la fréquence basse d'un axe.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)

#### Returns

void

**Details:**
pts_GestMouvStandardAxe

### `EcrRegFreqHauteAxe`

- Type: **function**

**Summary:** Cette fonction permet de programmer la fréquence haute d'un axe.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)

#### Returns

void

**Details:**
pts_GestMouvStandardAxe

### `EcrRegNbDecelerAxe`

- Type: **function**

**Summary:** Cette fonction permet de programmer la distance avant décélération d'un axe.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)

#### Returns

void

**Details:**
pts_GestMouvStandardAxe

### `EcrRegAccelerAxe`

- Type: **function**

**Summary:** Cette fonction permet de programmer l'accélération d'un axe.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)

#### Returns

void

**Details:**
pts_GestMouvStandardAxe

### `EcrRegPointCorrAxe`

- Type: **function**

**Summary:** Cette fonction permet de programmer le point de correction d'un axe.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)

#### Returns

void

**Details:**
pts_GestMouvStandardAxe

### `EcrRegModeAxe`

- Type: **function**

**Summary:** Cette fonction permet de programmer le registre de mode d'un axe.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)
- **c_mode** (OS_U8)

#### Returns

void

**Details:**
pts_GestMouvStandardAxe

### `EcrRegDistanceSuppNbPasCharAxe`

- Type: **function**

**Summary:** Cette fonction permet de programmer la distance supplémentaire par rapport à l'origine pour les axes chargeur.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)

#### Returns

void

**Details:**
pts_GestMouvStandardAxe

### `EcrRegDistanceSuppNbPasLavAxe`

- Type: **function**

**Summary:** Cette fonction permet de programmer la distance supplémentaire par rapport à l'origine pour les axes Laveurs.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)

#### Returns

void

**Details:**
pts_GestMouvStandardAxe

### `TMC_Config`

- Type: **function**

**Summary:** Fonction qui permet de configurer les drivers TMC2660 ou TMC260.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)

#### Returns

void

**Details:**
Tous les registres sont configurés sauf SGCSCONF qui gère le courant   pts_GestMouvStandardAxe

### `TMC_Config_SGCSCONF`

- Type: **function**

**Summary:** Fonction qui permet de configurer les drivers TMC2660 ou TMC260.

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)
- **etat** (OS_U8)

#### Returns

void

**Details:**
Permet de configurer le registre SGCSCONF qui gère le courant (entre autre)   pts_GestMouvStandardAxe        etat   état actif ou repos (courant de maintien au repos ou courant max en mouvement)

### `RempliStrConfigSPI`

- Type: **function**

**Summary:** cette fonction permet de remplir une structure de config SPI

#### Parameters

- **pts_ParamMouvStandardAxe** (S_PARAMMOUVSTANDARDAXE *)
- **l_TmcRegDRVCTRL** (OS_U32)
- **l_TmcRegSMARTEN** (OS_U32)
- **l_TmcRegCHOPCONF** (OS_U32)
- **l_TmcRegDRVCONF** (OS_U32)
- **l_TmcRegSGCSCONF_Repos** (OS_U32)
- **l_TmcRegSGCSCONF_Actif** (OS_U32)
- **c_TmcRegSGCSCONF_Mem** (OS_U8)

#### Returns

void

**Details:**
l_TmcRegDRVCTRL   Gère les microsteps      l_TmcRegSMARTEN   Gère COOLSTEP      l_TmcRegCHOPCONF   Gestion du courant (hystereris, blanking time etc..)      l_TmcRegDRVCONF   Configuration des erreurs matérielles (court-circuit, surchauffe)      l_TmcRegSGCSCONF_Repos   Configuration du courant (max jusqu'à 0 )      l_TmcRegSGCSCONF_Actif   Configuration du courant (max jusqu'à 1/32)

### `Configure_SPI_TMC`

- Type: **function**

**Summary:** Fonction qui permet de configurer les drivers TMC sur les 2 SPI des cartes actionneurs.

#### Parameters

- **** (void)

#### Returns

void

### `TMC_Config_AxesMulti_SPI`

- Type: **function**

**Summary:** Fonction qui permet de configurer les drivers TMC2660 ou TMC260.

#### Parameters

- **c_numSpiActionneur** (OS_U8)

#### Returns

void

**Details:**
Tous les registres sont configurés sauf SGCSCONF qui gère le courant   c_numSpiActionneur

### `TMC_Config_XYP_SPI`

- Type: **function**

**Summary:** Fonction qui permet de configurer les drivers TMC2660 ou TMC260.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Tous les registres sont configurés sauf SGCSCONF qui gère le courant

### `TMC_Config_SGCSCONF_AXESM`

- Type: **function**

**Summary:** Fonction qui permet de configurer les drivers TMC2660 ou TMC260.

#### Parameters

- **c_numSpiActionneur** (OS_U8)

#### Returns

void

**Details:**
Permet de configurer le registre SGCSCONF qui gère le courant (entre autre) Si une modification sur un driver, on renvoie la trame SPI complète (13 drivers chainés)   etat   état actif ou repos (courant de maintien au repos ou courant max en mouvement)

### `TMC_Config_MemSGCSCONF_AXESM`

- Type: **function**

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)
- **etat** (OS_U8)

#### Returns

void

### `TMC_Config_ChangeCourant_AXESM`

- Type: **function**

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)
- **etat** (OS_U8)

#### Returns

void

### `TMC_Config_ChangeCourant_AXESM_NumAxe`

- Type: **function**

#### Parameters

- **c_NumAxe** (enum e_NumAxeCommandeFPGA)
- **etat** (OS_U8)

#### Returns

void

### `TMC_Config_AXESM_NumAxe`

- Type: **function**

**Summary:** Fonction générique qui permet de configurer les drivers TMC2660 ou TMC260 via le numero d'axe.

#### Parameters

- **e_NumAxe** (enum e_NumAxeCommandeFPGA)
- **adresseRegistre** (enum e_TMC_Registers_Adr)
- **DonneeRegistre** (OS_U16)

#### Returns

void

**Details:**
Si une modification sur un driver, on renvoie la trame SPI complète (13 drivers chainés)   etat   état actif ou repos (courant de maintien au repos ou courant max en mouvement)

### `TMC_Config_XYZP_NumAxe`

- Type: **function**

**Summary:** Fonction générique qui permet de configurer les drivers TMC2660 ou TMC260 sur les axes XYP et Spare.

#### Parameters

- **e_NumAxe** (enum e_NumAxeCommandeFPGA)
- **adresseRegistre** (enum e_TMC_Registers_Adr)
- **DonneeRegistre** (OS_U16)

#### Returns

void

**Details:**
Permet de passer un registre complet de configuration au driver   e_NumAxe   Numéro d'axe      e_TMC_Registers   registre d'adresse du driver Trinamic : 3 bits correspondants aux bits 19, 18, et 17 du registre complet      TmcDataReg   16 bits de configuration des registres : exemple e_TMC_Reg_DRVCONF

### `TMC_Config_AXESM_NumAxe_desactiver`

- Type: **function**

#### Parameters

- **e_NumAxe** (enum e_NumAxeCommandeFPGA)

#### Returns

void

### `TMC_Config_AXESM_NumAxe_activer`

- Type: **function**

#### Parameters

- **e_NumAxe** (enum e_NumAxeCommandeFPGA)

#### Returns

void

### `TMC_LecEtat_XYPlatSP`

- Type: **function**

**Summary:** Fonction qui permet de lire l'état des drivers TMC2660 ou TMC260 sur la carte puissance (une SPI par axe).

#### Parameters

- **pts_GestMouvStandardAxe** (S_GESTMOUVSTANDARDAXE *)
- **etatAvantCommande** (OS_U8)

#### Returns

OS_U8

**Details:**
La lecture doit se faire juste après l'envoie d'une trame de commande car pas de trame propre à l'envoie de l'état Les données d'état sont stockées dans la structure sur 24 bits voir v_etat_TMC   pts_GestMouvStandardAxe        etatAvantCommande   état actif ou repos (moteur en mouvement ou en repos)

### `TMC_Config_XPREP_SPI`

- Type: **function**

**Summary:** fonction qui configure le driver TMC de l'XPREP


#### Returns

void

### `TMC_Config_SGCSCONF_XPREP`

- Type: **function**

**Summary:** Fonction qui permet de configurer les drivers TMC2660 ou TMC260.

#### Parameters

- **etat** (OS_U8)

#### Returns

void

**Details:**
Permet de configurer le registre SGCSCONF qui gère le courant (entre autre)   etat   état actif ou repos (courant de maintien au repos ou courant max en mouvement) SPECIFIQUE A L'AXE XPREP

