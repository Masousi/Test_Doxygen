# GestFPGA.c

📄 Back to [Index](../index.md)

---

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

### `sG_TabPosITtoNumAxe`

- Type: **variable**


#### Returns

const OS_U8

**Details:**
Uniquement pour les axes secondaires (FPGA 2) : Permet de retrouver l'axe associé à l'IT

### `sG_TabPosAxeChartoDistanceSup`

- Type: **variable**


#### Returns

const OS_U8

**Details:**
Pour un axe moteur donné renvoie l'adresse du registre de configuration de distance supplémentaire correspondant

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

### `sG_infoPbFPGA`

- Type: **variable**


#### Returns

S_INFOPROBLEMERELEVEFPGA

**Details:**
Pour DEBUG Tableau pour enregistrer les erreurs lecture/ecritures des FPGA

### `cG_index_InfoPbFPGA`

- Type: **variable**


#### Returns

OS_U8

### `lG_nbITLumino`

- Type: **variable**


#### Returns

OS_U32

### `nG_PbITFPGA`

- Type: **variable**


#### Returns

OS_U16

### `InitGestFPGA`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Cette fonction permet d'effectuer les initialisations sur variables globales concernant la gestion des FPGA. Les Sémaphore d'acces Ressources sont crées ici.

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

### `WaitConfFPGA`

- Type: **function**

**Summary:** Cette fonction permet d'attendre la fin de configuration des deux FPGA.


#### Returns

void

### `FPGA_Write_HAL`

- Type: **function**

**Summary:** Envoie un octet au FPGA à l'emplacement bloc->reg du FPGA.

#### Parameters

- **num_fpga** (enum e_NumFPGA_i20)
- **c_bloc_addr** (OS_U8)
- **c_reg_addr** (OS_U8)
- **c_data** (OS_U8)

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

### `HAL_GPIO_EXTI_Callback`

- Type: **function**

**Summary:** Fonction de callback IT.

#### Parameters

- **GPIO_Pin** (OS_U16)

#### Returns

void

**Details:**
Gère les IT FPGA, émet un signal vers la tâche correspondante après avoir acquitté l'interruption   GPIO_Pin

### `Lec_Version_FPGA`

- Type: **function**

**Summary:** Fonction qui lit la version et la revision du FPGA 1, celle-ci étant lié à l'indice de la carte CPU.

#### Parameters

- **** (void)

#### Returns

void

**Details:**
pas de sémaphore car initialisé dans tache démarrage et jamais réécrite

