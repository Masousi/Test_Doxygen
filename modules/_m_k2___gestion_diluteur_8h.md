# MK2_GestionDiluteur.h

📄 Back to [Index](../index.md)

---

### `MK2_GESTION_DEMIPAS_DILUTEUR`

- Type: **define**

### `MK2_GESTION_PASCOMPLET_DILUTEUR`

- Type: **define**

### `FB_PAR_DEFAUT_POMPE_PBC_PAS`

- Type: **define**

### `FH_PAR_DEFAUT_POMPE_PBC_PAS`

- Type: **define**

### `FACTEUR_ACC_PAR_DEFAUT_POMPE_PBC`

- Type: **define**

### `COURANT_REPOS_MOTEUR_POMPE_PBC`

- Type: **define**

### `COURANT_ACTIF_MOTEUR_POMPE_PBC`

- Type: **define**

### `RATTRAPAGE_JEU_PAR_DEFAUT_POMPE_PBC_DEMIPAS`

- Type: **define**

### `SENS_MONTEE_PBC`

- Type: **define**

### `SENS_DESCENTE_PBC`

- Type: **define**

### `AMPL_MAX_RECHERCHEORIGINE_AXE_PBC_PAS`

- Type: **define**

### `FB_RECHERCHEORIGINE_AXE_PBC_PAS`

- Type: **define**

### `MODE_SENSORIGINE_AXE_PBC`

- Type: **define**

### `AMPL_DEGAGEMENT_RECHERCHEORIGINE_AXE_PBC_PAS`

- Type: **define**

### `TIMEOUT_DEGAGEMENT_RECHERCHEORIGINE_AXE_PBC_PAS`

- Type: **define**

### `TIME_OUT_MVT_POMPE_PBC`

- Type: **define**

### `TIMEOUT_RECHERCHEORIGINE_AXE_PBC_PAS`

- Type: **define**

### `ATTENTE_APRES_BASCULEMENT_EV_PBC`

- Type: **define**

### `TAILLE_PILE_TACHE_MVT_DILUTEUR_PBC`

- Type: **define**

### `TAILLE_PILE_TACHE_CAILLOT`

- Type: **define**

### `TAILLE_PILE_TACHE_TRACE_CAILLOT`

- Type: **define**

### `AMPLITUDE_VOLUME_TOTAL_CAVRO`

- Type: **define**

### `VOLUME_PBC_TRIGGER_ISYS`

- Type: **define**

### `TOLERANCE_PAS_DIL_PREL`

- Type: **define**

### `EVT_TACHE_CAILLOT_MESURE`

- Type: **define**

### `EVT_TACHE_TRACE_CAILLOT_FIN`

- Type: **define**

### `TAILLE_TAB_MESURES_CAILLOT`

- Type: **define**

### `NBPOINTSMINICAILLOT`

- Type: **define**

### `POSPREMIERMAXCOURBEIDEALE`

- Type: **define**

### `AJUSTEMENTCALIBRATIONCAPTEURPRESSION`

- Type: **define**

### `NBPOINTMINICALIBRATION`

- Type: **define**

### `TIMEOUT_SOCKET_TRACE_CAILLOT`

- Type: **define**

### `e_Diluteur_PBC`

- Type: **enum**


#### Returns



### `e_EtatSeq_Diluteur_PBC`

- Type: **enum**


#### Returns



### `e_Defaut_Diluteur_PBC`

- Type: **enum**


#### Returns



### `e_Position_EV_PompePBC`

- Type: **enum**


#### Returns



### `sG_Tab_Caract_Pompe_PBC`

- Type: **variable**


#### Returns

const S_CARACT_POMPE_PBC

### `sG_Tab_Contexte_Diluteur`

- Type: **variable**


#### Returns

S_CONTEXTE_DILUTEUR_PBC

### `sG_Tab_Information_Diluteur`

- Type: **variable**


#### Returns

S_INFORMATION_DILUTEUR_PBC

### `sG_Tab_Sema_Contexte_Diluteur`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Tab_Sema_Information_Diluteur`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_TCB_Tache_Mvt_PBC_Rincage`

- Type: **variable**


#### Returns

OS_TASK

### `nG_Pile_Tache_Mvt_PBC_Rincage`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16

### `sG_TCB_Tache_Mvt_PBC_Prel`

- Type: **variable**


#### Returns

OS_TASK

### `nG_Pile_Tache_Mvt_PBC_Prel`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16

### `sG_TCB_Tache_Mvt_PBC_Lavage_Immuno`

- Type: **variable**


#### Returns

OS_TASK

### `nG_Pile_Tache_Mvt_PBC_LavageImmuno`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16

### `sG_TCB_Tache_Mvt_PBC_TriggerA`

- Type: **variable**


#### Returns

OS_TASK

### `nG_Pile_Tache_Mvt_PBC_TriggerA`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16

### `sG_TCB_Tache_Mvt_PBC_TriggerB`

- Type: **variable**


#### Returns

OS_TASK

### `nG_Pile_Tache_Mvt_PBC_TriggerB`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16

### `sG_TCB_Tache_Mvt_PBC1000`

- Type: **variable**


#### Returns

OS_TASK

### `nG_Pile_Tache_Mvt_PBC1000`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16

### `sG_Caillot`

- Type: **variable**


#### Returns

OS_TASK

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16 nG_Pile_Tache_Caillot[TAILLE_PILE_TACHE_CAILLOT]

### `sG_TraceCaillot`

- Type: **variable**


#### Returns

OS_TASK

### `sG_Sema_Acces_MesuresCaillot`

- Type: **variable**


#### Returns

OS_RSEMA

### `SECTION_SRAM1`

- Type: **variable**


#### Returns

OS_I32 lG_tab_Mesure_Caillot[TAILLE_TAB_MESURES_CAILLOT]

### `nG_Index_Mesures_Caillot`

- Type: **variable**


#### Returns

OS_U16

### `nG_Index_Trace_Caillot`

- Type: **variable**


#### Returns

OS_U16

### `sG_Infos_Capteur_Pression`

- Type: **variable**


#### Returns

S_INFOS_DETEC_CAILLOT

### `Creation_SemaR_DiluteurPBC`

- Type: **function**

**Summary:** création des sémaphores ressources des diluteurs PBC


#### Returns

void

### `InitStrContexteDiluteurPBC`

- Type: **function**

**Summary:** initialisation des structures de contexte diluteurs PBC

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)

#### Returns

void

**Details:**
e_dil_PBC

### `InitStrInformationDiluteurPBC`

- Type: **function**

**Summary:** initialisation des structures d'information des diluteurs PBC

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)

#### Returns

void

**Details:**
e_dil_PBC

### `InitGeneraleDiluteurPBC`

- Type: **function**

**Summary:** initialisation générale des diluteurs PBC


#### Returns

void

### `Calcul_Frequence_Diluteur_PBC`

- Type: **function**

**Summary:** calcule la fréquence à partir du paramètre vitesse de la phrase Cavro

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)
- **n_vitesse** (OS_U16)

#### Returns

OS_U16

**Details:**
e_dil_PBC        n_vitesse

### `Calcul_Acceleration_Diluteur_PBC`

- Type: **function**

**Summary:** calcule l'acceleration à partir du paramètre L de la phrase Cavro

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)
- **n_param_acceleration** (OS_U16)

#### Returns

OS_U16

**Details:**
e_dil_PBC        n_param_acceleration

### `Calcul_Amplitude_Deplacement_Diluteur_PBC`

- Type: **function**

**Summary:** calcule le nombre de pas de déplacement

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)
- **n_nb_pas** (OS_U16)

#### Returns

OS_U16

**Details:**
e_dil_PBC        n_nb_pas

### `Commande_EV_PBC_Gestion_Info_Etat`

- Type: **function**

**Summary:** cette fonction permet de commander les EV des pompes PBC avec gestion de l'état dans la structure d'information pompe PBC

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)
- **c_Sortie_EV_PBC** (OS_U8)

#### Returns

void

**Details:**
e_dil_PBC        c_Sortie_EV_PBC

### `Commande_EV_Diluteur`

- Type: **function**

#### Parameters

- **c_PosToR_SPI_Act** (enum e_Pos_ToutOuRien_SPI_Act)
- **c_commande** (OS_U8)

#### Returns

void

### `InterpretationCommandeDiluteurPBC`

- Type: **function**

**Summary:** cette fonction permet d'interpréter les commandes diluteurs.

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)
- **ptc_TrameDiluteur** (OS_U8 *)

#### Returns

OS_U8

**Details:**
e_dil_PBC        ptc_TrameDiluteur

### `Lire_Etat_Fct_StrContexte_Diluteur_PBC`

- Type: **function**

**Summary:** cette fonction permet de lire l'état de fonctionnement dans la structure de contexte module pompe PBC.

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)

#### Returns

enum e_EtatFctModule

**Details:**
e_dil_PBC

### `Gerer_Defaut_StrContexte_Diluteur_PBC`

- Type: **function**

**Summary:** cette fonction permet de gérer le signalement d'un défaut dans la structure de contexte module pompe PBC (n'écrase pas les motifs de défaut éventuellement présents et remet à jour le datage).

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)
- **e_Motif_Defaut** (enum e_Defaut_Diluteur_PBC)

#### Returns

void

**Details:**
e_dil_PBC        e_Motif_Defaut

### `Lire_Etat_Defaut_StrContexte_Diluteur_PBC`

- Type: **function**

**Summary:** cette fonction permet de lire le motif de défaut dans la structure de contexte module pompe PBC.

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)

#### Returns

enum e_Defaut_Diluteur_PBC

**Details:**
e_dil_PBC

### `Mouvement_Diluteur_PBC`

- Type: **function**

**Summary:** cette fonction permet de stocker les paramètres et de déclencher la tâche de gestion de mouvements sur la pompe PBC pour effectuer un mouvement.

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)
- **n_Amplitude_Mvt_DemiPas** (OS_U16)
- **e_Type_Deplacement** (enum e_Type_Deplacement_PompePBC)
- **c_Indic_Mvt_Rapide** (OS_U8)

#### Returns

void

**Details:**
e_dil_PBC        n_Amplitude_Mvt_DemiPas        e_Type_Deplacement        c_Indic_Mvt_Rapide

### `Rechercher_Origine_PBC`

- Type: **function**

**Summary:** cette fonction permet de stocker les paramètres et de déclencher la tâche de gestion de mouvements sur la pompe PBC pour effectuer une recherche d'origine.

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)

#### Returns

void

**Details:**
e_dil_PBC

### `Fonction_Commune_Tache_Gestion_Diluteur_PBC`

- Type: **function**

**Summary:** fonction commune pour la gestion tâche de gestion de mouvements sur la pompe PBC prelevement

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)
- **c_MemoEvtSortieAttente** (OS_U8)

#### Returns

void

**Details:**
e_dil_PBC        c_MemoEvtSortieAttente

### `Tache_Mouvement_PBC_Prelevement`

- Type: **function**

**Summary:** tâche de gestion de mouvements sur la pompe PBC prelevement

#### Parameters

- **** (void)

#### Returns

void

### `Tache_Mouvement_PBC_Rincage`

- Type: **function**

**Summary:** tâche de gestion de mouvements sur la pompe PBC rinçage

#### Parameters

- **** (void)

#### Returns

void

### `Tache_Mouvement_PBC_LavageImmuno`

- Type: **function**

**Summary:** tâche de gestion de mouvements sur la pompe PBC lavage immuno

#### Parameters

- **** (void)

#### Returns

void

### `Tache_Mouvement_PBC_TriggerA`

- Type: **function**

**Summary:** tâche de gestion de mouvements sur la pompe PBC trigger A

#### Parameters

- **** (void)

#### Returns

void

### `Tache_Mouvement_PBC_TriggerB`

- Type: **function**

**Summary:** tâche de gestion de mouvements sur la pompe PBC trigger B

#### Parameters

- **** (void)

#### Returns

void

### `Tache_Caillot`

- Type: **function**

**Summary:** tâche reception valeurs de caillot sous IT

#### Parameters

- **** (void)

#### Returns

void

### `Tache_Trace_Caillot`

- Type: **function**

**Summary:** tâche trace caillot pour envoyer les valeurs reçues en TCP à la fin d'un prélèvement

#### Parameters

- **** (void)

#### Returns

void

### `CalculCalibrationCapteurPression`

- Type: **function**

**Summary:** cette fonction calcul le décalage temporel du capteur en fonction du tableau IMPORTANT : avant de call cette fonction il faut effectuer une init diluteurs pour reinit le tableau de traces caillot puis effectuer un prélèvement. De cette manière on s'assure que l'index est correct Cette calibration fonctionne avec un prélèvement de 100µl

#### Parameters

- **n_ajustcalib** (OS_U8)

#### Returns

OS_U8

**Details:**
OS_U8 1 si OK, 0 si NOK

### `FPGA_ProgrammerSurPressionInstantannee`

- Type: **function**

**Summary:** cette fonction permet de programmer la pression maximale instantannee pendant la mesure de pression a venir.

#### Parameters

- **Pression** (OS_U32)

#### Returns

void

**Details:**
Pression

### `FPGA_ProgrammerDePressionInstantannee`

- Type: **function**

**Summary:** cette fonction permet de programmer la pression minimale instantannee pendant la mesure de pression a venir.

#### Parameters

- **Pression** (OS_U32)

#### Returns

void

**Details:**
Pression

### `FPGA_DemarrerMesureOffset`

- Type: **function**

**Summary:** cette fonction permet de demarrer une mesure de pression.

#### Parameters

- **** (void)

#### Returns

void

### `FPGA_ArreterMesureOffset`

- Type: **function**

**Summary:** cette fonction permet de stopper une mesure de pression en cours.

#### Parameters

- **** (void)

#### Returns

void

### `FPGALectureOffset`

- Type: **function**

**Summary:** cette fonction permet de relire la pression moyenne pendant la mesure de pression.

#### Parameters

- **** (void)

#### Returns

OS_I32

### `FPGALectureMiniPression`

- Type: **function**

**Summary:** cette fonction permet de relire a pression minimale pendant la mesure de pression.

#### Parameters

- **** (void)

#### Returns

OS_I32

### `FPGALectureMaxiPression`

- Type: **function**

**Summary:** cette fonction permet de relire a pression maximale pendant la mesure de pression.

#### Parameters

- **** (void)

#### Returns

OS_I32

### `LireValeurSensibiliteDetCaillot`

- Type: **function**

**Summary:** renvoie la valeur du coefficient de sensibilite Detection de caillot tel que memorise en EEPROM

#### Parameters

- **** (void)

#### Returns

OS_U32

### `LireValeurDecalageTemporelCapteurPression`

- Type: **function**

**Summary:** renvoie la valeur du coefficient de sensibilite Detection de caillot tel que memorise en EEPROM

#### Parameters

- **** (void)

#### Returns

OS_U16

### `FPGALectureNbPoints`

- Type: **function**

**Summary:** cette fonction permet de relire le nombre de points echantillonnees pendant la mesure de pression.

#### Parameters

- **** (void)

#### Returns

OS_U16

### `InitTableauMesurePression`

- Type: **function**

**Summary:** reinit du tableau de mesures de pression

#### Parameters

- **** (void)

#### Returns

void

### `FPGA_Lance_Caillot_IT`

- Type: **function**

**Summary:** cette fonction permet de lancer une acquisition de valeur de caillot via IT

#### Parameters

- **** (void)

#### Returns

void

### `FPGA_Arrete_Caillot_IT`

- Type: **function**

**Summary:** cette fonction permet d'arreter une acquisition de valeur de caillot via IT

#### Parameters

- **** (void)

#### Returns

void

### `FPGALectureValeurEnCours`

- Type: **function**

**Summary:** cette fonction permet de relire la pression en cours

#### Parameters

- **** (void)

#### Returns

OS_I32

### `CalculPressionAD7799`

- Type: **function**

**Summary:** cette fonction converti la valeur relative en unite de pression, avec signe

#### Parameters

- **sl_Valeur** (OS_I32)
- **l_Sensibilite** (OS_U32)

#### Returns

OS_I32

**Details:**
sl_Valeur        l_Sensibilite

### `Donne_Frequence_Basse_PBC`

- Type: **function**

**Summary:** cette fonction permet retourner la freq basse de la pompe PBC

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)

#### Returns

OS_U16

**Details:**
e_dil_PBC

### `Donne_Frequence_Haute_PBC`

- Type: **function**

**Summary:** cette fonction permet retourner la freq haute de la pompe PBC

#### Parameters

- **e_dil_PBC** (enum e_Diluteur_PBC)

#### Returns

OS_U16

**Details:**
e_dil_PBC

### `AjouterTraceDiluteur`

- Type: **function**

**Summary:** cette fonction permet d'ajouter une trace concernant le diluteur dans la trace actionneur

#### Parameters

- **c_index** (OS_U8)
- **e_dil_PBC** (enum e_Diluteur_PBC)
- **n_Amplitude_Mvt_DemiPas** (OS_U16)
- **e_Type_Deplacement** (enum e_Type_Deplacement_PompePBC)
- **n_Position_Piston_Actuelle_Absolue_DemiPas** (OS_U16)

#### Returns

void

**Details:**
c_index        e_dil_PBC        n_Amplitude_Mvt_DemiPas        e_Type_Deplacement        n_Position_Piston_Actuelle_Absolue_DemiPas

