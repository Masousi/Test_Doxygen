# GestXprep.h

📄 Back to [Index](../index.md)

---

### `DELAISUSPENSIONTACHEXPREP`

- Type: **define**

### `TAIPILETACHE_XPREP`

- Type: **define**

### `MASKRACKSXPREP`

- Type: **define**

### `XPREPAUCUNRACK`

- Type: **define**

### `PROBLEMEAGITATION`

- Type: **define**

### `RASAGITATION`

- Type: **define**

### `MASKCLIGNOTERLED`

- Type: **define**

### `LED1XPREP`

- Type: **define**

### `LED2XPREP`

- Type: **define**

### `LED3XPREP`

- Type: **define**

### `LED4XPREP`

- Type: **define**

### `LEDETEINTXPREP`

- Type: **define**

### `LEDROUGEXPREP`

- Type: **define**

### `LEDVERTEXPREP`

- Type: **define**

### `TOUTCLIGNOTER`

- Type: **define**

### `PERIODECLIGNOTEMENTLEDXPREP`

- Type: **define**

### `NBLEDSXPREP`

- Type: **define**

### `NBRACKXPREP`

- Type: **define**

### `NBMESSMAXMBMESSAGEINFOCBTACHEIDPOSITIVECBXPREP`

- Type: **define**

### `TEMPSDEBASEXPREP`

- Type: **define**

### `VALEURTEMPOMAXINSERTIONRACKXPREP`

- Type: **define**

### `TEMPSMEMORACKXPREP`

- Type: **define**

### `TAILLEMAXCBXPREP`

- Type: **define**

### `NBRACKMEMORISEXPREP`

- Type: **define**

### `PASDECBINDENTIQUE`

- Type: **define**

### `e_DefautXprep`

- Type: **enum**


#### Returns



### `nG_TabPileTache_Xprep`

- Type: **variable**


#### Returns

OS_STACKPTR int

### `sG_TCBTache_Xprep`

- Type: **variable**


#### Returns

OS_TASK

### `sG_MB_CB_XPREP`

- Type: **variable**


#### Returns

OS_Q

### `sG_MBMessageXPREP`

- Type: **variable**


#### Returns

S_MESSAGEINFOCBXPREP

### `sG_MessExtraitMBMessageInfoCBXPREP`

- Type: **variable**


#### Returns

S_MESSAGEINFOCBXPREP

### `sG_Tab_TempsXprep`

- Type: **variable**


#### Returns

S_TEMPSXPREP

### `sG_SemaRAccesStrTempsXprep`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Tab_TempsXprep_Memo`

- Type: **variable**


#### Returns

S_TEMPSXPREP

### `sG_ContexteXprep`

- Type: **variable**


#### Returns

S_CONTEXTEXPREP

### `sG_SemaRAccesStrContexteXprep`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_InformationXprep`

- Type: **variable**


#### Returns

S_INFORMATIONXPREP

### `sG_SemaRAccesStrInformationXprep`

- Type: **variable**


#### Returns

OS_RSEMA

### `CreatSemaRGest_Xprep`

- Type: **function**

**Summary:** création des sémaphores pour le module xprep

#### Parameters

- **** (void)

#### Returns

void

### `Init_Xprep`

- Type: **function**

**Summary:** cette fonction initialise les variables relatives au module xprep


#### Returns

void

### `Init_Generale_Xprep`

- Type: **function**

**Summary:** fonction d'init de l'xprep appellée seulement au démarrage

#### Parameters

- **** (void)

#### Returns

void

### `InitStrInformationXprep`

- Type: **function**

**Summary:** init de la structure d'information de l'xprep

#### Parameters

- **** (void)

#### Returns

void

### `InitStrContexteXprep`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de contexte de l'xprep

#### Parameters

- **** (void)

#### Returns

void

### `Init_Structure_TempsXprep`

- Type: **function**

**Summary:** cette fonction vient initialiser les temps et variables xprep pour un rack

#### Parameters

- **pts_TabStructTempsXprep** (S_TEMPSXPREP *)

#### Returns

void

**Details:**
c_NumRack

### `Copie_CB_Xprep`

- Type: **function**

**Summary:** cette fonction permet de copier un CB d'une structure plan rack à une structure xprep

#### Parameters

- **c_NumeroRail** (OS_U8)
- **c_TailleCB** (OS_U8)
- **ptc_CBAssos** (OS_I8 *)

#### Returns

void

**Details:**
c_TailleCB        ptc_CBAssos

### `Renvoie_Index_si_CB_Memorise`

- Type: **function**

**Summary:** cette fonction renvoie l'index du Cb dans le tableau mémorisé si celui ci est présent si pas de CB indentique trouvé PASDECBINDENTIQUE sinon l'index varie de 0 à NBRACKMEMORISEXPREP

#### Parameters

- **c_NumeroRail** (OS_U8)

#### Returns

OS_U8

### `LireEtatActivationStrContexteXprep`

- Type: **function**

**Summary:** renvoie l'etat d'activation xprep

#### Parameters

- **** (void)

#### Returns

OS_U8

### `Pilotage_Moteur_Agitation_Xprep`

- Type: **function**

**Summary:** cette fonction pilote le moteur agitation de l'xprep (MARCHE/ARRET)

#### Parameters

- **c_indicMA** (OS_U8)

#### Returns

void

### `Relecture_Etat_Racks_Xprep`

- Type: **function**

**Summary:** cette fonction renvoie l'état d'un des 4 racks XPREP (Present/Absent) (0 à 3)

#### Parameters

- **c_numeroRack** (OS_U8)

#### Returns

OS_U8

### `Besoin_Agiter_Xprep`

- Type: **function**

**Summary:** cette fonction Indique si il est nécessaire d'agiter (au moins un rack présent)


#### Returns

OS_U8

**Details:**
VRAI ou FAUX

### `Lecture_Monostable_Agitation`

- Type: **function**

**Summary:** cette fonction renvoie l'etat du capteur d'agitation afin de détecter un problème


#### Returns

OS_U8

### `Demande_Clignotement_Leds`

- Type: **function**

**Summary:** cette fonction vient regarder le tableau d'etat des leds pour gérer le clignotement de maniere periodique Les 4 bits de poids forts sont utilisés pour indiquer une demande de clignotement d'une led Cela vient changer la structure d'etat des leds en mettant le bit de clignotement à 1

#### Parameters

- **c_ledAClignoter** (OS_U8)

#### Returns

void

**Details:**
Exemple : c_ledAClignoter = 0b00000100 On vient passer le bit 0 de c_tabEtatLEDXPREP[2] à 1

### `Gestion_Clignotement_LED`

- Type: **function**

**Summary:** cette fonction permet de piloter les leds qui ont une demande de clignotement à 1


#### Returns

void

### `Tache_Xprep`

- Type: **function**

**Summary:** tache qui gère l'XPREP


#### Returns

void

### `Convertir_Numero_Rack`

- Type: **function**

**Summary:** cette fonction convertit le num rack en décimal

#### Parameters

- **c_BitChange** (OS_U8)

#### Returns

OS_U8

**Details:**
c_BitChange

### `Convertir_Numero_Rack_Inverse`

- Type: **function**

**Summary:** cette fonction convertit le num decimal en rack binaire

#### Parameters

- **c_NumRack** (OS_U8)

#### Returns

OS_U8

**Details:**
c_BitChange

### `Allumage_Extinction_LED_XPREP`

- Type: **function**

**Summary:** cette fonction va allumer d'une couleur une led de l'XPREP c_Couleur = 0 --> eteinte (coupe aussi le clignotement) c_Couleur = 1 --> rouge c_Couleur = 2 --> vert c_ledConcernee de 0 à 3

#### Parameters

- **c_ledConcernee** (OS_U8)
- **c_Couleur** (OS_U8)

#### Returns

void

**Details:**
c_ledConcernee        c_Couleur

### `Determine_Etat_Rack_Xprep`

- Type: **function**

**Summary:** cette fonction renvoie l'etat courant du rack concerne

#### Parameters

- **c_NumRack** (OS_U8)

#### Returns

enum e_EtatRackXprep

**Details:**
c_NumRack       enum e_EtatRackXprep

