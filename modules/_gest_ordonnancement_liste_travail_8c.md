# GestOrdonnancementListeTravail.c

📄 Back to [Index](../index.md)

---

### `sG_SemaRAccesListeEv`

- Type: **variable**


#### Returns

OS_RSEMA

### `SECTION_SRAM1`

- Type: **variable**


#### Returns

S_EVENEMENTS sG_TableauEvenement[NBMAXIACTIONS]

### `SECTION_RAM_D2`

- Type: **variable**


#### Returns

S_LISTE_ACTIONS sG_StructureListeAction

### `sG_StructureDilutionCuve`

- Type: **variable**


#### Returns

S_ORDO_DILUTION_CUVE

### `sG_StructureDilutionCuveACuve`

- Type: **variable**


#### Returns

S_ORDO_DILUTION_CUVE_A_CUVE

### `sG_SemaRAccesTableDispoReactif`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_TableDispoReactif`

- Type: **variable**


#### Returns

S_TABLE_DISPO_REACTIF

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

char szG_PileTacheOrdonnancement[TAILLEPILTACHEORDONNANCEMENT]

### `sG_TableauDilution`

- Type: **variable**


#### Returns

S_ORGANISATION_DILUTION

### `sG_SemaRAccesInfosOrdo_Exec`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_InfosOrdo_Exec`

- Type: **variable**


#### Returns

S_INFO_ORDO_EXEC

### `sG_TacheOrdonnancement`

- Type: **variable**


#### Returns

OS_TASK

### `sG_ParamsFlexERP`

- Type: **variable**


#### Returns

S_PARAMS_FLEX_ERP

### `sG_SemaRAccesParamsFlexERP`

- Type: **variable**


#### Returns

OS_RSEMA

### `lG_BaseChargePreventive`

- Type: **variable**


#### Returns

OS_U32

### `nG_IndexTableauChargePreventive`

- Type: **variable**


#### Returns

OS_U16

### `cG_IndicateurDernierEnregistrementChargePreventiveEstNul`

- Type: **variable**


#### Returns

OS_U8

### `sG_TableTraceChargePrev`

- Type: **variable**


#### Returns

OS_U8

### `nG_IndexTableTraceChargePrev`

- Type: **variable**


#### Returns

OS_U16

### `sG_TableTraceEvOrdo`

- Type: **variable**


#### Returns

OS_U8

### `nG_IndexTableTraceEvOrdo`

- Type: **variable**


#### Returns

OS_U16

### `s_Orga_Dilution_Optimisation`

- Type: **variable**


#### Returns

S_ORGANISATION_DILUTION

### `cG_indic_amorcage_bras_en_cours`

- Type: **variable**


#### Returns

OS_U8

### `cG_indic_amorcage_trigger_en_cours`

- Type: **variable**


#### Returns

OS_U8

### `cG_indic_amorcage_wash_en_cours`

- Type: **variable**


#### Returns

OS_U8

### `cG_indic_amorcage_DSORB_en_cours`

- Type: **variable**


#### Returns

OS_U8

### `CreatRSemaAccesListeEv`

- Type: **function**

**Summary:** Cette fonction permet de creer le semaphore d'acces a la zone de la liste de travail ainsi que l'index de lecture et d'ecriture.

#### Parameters

- **** (void)

#### Returns

void

### `DeterminerActionneurDeMiseAudechet`

- Type: **function**

**Summary:** cette fonction détermine l'actionneur à utiliser pour la mise au déchet (état d'activation == ACTIVE et Etat de fonctionnement == OK)


#### Returns

enum e_OrdoActionneur

### `DeterminerConfigurationCuves`

- Type: **function**

**Summary:** cette fonction permet d'initialiser 4 entiers passés par pointeur

#### Parameters

- **IndicateurDansZoneBiochimie** (OS_U8)
- **n_nbCuveChargeLibre** (OS_U16 *)
- **n_nbCuveLibreReserve** (OS_U16 *)
- **n_ProchaineCuveChargeLibre** (OS_U16 *)
- **n_CuveChargeLibreSuivante** (OS_U16 *)
- **n_ProchaineCuveLibre** (OS_U16 *)
- **n_ProchaineCuveDechet** (OS_U16 *)

#### Returns

void

**Details:**
IndicateurDansZoneBiochimie        n_nbCuveChargeLibre        n_nbCuveLibreReserve        n_ProchaineCuveChargeLibre        n_CuveChargeLibreSuivante        n_ProchaineCuveLibre        n_ProchaineCuveDechet

### `InitGestOrdonnancementListeTravail`

- Type: **function**

**Summary:** cette fonction permet d'initialiser les tables d'evenements, d'actions et les variables de gestion de la table d'evenements, sous controle du semaphore d'acces

#### Parameters

- **** (void)

#### Returns

void

### `InitChargePreventive`

- Type: **function**

**Summary:** Objet : cette fonction permet d'initialiser la table de charge préventive.


#### Returns

void

### `GestionFinRun`

- Type: **function**

**Summary:** cette fonction verifie si la fin de run est atteint

#### Parameters

- **** (void)

#### Returns

void

### `OperationsSupplementairesFinDeRun`

- Type: **function**

**Summary:** cette fonction lance les opérations qui doivent se dérouler de manière unique à la fin du run

#### Parameters

- **** (void)

#### Returns

void

### `Attendre_Fin_Evt_Fixe`

- Type: **function**

**Summary:** cette fonction permet d'attendre la fin d'un événement fixe.

#### Parameters

- **pts_Evt_Fixe** (S_EVENEMENTS *)

#### Returns

void

**Details:**
pts_Evt_Fixe

### `GestionLancementDilutions`

- Type: **function**

**Summary:** cette fonction vérifie s'il est possible de lancer en exécution une dilution et réserve les actions dans la liste des évènements

#### Parameters

- **ptl_DureeUtilisationBras** (OS_U32 *)

#### Returns

OS_U8

**Details:**
ptl_DureeUtilisationBras

### `RemplirStructureDilution`

- Type: **function**

**Summary:** cette fonction remplit la structure d'action de dilution de tube à cuve à partir des paramètres

#### Parameters

- **pts_StructureListeAction** (S_ORDO_DILUTION_CUVE *)
- **n_ProchaineCuveLibre** (OS_U16)
- **s_EtapeDilution** (S_ORGANISATION_DILUTION)

#### Returns

void

**Details:**
pts_StructureListeAction        n_ProchaineCuveLibre        s_EtapeDilution

### `CalculDureeDistributionMelangeBras`

- Type: **function**

**Summary:** cette fonction permet de calculer la durée de distribution et de mélange du bras.

#### Parameters

- **c_IndicateurActivationMelange** (OS_U8)
- **pts_ParametreHomogeneisation** (S_PARAMETREHOMOGENEISATION *)
- **n_VolumeDistribue** (OS_U16)
- **n_VolumeFlush** (OS_U16)
- **n_EmplacementDepart** (OS_U16)
- **n_EmplacementDestination** (OS_U16)

#### Returns

OS_U32

**Details:**
c_IndicateurActivationMelange        pts_ParametreHomogeneisation        n_VolumeDistribue        n_VolumeFlush        n_EmplacementDepart        n_EmplacementDestination

### `CalculTempsDistributionPSR`

- Type: **function**

**Summary:** cette fonction retourne le temps d'action en milliseconde du PSR, avec un minimum de 300ms

#### Parameters

- **n_Volume** (OS_U16)
- **e_Selecteur** (enum e_SelecteurVitessePrelevement)

#### Returns

OS_U16

**Details:**
n_Volume        e_Selecteur

### `EtablirTempsActionBras_P_TDS`

- Type: **function**

**Summary:** cette fonction calucle le temps qu'il faut au bras depuis le début d'action jusqu'à la synchronisation de depot en cuve de la preparation. Le pipetage de l'echanillon est obligatoire sur le plan de travail

#### Parameters

- **s_action_bras** (S_ANALYSE_BRAS *)

#### Returns

OS_U32

**Details:**
s_action_bras

### `CalculDureeRincageAiguilleBras`

- Type: **function**

**Summary:** cette fonction permet de calculer la durée de rinçage de l'aiguille du bras en fonction du type de rinçage.

#### Parameters

- **e_type_rincage** (enum e_Type_Rincage)
- **n_VolumeDecSpec** (OS_U16)

#### Returns

OS_U32

**Details:**
e_type_rincage        n_VolumeDecSpec

### `CalculTempsAspirationPSR`

- Type: **function**

**Summary:** cette fonction retourne le temps d'action en milliseconde du PSR, avec un minimum de 300ms

#### Parameters

- **n_Volume** (OS_U16)
- **e_Selecteur** (enum e_SelecteurVitessePrelevement)

#### Returns

OS_U16

**Details:**
n_Volume        e_Selecteur

### `CalculTempsDeplacementXY`

- Type: **function**

**Summary:** cette fonction retourne le temps d'action en milliseconde du XY

#### Parameters

- **n_EmplacementDepart** (OS_U16)
- **n_EmplacementDestination** (OS_U16)

#### Returns

OS_U16

**Details:**
n_EmplacementDepart        n_EmplacementDestination

### `CalculTempsDeplacementChgtPortoir`

- Type: **function**

**Summary:** cette fonction observe si il y a un changement de portoir réactif et ajoute un temps de deplacement à ce moment là

#### Parameters

- **n_EmplacementDepart** (OS_U16)
- **n_EmplacementDestination** (OS_U16)

#### Returns

OS_U16

**Details:**
n_EmplacementDepart        n_EmplacementDestination

### `CalculTempsMouvementMoteur`

- Type: **function**

**Summary:** cette fonction retourne le temps d'action en milliseconde d'un mouvement X ou Y

#### Parameters

- **n_Amplitude** (OS_U16)
- **c_AxeY** (OS_U8)
- **c_InidcateurMvtRapide** (OS_U8)

#### Returns

OS_U16

**Details:**
n_Amplitude        c_AxeY        c_InidcateurMvtRapide

### `DeterminerVolumeEnContactAvecAiguille`

- Type: **function**

**Summary:** cette fonction retourne le volume en contact avec l'aiguille

#### Parameters

- **s_Preparation** (S_ANALYSE_BRAS *)

#### Returns

OS_U16

**Details:**
s_Preparation

### `InsererEvenementEtAction`

- Type: **function**

**Summary:** cette fonction permet d'inserer un evenement dans la liste triee des evenements. L'action liee a l'evenement est ajoutee au tableau des actions non triee Prise de sémaphore dans la fonction appelante !

#### Parameters

- **pts_Evenement** (S_EVENEMENTS *)
- **pts_Action** (S_PARAMETREACTION *)

#### Returns

void

**Details:**
pts_Evenement        pts_Action

### `AjouterChargePreventiveDansTraceChargePrev`

- Type: **function**

**Summary:** Cette fonction calcule la charge entre l_Moment et l_DernierMoment puis remet les structures de charge à zéro. L'indicateur d'enregistrement permet d'enregistrer la charge dans la trace dédiée.

#### Parameters

- **c_InidicateurEnregistrement** (OS_U8)

#### Returns

void

**Details:**
c_InidicateurEnregistrement

### `AjouterInfoLancementTest`

- Type: **function**

**Summary:** Cette fonction enregistre le moment, l'id de test, l'ID de protocole ainsi qu'un message de test ou dilution.

#### Parameters

- **l_Moment** (OS_U32)
- **l_IdTest** (OS_U32)
- **pts_IdProtocole** (OS_U8 *)
- **c_IndicateurDil** (OS_U8)

#### Returns

void

**Details:**
l_Moment        l_IdTest        pts_IdProtocole        c_IndicateurDil

### `PlacerActionsDilutionCuve`

- Type: **function**

**Summary:** cette fonction permet deux fonctions distinctes via le sélecteur Inserer

#### Parameters

- **l_TempsDepart** (OS_U32)
- **pts_StructureListeAction** (S_ORDO_DILUTION_CUVE *)

#### Returns

OS_U32

**Details:**
si inserer = 0 : cette fonction permet de tester le placement de la liste d'actions dans la liste des evenements, avec un temps de depart fixe entre TempsDepart et TempsDepartMaxi. Si le test est negatif (si les actions ne peuvent pas etre fixees avec le temps de depart mentionne), la fonction renvoie le prochain moment de depart possible. Si le test est positif, la fonction renvoie le moment de depart possible. si inserer = 1 : cette fonction insere les actions dans la liste d'evenement à partir de TempsDepart. Temps depart est ajoute à tous les temps de debut et fin d'actions ainsi que sur les temsp de synchros a l'interieur des actions.     l_TempsDepart        pts_StructureListeAction

### `PlacerActionsDilutionCuveACuve`

- Type: **function**

**Summary:** cette fonction permet deux fonctions distinctes via le sélecteur Inserer

#### Parameters

- **l_TempsDepart** (OS_U32)
- **pts_StructureListeAction** (S_ORDO_DILUTION_CUVE_A_CUVE *)

#### Returns

OS_U32

**Details:**
si inserer = 0 : cette fonction permet de tester le placement de la liste d'actions dans la liste des evenements, avec un temps de depart fixe entre TempsDepart et TempsDepartMaxi. Si le test est negatif (si les actions ne peuvent pas etre fixees avec le temps de depart mentionne), la fonction renvoie le prochain moment de depart possible. Si le test est positif, la fonction renvoie le moment de depart possible. si inserer = 1 : cette fonction insere les actions dans la liste d'evenement à partir de TempsDepart. Temps depart est ajoute à tous les temps de debut et fin d'actions ainsi que sur les temsp de synchros a l'interieur des actions.     l_TempsDepart        pts_StructureListeAction

### `RemplirStructureDilutionCuveACuve`

- Type: **function**

**Summary:** cette fonction remplit la structure d'action de dilution de cuve à cuve à partir des paramètres

#### Parameters

- **pts_StructureListeAction** (S_ORDO_DILUTION_CUVE_A_CUVE *)
- **n_ProchaineCuveLibre** (OS_U16)
- **n_CuveSource** (OS_U16)
- **s_EtapeDilution** (S_ORGANISATION_DILUTION)

#### Returns

void

**Details:**
pts_StructureListeAction        n_ProchaineCuveLibre        n_CuveSource        s_EtapeDilution

### `EtablirTempsActionBras_T_DSR`

- Type: **function**

**Summary:** cette fonction calcule le temps jusqu'a recuperation echantillon dans une cuve

#### Parameters

- **s_action_bras** (S_ANALYSE_BRAS *)

#### Returns

OS_U32

**Details:**
s_action_bras

### `EtablirTempsActionPrelevementEchantillonEnCuve`

- Type: **function**

**Summary:** cette fonction calucle le temps qu'il faut au bras pour prélever dans une cuve en fonction des paramètres de l'échantillon à prélever

#### Parameters

- **s_action_bras** (S_ANALYSE_BRAS *)

#### Returns

OS_U32

**Details:**
s_action_bras

### `VerifierDisponibiliteDilution`

- Type: **function**

**Summary:** cette fonction vérifie si une dilution est prête et renvoie (via les pointeurs passés en paramètre) les variables necessaires à l'exploitation

#### Parameters

- **n_NumeroCuveDilutionTerminee** (OS_U16)
- **n_VolumeEchDilutionCuvetteSource** (OS_U16)
- **n_VolumeDiluantDilutionCuvetteSource** (OS_U16)
- **n_VolumeEchDilutionCuvetteCourante** (OS_U16)
- **n_VolumeDiluantDilutionCuvetteCourante** (OS_U16)
- **n_VolumeDispo** (OS_U16)
- **ptc_IndicateurSourceDilutionValide** (OS_U8 *)
- **ptc_IndicateurDilutionPrete** (OS_U8 *)
- **ptl_MomentPeremptionDilution** (OS_U32 *)

#### Returns

void

**Details:**
n_NumeroCuveDilutionTerminee        n_VolumeEchDilutionCuvetteSource        n_VolumeDiluantDilutionCuvetteSource        n_VolumeEchDilutionCuvetteCourante        n_VolumeDiluantDilutionCuvetteCourante        n_VolumeDispo        ptc_IndicateurSourceDilutionValide        ptc_IndicateurDilutionPrete        ptl_MomentPeremptionDilution

### `GestionRecuperationDilution`

- Type: **function**

**Summary:** cette fonction décide si une dilution peut être une source potentielle et renvoie (via les pointeurs passés en paramètre) les variables necessaires à l'exploitation

#### Parameters

- **ptc_IndicateurDilutionPrete** (OS_U8 *)
- **ptl_MomentPeremptionDilution** (OS_U32 *)
- **ptc_RecupDilutionPourTestExploitee** (OS_U8 *)
- **ptn_NumeroCuveDilutionTerminee** (OS_U16 *)

#### Returns

void

**Details:**
ptc_IndicateurDilutionPrete        ptl_MomentPeremptionDilution        ptc_RecupDilutionPourTestExploitee        ptn_NumeroCuveDilutionTerminee

### `CreerDesDilutions`

- Type: **function**

**Summary:** cette fonction initialise la table d'étapes de dilution à partir du test le plus prioritaire.

#### Parameters

- **** (void)

#### Returns

void

### `GestionPeremptionCuvesDeDilution`

- Type: **function**

**Summary:** cette fonction passe les cuves de dilution en péremption à mettre au déchet

#### Parameters

- **** (void)

#### Returns

void

### `Calcul_Volume_Melange`

- Type: **function**

**Summary:** cette fonction permet de calculer le volume de mélange lors de l'injection en fonction des volumes à injecter et du volume déjà présent dans la cuve

#### Parameters

- **n_volume_total** (OS_U16)
- **n_VolumeMelangeProtocole** (OS_U16)

#### Returns

OS_U16

**Details:**
n_volume_total        n_VolumeMelangeProtocole

### `GestionFinCharge`

- Type: **function**

**Summary:** cette fonction s'il n'y a plus de charge dans la liste de travail puis envoie un message au gestionnaire de structure si l'Indicateur passé en paramètre est FAUX

#### Parameters

- **c_IndicateurFinDeChargeEnvoyeeAuGestStruct** (OS_U8)

#### Returns

OS_U8

**Details:**
c_IndicateurFinDeChargeEnvoyeeAuGestStruct

### `TyperTestOffsetFixe`

- Type: **function**

**Summary:** cette fonction initialise la variable c_IndicOffsetFixe dans la structure de test

#### Parameters

- **l_IdentifiantTest** (OS_U32)

#### Returns

void

**Details:**
l_IdentifiantTest

### `PlacerActions`

- Type: **function**

**Summary:** cette fonction permet deux fonctions distinctes via le sélecteur Inserer

#### Parameters

- **l_TempsDepart** (OS_U32)
- **pts_StructureListeAction** (S_LISTE_ACTIONS *)
- **c_IndicateurDilution_SansCuvette** (OS_U8)

#### Returns

OS_U32

**Details:**
si inserer = 0 : cette fonction permet de tester le placement de la sites d'actions dans la liste des evenements, avec un temps de depart fixe entre TempsDepart et TempsDepartMaxi. Si le test est negatif (si les actions ne peuvent pas etre fixees avec le temps de depart mentionne), la fonction renvoie le prochain moment de depart possible. Si le test est positif, la fonction renvoie le moment de depart possible. si inserer = 1 : cette fonction insere les actions dans la liste d'evenement à partir de TempsDepart. Temps depart est ajoute à tous les temps de debut et fin d'actions ainsi que sur les temsp de synchros a l'interieur des actions. Elle modifie également la structure d'action pour affecter le temps de fin réel d'une lecture de DO qui ne peut être établi que dans cette étape.     l_TempsDepart        pts_StructureListeAction        c_IndicateurDilution_SansCuvette

### `RemplirStructureAction`

- Type: **function**

**Summary:** cette fonction permet de lire la zone protegee du test le plus prioritaire et de remplir la structure des actions. La zone partagee du test le plus prioritaire est ensuite marquee invalide.

#### Parameters

- **pts_StructureListeAction** (S_LISTE_ACTIONS *)
- **n_EmplacementCuvePreTraitement** (OS_U16)
- **n_EmplacementCuveTest** (OS_U16)
- **c_IndicateurDilution** (OS_U8)
- **n_EmplacementSourceDilution** (OS_U16)
- **pts_DemandeAnalyse** (S_GESTSTRUCTDEMANDEANALYSEORIGINALE *)
- **pts_Protocole** (S_GESTSTRUCTPROTOCOLE *)
- **c_IndicCartographieCouronneRougeDeCresol** (OS_U8)

#### Returns

void

**Details:**
pts_StructureListeAction        n_EmplacementCuvePreTraitement        n_EmplacementCuveTest        c_IndicateurDilution        n_EmplacementSourceDilution        pts_DemandeAnalyse        pts_Protocole        c_IndicCartographieCouronneRougeDeCresol

### `AjouterChargeAncillaireRincage`

- Type: **function**

**Summary:** cette fonction permet d'ajouter la charge Liquide systeme et decontaminant specifique en fonction du numero de rincage au protocole pointe

#### Parameters

- **e_Rincage** (enum e_Type_Rincage)
- **n_VolumeFlush** (OS_U16)
- **ptr_Protocole** (S_GESTSTRUCTPROTOCOLE *)

#### Returns

void

**Details:**
e_Rincage        n_VolumeFlush        ptr_Protocole

### `AjouterChargeAncillaireLavage`

- Type: **function**

**Summary:** cette fonction permet d'ajouter la charge Wash au protocole pointe

#### Parameters

- **c_MotifLavageCodeParBit** (OS_U8)
- **ptr_Protocole** (S_GESTSTRUCTPROTOCOLE *)

#### Returns

void

**Details:**
c_MotifLavageCodeParBit        ptr_Protocole

### `AjouterChargeAncillaireNAOH`

- Type: **function**

**Summary:** cette fonction permet d'ajouter la charge NAOH au protocole pointe

#### Parameters

- **n_VolumeAncillaire** (OS_U16)
- **ptr_Protocole** (S_GESTSTRUCTPROTOCOLE *)

#### Returns

void

**Details:**
n_VolumeAncillaire        ptr_Protocole

### `AjouterChargeAncillaireH2O2`

- Type: **function**

**Summary:** cette fonction permet d'ajouter la charge H2O2 au protocole pointe

#### Parameters

- **n_VolumeAncillaire** (OS_U16)
- **ptr_Protocole** (S_GESTSTRUCTPROTOCOLE *)

#### Returns

void

**Details:**
n_VolumeAncillaire        ptr_Protocole

### `AjouterChargeAncillaireSubstrat`

- Type: **function**

**Summary:** cette fonction permet d'ajouter la charge NAOH au protocole pointe

#### Parameters

- **n_VolumeAncillaire** (OS_U16)
- **ptr_Protocole** (S_GESTSTRUCTPROTOCOLE *)

#### Returns

void

**Details:**
n_VolumeAncillaire        ptr_Protocole

### `EtablirTempsActionBras_Distribution`

- Type: **function**

**Summary:** cette fonction calucle le temps de distribution homogénéisation d'une action du bras

#### Parameters

- **s_action_bras** (S_ANALYSE_BRAS *)
- **c_LimitationTemps** (OS_U8)

#### Returns

OS_U32

**Details:**
s_action_bras        c_LimitationTemps

### `TrouverNombreInjectionApresDernierLavage`

- Type: **function**

**Summary:** cette fonction retourne le nombre d'injection de réactif qui existe apres le dernier lacage

#### Parameters

- **pts_StructureListeAction** (S_LISTE_ACTIONS *)
- **l_MomentUtilisationLaveur** (OS_U32)

#### Returns

OS_U8

**Details:**
pts_StructureListeAction        l_MomentUtilisationLaveur

### `EtablirTempsExecutionInjectionSubstrat`

- Type: **function**

**Summary:** cette fonction calcule le temps d'occupation du poste injection suivant le paramétrage d'un cycle de lavage.

#### Parameters

- **s_param_injection** (S_ACTIONPOSTEINJECTION)

#### Returns

OS_U32

**Details:**
s_param_injection

### `EtablirTempsExecutionLavage`

- Type: **function**

**Summary:** cette fonction calcule le temps d'occupation d'un laveur suivant le motif paramétrage d'un cycle de lavage.

#### Parameters

- **s_param_lavage** (S_PARAMETRELAVAGEIMMUNOLOGIE)

#### Returns

OS_U32

**Details:**
s_param_lavage

### `CalculDepartActionDiluteurLaveurDistributionVolResiduel`

- Type: **function**

**Summary:** cette fonction permet de calculer le moment de départ de l'action diluteur pour la distribution n°6.

#### Parameters

- **s_param_lavage** (S_PARAMETRELAVAGEIMMUNOLOGIE)

#### Returns

OS_U32

**Details:**
s_param_lavage

### `CalculDepartActionDiluteurLaveurDistribution1`

- Type: **function**

**Summary:** cette fonction permet de calculer le moment de départ de l'action diluteur pour la distribution n°1.

#### Parameters

- **s_param_lavage** (S_PARAMETRELAVAGEIMMUNOLOGIE)

#### Returns

OS_U32

**Details:**
s_param_lavage

### `CalculDepartActionDiluteurLaveurDistribution2`

- Type: **function**

**Summary:** cette fonction permet de calculer le moment de départ de l'action diluteur pour la distribution n°2.

#### Parameters

- **s_param_lavage** (S_PARAMETRELAVAGEIMMUNOLOGIE)

#### Returns

OS_U32

**Details:**
s_param_lavage

### `CalculDepartActionDiluteurLaveurDistribution3`

- Type: **function**

**Summary:** cette fonction permet de calculer le moment de départ de l'action diluteur pour la distribution n°3.

#### Parameters

- **s_param_lavage** (S_PARAMETRELAVAGEIMMUNOLOGIE)

#### Returns

OS_U32

**Details:**
s_param_lavage

### `CalculMomentDepartActionDepotLavage`

- Type: **function**

**Summary:** cette fonction permet de calculer le moment de départ d'une action dépôt lavage.

#### Parameters

- **pts_StructureListeAction** (S_LISTE_ACTIONS *)
- **pts_GestEtapePrepDistribReactifEchantillon** (S_GESTETAPEPREPDISTRIBREACTIFECHANTILLON *)
- **n_DelaiLavageApresPremiereInjection** (OS_U16)

#### Returns

OS_U32

**Details:**
pts_StructureListeAction        pts_GestEtapePrepDistribReactifEchantillon        n_DelaiLavageApresPremiereInjection

### `CalculMomentDepartActionDepotSedimentation_Pretraitement`

- Type: **function**

**Summary:** cette fonction permet de calculer le moment de départ d'une action sédimentation pré-traitement.

#### Parameters

- **pts_StructureListeAction** (S_LISTE_ACTIONS *)
- **pts_GestEtapePrepDistribReactifEchantillon** (S_GESTETAPEPREPDISTRIBREACTIFECHANTILLON_PRETRAITEMENT *)
- **n_DelaiSedimentationApresPremiereInjection** (OS_U16)

#### Returns

OS_U32

**Details:**
pts_StructureListeAction        pts_GestEtapePrepDistribReactifEchantillon        n_DelaiSedimentationApresPremiereInjection

### `CalculMomentDepartActionDepotLavage_Pretraitement`

- Type: **function**

**Summary:** cette fonction permet de calculer le moment de départ d'une action dépôt lavage pré-traitement.

#### Parameters

- **pts_StructureListeAction** (S_LISTE_ACTIONS *)
- **pts_GestEtapePrepDistribReactifEchantillon** (S_GESTETAPEPREPDISTRIBREACTIFECHANTILLON_PRETRAITEMENT *)
- **n_DelaiLavageApresPremiereInjection** (OS_U16)

#### Returns

OS_U32

**Details:**
pts_StructureListeAction        pts_GestEtapePrepDistribReactifEchantillon        n_DelaiLavageApresPremiereInjection

### `Verif_Coherence_Groupage_Pretraitement`

- Type: **function**

**Summary:** cette fonction met à jour le protocole suivant les informations de groupage.

#### Parameters

- **pts_Protocole** (S_GESTSTRUCTPROTOCOLE *)

#### Returns

void

**Details:**
pts_Protocole

### `Verif_Coherence_Groupage`

- Type: **function**

**Summary:** cette fonction met à jour le protocole suivant les infos de groupage

#### Parameters

- **pts_Protocole** (S_GESTSTRUCTPROTOCOLE *)

#### Returns

void

**Details:**
pts_Protocole

### `Modification_Protocole_Suivant_Echantillon`

- Type: **function**

**Summary:** cette fonction met à jour le protocole en fonction de la nature de l'ech (ech ou calibrant)

#### Parameters

- **pts_DemandeAnalyse** (S_GESTSTRUCTDEMANDEANALYSEORIGINALE *)
- **pts_Protocole** (S_GESTSTRUCTPROTOCOLE *)

#### Returns

void

**Details:**
pts_DemandeAnalyse        pts_Protocole

### `TacheGestOrdonnancement`

- Type: **function**

**Summary:** cette fonction est la tâche de gestionnaire d'ordonnancement

#### Parameters

- **** (void)

#### Returns

void

### `PlacerActionsAmorcage`

- Type: **function**

**Summary:** cette fonction place les actions des amorçages

#### Parameters

- **l_TempsDepart** (OS_U32)
- **e_Etape** (enum e_OrdoEtapeAction)
- **n_cuvette** (OS_U16)

#### Returns

void

**Details:**
l_TempsDepart        e_Etape        n_cuvette

### `AjouterTraceFinTempo`

- Type: **function**

**Summary:** ajoute une trace dans la trace des evs. d'ordo composée du moment + "FT"

#### Parameters

- **l_Moment** (OS_U32)

#### Returns

void

**Details:**
l_Moment

### `TesterChargeModuleSedimentation`

- Type: **function**

**Summary:** cette fonction permet de tester si la charge préventive peut absorber une charge supplémentaire

#### Parameters

- **l_DebutCharge** (OS_U32)
- **l_FinCharge** (OS_U32)

#### Returns

OS_U8

**Details:**
l_DebutCharge        l_FinCharge

### `TesterCompatibiliteChargeLaveur`

- Type: **function**

**Summary:** Cette fonction verifie si les 3 étapes de dépot-lavage-reprise peuvent être absorbés par les laveurs sans atteindre le seuil critique.

#### Parameters

- **l_TempsDepart** (OS_U32)
- **pts_StructureListeAction** (S_LISTE_ACTIONS *)

#### Returns

OS_U8

**Details:**
l_TempsDepart        pts_StructureListeAction

### `TesterChargeLaveur`

- Type: **function**

**Summary:** cette fonction permet de tester si la charge préventive peut absorber une charge supplémentaire

#### Parameters

- **l_DebutCharge** (OS_U32)
- **l_FinCharge** (OS_U32)

#### Returns

OS_U8

**Details:**
l_DebutCharge        l_FinCharge

### `TesterChargeLumino`

- Type: **function**

**Summary:** cette fonction permet de tester si la charge préventive peut absorber une charge supplémentaire

#### Parameters

- **l_DebutCharge** (OS_U32)
- **l_FinCharge** (OS_U32)

#### Returns

OS_U8

**Details:**
l_DebutCharge        l_FinCharge

### `TesterChargeInjecteur`

- Type: **function**

**Summary:** cette fonction permet de tester si la charge préventive peut absorber une charge supplémentaire

#### Parameters

- **l_DebutCharge** (OS_U32)
- **l_FinCharge** (OS_U32)

#### Returns

OS_U8

**Details:**
l_DebutCharge        l_FinCharge

### `AjouterInfoAttenteTraceEvOrdo`

- Type: **function**

**Summary:** Cette fonction enregistre le moment, l'id de test et le message attente dans la trace des evenements de l'ordonnancement.

#### Parameters

- **l_Moment** (OS_U32)
- **l_IdTest** (OS_U32)

#### Returns

void

**Details:**
l_Moment        l_IdTest

### `AjouterInfoPlusDeCuvesPourLancer`

- Type: **function**

**Summary:** ajoute une trace dans la trace COM IHM composée du moment + "CUVE"

#### Parameters

- **l_Moment** (OS_U32)

#### Returns

void

**Details:**
l_Moment

### `AjouterChargePreventive`

- Type: **function**

**Summary:** cette fonction permet d'ajouter une charge unitaire (correspondant en général à un évènement) dans la table de charge preventive

#### Parameters

- **l_DebutCharge** (OS_U32)
- **l_FinCharge** (OS_U32)
- **e_Etape** (enum e_OrdoEtapeAction)

#### Returns

void

**Details:**
l_DebutCharge        l_FinCharge        e_Etape

### `EtablirTempsLavageAvecMouvEnS`

- Type: **function**

**Summary:** cette fonction permet de calculer le temps d'exécution en seconde d'un lavage avec les mouvements de dépose, reprise cuvette et plateau avec marge.

#### Parameters

- **s_param_lavage** (S_PARAMETRELAVAGEIMMUNOLOGIE)

#### Returns

OS_U16

**Details:**
s_param_lavage

### `Etablir_Duree_Sedimentation_Avec_Mvt_En_S`

- Type: **function**

**Summary:** cette fonction permet de calculer la durée d'exécution en seconde d'une sédimentation avec les mouvements de dépose et plateau avec marge.

#### Parameters

- **c_Duree_Sedimentation_Module_Sedimentation** (OS_U8)

#### Returns

OS_U16

**Details:**
c_Duree_Sedimentation_Module_Sedimentation

