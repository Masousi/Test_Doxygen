# GestionDiluteur.h

📄 Back to [Index](../index.md)

---

### `TAILLE_MAXI_REPONSE_DIL`

- Type: **define**

### `NB_COMMANDE_DILUTEUR`

- Type: **define**

### `TAILLE_PILE_TACHE_DILUTEUR`

- Type: **define**

### `TAILLE_QUEUE_DILUTEUR`

- Type: **define**

### `ADRESSE_DILUTEUR1`

- Type: **define**

### `ADRESSE_DILUTEUR2`

- Type: **define**

### `ADRESSE_DILUTEURLAVEURIMMUNO`

- Type: **define**

### `ADRESSE_MOUVEMENTZ`

- Type: **define**

### `VOLUME_DILUTEUR1`

- Type: **define**

### `VOLUME_INITIAL_DILUTEUR1`

- Type: **define**

### `VOLUME_DILUTEUR2`

- Type: **define**

### `VOLUME_MAXI_PREL_PETIT_VOLUME`

- Type: **define**

### `NB_PAS_DILUTEUR`

- Type: **define**

### `VOLUMEDILUTEURLAVEURIMMUNO`

- Type: **define**

### `VOLUME_RATTRAPAGE_JEU_DILUTEUR`

- Type: **define**

### `CONVERTIT_VOLUME_TO_PAS_DIL1`

- Type: **define**

### `CONVERTIT_VOLUME_TO_PAS_DIL2`

- Type: **define**

### `GROUPE`

- Type: **define**

### `CPU_TO_DILUTEUR`

- Type: **define**

### `DILUTEUR_TO_CPU`

- Type: **define**

### `NBMINIMICROLITREPASENTIERDILUTEUR2ML5`

- Type: **define**

### `DILUTEUR_ALARME_SURPRESSION`

- Type: **define**

### `DILUTEUR_ALARME_DEPRESSION`

- Type: **define**

### `DILUTEUR_ALARME`

- Type: **define**

### `VERSION_TETE_SORTIE_LIQUIDE`

- Type: **define**

### `REVISION_TETE_SORTIE_LIQUIDE`

- Type: **define**

### `e_Message_Diluteur`

- Type: **enum**


#### Returns



### `e_Etat_Diluteur`

- Type: **enum**


#### Returns



### `e_Etat_Communication_Diluteur`

- Type: **enum**


#### Returns



### `e_Erreur_Diluteur`

- Type: **enum**


#### Returns



### `e_Numero_Diluteur`

- Type: **enum**


#### Returns



### `sG_TabCommandeDiluteur`

- Type: **variable**


#### Returns

const S_COMMANDE_DILUTEUR

**Details:**
Tableau des messages diluteurs : retourne une commande de type CAVRO en fonction de la position dans le tableau

### `sG_Diluteur1`

- Type: **variable**


#### Returns

S_DILUTEUR

**Details:**
STRUCTURE concernant les paramètres et informations du diluteur 1

### `sG_Diluteur2`

- Type: **variable**


#### Returns

S_DILUTEUR

### `sG_DiluteurLaveurImmuno`

- Type: **variable**


#### Returns

S_DILUTEUR

### `nG_TabPileTacheDiluteur1`

- Type: **variable**


#### Returns

OS_STACKPTR int

### `nG_TabPileTacheDiluteur2`

- Type: **variable**


#### Returns

OS_STACKPTR int

### `nG_TabPileTacheDiluteurLaveurImmuno`

- Type: **variable**


#### Returns

OS_STACKPTR int

### `sG_Tache_Diluteur1`

- Type: **variable**


#### Returns

OS_TASK

### `sG_Tache_Diluteur2`

- Type: **variable**


#### Returns

OS_TASK

### `sG_TacheDiluteurLaveurImmuno`

- Type: **variable**


#### Returns

OS_TASK

### `sG_Sema_Etat_Diluteur1`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Sema_Etat_Diluteur2`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Sema_Fin_Action_Diluteur1`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Sema_Fin_Action_Diluteur2`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrFinActionDiluteurLaveurImmuno`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrEtatDiluteurLaveurImmuno`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Queue_Diluteur1`

- Type: **variable**


#### Returns

OS_Q

### `sG_Queue_Diluteur2`

- Type: **variable**


#### Returns

OS_Q

### `szG_Tab_Queue_Dil1`

- Type: **variable**


#### Returns

OS_U8

### `szG_Tab_Queue_Dil2`

- Type: **variable**


#### Returns

OS_U8

### `sG_QueueDiluteurLaveurImmuno`

- Type: **variable**


#### Returns

OS_Q

### `szG_TabQueueDiluteurLaveurImmuno`

- Type: **variable**


#### Returns

OS_U8

### `sG_Fin_Action_Diluteur1`

- Type: **variable**


#### Returns

S_FIN_ACTION_DILUTEUR

### `sG_Fin_Action_Diluteur2`

- Type: **variable**


#### Returns

S_FIN_ACTION_DILUTEUR

### `sG_FinActionDiluteurLaveurImmuno`

- Type: **variable**


#### Returns

S_FIN_ACTION_DILUTEUR

### `sG_ParametresGenerauxDiluteur`

- Type: **variable**


#### Returns

S_PARAMETRESGENERAUXDILUTEUR

### `sG_SemaRAccesStrParametresGenerauxDiluteur`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_MouvementZ`

- Type: **variable**


#### Returns

S_DILUTEUR

### `szG_Pile_Mvt_Z`

- Type: **variable**


#### Returns

OS_STACKPTR int

### `sG_Tache_Mvt_Z`

- Type: **variable**


#### Returns

OS_TASK

### `sG_SemaRAccesStrEtatMouvementZ`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrFinActionMouvementZ`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_QueueMouvementZ`

- Type: **variable**


#### Returns

OS_Q

### `szG_TabQueueMouvementZ`

- Type: **variable**


#### Returns

OS_U8

### `sG_FinActionMouvementZ`

- Type: **variable**


#### Returns

S_FIN_ACTION_DILUTEUR

### `nG_VolumeRemplissageDiluteurLaveur`

- Type: **variable**


#### Returns

OS_U16

### `nG_NombreAspirationDepuisZero`

- Type: **variable**


#### Returns

OS_U16

### `sG_Trace_Dil1`

- Type: **variable**


#### Returns

S_TRACE_CAN

### `sG_Trace_Dil2`

- Type: **variable**


#### Returns

S_TRACE_CAN

### `sG_Trace_Dil3`

- Type: **variable**


#### Returns

S_TRACE_CAN

### `sG_Trace_Dil4`

- Type: **variable**


#### Returns

S_TRACE_CAN

### `sG_Trace_Dil5`

- Type: **variable**


#### Returns

S_TRACE_CAN

### `sG_Trace_Dil6`

- Type: **variable**


#### Returns

S_TRACE_CAN

### `sG_Version_Diluteur`

- Type: **variable**


#### Returns

S_VERSION_DILUTEUR

### `InitialisationDiluteur`

- Type: **function**

**Summary:** cette fonction permet d'initialiser les diluteurs.


#### Returns

void

### `ReseterDiluteur`

- Type: **function**

**Summary:** cette fonction permet de reseter un diluteur ou mouvement particulier.

#### Parameters

- **pts_SemaStrEtat** (OS_RSEMA *)
- **pts_Diluteur** (S_DILUTEUR *)
- **pts_QueueMessage** (OS_Q *)

#### Returns

void

**Details:**
pts_SemaStrEtat        pts_Diluteur        pts_QueueMessage

### `Creation_SemaR_Diluteur`

- Type: **function**

**Summary:** cette fonction permet d'initialiser les diluteurs.


#### Returns

void

### `Mouvement_Z`

- Type: **function**

**Summary:** fonction principale de la tache mouvement Z via CAN


#### Returns

void

### `Tache_Diluteur1`

- Type: **function**

**Summary:** fonction principale de la tache diluteur 1


#### Returns

void

### `Tache_Diluteur2`

- Type: **function**

**Summary:** fonction principale de la tache diluteur 2


#### Returns

void

### `TacheDiluteurLaveurImmuno`

- Type: **function**

**Summary:** tâche de gestion du diluteur laveurs immunologie.

#### Parameters

- **** (void)

#### Returns

void

### `Prepare_Trame_Brute`

- Type: **function**

**Summary:** fonction permettant de préparer la trame à envoyer au diluteur avant découpage au format CAN (recopie du tableau sG_TabCommandeDiluteur, paramétrage)

#### Parameters

- **sz_trame_brut** (OS_U8 *)
- **ptc_message** (S_MESSAGE_TO_DILUTEUR *)
- **e_diluteur** (enum e_Numero_Diluteur)

#### Returns

void

**Details:**
sz_trame_brut        ptc_message        e_diluteur

### `Formatage_Et_Stockage_Trame_CAN`

- Type: **function**

**Summary:** fonction permettant de formater la trame brut en trame CAN et de la stocker dans le buffer d'emission

#### Parameters

- **sz_trame_brut** (OS_U8 *)
- **n_adresse_diluteur** (OS_U8)
- **ptc_message** (S_MESSAGE_TO_DILUTEUR *)

#### Returns

void

**Details:**
sz_trame_brut        n_adresse_diluteur        ptc_message

### `Calcul_Parametre`

- Type: **function**

**Summary:** fonction permettant de calculer les paramètres vitesse et accélération pour prélèvement d'un volume

#### Parameters

- **e_num_dil** (enum e_Numero_Diluteur)
- **n_volume** (OS_U16)
- **n_vitesse** (OS_U16 *)
- **n_acceleration** (OS_U16 *)

#### Returns

void

**Details:**
e_num_dil        n_volume        n_vitesse        n_acceleration

### `Traite_Reception_Message_Diluteur`

- Type: **function**

**Summary:** fonction permettant de traiter une trame reçue par le diluteur

#### Parameters

- **ptc_message** (S_MESSAGE_FROM_DILUTEUR *)
- **pts_tache_emettrice_commande** (OS_TASK *)
- **pts_tache_emettrice_question** (OS_TASK *)
- **e_diluteur** (enum e_Numero_Diluteur)
- **s_diluteur** (S_DILUTEUR *)
- **sz_trame_brut_reception** (OS_U8 *)
- **n_index_reception** (OS_U16 *)

#### Returns

void

**Details:**
ptc_message        pts_tache_emettrice_commande        pts_tache_emettrice_question        e_diluteur        s_diluteur        sz_trame_brut_reception        n_index_reception

### `OS_Q_IsSpaceForMessage`

- Type: **function**

**Summary:** fonction permettant de savoir s'il est possible de stocker un message dans la queue

#### Parameters

- **pQ** (OS_Q *)
- **n_size** (OS_U16)

#### Returns

OS_U16

**Details:**
pQ        n_size

### `Donne_Etat_Fonctionnement_Diluteur`

- Type: **function**

**Summary:** cette fonction permet de retourner l'état de fonctionnement du diluteur

#### Parameters

- **e_diluteur** (enum e_Numero_Diluteur)

#### Returns

enum e_Etat_Diluteur

**Details:**
e_diluteur

### `Trace_Temps_Diluteur`

- Type: **function**

**Summary:** cette fonction permet de mesurer les temps d'action diluteur

#### Parameters

- **s_trace_CAN** (S_TRACE_CAN *)

#### Returns

void

**Details:**
s_trace_CAN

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

### `Lance_Ordre_Mouvement_Z`

- Type: **function**

**Summary:** place le message dans la queue du mouvement Z et attand sa rÃ©ponse. La fonction modifie la structure d'Ã©tat du bras ainsi que la structure d'information Bras

#### Parameters

- **s_message_Z** (S_MESSAGE_TO_DILUTEUR *)

#### Returns

OS_U8

**Details:**
s_message_Z

