# GestEntreeSortieToutOuRien.h

📄 Back to [Index](../index.md)

---

### `MASQENTETATPROGRAMFPGA1`

- Type: **define**

### `MASQENTETATPROGRAMFPGA0`

- Type: **define**

### `MASQSORCSSPI`

- Type: **define**

### `MASQSORRESETAPPLICATIONFPGA`

- Type: **define**

### `ADRESSEBINAIRELED1RACKECHANTILLON`

- Type: **define**

### `ADRESSEBINAIRELED2RACKECHANTILLON`

- Type: **define**

### `ADRESSEBINAIRELED3RACKECHANTILLON`

- Type: **define**

### `ADRESSEBINAIRELED4RACKECHANTILLON`

- Type: **define**

### `ADRESSEBINAIRELED5RACKECHANTILLON`

- Type: **define**

### `ADRESSEBINAIRELED6RACKECHANTILLON`

- Type: **define**

### `ADRESSEBINAIRELED7RACKECHANTILLON`

- Type: **define**

### `ADRESSEBINAIRELED8RACKECHANTILLON`

- Type: **define**

### `ADRESSEBINAIRELED9RACKECHANTILLON`

- Type: **define**

### `MASQUEETATLEDRACKECHANTILLON`

- Type: **define**

### `ETATTOUTESLEDRACKECHANTILLONAVERTES`

- Type: **define**

### `ETATLED9AVERT`

- Type: **define**

### `ETATTOUTESLEDRACKECHANTILLONAROUGE`

- Type: **define**

### `ETATLED9AROOUGE`

- Type: **define**

### `NBOCTETREGISTRELEDOUTLED`

- Type: **define**

### `NBOCTETCONFIGDRIVERLED`

- Type: **define**

### `NBOCTETDRIVERToRSPI`

- Type: **define**

### `DELAITRAMESPITOR_US`

- Type: **define**

### `DELAI_LED_CHENILLARD`

- Type: **define**

### `DELAI_ALLE_RETOUR_CHENILLARD`

- Type: **define**

### `e_EtatLedRackEchantillon`

- Type: **enum**


#### Returns



### `sG_SemaR_Indic_Arret_Volontaire_Agitation`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_Indic_Arret_Volontaire_Agitation`

- Type: **variable**


#### Returns

OS_U8

### `sG_SemaR_Indic_Arret_Volontaire_Agitation2`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_Indic_Arret_Volontaire_Agitation2`

- Type: **variable**


#### Returns

OS_U8

### `cG_Marche_Arret_Chauffage_Couronne`

- Type: **variable**


#### Returns

OS_U8

### `sG_SemaR_Gestion_MA_Regul_Num_Rechauffeur_Ligne_ISYS2`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Gestion_MA_Regul_Num_Rechauffeur_Ligne_ISYS2`

- Type: **variable**


#### Returns

S_GEST_MA_REGUL_NUM_RECHAUFFEUR_LIGNE_ISYS2

### `sG_GestionToRAct1`

- Type: **variable**


#### Returns

S_GESTIONTORSPI

### `sG_GestionToRAct2`

- Type: **variable**


#### Returns

S_GESTIONTORSPI

### `sG_Mutex_GestionSPI_ToR_Actionneur1`

- Type: **variable**


#### Returns

OS_MUTEX

### `sG_Mutex_GestionSPI_ToR_Actionneur2`

- Type: **variable**


#### Returns

OS_MUTEX

### `CreatSemaRESTOR`

- Type: **function**

**Summary:** Cette fonction cree les semaphores d'acces pour les E/S binaires.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrGestionSPI_ToR`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `Configure_SPI_ToR`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

### `InitGestESTOR`

- Type: **function**

**Summary:** cette fonction initialise les E/S tout ou rien

#### Parameters

- **** (void)

#### Returns

void

### `EcrEtatCSSPI`

- Type: **function**

**Summary:** cette fonction permet d'écrire un état haut/bas sur la broche CS/ sur la liaison série synchrone SPI (PG15 microcontrôleur).

#### Parameters

- **c_IndicEtatCSSPI** (OS_U8)

#### Returns

void

**Details:**
c_IndicEtatCSSPI

### `EtatFermetureBulle`

- Type: **function**

**Summary:** cette fonction permet de déterminer l'état de fermeture de la bulle VRAI : fermee, FAUX : ouverte

#### Parameters

- **** (void)

#### Returns

OS_U8

### `LecEtatVerrouBulle`

- Type: **function**

**Summary:** Cette fonction retourne l'etat du verrou du capot VRAI : Verrouille FAUX : deverouille.


#### Returns

OS_U8

### `LecModeBancDeTest`

- Type: **function**

**Summary:** Cette fonction indique si on est en config normale automate ou config ESP banc de test en fonction du switch SW1 VRAI : banc de test ESP, FAUX : automate normal complet.


#### Returns

OS_U8

### `Donne_Etat_Interlock`

- Type: **function**

**Summary:** cette fonction permet de lire l'état du capteur d'interlock FAUX(0) : bulle ouverte, VRAI(1) : bulle fermée


#### Returns

OS_U8

### `Lecture_Entree_Deportee`

- Type: **function**

#### Parameters

- **e_lecture** (enum e_AdresseRelBitBlocEntreesDeportees)

#### Returns

OS_U8

### `Marche_Arret_Regul_Num_Rechauffeur_Ligne_ISYS2`

- Type: **function**

**Summary:** Cette fonction permet de piloter marche/arrêt de la régulation numérique réchauffeur ligne.

#### Parameters

- **c_Indic_Marche_Arret** (OS_U8)

#### Returns

void

**Details:**
c_Indic_Marche_Arret

### `Ecriture_Sortie_Deportee`

- Type: **function**

#### Parameters

- **e_sortie** (enum e_AdresseRelBitBlocSortiesDeportees)
- **c_valeur_sortie** (OS_U8)
- **c_valeur_sens** (OS_U8)

#### Returns

void

### `CommandeMoteurAgitationReactif`

- Type: **function**

**Summary:** cette fonction permet de commander le moteur d'agitation

#### Parameters

- **c_etat** (OS_U8)

#### Returns

void

**Details:**
c_etat

### `Commande_Pompe_Evacuation`

- Type: **function**

**Summary:** cette fonction permet de Commander la pompe d'évacuation Arrêt : 0x00, Marche 0x01

#### Parameters

- **c_commande** (OS_U8)

#### Returns

void

**Details:**
c_commande

### `Commande_Pompe_DSORB`

- Type: **function**

**Summary:** cette fonction permet de Commander la pompe DESORB Arrêt : 0x00, Marche 0x01

#### Parameters

- **c_commande** (OS_U8)

#### Returns

void

**Details:**
c_commande

### `Commande_Pompe_Degazeur`

- Type: **function**

**Summary:** cette fonction permet de Commander la pompe dégazeur Arrêt : 0x00, Marche 0x01

#### Parameters

- **c_commande** (OS_U8)

#### Returns

void

**Details:**
c_commande

### `Commande_Verrouillage_Bulle`

- Type: **function**

**Summary:** cette fonction permet de verrouiller/déverrouiller la bulle VRAI/MARCHE : verrouillage de la bulle, FAUX/ARRET : deverrouillage

#### Parameters

- **c_action** (OS_U8)

#### Returns

void

**Details:**
c_action

### `Commander_Detection_Debordement`

- Type: **function**

**Summary:** cette fonction permet de commander (marche/arrêt) la détection de risque de débordement sur le laveur sélectionné

#### Parameters

- **e_Num_Laveur** (enum e_NumeroLaveur)
- **c_Indic_Commande** (OS_U8)

#### Returns

void

**Details:**
e_Num_Laveur        c_Indic_Commande

### `Etat_Detection_Debordement`

- Type: **function**

**Summary:** cette fonction permet de lire l'état de la détection de risque de débordement sur le laveur sélectionné.

#### Parameters

- **e_Num_Laveur** (enum e_NumeroLaveur)

#### Returns

OS_U8

**Details:**
e_Num_Laveur

### `ComBarOptiqueOrigBarilletFiltre`

- Type: **function**

#### Parameters

- **c_IndicComBarOptiqueOrigBarilletFiltre** (OS_U8)

#### Returns

void

### `ComBuzzer`

- Type: **function**

**Summary:** cette fonction permet de commander le buzzer

#### Parameters

- **c_IndicComBuzzer** (OS_U8)

#### Returns

void

**Details:**
c_IndicComBuzzer

### `ComChauffageCourReaction`

- Type: **function**

**Summary:** cette fonction permet de commander le chauffage de la couronne réactionnelle

#### Parameters

- **c_IndicComChauffageCourReaction** (OS_U8)

#### Returns

void

**Details:**
c_IndicComChauffageCourReaction

### `CommandeLedRackEchantillon`

- Type: **function**

**Summary:** cette fonction permet de commander les LED du rack echantillon

#### Parameters

- **l_SequenceLed** (OS_U32)
- **l_SequenceLed2** (OS_U8)

#### Returns

void

**Details:**
l_SequenceLed

### `LecEtatAgitationReactif`

- Type: **function**

**Summary:** cette fonction permet de lire et retourner l'état de la détection d'agitation du réactif :

#### Parameters

- **** (void)

#### Returns

OS_U8

### `ComLampe`

- Type: **function**

#### Parameters

- **c_IndicComLampe** (OS_U8)

#### Returns

void

### `ComRefrigReactif`

- Type: **function**

#### Parameters

- **c_IndicComRefrigReactif** (OS_U8)

#### Returns

void

### `ComRefrigReactifPortoir2`

- Type: **function**

#### Parameters

- **c_IndicComRefrigReactif** (OS_U8)

#### Returns

void

### `CommandeMoteurAgitationReactifPortoir2`

- Type: **function**

**Summary:** cette fonction permet de commander le moteur d'agitation

#### Parameters

- **c_etat** (OS_U8)

#### Returns

void

**Details:**
c_etat

### `LecEtatAgitationReactifPortoir2`

- Type: **function**

**Summary:** cette fonction permet de lire et retourner l'état de la détection d'agitation du réactif du 2e portoir

#### Parameters

- **** (void)

#### Returns

OS_U8

### `Commande_Verrouillage_Tiroir`

- Type: **function**

**Summary:** cette fonction permet de verrouiller/déverrouiller un tiroir : echantillon ou reactif VRAI/MARCHE : verrouillage du tiroir, FAUX/ARRET : deverrouillage

#### Parameters

- **Tiroir** (enum e_Tiroir)
- **c_action** (OS_U8)

#### Returns

void

**Details:**
c_action

### `Lecture_Etat_Tiroir`

- Type: **function**

**Summary:** cette fonction permet de lire l'état de fermeture/ouverture d'un tiroir echantillon ou reactif Etat retourné : 1 --> Tiroir Fermé 0 --> Tiroir Ouvert

#### Parameters

- **e_Tiroir** (enum)

#### Returns

OS_U8

### `Commande_LED_I2C`

- Type: **function**

**Summary:** cette fonction permet de commander une LED fonctionnant avec un driver I2C via le FPGA 2 MARCHE (1) / ARRET (0)

#### Parameters

- **numLED** (enum e_LED)
- **Etat** (enum e_EtatLED)

#### Returns

void

**Details:**
numLED        c_action

### `Configuration_Driver_LED_I2C`

- Type: **function**

**Summary:** cette fonction configure les drivers I2C des LED


#### Returns

void

**Details:**
numLED        c_action

### `Envoi_I2C_Driver_LED`

- Type: **function**

**Summary:** cette fonction permet de commander un driver I2C LED

#### Parameters

- **c_adresse_driver** (OS_U8)
- **ptc_commande** (OS_U8 *)
- **c_taille** (OS_U8)

#### Returns

void

**Details:**
c_adresse_driver        ptc_commande        c_taille

### `Chenillard_Echantillon`

- Type: **function**


#### Returns

void

### `Commande_ToR_SPI`

- Type: **function**

**Summary:** Permet de commander les actionneurs ToR via une SPI chainée (12 actionneurs).

#### Parameters

- **c_commande** (OS_U8)
- **c_numSpiActionneur** (enum e_Num_SPI_Actionneur)
- **c_PosToR_SPI_Act** (enum e_Pos_ToutOuRien_SPI_Act)

#### Returns

void

**Details:**
Après chaque commande l'état est mémorisé dans un vecteur   c_commande   marche/arret      c_numSpiActionneur   Numero de la SPI sur laquelle est l'actionneur (1 ou 2)      c_PosToR_SPI_Act   Position de l'actionneur sur la chaine SPI (0 début de chaine, 11 dernier de la chaine)

### `CommandeMultiple_ToR_SPI`

- Type: **function**

**Summary:** Permet de commander les actionneurs ToR via une SPI chainée (12 actionneurs).

#### Parameters

- **l_commande** (OS_U16)
- **c_numSpiActionneur** (enum e_Num_SPI_Actionneur)
- **l_PosToR_SPI_Act** (OS_U16)

#### Returns

void

**Details:**
Après chaque commande l'état est mémorisé dans un vecteur Ex : CommandeMultiple_ToR_SPI (Mask_ToRSPI_ACT1_Reg2_PO_LAV1|Mask_ToRSPI_ACT1_Reg2_PO_LAV2, SPI_Actionneur1, Mask_ToRSPI_ACT1_Reg2_PO_LAV1|Mask_ToRSPI_ACT1_Reg2_PO_LAV2);   l_commande   marche/arret correspondant à la position des actionneurs commandées      c_numSpiActionneur   Numero de la SPI sur laquelle est l'actionneur (1 ou 2)      l_PosToR_SPI_Act   Position des actionneurs commandées sur la chaine SPI (0 début de chaine, 11 dernier de la chaine)

### `LectureMultiple_ToR_SPI`

- Type: **function**

**Summary:** Permet de lire l'état des actionneurs ToR via une SPI chainée (12 actionneurs).

#### Parameters

- **c_numSpiActionneur** (enum e_Num_SPI_Actionneur)

#### Returns

void

**Details:**
Après chaque commande l'état est mémorisé dans un vecteur n_MemConnexionToR_SPI_ACT : si 1 : l'actionneur est déconnecté ou court-circuit à GND, les positions correspondent à : e_Pos_ToutOuRien_SPI_Act n_MemEtatToR_SPI_ACT : si 1 : l'actionneur est en court/circuit sur 24V ou surchauffe/surcournant, les positions correspondent à : e_Pos_ToutOuRien_SPI_Act   c_numSpiActionneur   Numero de la SPI sur laquelle est l'actionneur (1 ou 2)

### `Convert_MemToR_SPI_to_TabToRDriver_SPI`

- Type: **function**

**Summary:** Permet de convertir le vecteur de mémorisation d'états des actionneurs.

#### Parameters

- **pts_GestionToRAct** (S_GESTIONTORSPI *)

#### Returns

void

**Details:**
en tableau d'octets lisibles directement par le driver NCV7750   pts_GestionToRAct

### `Lecture_BO_Serialise`

- Type: **function**

**Summary:** cette fonction renvoie la valeur de la Bo en interrogeant le FPGA elle effectue le décodage de l'enum e_BO_Serialise

#### Parameters

- **e_lecture** (enum e_BO_Serialise)

#### Returns

OS_U8

**Details:**
e_lecture

### `Lecture_SW_Serialise`

- Type: **function**

**Summary:** cette fonction renvoie la valeur du switch en interrogeant le FPGA elle effectue le décodage de l'enum e_SW_Serialise

#### Parameters

- **e_lecture** (enum e_SW_Serialise)

#### Returns

OS_U8

**Details:**
e_lecture

### `MA_VentilReac`

- Type: **function**

#### Parameters

- **c_ReactifNbPortoir** (enum e_NumReactif)
- **c_marcheArret** (OS_U8)

#### Returns

void

**Details:**
c_ReactifNbPortoir        c_marcheArret

