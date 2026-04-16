# GestFPGA.h

📄 Back to [Index](../index.md)

---

### `FREQUENCEHORLOGEFPGA`

- Type: **define**

**Details:**
Fréquence d'horloge FPGA en Hz: 50 Mhz

### `FACTDIVISIONNBDECELER`

- Type: **define**

**Details:**
Facteur de division pour l'élaboration du nombre de décélérations

### `FPGA1_ADDR`

- Type: **define**

### `FPGA2_ADDR`

- Type: **define**

### `MASK_BLOC`

- Type: **define**

**Details:**
BLOC

### `MASK_REG`

- Type: **define**

**Details:**
REGISTRE

### `NBBLOCAXEFPGA1I20`

- Type: **define**

**Details:**
X, Y, Plateau Spare et les 6 diluteurs blocs

### `NBBLOCAXEFPGA2I20`

- Type: **define**

**Details:**
6 chargeurs, 8 mot laveur

### `NBTOTALBLOCAXEFPGAI20`

- Type: **define**

**Details:**
Nombre total de blocs de commande d'axes dans tous les FPGA.

### `NB_REGISTRE_UTILE_PORTOIR_ECHANTILLON`

- Type: **define**

**Details:**
Nombre total de registres utiles pour les positions échantillons (exclusion du registre motif carte 1).

### `NB_REGISTRE_PORTOIR_REACTIF`

- Type: **define**

**Details:**
Nombre total de registres à relire pour les positions réactifs

### `NUMERO_REGISTRE_VERIF_PORTOIR_REACTIF`

- Type: **define**

**Details:**
Numéro du registre contenant l'information de verification de connexion

### `NB_CARTE_PORTOIR_REACTIF`

- Type: **define**

**Details:**
Nombre de cartes portoir réactif

### `NB_REGISTRE_UTILE_IDENTIF_ECHANTILLON_REACTIF`

- Type: **define**

**Details:**
Nombre de registres utiles pour l'identification échantillons et réactifs

### `ATTENTEACQUISITIONPORTOIR`

- Type: **define**

**Details:**
25 ms : Attente séquence acquisition portoirs.

### `MASQDEFAUTCODEURPLATEAUREACTIONNEL`

- Type: **define**

**Details:**
Masque défaut codeur plateau réactionnel (problème d'entraînement du plateau)

### `MASQIMAGEBOCODEURPLATEAUREACTIONNEL`

- Type: **define**

**Details:**
Masque image directe de la barrière optique codeur plateau réactionnel (vérification en fin de mouvement)

### `MASQIMAGEBOORIGINEPLATEAUREACTIONNEL`

- Type: **define**

**Details:**
Masque image directe de la barrière optique origine plateau réactionnel (vérification en fin de mouvement)

### `NBPROBLEMEFPGARELEVE`

- Type: **define**

### `OFFSETADRAXEPP`

- Type: **define**

### `e_Rev_CPU_ind`

- Type: **enum**


#### Returns



**Details:**
Revisions Carte CPU

### `e_AdrB_FPGA`

- Type: **enum**

**Summary:** Adresses des blocs FPGA.


#### Returns



**Details:**
Il faut un bloc (ou module), puis un registre pour utiliser une fonction d'un FPGA Les adresses des deux blocs sont renseigné dans cette unique énumération

### `e_AdrR_VersionRevFPGA`

- Type: **enum**


#### Returns



### `e_AdrR_AxesMultiples`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA : Lié à AdrB_AxesMultiples, FPGA2 Adresses des registres des axes multiples, ordre d'adressage historique Utiliser le numéro d'AXE pour retouver l'axe dans le FPGA (ajouter -1 en effet Axe 1 embarqué -> axe 0 FPGA)

### `e_AdrR_BlocAxeFPGA`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA de paramétrisation des moteurs : Lié à tous les AdrB_Axe... FPGA1 ainsi que AdrB_AxesMultiples FPGA2 RW : Permet de programmer les paramètres moteurs R : Permet de lire les états moteurs ou l'amplitude restante

### `e_AdrR_Encodeur`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA : Lié à AdrB_AxesEncodeursXBras ou AdrB_AxesEncodeursYBras FPGA1 RW : Permet de programmer les paramètres R : Permet de lire les états encodeurs

### `e_AdrR_BlocIdSourceITFPGA`

- Type: **enum**

**Summary:** REGISTRE FPGA : Lié à AdrB_BlocSourceITFPGA1 ou AdrB_BlocSourceITFPGA2.


#### Returns



**Details:**
Permet de retrouver le bloc d'origine de l'IT des FPGA

### `e_AdrR_ToutOuRien_FPGA1`

- Type: **enum**

**Summary:** REGISTRE FPGA : Lié au bloc : AdrB_ToutOuRien_FPGA1.


#### Returns



**Details:**
Permet des commander les actionneurs ToR qui ne sont pas sur les drivers SPI Envoyer en données 0x01 -> marche, 0x00 -> arrêt

### `e_AdrR_ToutOuRien`

- Type: **enum**

**Summary:** REGISTRE FPGA : Lié au bloc : AdrB_ToutOuRien_FPGA2.


#### Returns



**Details:**
Permet de lire des BO Permet des commander les actionneurs ToR qui ne sont pas sur les drivers SPI : verrous car PWM Permet de commander des modules FPGA : agitation réactifs et XPREP Permet de commander des transitors : activation BO, débordement  La commande arrêt ou marche dépend du registre

### `e_Mask_ToutOuRien`

- Type: **enum**

**Summary:** MASQUE REGISTRE FPGA : Lié au registre : e_AdrR_ToutOuRien.


#### Returns



**Details:**
La signification de l'état (binaire) dépend de l'actionneur

### `e_Mask_EtatBOAgitation`

- Type: **enum**


#### Returns



### `e_AdrR_ToutOuRien_SPI`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA : Lié au BLOC : c_AdrB_ToR_SPI_Act Seuls les LSB sont utilisés par le driver, les MSB servent à la compatibilité avec d'autres drivers

### `e_MaskDefault_ToutOuRien_SPI_Act`

- Type: **enum**


#### Returns



### `e_AdrR_CommandeLEDI2C`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA : Lié au BLOC : AdrB_CommandeLEDI2C FPGA2 Registre de commande des LED des portoirs

### `e_AdrR_Driver_74HC166D`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA : Lié aux BLOCS : AdrB_SwitchsEchTrigger FPGA2 et AdrB_SwitchsREAC1 FPGA2 et AdrB_SwitchsREAC2 FPGA2 Definit la position des octets de retour

### `e_AdrR_Driver_Peltier`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA : lié à BLOC AdrB_Peltier FPGA2 Permet de commander les drivers Peltier

### `e_AdrR_Driver_CAN`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA lié à BLOC : AdrB_LectureTemp FPGA 2 Registres permettant d'acquerir les températures analogiques Les registres marqués reservés ne sont pas utilisé

### `e_AdrR_Driver_CNA`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA lié à BLOC : AdrB_RegulationTemp Registres permettant de paramétrer les valeur de consignes de régulation analogiques

### `e_AdrR_Gestion_Temperature_TMP275`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA lié à lié à BLOC : AdrB_LectureRegTempNum_FPGA1 ET AdrB_LectureTemp_Num_FPGA2 (uniquement pour carte CPU indice 0) Permet de lire les température des capteur I2C TMP257 Permet aussi de paramétrer les températures min et max de la commande en température type ToR du réchauffeur ligne liquide système

### `e_AxePosSPI`

- Type: **enum**


#### Returns



**Details:**
Position des moteurs secondaires sur la chaine TODO:Obsolète ?

### `e_AdrR_MonitoringTension`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA lié à AdrB_Monitoring_Tensions

### `e_AdrR_Spectro`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA lié à AdrR_Spectro

### `e_AdrR_Lumino`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA lié à

### `e_AdrR_DetectCaillot`

- Type: **enum**


#### Returns



**Details:**
REGISTRE FPGA lié à bloc AdrB_DetectCaillot

### `e_BitRegModeFPGAAxe`

- Type: **enum**


#### Returns



**Details:**
Enumération des bits registre de mode commande FPGA axes.

### `e_BitRegEtatFPGAAxe`

- Type: **enum**


#### Returns



**Details:**
Enumération des bits registre d'état commande FPGA axes.

### `e_Bit_Reg_Commande_Gestion_Temperature_TMP275`

- Type: **enum**


#### Returns



### `e_Bit_Reg_Etat_Gestion_Temperature_TMP275`

- Type: **enum**


#### Returns



### `e_Bit_Commande_Gestion_Regul_Rechauffeur_Ligne`

- Type: **enum**


#### Returns



### `e_NumAxeCommandeFPGA`

- Type: **enum**


#### Returns



**Details:**
Numéro des Axes si changement d'ordre implique de modifier le prog FPGA  Ne pas modifier l'ordre ou respecter la continuiter (beaucoup de fonctions utilisent l'ordre ET la continuité des axes)

### `sG_TabPosAxeChartoDistanceSup`

- Type: **variable**


#### Returns

const OS_U8

### `sG_TabStrNumFPGAAdrBlocRegAxe`

- Type: **variable**


#### Returns

const S_INFONUMFPGAADRBLOCREGAXE

**Details:**
Pour un axe donné, renvoie le FPGA, le bloc, et dans le cas des moteurs secondaire le registre correspondant

### `sG_TabStrNumFPGAAdrBlocSPIAxe`

- Type: **variable**


#### Returns

const S_INFONUMFPGAADRBLOCSPIAXE

**Details:**
Pour un axe donné, renvoie le FPGA, le bloc SPI, et dans le cas des moteurs secondaires le numero de la carte actionneur. Est aussi retourné : le bloc de lecture des drivers

### `sG_TabPosSPItoNumAxe`

- Type: **variable**


#### Returns

const OS_U8

**Details:**
Seulement pour les axes secondaires : Permet de retrouver le numero d'axe en fonction de la position SPI, 13 moteurs par ligne SPI (offset de 12 pour la première SPI à retrancher)

### `sG_Sema_Lecture_Portoir`

- Type: **variable**


#### Returns

OS_RSEMA

**Details:**
MUTEX Ressource sur la lecture des portoirs

### `sG_SemaR_AccesIndicateurCourantDeReposAxeRadiauxLaveurs`

- Type: **variable**


#### Returns

OS_RSEMA

**Details:**
MUTEX d'acces a l'indicateur de courant de repos sur les axes radiaux

### `cG_IndicateurCourantDeReposAxeRadiauxLaveurs`

- Type: **variable**


#### Returns

OS_U8

**Details:**
Variable globale indicateur de courant de repos sur les axes radiaux

### `cG_VersionFPGA1`

- Type: **variable**


#### Returns

OS_U8

**Details:**
Variable globale version number FPGA1

### `cG_RevisionFPGA1`

- Type: **variable**


#### Returns

OS_U8

**Details:**
Variable globale revision number FPGA1

### `sG_SemaR_Acces_Capteur_TMP275`

- Type: **variable**


#### Returns

OS_RSEMA

**Details:**
MUTEX Ressource, access temperature sensor TMP275

### `InitGestFPGA`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Cette fonction permet d'effectuer les initialisations sur variables globales concernant la gestion des FPGA. Les Sémaphore d'acces Ressources sont crées ici.

### `EcrRegFPGA`

- Type: **function**

#### Parameters

- **e_NumeroFPGA** (enum e_NumFPGA)
- **c_AdrRelativeReg** (OS_U8)
- **c_ValOctetEcr** (OS_U8)

#### Returns

void

### `LecRegFPGA`

- Type: **function**

#### Parameters

- **e_NumeroFPGA** (enum e_NumFPGA)
- **c_AdrRelativeReg** (OS_U8)

#### Returns

OS_U8

### `Lecture_Portoirs_i20`

- Type: **function**

**Summary:** cette fonction permet de relire les présences portoirs sur MKII

#### Parameters

- **c_tab_portoir_echantillon** (OS_U8 *)
- **c_tab_portoir_reactif** (OS_U8 *)

#### Returns

OS_U8

**Details:**
c_tab_portoir_echantillon   Tableau contenant les présences echantillons sur chaque rack pour le portoir      c_tab_portoir_reactif   Tableau contenant les présences reactifs sur chaque rack pour les 2 portoirs

### `FPGA_Write_HAL`

- Type: **function**

**Summary:** Envoie un octet au FPGA à l'emplacement bloc->reg du FPGA.

#### Parameters

- **num_fpga** (enum e_NumFPGA_i20)
- **bloc_addr** (OS_U8)
- **reg_addr** (OS_U8)
- **data** (OS_U8)

#### Returns

void

**Details:**
num_fpga   Numéro de FPGA : 1 ou 2 en fonction des blocs implémentés      bloc_addr   Adresse du bloc sur 7 bits      reg_addr   Adresse du registre sur 7 bit (tous les anciens registres sont sur 4 bits)      data   8 bit de données

### `FPGA_Read_HAL`

- Type: **function**

**Summary:** Lit un octet renvoyé par le FPGA à l'emplacement bloc->reg du FPGA.

#### Parameters

- **num_fpga** (enum e_NumFPGA_i20)
- **c_bloc_addr** (OS_U8)
- **c_reg_addr** (OS_U8)

#### Returns

OS_U8

**Details:**
num_fpga   Numéro de FPGA : 1 ou 2 en fonction des blocs implémentés      bloc_addr   Adresse du bloc sur 7 bits      reg_addr   Adresse du registre sur 7 bit (tous les anciens registres sont sur 4 bits)     8 bit de données

### `WaitConfFPGA`

- Type: **function**

**Summary:** Cette fonction permet d'attendre la fin de configuration des deux FPGA.

#### Parameters

- **** (void)

#### Returns

void

### `Lec_Version_FPGA`

- Type: **function**

**Summary:** Fonction qui lit la version et la revision du FPGA 1, celle-ci étant lié à l'indice de la carte CPU.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
pas de sémaphore car initialisé dans tache démarrage et jamais réécrite

