# Fonction_commune.h

📄 Back to [Index](../index.md)

---

### `SECTION_SRAM1`

- Type: **define**

### `SECTION_SRAM2`

- Type: **define**

### `SECTION_DTCMRAM`

- Type: **define**

### `SECTION_BACKUP_RAM`

- Type: **define**

### `SECTION_RAM_D2`

- Type: **define**

### `SECTION_RAM_D3`

- Type: **define**

### `SRAM_SIZE`

- Type: **define**

### `SRAM1_ADDR`

- Type: **define**

### `SRAM2_ADDR`

- Type: **define**

### `BKPSRAM_BASE`

- Type: **define**

### `RAMD2_ADDR`

- Type: **define**

### `RAMD2_SIZE`

- Type: **define**

### `RAMD3_ADDR`

- Type: **define**

### `RAMD3_SIZE`

- Type: **define**

### `TAILLE_TABLE_TRACE_COMMUNE`

- Type: **define**

### `DUREE_MINI_CRENEAU_AMORCAGE_LIQUIDE_SYS_BRAS`

- Type: **define**

### `EXPIRATION_PROCHE_AMORCAGE_LIQUIDE_SYS_BRAS`

- Type: **define**

### `DUREE_MINI_CRENEAU_AMORCAGE_DESORB_BRAS`

- Type: **define**

### `EXPIRATION_PROCHE_AMORCAGE_DESORB_BRAS`

- Type: **define**

### `DUREE_MINI_CRENEAU_AMORCAGE_WASH_1_LAVEUR`

- Type: **define**

### `DUREE_MINI_CRENEAU_AMORCAGE_WASH_2_LAVEURS`

- Type: **define**

### `DUREE_MINI_CRENEAU_AMORCAGE_WASH_3_LAVEURS`

- Type: **define**

### `DUREE_MINI_CRENEAU_AMORCAGE_WASH_4_LAVEURS`

- Type: **define**

### `EXPIRATION_PROCHE_AMORCAGE_WASH_LAVEURS`

- Type: **define**

### `DUREE_MINI_CRENEAU_AMORCAGE_TRIGGERS_LUMINO`

- Type: **define**

### `EXPIRATION_PROCHE_AMORCAGE_TRIGGERS_LUMINO`

- Type: **define**

### `e_NumeroCompteurPlanCompteurs`

- Type: **enum**


#### Returns



### `e_IndicValeurEchecOuvrantNonFerme`

- Type: **enum**


#### Returns



### `e_Etat_Creneau_Amorcage_Run`

- Type: **enum**


#### Returns



### `cG_TabInitCodeBarre`

- Type: **variable**


#### Returns

OS_I8

### `sG_SemaRAccesControleurCRC`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_PlanEtatAutomate`

- Type: **variable**


#### Returns

S_PLANETATAUTOMATE

### `sG_PlanIdentificationConfigurationAutomate`

- Type: **variable**


#### Returns

S_PLANIDENTIFICATIONCONFIGURATIONAUTOMATE

### `sG_SemaRPlanEtatAutomate`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRPlanIdentificationConfigurationAutomate`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_PlanCompteRenduOrdreDirect`

- Type: **variable**


#### Returns

S_PLANCOMPTERENDUORDREDIRECT

### `sG_SemaRPlanCompteRenduOrdreDirect`

- Type: **variable**


#### Returns

OS_RSEMA

### `lG_SynchroTempsSeconde01011970`

- Type: **variable**


#### Returns

OS_U32

### `sG_SemaRAccesSynchroTempsSeconde01011970`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesGestionMarcheArretLampe`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_IndicMarcheArretLampe`

- Type: **variable**


#### Returns

OS_U8

### `sG_SemaRAccesGestionMarcheArretCouronneReaction`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_MarcheArretChauffageCouronne`

- Type: **variable**


#### Returns

S_MARCHE_ARRET_COURONNE

### `sG_MomentPrevisionnelFinCharge`

- Type: **variable**


#### Returns

S_MOMENTPREVISIONNELFINCHARGE

### `sG_SemaRAccesStrMomentPrevisionnelFinCharge`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Sema_R_Acces_Tab_Charge_Travail_IHM`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Gestion_Charge_Travail_IHM`

- Type: **variable**


#### Returns

S_GESTION_CHARGE_TRAVAIL_IHM

### `sG_Sema_R_Acces_Tab_Charge_Ancillaires_IHM`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SommeChargesAncillaires`

- Type: **variable**


#### Returns

S_SOMME_GLOBALE_VOLUME_CHARGE

### `n_ConfigurationsCartouche`

- Type: **variable**


#### Returns

OS_U16

### `sG_Sema_Acces_Configuration_Cartouche`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_TableTraceCommune`

- Type: **variable**


#### Returns

OS_U8

### `nG_IndexTableCommune`

- Type: **variable**


#### Returns

OS_U16

### `sG_SemaRIndicCartographieCouronneRougeDeCresol`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_IndicCartographieCouronneRougeDeCresol`

- Type: **variable**


#### Returns

OS_U8

### `cG_ModeBancTestESP`

- Type: **variable**


#### Returns

OS_U8

### `__attribute__`

- Type: **function**

#### Parameters

- **** ((section(".version_appli")))

#### Returns

const OS_U8

### `__attribute__`

- Type: **function**

#### Parameters

- **** ((section(".revision_appli")))

#### Returns

const OS_U8

### `__attribute__`

- Type: **function**

#### Parameters

- **** ((section(".patch_appli")))

#### Returns

const OS_U8

### `__attribute__`

- Type: **function**

#### Parameters

- **** ((section(".info_micro")))

#### Returns

const OS_U8

### `CreatSemaRCommun`

- Type: **function**

**Summary:** cette fonction permet de créer les sémaphores ressources communs.

#### Parameters

- **** (void)

#### Returns

void

### `InitGeneraleFonctionCommune`

- Type: **function**

**Summary:** cette fonction permet d'effectuer les initialisations générales concernant les fonctions communes.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrMomentPrevisionnelFinCharge`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de calcul du moment prévisionnel de fin de la charge de travail.

#### Parameters

- **** (void)

#### Returns

void

### `Init_Gestion_Charge_Travail_IHM`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de gestion charge de travail présente dans l'IHM.

#### Parameters

- **** (void)

#### Returns

void

### `ConverASCIIDecimalUChar`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion ASCII -> décimal d'un unsigned char et de retourner

#### Parameters

- **ptc_TabCarASCIIAConver** (OS_I8 *)
- **c_NombreCarAConver** (OS_U8)

#### Returns

OS_U8

**Details:**
ptc_TabCarASCIIAConver        c_NombreCarAConver

### `ConverASCIIDecimalUShort`

- Type: **function**

**Summary:** ette fonction permet de faire une conversion ASCII -> décimal d'un unsigned short et de retourner la valeur.

#### Parameters

- **ptc_TabCarASCIIAConver** (OS_I8 *)
- **c_NombreCarAConver** (OS_U8)

#### Returns

OS_U16

**Details:**
ptc_TabCarASCIIAConver        c_NombreCarAConver

### `ConverASCIIDecimalULong`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion ASCII -> décimal d'un unsigned long et de retourner la valeur.

#### Parameters

- **ptc_TabCarASCIIAConver** (OS_I8 *)
- **c_NombreCarAConver** (OS_U8)

#### Returns

OS_U32

**Details:**
ptc_TabCarASCIIAConver        c_NombreCarAConver

### `ConverASCIIHexaUChar`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion ASCII -> hexadécimal d'un unsigned char et de retourner la valeur.

#### Parameters

- **ptc_TabCarASCIIAConver** (OS_I8 *)
- **c_NombreCarAConver** (OS_U8)

#### Returns

OS_U8

**Details:**
ptc_TabCarASCIIAConver        c_NombreCarAConver

### `ConverASCIIHexaUShort`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion ASCII -> hexadécimal d'un unsigned short et de retourner la valeur.

#### Parameters

- **ptc_TabCarASCIIAConver** (OS_I8 *)
- **c_NombreCarAConver** (OS_U8)

#### Returns

OS_U16

**Details:**
ptc_TabCarASCIIAConver        c_NombreCarAConver

### `ConverASCIIHexaULong`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion ASCII -> hexadécimal d'un unsigned long et de retourner la valeur.

#### Parameters

- **ptc_TabCarASCIIAConver** (OS_I8 *)
- **c_NombreCarAConver** (OS_U8)

#### Returns

OS_U32

**Details:**
ptc_TabCarASCIIAConver        c_NombreCarAConver

### `ConvHexaASCIICharStockTab`

- Type: **function**

**Summary:** convertit un char hexa en ASCII

#### Parameters

- **c_CharAConver** (OS_I8)
- **ptc_TabStockConver** (OS_U8 *)

#### Returns

void

**Details:**
c_CharAConver        ptc_TabStockConver

### `ConvHexaASCIIShortStoTab`

- Type: **function**

**Summary:** convertit un short hexa en ASCII

#### Parameters

- **n_ShortAConver** (OS_I16)
- **ptc_TabStockConver** (OS_U8 *)

#### Returns

void

**Details:**
n_ShortAConver        ptc_TabStockConver

### `ConvHexaASCIILongStoTab`

- Type: **function**

**Summary:** convertit un long hexa en ASCII

#### Parameters

- **l_LongAConver** (OS_I32)
- **ptc_TabStockConver** (OS_U8 *)

#### Returns

void

**Details:**
l_LongAConver        ptc_TabStockConver

### `ConvUShortHexaULongDecimal`

- Type: **function**

**Summary:** convertit ushort hexa en ulong decimal

#### Parameters

- **n_UShortAConver** (OS_U16)

#### Returns

OS_U32

**Details:**
n_UShortAConver

### `ConverASCIIHexaUShortElementCodeAppliEmbarquee`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion ASCII -> hexadécimal et de retourner la valeur, pour le traitement spécifique de l'élément code de l'application embarquée.

#### Parameters

- **ptc_TabCarASCIIAConver** (OS_I8 *)

#### Returns

OS_U16

**Details:**
ptc_TabCarASCIIAConver

### `LecEtatExecutionOrdreDirect`

- Type: **function**

**Summary:** cette fonction permet de lire l'état exécution ordre direct dans le plan compte rendu d'ordre direct.

#### Parameters

- **** (void)

#### Returns

enum e_DiffEtatExecutionOrdreDirect

### `LecIndicOrdreDirectDejaLance`

- Type: **function**

**Summary:** cette fonction permet de lire l'indicateur au moins un ordre direct déjà lancé.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `RecopieZoneMemoireAvecSuspensionTache`

- Type: **function**

**Summary:** cette fonction permet de recopier une zone mémoire source dans une zone mémoire destination.

#### Parameters

- **ptc_ZoneDestination** (OS_U8 *)
- **ptc_ZoneSource** (OS_U8 *)
- **l_TailleZoneARecopier** (OS_U32)

#### Returns

void

**Details:**
ptc_ZoneDestination        ptc_ZoneSource        l_TailleZoneARecopier

### `EcrGeneralePlanCompteRenduOrdreDirect`

- Type: **function**

**Summary:** cette fonction permet l'écriture générale dans la structure plan compte rendu d'ordre direct.

#### Parameters

- **c_NbParamInconnuDecodageOrdreDirect** (OS_U8)
- **e_EtatExecutionOrdreDirect** (enum e_DiffEtatExecutionOrdreDirect)
- **l_DernierNumeroTraiteOrdreDirect** (OS_U32)
- **n_FonctionConcerneeOrdreDirect** (OS_U16)
- **c_IndicOrdreDirectDejaLance** (OS_U8)

#### Returns

void

**Details:**
c_NbParamInconnuDecodageOrdreDirect        e_EtatExecutionOrdreDirect        l_DernierNumeroTraiteOrdreDirect        n_FonctionConcerneeOrdreDirect        c_IndicOrdreDirectDejaLance

### `ConvDecimalASCIIULongStoTab`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion décimale -> ASCII d'un unsigned long et de stocker le résultat dans un tableau.

#### Parameters

- **l_ULongAConver** (OS_U32)
- **ptc_TabStockConver** (OS_I8 *)
- **c_LimitationNombreOctetsAStock** (OS_U8)

#### Returns

void

**Details:**
l_ULongAConver        ptc_TabStockConver        c_LimitationNombreOctetsAStock

### `ConvDecimalASCIIUCharStoTab`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion décimale -> ASCII d'un unsigned char et de stocker le résultat dans un tableau.

#### Parameters

- **c_UCharAConver** (OS_U8)
- **ptc_TabStockConver** (OS_I8 *)
- **c_LimitationNombreOctetsAStock** (OS_U8)

#### Returns

void

**Details:**
c_UCharAConver        ptc_TabStockConver        c_LimitationNombreOctetsAStock

### `ConvHexaASCIIUShortStoTab`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion hexadécimal -> ASCII d'un unsigned short et de stocker le résultat dans un tableau.

#### Parameters

- **c_UShortAConver** (OS_U16)
- **ptc_TabStockConver** (OS_I8 *)
- **c_LimitationNombreOctetsAStock** (OS_U8)

#### Returns

void

**Details:**
c_UShortAConver        ptc_TabStockConver        c_LimitationNombreOctetsAStock

### `ConvDecimalASCIIUShortStoTab`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion décimale -> ASCII d'un unsigned short et de stocker le résultat dans un tableau.

#### Parameters

- **n_UShortAConver** (OS_U16)
- **ptc_TabStockConver** (OS_I8 *)
- **c_LimitationNombreOctetsAStock** (OS_U8)

#### Returns

void

**Details:**
n_UShortAConver        ptc_TabStockConver        c_LimitationNombreOctetsAStock

### `InitPlanCompteRenduOrdreDirect`

- Type: **function**

**Summary:** cette fonction permet d'initialiser le plan compte rendu d'ordre direct.

#### Parameters

- **** (void)

#### Returns

void

### `CalculCRCZoneMemoire`

- Type: **function**

**Summary:** cette fonction permet de calculer la CRC sur une zone mémoire.

#### Parameters

- **ptc_DebutZone** (OS_U8 *)
- **l_TailleZone** (OS_U32)
- **n_BaseCalculCRC** (OS_U16)

#### Returns

OS_U16

**Details:**
ptc_DebutZone        l_TailleZone        n_BaseCalculCRC

### `inverse_endiannes`

- Type: **function**

**Summary:** permet d'inverser un entier non signé sur 32 bits

#### Parameters

- **l_value** (OS_U32)

#### Returns

OS_U32

**Details:**
l_value

### `InitialiserStructureChargeAncillaire`

- Type: **function**

**Summary:** cette fonction permet de mettre a zero l'ensemble des volumes d'une structure de charge ancillaire

#### Parameters

- **ptr_Volumes_Charge_Ancillaires** (S_PARAM_ELEMENT_VOLUME_CHARGE *)

#### Returns

void

**Details:**
ptr_Volumes_Charge_Ancillaires

### `CalculCRCRecopieDevalideBufferTampon`

- Type: **function**

**Summary:** cette fonction permet de calculer la CRC, recopier le contenu d'un buffer tampon dans un buffer et dévalider le contenu du buffer tampon.

#### Parameters

- **pt_BufferTampon** (void *)
- **ptn_CRCBufferTampon** (OS_U16 *)
- **pt_BufferDestination** (void *)
- **n_TailleBuffer** (OS_U16)

#### Returns

void

**Details:**
pt_BufferTampon        ptn_CRCBufferTampon        pt_BufferDestination        n_TailleBuffer

### `ConvHexaASCIIULongStoTab`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion hexadécimal -> ASCII d'un unsigned long et de stocke le résultat dans un tableau.

#### Parameters

- **c_ULongAConver** (OS_U32)
- **ptc_TabStockConver** (OS_I8 *)
- **c_LimitationNombreOctetsAStock** (OS_U8)

#### Returns

void

**Details:**
c_ULongAConver        ptc_TabStockConver        c_LimitationNombreOctetsAStock

### `LecSynchroTempsSeconde01011970`

- Type: **function**

**Summary:** cette fonction permet de lire la variable générale synchronisation temps en seconde depuis le 01/01/1970. Pas de paramètres en entrée pour gagner du temps.

#### Parameters

- **** (void)

#### Returns

OS_U32

### `UtilisationPackageThermique`

- Type: **function**

**Summary:** cette fonction permet de retourner un état utilisation du package thermique.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `ConvHexaASCIIUCharStoTab`

- Type: **function**

**Summary:** cette fonction permet de faire une conversion hexadécimal -> ASCII d'un unsigned char et de stocker le résultat dans un tableau.

#### Parameters

- **c_UCharAConver** (OS_U8)
- **ptc_TabStockConver** (OS_I8 *)
- **c_LimitationNombreOctetsAStock** (OS_U8)

#### Returns

void

**Details:**
c_UCharAConver        ptc_TabStockConver        c_LimitationNombreOctetsAStock

### `Donne_Type_Lampe`

- Type: **function**

**Summary:** Cette fonction retourne le type de spectro.


#### Returns

enum e_Type_Lampe

### `Config_Activation_TriggerAetB`

- Type: **function**

**Summary:** Cette fonction permet d'indiquer si la configuration système activation des triggers A et B.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `InitialiserMesureCharge`

- Type: **function**

**Summary:** InitialiserMesureCharge.

#### Parameters

- **pts_Charge** (S_INDICATEUR_CHARGE *)

#### Returns

void

**Details:**
pts_Charge

### `init_Gestion_Cartouche`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la configuration de l'automate. fonctionnement de la condition de compilation CONFIG_CARTOUCHE :

#### Parameters

- **** (void)

#### Returns

void

**Details:**
0 Tout autoriser 1 Uniquement euroimmun 2 Tout sauf euroimmun

### `InitPlanEtatAutomate`

- Type: **function**

**Summary:** cette fonction permet d'initialiser le plan état automate.

#### Parameters

- **** (void)

#### Returns

void

### `InitPlanIdentificationConfigurationAutomate`

- Type: **function**

**Summary:** cette fonction permet d'initialiser le plan identification et configuration automate

#### Parameters

- **** (void)

#### Returns

void

### `StockEvtPtTCBTache`

- Type: **function**

**Summary:** cette fonction permet de stocker un événement et un pointeur sur le TCB (Task Control Block) d'une tâche dans une structure spécifique associée à une tâche.

#### Parameters

- **c_EvtAStock** (OS_U8)
- **pts_TCBAStock** (OS_TASK *)
- **pts_EvtPtTCBTacheGenEvt** (S_EVTPTTCBTACHEGENEVT *)

#### Returns

void

**Details:**
c_EvtAStock        pts_TCBAStock        pts_EvtPtTCBTacheGenEvt

### `LireCompteurPlanCompteursEEPROM`

- Type: **function**

**Summary:** cette fonction permet de lire la valeur d'un compteur dans le plan des compteurs en EEPROM

#### Parameters

- **e_NumeroCompteur** (enum e_NumeroCompteurPlanCompteurs)
- **ptl_StockValeurCompteur** (OS_U32 *)

#### Returns

OS_U8

**Details:**
e_NumeroCompteur        ptl_StockValeurCompteur

### `EcrireCompteurPlanCompteursEEPROM`

- Type: **function**

**Summary:** cette fonction permet d'écrire la valeur d'un compteur dans le plan des compteurs en EEPROM

#### Parameters

- **e_NumeroCompteur** (enum e_NumeroCompteurPlanCompteurs)
- **l_ValeurCompteur** (OS_U32)

#### Returns

OS_U8

**Details:**
e_NumeroCompteur        l_ValeurCompteur

### `IncrementerCompteurPlanCompteursEEPROM`

- Type: **function**

**Summary:** cette fonction permet d'incrémenter la valeur d'un compteur dans le plan des compteurs en EEPROM

#### Parameters

- **e_NumeroCompteur** (enum e_NumeroCompteurPlanCompteurs)
- **l_IncrementCompteur** (OS_U32)

#### Returns

OS_U8

**Details:**
e_NumeroCompteur        l_IncrementCompteur

### `MoyenneCompteurPlanCompteursEEPROM`

- Type: **function**

**Summary:** cette fonction permet de faire la moyenne sur la valeur d'un compteur dans le plan des compteurs en EEPROM

#### Parameters

- **e_NumeroCompteur** (enum e_NumeroCompteurPlanCompteurs)
- **l_IncrementCompteur** (OS_U32)

#### Returns

OS_U8

**Details:**
e_NumeroCompteur        l_IncrementCompteur

### `Datage`

- Type: **function**


#### Returns

OS_U32

### `EcrSynchroTempsSeconde01011970`

- Type: **function**

**Summary:** cette fonction permet d'écrire le temps en seconde dans la variable générale synchronisation temps en seconde depuis le 01/01/1970.

#### Parameters

- **l_SynchroTempsSeconde01011970** (OS_U32)

#### Returns

void

**Details:**
l_SynchroTempsSeconde01011970

### `Nb_Chiffre_Parametre_String`

- Type: **function**

**Summary:** cette fonction permet de retourner le nombre de chiffres d'un paramètre dans une chaîne de caractère.

#### Parameters

- **ptc_String** (OS_U8 *)

#### Returns

OS_U8

**Details:**
ptc_String

### `Calcul_Hauteur_Detection_Zone_Haute`

- Type: **function**

**Summary:** cette fonction calcule la hauteur limite entre la détection zone haute et la détection permise pour les échantillons

#### Parameters

- **e_contenant** (enum e_Contenant)
- **c_NumeroRack** (OS_U16)

#### Returns

OS_U16

**Details:**
e_contenant

### `Donne_Type_Portoir_Ech`

- Type: **function**

**Summary:** cette fonction retourne le type de portoir ech


#### Returns

enum e_Type_Portoir_Ech

### `OS_DelayJusqua65535secondes`

- Type: **function**

**Summary:** cette fonction permet d'étendre la fonction du noyau temps réel OS_Delay() jusqu'à une durée de 65535 secondes.

#### Parameters

- **n_DureeEnSeconde** (OS_U16)

#### Returns

void

**Details:**
n_DureeEnSeconde

### `DemarrerMesureCharge`

- Type: **function**

**Summary:** cette fonction initialise les donnes de depart d'une mesure de charge

#### Parameters

- **pts_Charge** (S_INDICATEUR_CHARGE *)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
pts_Charge        l_MomentActuel

### `FinirMesureCharge`

- Type: **function**

**Summary:** cette fonction initialise les donnes de depart d'une mesure de charge

#### Parameters

- **pts_Charge** (S_INDICATEUR_CHARGE *)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
pts_Charge        l_MomentActuel

### `Donne_Autorisation_Fonctionnement_Sans_Cuve`

- Type: **function**


#### Returns

OS_U8

### `Calcul_Volume_Mort_Contenant`

- Type: **function**

**Summary:** cette fonction calcule le volume mort d'un contenant en tenant compte de sa zone. Cette fonction ne gère pas l'ajustement de la planéité

#### Parameters

- **n_emplacement** (OS_U16)
- **e_contenant** (enum e_Contenant)

#### Returns

OS_U16

**Details:**
n_emplacement        e_contenant

### `Donne_Activation_Desorb`

- Type: **function**

**Summary:** cette fonction retourne l'activation du désorb


#### Returns

OS_U8

### `GestionMiseAuDechetCuvetteFctModule`

- Type: **function**

**Summary:** cette fonction permet de gérer la mise au déchet d'une cuvette en fonction du module disponible.

#### Parameters

- **c_NumeroCuvette** (OS_U8)

#### Returns

OS_U8

**Details:**
c_NumeroCuvette

### `Donne_Poubelle_Solide_Utilisable`

- Type: **function**

**Summary:** cette fonction indique si la poubelle solide est présente et non pleine pour évacuer une cuvette


#### Returns

OS_U8

### `Modif_Plan_Cuvette_Mise_Dechets`

- Type: **function**

**Summary:** cette fonction permet de modifier un élément du plan des cuvettes pour préparer une mise aux déchets.

#### Parameters

- **c_Numero_Cuvette** (OS_U8)

#### Returns

void

**Details:**
c_Numero_Cuvette

### `Gestion_Decompte_Poubelle_Solide`

- Type: **function**

**Summary:** cette fonction incrémente le plan des emplacements pour la poubelle solide


#### Returns

void

### `Donne_Type_Recepteur_SpectroLED`

- Type: **function**

**Summary:** Fonction qui permet de retourner le type de récepteur du spectrophotomètre:

#### Parameters

- **** (void)

#### Returns

enum e_Recepteur_Spectro

**Details:**
pour iSYS: carte V1 ou V2 pour i10: Lampe V1 ou Lampe V2(trou diam 3.7 mm)

### `TraceCuvetteLectureDO`

- Type: **function**

**Summary:** cette fonction permet d'écrire des informations trace cuvette lecture DO.

#### Parameters

- **c_NumeroPremiereCuvetteLectureDO** (OS_U8)
- **c_NumeroDerniereCuvetteLectureDO** (OS_U8)

#### Returns

void

**Details:**
c_NumeroPremiereCuvetteLectureDO        c_NumeroDerniereCuvetteLectureDO

### `TraceLectureDO`

- Type: **function**

**Summary:** cette fonction permet d'écrire des informations trace lecture DO.

#### Parameters

- **** (void)

#### Returns

void

### `ActivationCartographieCouronne`

- Type: **function**

**Summary:** cette fonction permet de retourner la valeur de l'indicateur cartographie couronne réactionnelle avec Rouge de Crésol.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `CalculerTemperatureAmbiante`

- Type: **function**

**Summary:** cette fonction permet de calculer la température ambiante en fonction de la température interne

#### Parameters

- **** (void)

#### Returns

OS_U16

### `Gestion_Verrouillage_Tiroir_Reactif`

- Type: **function**

**Summary:** cette fonction pilote le verrouillage du tiroir réactif via la structure sG_VerrouillageLEDTiroirReactif


#### Returns

void

### `Gestion_Verrouillage_Tiroir_Echantillon`

- Type: **function**

**Summary:** cette fonction pilote le verrouillage du tiroir Echantillon via la structure sG_VerrouillageLEDTiroirEchantillon


#### Returns

void

### `Calcul_Creneaux_Amorcage`

- Type: **function**

**Summary:** cette fonction permet de calculer les créneaux d'amorçage (liquide système, DESORB, Wash, trigger A, trigger B).

#### Parameters

- **l_Moment_Actuel** (OS_U32)

#### Returns

void

**Details:**
l_Moment_Actuel

### `Is_Trigger_A_Bord`

- Type: **function**

**Summary:** cette fonction indique si les triggers sont à bords ou non


#### Returns

OS_U8

### `Convertit_Position_Portoir_64_Pos_To_Portoir_80_Pos`

- Type: **function**

**Summary:** cette fonction convertit une position du portoir ech 64 positions en une position pour portoir 80 pos. Dans le tableau des emplacements et lors de la relecture des éléments présents, on utilise la position portoir 80 pos

#### Parameters

- **n_emplacement** (OS_U16 *)
- **c_type_conversion** (OS_U8)

#### Returns

void

**Details:**
n_emplacement        c_type_conversion

### `Indique_Necessite_Agitation`

- Type: **function**

**Summary:** cette fonction indique si l'agitation d'un ou des deux portoirs réactifs est nécessaire


#### Returns

void

### `ActivationModuleFctConfigAutomate`

- Type: **function**

**Summary:** cette fonction permet d'activer ou non les modules en fonction de la configuration automate.

#### Parameters

- **** (void)

#### Returns

void

### `OperationsMiseSousTensionAutomate`

- Type: **function**

**Summary:** cette fonction permet d'effectuer les opérations nécessaires à la mise sous tension ou mise en veille de l'automate.

#### Parameters

- **e_TypeOperation** (enum e_TypeOperationMiseSousTensionVeilleAutomate)

#### Returns

void

**Details:**
e_TypeOperation

### `Gestion_Utilisation_Racks_Echantillon`

- Type: **function**

**Summary:** cette fonction s'occupe de la gestion du nombre de tests en cours pour chaque rack echantillon

#### Parameters

- **c_AjoutTest** (OS_U8)
- **n_Emplacement** (OS_U16)

#### Returns

void

**Details:**
c_AjoutTest        n_Emplacement

### `RetrancherVolumeChargeAncillaireASommeChargeAncillaire`

- Type: **function**

**Summary:** cette fonction permet de retrancher des charges ancillaires a la somme de charge ancillaire

#### Parameters

- **s_Volumes_Charge_Ancillaires** (S_PARAM_ELEMENT_VOLUME_CHARGE)
- **n_VolumeChargeLiquideSysteme_Dilution** (OS_U16)
- **n_VolumeChargeDecontaminantSpecifique_Dilution** (OS_U16)
- **c_VolumeChargeCuvettes_Dilution** (OS_U8)

#### Returns

void

**Details:**
s_Volumes_Charge_Ancillaires        n_VolumeChargeLiquideSysteme_Dilution        n_VolumeChargeDecontaminantSpecifique_Dilution        c_VolumeChargeCuvettes_Dilution

### `CalculerChargeAncillaireFonctionLavage`

- Type: **function**

**Summary:** cette fonction permet de calculer la charge de Wash en fonction du motif de lavage au gestionnaire de structure

#### Parameters

- **c_MotifLavageCodeParBit** (OS_U8)
- **ptr_Volumes_Charge_Ancillaires** (S_PARAM_ELEMENT_VOLUME_CHARGE *)

#### Returns

void

**Details:**
c_MotifLavageCodeParBit        ptr_Volumes_Charge_Ancillaires

### `CalculerChargeAncillaireFonctionRincage`

- Type: **function**

**Summary:** cette fonction permet de calculer la charge Liquide systeme et decontaminant specifique en fonction du numero de rincage au gestionnaire de structure

#### Parameters

- **e_Rincage** (enum e_Type_Rincage)
- **n_VolumeFlush** (OS_U16)
- **ptr_Volumes_Charge_Ancillaires** (S_PARAM_ELEMENT_VOLUME_CHARGE *)

#### Returns

void

**Details:**
e_Rincage        n_VolumeFlush        ptr_Volumes_Charge_Ancillaires

### `CalculerVolumeWash`

- Type: **function**

**Summary:** cette fonction permet de calculer le nombre d'injections de WASh à partir du motif de lavage code par bit

#### Parameters

- **c_MotifLavageCodeParBit** (OS_U8)

#### Returns

OS_U32

**Details:**
c_MotifLavageCodeParBit

### `CalculerVolumeDecontaminantSpecifique`

- Type: **function**

**Summary:** cette fonction permet de calculer le volume de Decontaminant Specifique a partir des parametres du rincage

#### Parameters

- **e_Rincage** (enum e_Type_Rincage)

#### Returns

OS_U32

**Details:**
e_Rincage

### `CalculerVolumeLiquideSysteme`

- Type: **function**

**Summary:** cette fonction permet de calculer le volume de liquide systeme a partir des parametres du rincage

#### Parameters

- **e_Rincage** (enum e_Type_Rincage)

#### Returns

OS_U32

**Details:**
e_Rincage

### `ActivationRotationPeriodique`

- Type: **function**

**Summary:** cette fonction permet de retourner l'indicateur activation des rotations périodiques homogénéisation température liquide cuvette package thermique.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `Init_RAM`

- Type: **function**

**Summary:** Cette fonction initialise les RAM avec des zeros.


#### Returns

void

### `GestionEvacuationCuvettePosteInjection`

- Type: **function**

**Summary:** cette fonction permet de gérer l'évacuation des cuvettes présentes dans poste d'injection


#### Returns

OS_U8

### `GestionEvacuationCuvetteLaveur`

- Type: **function**

**Summary:** cette fonction permet de gérer l'évacuation des cuvettes présentes dans les laveurs.

#### Parameters

- **c_num_laveur** (OS_U8)

#### Returns

OS_U8

**Details:**
c_num_laveur

### `GestionDesOuvrants`

- Type: **function**

**Summary:** cette fonction permet de gérer les ouvrants (tiroirs et capot) de l'automate.

#### Parameters

- **** (void)

#### Returns

enum e_IndicValeurEchecOuvrantNonFerme

### `Evacuation_Cuve_Presente_Plateau`

- Type: **function**

**Summary:** cette fonction évacue des cuvettes restées sur le plateau


#### Returns

OS_U8

### `NumCuvetteGestionLectureDOMiseAuDechet`

- Type: **function**

**Summary:** cette fonction permet de déterminer le numéro de cuvette en position lecture DO pour laquelle une mise au déchet simultannée peut être effectuée.

#### Parameters

- **** (void)

#### Returns

OS_U8

### `Donne_Compteur_NbTestsLibres`

- Type: **function**

**Summary:** Donne_Compteur_NbTestsLibres.


#### Returns

OS_U16

### `CalculMomentPrevisionnelFinCharge_IHM`

- Type: **function**

**Summary:** cette fonction permet de calculer le moment prévisionnel de fin de la charge de travail IHM.

#### Parameters

- **** (void)

#### Returns

void

### `Donne_Rincage_Laveur_DSORB`

- Type: **function**

**Summary:** cette fonction donne l'etat de configuration du rincage des laveurs au DSORB


#### Returns

OS_U8

### `Donne_Zone_Emplacement_Definition_ZMax`

- Type: **function**

**Summary:** cette fonction indique par rapport à quel emplacement est defini le ZMax (portoir reactif ou echantillon) pour un contenant donné

#### Parameters

- **e_contenant** (enum e_Contenant)

#### Returns

enum e_ZonesEmplacements

**Details:**
e_contenant

### `CalculerCRCAppli`

- Type: **function**

**Summary:** cette fonction renvoie la checksum de l'appli embarquée contenue à l'adresse indiquée

#### Parameters

- **l_AdresseAppli** (OS_U32 *)

#### Returns

OS_U32

**Details:**
OS_U32

### `Enregistrer_Etat_Ancillaires`

- Type: **function**


#### Returns

void

### `Init_Tableau_Ancillaires`

- Type: **function**

**Summary:** cette fonction permet d'init la partie en backup RAM contenant les ancillaires à la premiere mise en route


#### Returns

void

### `Init_BackUpRam`

- Type: **function**

**Summary:** cette fonction permet d'activer la backup ram ainsi que la charge de la batterie


#### Returns

void

### `Test_Coherence_Appli`

- Type: **function**

**Summary:** cette fonction permet de tester la coherence de l'appli stockee en flash avec sa checksum avant un démarrage


#### Returns

OS_U8

### `ModifieNiemeBit`

- Type: **function**

**Summary:** Cette fonction permet de modifier le Nième bit d'un octet d'apres une valeur.

#### Parameters

- **c_entree** (OS_U8)
- **c_nieme** (OS_U8)
- **c_valeur** (OS_U8)

#### Returns

OS_U8

**Details:**
c_nieme        c_valeur

### `EcritBufferEmissionCompteRenduOD_ValReglagePortoirEchPartieAmovible`

- Type: **function**


#### Returns

void

### `EcritBufferEmissionCompteRenduOD_ValReglagePortoir2Reactif`

- Type: **function**


#### Returns

void

### `Enregistrer_En_BackupRAM`

- Type: **function**

**Summary:** cette fonction permet d'enregistrer l'etat des ancillaires en backup RAM Appellée sous une interruption zero latency -> aucune fct EMBOS permise


#### Returns

void

