# GestEntreeSortieAnalogique.c

📄 Back to [Index](../index.md)

---

### `sG_Tab_Couronne_NTCAIMME3C90373_MARKII`

- Type: **variable**


#### Returns

const S_CTN_NTCAIMME3C90373_MARKII

### `sG_Tab_Refrig_NTCAIMME3C90373_MARKII`

- Type: **variable**


#### Returns

const S_CTN_NTCAIMME3C90373_MARKII

### `sG_TabGestPIDPeltierReactif`

- Type: **variable**


#### Returns

S_PELTIER_CTRL_PID

### `sG_Tab_PontDiv_Tensions`

- Type: **variable**


#### Returns

const float

### `sG_SemaRAccesCAN_Temp`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesCNA_Temp`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesCNAGereFPGA0`

- Type: **variable**


#### Returns

OS_RSEMA

### `nG_Coeff_Ventilation_Fonction_Temps`

- Type: **variable**


#### Returns

OS_U8

### `sG_SemaR_Offset_Regul_Couronne`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Mutex_AccesStrct_PeltierPID`

- Type: **variable**


#### Returns

OS_MUTEX

### `sG_SemaRProgConsigneFixe`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_ConsigneFixeEtalonnage1Point`

- Type: **variable**


#### Returns

S_CONSIGNE_FIXE_ETALONNAGE_1POINT

### `sG_SemaR_Consigne_Fixe_Etalon_Refrig_MARKII`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Consigne_Fixe_Etalon_Refrig_MARKII`

- Type: **variable**


#### Returns

S_CONSIGNE_FIXE_ETALONNAGE_1POINT

### `sG_SemaR_Consigne_Fixe_Etalon_Rechauf_Ligne_MARKII`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Consigne_Fixe_Etalon_Rechauf_Ligne_MARKII`

- Type: **variable**


#### Returns

S_CONSIGNE_FIXE_ETALONNAGE_1POINT

### `cG_Indic_Utilisation_Capteur_I2C_TMP275`

- Type: **variable**


#### Returns

OS_U8

### `sG_MoyGlissTempCuv`

- Type: **variable**


#### Returns

S_MOY_GLISS

### `sG_MoyGlissTempCour`

- Type: **variable**


#### Returns

S_MOY_GLISS

### `sG_SemaR_TensionAutomate`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaAcStr_TensionAutomate`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_TensionsAutomate`

- Type: **variable**


#### Returns

S_TENSION_AUTOMATE

### `CreatSemaRGestEntreeSortieAnalogique`

- Type: **function**

**Summary:** Cette fonction permet de créer les sémaphores ressources concernant les entrées/sorties analogiques.

#### Parameters

- **** (void)

#### Returns

void

### `InitialisationEntreesSortiesAnalogiques`

- Type: **function**

**Summary:** Cette fonction permet l'initialisation des entrées/sorties analogiques.

#### Parameters

- **** (void)

#### Returns

void

### `EcrConsPotNumMK2`

- Type: **function**

**Summary:** cette fonction permet d'ecrire une consigne 8 bits dans un potentiomètre numerique MK2.

#### Parameters

- **e_Canal** (enum e_RegBlocPotNum)
- **c_ValeurConsigne** (OS_U8)

#### Returns

void

**Details:**
e_Canal   Registre du bloc Potentiomètre numérique      c_ValeurConsigne   Consigne appliqué au Potentimètre

### `InitialiserTouslesPotNumEnNominal`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser tous les potentiomètres numériques en nominal.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Sont concernés : couronne, reactif 1, réactif 2.

### `Lec_Temperature_Rechauf_Ligne_MARKII`

- Type: **function**

**Summary:** Cette fonction permet de tronquer la partie décimale de la température du capteur réchauffeur ligne en 1/10 de degré

#### Parameters

- **** (void)

#### Returns

OS_U16

### `Ecr_Consigne_Rechauffeur_Ligne_MARKII`

- Type: **function**

**Summary:** cette fonction permet d'écrire la consigne température réchauffeur en ligne

#### Parameters

- **n_Valeur_Consigne** (OS_U16)

#### Returns

void

**Details:**
Est utilisé pour la regulation numerique, en effet on écrit la valeur max sur le DAC   n_Valeur_Consigne

### `LecTemperatureIncubation10iemeDegre`

- Type: **function**

**Summary:** Cette fonction permet de calculer la température d'incubation en 1/10 de degré.

#### Parameters

- **** (void)

#### Returns

OS_U16

**Details:**
A partir de la valeur ADC capteur couronne et d'un tableau correspondance valeur ADC / température capteur de température On déterminer la valeur capteur couronne en degré celsius A partir de la température capteur ambiant (°C) et de la température couronne (°C) on détermine la température incubation. La température d'incubation est moyennée sur 30 echantillons pour approximer l'inertie du transfert thermique entre la couronne et le liquide cuvette (via convection en grande partie) . Fréquence d'échantillonnage (en ms) : INITCOMPTEURLECTURETEMPERATURES

### `moyenneGlissante`

- Type: **function**

**Summary:** Fonction générique de calcul de moyenne glissante.

#### Parameters

- **ptr_MoyGliss** (S_MOY_GLISS *)
- **n_Ech** (OS_U16)

#### Returns

OS_U16

**Details:**
Passe ptr_MoyGliss.c_MoyValide à vrai quand le nombre d'échnatillon du tableau est atteint   [in/out]   ptr_MoyGliss Nécessite une structure de type S_MOY_GLISS      n_Ech   Echantillon de la mesure moyennée sur 16 bits

### `init_moyenneGlissante`

- Type: **function**

**Summary:** Fonction générique d'initialisation de structure de type S_MOY_GLISS.

#### Parameters

- **ptr_MoyGliss** (S_MOY_GLISS *)

#### Returns

void

**Details:**
[in/out]   ptr_MoyGliss Type S_MOY_GLISS

### `LecTemperatureCouronneTheorique`

- Type: **function**

**Summary:** Pour mise au point Cette fonction permet de calculer la température couronne théorique en fonction de la température ambiante.

#### Parameters

- **** (void)

#### Returns

OS_U16

### `LecTemperatureAmbiante10iemeDegre`

- Type: **function**

**Summary:** Cette fonction permet de lire la température ambiante en 1/10 de degré.

#### Parameters

- **** (void)

#### Returns

OS_U16

### `LecTemperatureCouronne10iemeDegre`

- Type: **function**

**Summary:** Cette fonction permet de lire la température couronne en 1/10 de degré. Utilisé pour log/test. La température en °C est déterminé par une conversion via tableau correspondance valeur ADC / température en °C.

#### Parameters

- **** (void)

#### Returns

OS_U16

### `Lec_Valeur_ADC_Temperature_Couronne`

- Type: **function**

**Summary:** Cette fonction permet de lire la valeur température couronne CAN (FPGA2). Cette fonction lit la valeur recupérer par la FPGA2 de l'ADC du capteur de température couronne.

#### Parameters

- **c_IndicCorrectionOffsetLogiciel** (OS_U8)

#### Returns

OS_U16

**Details:**
c_IndicCorrectionOffsetLogiciel

### `Init_LectureRegulation_Temperature_Num`

- Type: **function**

**Summary:** Cette fonction permet de lancer la lecture des températures et la regulation numériques Capteurs : ambiant et manifold (ligne) Regulation : manifold (ligne).

#### Parameters

- **** (void)

#### Returns

void

### `Lancer_Gestion_Capteurs_TMP275_FPGA1`

- Type: **function**

**Summary:** Cette fonction permet de lancer la gestion des capteurs de température TMP275 sur le bus I²C automate.

#### Parameters

- **** (void)

#### Returns

void

### `Lancer_Gestion_Capteurs_TMP275_FPGA2`

- Type: **function**

**Summary:** Cette fonction permet de lancer la gestion des capteurs de température TMP275 sur le bus I²C automate.

#### Parameters

- **** (void)

#### Returns

void

### `Lec_Temperature_Interne_TMP275_iSYS2`

- Type: **function**

**Summary:** Cette fonction permet de lire la température interne automate en 1/10°C sur le capteur de température TMP275.

#### Parameters

- **** (void)

#### Returns

OS_U16

### `Lec_Temperature_Rechauffeur_Ligne_TMP275_iSYS2`

- Type: **function**

**Summary:** Cette fonction permet de lire la température interne automate en 1/10°C sur le capteur de température TMP275.

#### Parameters

- **** (void)

#### Returns

OS_U16

### `Config_Regul_Num_Rechauffeur_Ligne`

- Type: **function**

**Summary:** Cette fonction permet de configurer la régulation numérique réchauffeur ligne.

#### Parameters

- **** (void)

#### Returns

void

### `Calcul_Consigne_Prechauffage`

- Type: **function**

**Summary:** cette fonction calcule la consigne en fonction de la température ambiante et en fonction de l'offset

#### Parameters

- **n_temp_ambiante** (OS_U16)
- **n_delta_etalonnage** (OS_U16)

#### Returns

OS_U16

**Details:**
n_temp_ambiante        n_delta_etalonnage   :TODO: obsolète supprimer

### `LecValeurTemperatureRefrigerationReactif10iemeDegre`

- Type: **function**

**Summary:** cette fonction permet de lire la valeur température réfrigération réactifs en 1/10 °C.

#### Parameters

- **NumReactif** (enum e_NumReactif)

#### Returns

OS_U16

### `InitStrMoyenneGlissanteTempCuvette`

- Type: **function**

**Summary:** Initialisation les structures de gestion du correcteur PID pour a refrigeration @bried des portoirs réactifs à l'aide du driver pour Peltiers.

#### Parameters

- **pts_ParamPeltierPID** (S_PELTIER_CTRL_PID *)
- **c_itera** (OS_U8)

#### Returns

void

**Details:**
pts_ParamPeltierPID        c_itera

### `InitStrPID_Peltier`

- Type: **function**

**Summary:** Initialisation les structures de gestion du correcteur PID pour a refrigeration @bried des portoirs réactifs à l'aide du driver pour Peltiers.

#### Parameters

- **pts_ParamPeltierPID** (S_PELTIER_CTRL_PID *)
- **c_itera** (OS_U8)

#### Returns

void

**Details:**
pts_ParamPeltierPID        c_itera

### `initPIDPeltier`

- Type: **function**

**Summary:** Initialise les structures relatives au driver Peltier Met en marche la regulation en température.

#### Parameters

- **** (void)

#### Returns

void

### `PIDPeltier`

- Type: **function**

**Summary:** Régulateur PID.

#### Parameters

- **pts_ParamPeltierPID** (S_PELTIER_CTRL_PID *)
- **input** (OS_U16)

#### Returns

OS_U8

**Details:**
regulateur générique, il y a suelement une remise à l'échelle à la fin car la commande en rapport cyclique des Peltiers se fait sur 8 bits   pts_ParamPeltierPID   Structure qui contient les paramètres du PID      input   feedback via capteur

### `commandePIDPeltier`

- Type: **function**

#### Parameters

- **pts_ParamPeltierPID** (S_PELTIER_CTRL_PID *)
- **n_valeurCapteur** (OS_U16)

#### Returns

void

**Details:**
pts_ParamPeltierPID        n_valeurCapteur

### `MA_Peltier`

- Type: **function**

#### Parameters

- **pts_ParamPeltierPID** (S_PELTIER_CTRL_PID *)
- **c_marcheArret** (OS_U8)

#### Returns

void

**Details:**
pts_ParamPeltierPID        c_marcheArret

### `ProgConsigneTemperatureIncubation`

- Type: **function**

**Summary:** Cette fonction permet de programmer la consigne de température d'incubation.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
IMPORTANT : on fixe le calcul de la consigne de température d'incubation pour une température ambiante comprise entre 15 °C et 35 °C.

### `EcrConsigneTemperatureCouronneCNA`

- Type: **function**

**Summary:** Cette fonction permet d'écrire la consigne température couronne CNA géré par le FPGA2.

#### Parameters

- **n_ValeurConsigne** (OS_U16)

#### Returns

void

**Details:**
C'est à partir de cette consigne de température couronne, que le contrôleur PID de la carte puissance va reguler la température couronne.   n_ValeurConsigne   Consigne en valeur brute CNA

### `Lec_Valeur_ADC_Temperature_Refrig`

- Type: **function**

**Summary:** Cette fonction permet de lire la valeur ADC associée aux capteur température réfrigération portoir 1 ou 2.

#### Parameters

- **NumReactif** (enum e_NumReactif)
- **c_Indic_Correction_Offset** (OS_U8)

#### Returns

OS_U16

**Details:**
NumReactif   Portoir 1 ou 2 e_NumReactif      c_Indic_Correction_Offset   a supprimer obsolete

### `Lec_Valeur_ADC_Temperature_Rechauf_Ligne_MARKII`

- Type: **function**

**Summary:** cette fonction permet de lire la valeur ADC associée au capteur température réchauffeur ligne MARKII.

#### Parameters

- **c_Indic_Correction_Offset** (OS_U8)

#### Returns

OS_U16

**Details:**
c_Indic_Correction_Offset

### `CreatSemaR_TensionsAutomate`

- Type: **function**

**Summary:** Création des sémaphores Ressource et Structure pour le module lecture des tensions automates.

#### Parameters

- **** (void)

#### Returns

void

### `Init_TensionsAutomates`

- Type: **function**

**Summary:** Initialise la strucutre pour le module lecture des tensions automates.

#### Parameters

- **** (void)

#### Returns

void

### `Lec_Valeur_ADC_Monitoring_Tensions`

- Type: **function**

**Summary:** Cette fonction permet de calculer et enregistrer dans la structure associée les valeurs brutes provenants des ADC I2C lus par le FPGA1.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Important appeller la fonction au dessus de l'interval minimum : TEMPS_PARCONVERTIONADC_US*NB_CHANNEL_ADC_MONITORING_I2C_INFO+1 En effet l'ADC doit avoir le temps de communiquer au FPGA les dernières trames correspondantes aux 8 channels avec l'ADC sélectionné

### `Verif_Fusibles24v`

- Type: **function**

**Summary:** Cette fonction, à partir des tensions de l'automate en deduit l'état des fusibles Le premier bit ocrrrespond à la validité de l'état des fusible passe à 1, une fois que tous les ADC ont été lu au moins une fois Les bits suivants correspondent aux différents fusibles des rails 24V (hormis le 24v_1 qui alimente les ADC).

#### Parameters

- **** (void)

#### Returns

void

