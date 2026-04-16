# GestExecutionAutomatique.c

📄 Back to [Index](../index.md)

---

### `POIDS_ETAPE`

- Type: **define**

### `POIDS_ETAPE`

- Type: **define**

### `sG_ActionEnCours`

- Type: **variable**


#### Returns

S_MEMOACTIONS

### `sG_MemoLaveur`

- Type: **variable**


#### Returns

S_MEMOPERIPH

### `sG_MemoLumino`

- Type: **variable**


#### Returns

S_MEMOPERIPH

### `sG_MemoPosteInjection`

- Type: **variable**


#### Returns

S_MEMOPERIPH

### `sG_Memo_Info_Cuvette_Module_Sedimentation`

- Type: **variable**


#### Returns

S_MEMO_INFO_CUVETTE_MODULE_SEDIMENTATION

### `sG_SemaR_Acces_Str_Memo_Info_Cuvette_Module_Sedimentation`

- Type: **variable**


#### Returns

OS_RSEMA

### `SECTION_SRAM1`

- Type: **variable**


#### Returns

S_CUVE sG_TableauCuves[NB_POSITION_PLATEAU_TAILLE_TABLEAU]

### `sG_DateDebutDerniereLecturePeriodique`

- Type: **variable**


#### Returns

OS_U32

### `sG_DateFinDernierRincageAiguille`

- Type: **variable**


#### Returns

OS_U32

### `sG_DateFinDernierMouvementPlateau`

- Type: **variable**


#### Returns

OS_U32

### `sG_GestMBExecAutoMsgFinOperation`

- Type: **variable**


#### Returns

OS_MAILBOX

### `sG_GestMBExecAutoMsgFinOperationBuffer`

- Type: **variable**


#### Returns

S_EXECAUTOMSGFINOPERATION

### `sG_ListeEligible`

- Type: **variable**


#### Returns

S_EVENEMENT_ELIGIBLE

### `nG_NombreActionEligible`

- Type: **variable**


#### Returns

OS_U16

### `cG_NombreCuvesEnLectureDO`

- Type: **variable**


#### Returns

OS_U8

### `s_EvenementFixeMiseAuDechetCuve`

- Type: **variable**


#### Returns

S_EVENEMENTS

### `s_EvenementFixeChargementCuve`

- Type: **variable**


#### Returns

S_EVENEMENTS

### `s_EvenementFixeDeTrace`

- Type: **variable**


#### Returns

S_EVENEMENTS

### `sG_EvenementFixeEvacCuvetteLumino`

- Type: **variable**


#### Returns

S_EVENEMENTS

### `sG_Evenement_Fixe_Vide_Chaine`

- Type: **variable**


#### Returns

S_EVENEMENTS

### `sG_Moment_Derniere_Lecture_Lumino`

- Type: **variable**


#### Returns

OS_U32

### `sG_EvenementFixeRotationPeriodiquePlateau`

- Type: **variable**


#### Returns

S_EVENEMENTS

### `sG_StatERP`

- Type: **variable**


#### Returns

S_STATERP

### `sG_SemaRAccesStatistiquesERP`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_TableTraceERP`

- Type: **variable**


#### Returns

OS_U8

### `nG_IndexTableTraceERP`

- Type: **variable**


#### Returns

OS_U16

### `SECTION_RAM_D3`

- Type: **variable**


#### Returns

OS_U8 sG_TableTraceMargeBras[TAILLE_TABLE_MARGE_BRAS]

### `nG_IndexTableTraceMargeBras`

- Type: **variable**


#### Returns

OS_U16

### `nG_Index_Buffer_Memo_Info_Prelevement`

- Type: **variable**


#### Returns

OS_U16

### `SECTION_RAM_D2`

- Type: **variable**


#### Returns

OS_U8 sG_TableTraceChargeExec[TAILLE_TABLE_TRACE_CHARGE_EXEC]

### `nG_IndexTableTraceChargeExec`

- Type: **variable**


#### Returns

OS_U16

### `sG_SemaRAccesCuves`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_TacheExecutionAutomatique`

- Type: **variable**


#### Returns

OS_TASK

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16 szG_PileTacheExecutionAutomatique[TAILLEPILTACHEEXECAUTO]

### `sG_TacheTracePeriodique`

- Type: **variable**


#### Returns

OS_TASK

### `cG_ForcerUnRincageBrasDejaProgramme`

- Type: **variable**


#### Returns

OS_U8

### `cG_ForcerUnRincageBrasPrechauffage`

- Type: **variable**


#### Returns

OS_U8

### `cG_ForcerUneLectureDeDO`

- Type: **variable**


#### Returns

OS_U8

### `cG_IndicateurBesoinPossibleDePrechauffage`

- Type: **variable**


#### Returns

OS_U8

### `lG_PrevisionMomentUtilisationPlateau`

- Type: **variable**


#### Returns

OS_U32

### `lG_PrevisionDureeUtilisationPlateau`

- Type: **variable**


#### Returns

OS_U32

### `lG_MomentDerniereUtilisationBrasPourLancerPrerincage`

- Type: **variable**


#### Returns

OS_U32

### `cG_IndicateurTestEnAttenteDansERP`

- Type: **variable**


#### Returns

OS_U8

### `cG_Nb_Reessai_Bras`

- Type: **variable**


#### Returns

OS_U8

### `cG_IndicateurDernierEnregistrementChargeEstNul`

- Type: **variable**


#### Returns

OS_U8

### `lG_DernierEnregistrementCharge`

- Type: **variable**


#### Returns

OS_U32

### `ptsG_LastEvBloque`

- Type: **variable**


#### Returns

S_EVENEMENTS *

### `cG_RincageAvantProchainPrelevementDemande`

- Type: **variable**


#### Returns

OS_U8

### `CreatSemaRExecutionAutomatique`

- Type: **function**

**Summary:** cette fonction permet de creer le semaphore d'acces a la table des cuves. Cette table sera partagee avec l'ordonnancement

#### Parameters

- **** (void)

#### Returns

void

### `InitGestExecutionAutomatique`

- Type: **function**

**Summary:** cette fonction permet d'initialiser le plan des cuves au démarrage de l'exécution automatique

#### Parameters

- **** (void)

#### Returns

void

### `AnnulerTestSurCuve`

- Type: **function**

**Summary:** cette fonction permet de modifier l'état du plan des cuves pour forcer un nouvel état libre, chargé libre, à mettre au déchet ou à mettre au dechet au retour du lavage L'indicateur de validité de l'ID du Test associé est invalidé, le contrôle spécifique au test est perdu.

#### Parameters

- **l_IDTest** (OS_U32)

#### Returns

void

**Details:**
l_IDTest

### `envoyerResultatDOAuGestStruct`

- Type: **function**

**Summary:** cette fonction permet d'envoyer un resulat de DO au gestionnaire de structure

#### Parameters

- **l_MomentMesure** (OS_U32)
- **n_DO_Primaire** (OS_U16)
- **n_DO_Secondaire** (OS_U16)
- **s_IDTest** (S_GESTSTRUCTIDTEST)
- **c_IndicLampeNonStable** (OS_U8)

#### Returns

void

**Details:**
l_MomentMesure        n_DO_Primaire        n_DO_Secondaire        s_IDTest        c_IndicLampeNonStable

### `envoyerResultatLuminoAuGestStruct`

- Type: **function**

**Summary:** cette fonction permet d'envoyer un resulat de luminescence au gestionnaire de structure

#### Parameters

- **l_moment_mesure** (OS_U32)
- **l_luminescence** (OS_U32)
- **c_resultat_calcule** (OS_U8)
- **s_IDTest** (S_GESTSTRUCTIDTEST)
- **c_IndicPMLuminometreNonStable** (OS_U8)
- **n_TemperatureAmbianteLuminescence** (OS_U16)

#### Returns

void

**Details:**
l_moment_mesure        l_luminescence        c_resultat_calcule        s_IDTest        c_IndicPMLuminometreNonStable        n_TemperatureAmbianteLuminescence

### `envoyerEtatAuGestStructAvecMotifRecyclage`

- Type: **function**

**Summary:** cette fonction permet d'envoyer un nouvel état pour un test au gestionnaire de structure SI cet état est "A Recycler, les motifs passés en paramètre sont transmis au gestionnaire de structure

#### Parameters

- **e_Etat** (enum e_GestStructEtatsDemandeAnalyse)
- **s_IDTest** (S_GESTSTRUCTIDTEST)
- **e_MotifAbsenceContenant** (enum e_ProduitConcerneContenant)
- **e_MotifContenantVide** (enum e_ProduitConcerneContenant)
- **e_MotifMauvaisIdentifiant** (enum e_ProduitConcerneContenant)
- **e_MotifAnomalieVolumeAttenduMesure** (enum e_ProduitConcerneContenant)
- **e_MotifAnomalieDetectionZoneHaute** (enum e_ProduitConcerneContenant)
- **e_MotifIndisponibleChargementReactif** (enum e_ProduitConcerneContenant)
- **e_MotifDefautModuleFamille** (enum e_ModuleFamille)
- **n_LongOndeMotifDefautFamilleBiochimie** (OS_U16)
- **e_MotifRecyclageVolontaire** (enum e_MotifRecyclageVolontaire)
- **e_MotifRecyclageManque** (enum e_MotifRecyclageManque)
- **e_MotifCaillot** (enum e_ProduitConcerneContenant)

#### Returns

void

**Details:**
e_Etat        s_IDTest        e_MotifAbsenceContenant        e_MotifContenantVide        e_MotifMauvaisIdentifiant        e_MotifAnomalieVolumeAttenduMesure        e_MotifAnomalieDetectionZoneHaute        e_MotifIndisponibleChargementReactif        e_MotifDefautModuleFamille        n_LongOndeMotifDefautFamilleBiochimie        e_MotifRecyclageVolontaire        e_MotifRecyclageManque        e_MotifCaillot

### `envoyerTracabiliteAuGestStruct`

- Type: **function**

**Summary:** cette fonction permet d'envoyer un identifiant d'élément au gestionnaire de structure

#### Parameters

- **s_IDTest** (S_GESTSTRUCTIDTEST)
- **c_NombreCodes** (OS_U8)
- **e_TabProduit** (enum e_ProduitConcerneContenant)
- **pts_TabPointeurCodes** (OS_I8 *)

#### Returns

void

**Details:**
s_IDTest        c_NombreCodes        e_TabProduit        pts_TabPointeurCodes

### `envoyerTracabiliteAncillaireAuGestStruct`

- Type: **function**

**Summary:** cette fonction permet d'envoyer les identifiant d'éléments ancillaires au gestionnaire de structure

#### Parameters

- **s_IDTest** (S_GESTSTRUCTIDTEST)
- **e_Ancillaire** (enum e_Ancillaires)
- **e_SourceMessage** (enum e_GestStructSourceMessage)

#### Returns

void

**Details:**
s_IDTest        e_Ancillaire        e_SourceMessage

### `envoyerTracabiliteLaveurAuGestStruct`

- Type: **function**

**Summary:** cette fonction permet d'envoyer une information de tracabilite de laveur utilise au gestionnaire de structure

#### Parameters

- **s_IDTest** (S_GESTSTRUCTIDTEST)
- **e_ActLaveur** (enum e_OrdoActionneur)
- **e_Lavage_Tracabilite** (enum e_CodeFonctionLaveur)

#### Returns

void

**Details:**
s_IDTest        e_ActLaveur        e_Lavage_Tracabilite

### `RecyclerTestSiLectureDONonAssuree`

- Type: **function**

**Summary:** Fonction qui recycle les tests dont le lecture de DO n'a pas pu être assurée.

#### Parameters

- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
l_MomentActuel

### `ArreterUnTest`

- Type: **function**

**Summary:** Cette fonction permet de supprimer toutes les donnees necessaire lors d'un arret de test.

#### Parameters

- **e_EtatDemandeAnalyse** (enum e_GestStructEtatsDemandeAnalyse)
- **s_IDTest** (S_GESTSTRUCTIDTEST)
- **c_IndicateurAssurerRincageBras** (OS_U8)
- **l_TempsActuel** (OS_U32)
- **e_MotifAbsenceContenant** (enum e_ProduitConcerneContenant)
- **e_MotifContenantVide** (enum e_ProduitConcerneContenant)
- **e_MotifMauvaisIdentifiant** (enum e_ProduitConcerneContenant)
- **e_MotifAnomalieVolumeAttenduMesure** (enum e_ProduitConcerneContenant)
- **e_MotifAnomalieDetectionZoneHaute** (enum e_ProduitConcerneContenant)
- **e_MotifIndisponibleChargementReactif** (enum e_ProduitConcerneContenant)
- **e_MotifDefautModuleFamille** (enum e_ModuleFamille)
- **n_LongOndeMotifDefautFamilleBiochimie** (OS_U16)
- **e_MotifRecyclageVolontaire** (enum e_MotifRecyclageVolontaire)
- **e_MotifRecyclageManque** (enum e_MotifRecyclageManque)
- **e_MotifCaillot** (enum e_ProduitConcerneContenant)
- **c_IndicVerifRincageAEffectuer** (OS_U8)

#### Returns

void

**Details:**
=> changement d'état de la cuve => recyclage en local du test => libération des evenements liés au test => libération de l'emplacement dans la liste par test => Initialise la variable cG_ForcerUnRincageBrasDejaProgramme qui va provoquer un rinçage bras si jamais le bras est utilisé en ce moment par le système => ceci provoquera un rincage bras dès que l'opération bras est terminée ATTENTION : il faut prendre le sémaphore de la liste des évènements avant l'appel de cette fonction   e_EtatDemandeAnalyse        s_IDTest        c_IndicateurAssurerRincageBras        l_TempsActuel        e_MotifAbsenceContenant        e_MotifContenantVide        e_MotifMauvaisIdentifiant        e_MotifAnomalieVolumeAttenduMesure        e_MotifAnomalieDetectionZoneHaute        e_MotifIndisponibleChargementReactif        e_MotifDefautModuleFamille        n_LongOndeMotifDefautFamilleBiochimie        e_MotifRecyclageVolontaire        e_MotifRecyclageManque        e_MotifCaillot        c_IndicVerifRincageAEffectuer

### `AjouterTraceAnnulationTest`

- Type: **function**

**Summary:** cette fonction permet d'ajouter une fin d'action dans la trace de l'ERP

#### Parameters

- **l_TempsActuel** (OS_U32)
- **pts_ev** (S_EVENEMENTS *)
- **l_OffsetVariable** (OS_I32)

#### Returns

void

**Details:**
l_TempsActuel        pts_ev        l_OffsetVariable

### `AjouterTraceAnnulationTestSansEvenement`

- Type: **function**

**Summary:** cette fonction permet d'ajouter une fin d'action dans la trace de l'ERP, pour une annulation sans ev (typiquement verif de lecture de DO)

#### Parameters

- **l_TempsActuel** (OS_U32)
- **l_IdentifiantTest** (OS_U32)

#### Returns

void

**Details:**
l_TempsActuel        l_IdentifiantTest

### `LancerLectureDeDOPeriodique`

- Type: **function**

**Summary:** Fonction qui rassemble les données de lecture de DO des cuves en zone BIOCH et lance le plateau avec ce paramétrage.

#### Parameters

- **l_MomentACtuel** (OS_U32)

#### Returns

void

**Details:**
l_MomentACtuel

### `MettreAJourOffsetVariableDuTest`

- Type: **function**

**Summary:** Fonction met à jour l'offset variable d'un test par rapport au moment de depart d'un EV.

#### Parameters

- **pts_ev** (S_EVENEMENTS *)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
ATTENTION : cette fonction n'est pas protegee par semaphore, c'est la fonction appelante qui gère l'accès à la liste des evenements   pts_ev        l_MomentActuel

### `GererEffacementEvenementParTest`

- Type: **function**

**Summary:** Fonction qui efface un evenement du test, et qui peut effacer le test en entier.

#### Parameters

- **pts_ev** (S_EVENEMENTS *)

#### Returns

void

**Details:**
ATTENTION : il faut prendre le sémaphore de la liste des évènements avant l'appel de cette fonction   pts_ev

### `GestionFinActionBrasSucces`

- Type: **function**

**Summary:** Opérations spécifiques à une fin d'action bras avec succes.

#### Parameters

- **** (void)

#### Returns

void

### `GestionFinActionPlateauSucces`

- Type: **function**

**Summary:** Opérations spécifiques à une fin d'action plateau avec succes.

#### Parameters

- **l_MomentActuel** (OS_U32)
- **l_MomentDernierLancement** (OS_U32)
- **l_DecalageAuLancement** (OS_I32)

#### Returns

void

**Details:**
l_MomentActuel        l_MomentDernierLancement        l_DecalageAuLancement

### `envoyerMomentPremiereInjAuGestStruct`

- Type: **function**

**Summary:** cette fonction permet d'envoyer le moment de premiere injection au gestionnaire de structure

#### Parameters

- **l_Moment** (OS_U32)
- **s_IDTest** (S_GESTSTRUCTIDTEST)

#### Returns

void

**Details:**
l_Moment        s_IDTest

### `envoyerMomentSecondeInjAuGestStruct`

- Type: **function**

**Summary:** cette fonction permet d'envoyer le moment de seconde injection au gestionnaire de structure

#### Parameters

- **l_Moment** (OS_U32)
- **s_IDTest** (S_GESTSTRUCTIDTEST)

#### Returns

void

**Details:**
l_Moment        s_IDTest

### `envoyerMomentTroisiemeInjAuGestStruct`

- Type: **function**

**Summary:** cette fonction permet d'envoyer le moment de Troisieme injection au gestionnaire de structure

#### Parameters

- **l_Moment** (OS_U32)
- **s_IDTest** (S_GESTSTRUCTIDTEST)

#### Returns

void

**Details:**
l_Moment        s_IDTest

### `envoyerLectureDOAuGestStruct`

- Type: **function**

**Summary:** cette fonction permet d'envoyer la duree de lecture DO et le moment de fin

#### Parameters

- **l_Moment_Fin** (OS_U32)
- **l_DureeLectureDO** (OS_U32)
- **s_IDTest** (S_GESTSTRUCTIDTEST)

#### Returns

void

**Details:**
l_Moment_Fin        l_DureeLectureDO        s_IDTest

### `GestionFinActionBrasEchec`

- Type: **function**

**Summary:** Opérations spécifiques à une fin d'action bras avec échec.

#### Parameters

- **** (void)

#### Returns

void

### `GestionFinActionPlateauEchec`

- Type: **function**

**Summary:** Opérations spécifiques à une fin d'action plateau avec échec.

#### Parameters

- **** (void)

#### Returns

void

### `GestionFinActionLuminometreSucces`

- Type: **function**

**Summary:** Opérations spécifiques à une fin d'action luminometre avec succes.

#### Parameters

- **** (void)

#### Returns

void

### `GestionFinActionLuminometreEchec`

- Type: **function**

**Summary:** Opérations spécifiques à une fin d'action luminometre avec succes.

#### Parameters

- **** (void)

#### Returns

void

### `LancerActionLumino`

- Type: **function**

**Summary:** Opérations spécifiques pour lancer une action sur le luminomètre.

#### Parameters

- **n_IndexTable** (OS_U16)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
n_IndexTable        l_MomentActuel

### `LancerActionLaveur1`

- Type: **function**

**Summary:** cette fonction lance le cycle sur laveur1 sur l'evenement désigné par l'index dans le tableau déligibilité

#### Parameters

- **n_IndexTable** (OS_U16)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
ATTENTION : il faut prendre le sémaphore de la liste des évènements avant l'appel de cette fonction   n_IndexTable        l_MomentActuel

### `LancerActionLaveur2`

- Type: **function**

**Summary:** cette fonction lance le cycle sur laveur2 sur l'evenement désigné par l'index dans le tableau déligibilité

#### Parameters

- **n_IndexTable** (OS_U16)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
n_IndexTable        l_MomentActuel

### `LancerActionLaveur3`

- Type: **function**

**Summary:** cette fonction lance le cycle sur laveur1 sur l'evenement désigné par l'index dans le tableau déligibilité

#### Parameters

- **n_IndexTable** (OS_U16)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
ATTENTION : il faut prendre le sémaphore de la liste des évènements avant l'appel de cette fonction   n_IndexTable        l_MomentActuel

### `LancerActionLaveur4`

- Type: **function**

**Summary:** cette fonction lance le cycle sur laveur1 sur l'evenement désigné par l'index dans le tableau déligibilité

#### Parameters

- **n_IndexTable** (OS_U16)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
n_IndexTable        l_MomentActuel

### `LancerActionPosteInjection`

- Type: **function**

**Summary:** cette fonction lance le cycle sur le poste injection sur l'evenement désigné par l'index dans le tableau déligibilité

#### Parameters

- **n_IndexTable** (OS_U16)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
ATTENTION : il faut prendre le sémaphore de la liste des évènements avant l'appel de cette fonction   n_IndexTable        l_MomentActuel

### `LancerRincageDejaProgramme`

- Type: **function**

**Summary:** cette fonction permet de lancer une étape de rincage pour récupération bras

#### Parameters

- **** (void)

#### Returns

void

### `LancerRincagePreChauffage`

- Type: **function**

**Summary:** cette fonction permet de lancer un rincage standard sur le bras

#### Parameters

- **** (void)

#### Returns

void

### `VerifierSiPossibleLancerRincagePreChauffage`

- Type: **function**

**Summary:** cette fonction verifie s'il est possible de lancer un rincage de prechauffage, d'apres l'etat de fonctionnement et sequence du bras et le consommable liquide systeme


#### Returns

OS_U8

### `LancerActionBras`

- Type: **function**

**Summary:** cette fonction lance le bras sur l'evenement désigné par l'index dans le tableau déligibilité

#### Parameters

- **n_IndexTable** (OS_U16)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
ATTENTION : il faut prendre le sémaphore de la liste des évènements avant l'appel de cette fonction   n_IndexTable        l_MomentActuel

### `LancerActionPlateau`

- Type: **function**

**Summary:** cette fonction lance le plateau sur l'evenement désigné par l'index dans le tableau déligibilité

#### Parameters

- **n_IndexTable** (OS_U16)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
n_IndexTable        l_MomentActuel

### `ChoisirActionALancerLumino`

- Type: **function**

**Summary:** Fonction qui désigne l'une des actions du tableau des actions éligibles au lancement Il faut que la cuve du test qui peut être lu soit dans le lumino.

#### Parameters

- **l_TempsActuel** (OS_U32)

#### Returns

OS_U16

**Details:**
l_TempsActuel

### `ChoisirActionALancerBras`

- Type: **function**

**Summary:** Fonction qui désigne l'une des actions du tableau des actions éligibles au lancement.

#### Parameters

- **l_TempsActuel** (OS_U32)
- **ptc_IndicBesoinReactifTiroirOuvert** (OS_U8 *)
- **ptc_IndicBesoinEchantillonTiroirOuvert** (OS_U8 *)
- **ptc_IndicLancementPossibleAction** (OS_U8 *)

#### Returns

OS_U16

**Details:**
Critère 1 : type étape Critère 2 : Moment de départ normal Critère 3 : Temps avant annulation     l_TempsActuel        ptc_IndicBesoinReactifTiroirOuvert        ptc_IndicBesoinEchantillonTiroirOuvert        ptc_IndicLancementPossibleAction

### `ChoisirActionALancerPlateau`

- Type: **function**

**Summary:** Fonction qui désigne l'une des actions du tableau des actions éligibles au lancement.

#### Parameters

- **l_TempsActuel** (OS_U32)

#### Returns

OS_U16

**Details:**
Critère 1 : type étape Critère 2 : Moment de départ normal Critère 3 : Temps avant annulation     l_TempsActuel

### `ChoisirActionALancerLaveur`

- Type: **function**

**Summary:** Fonction qui désigne l'une des actions du tableau des actions éligibles au lancement.

#### Parameters

- **l_TempsActuel** (OS_U32)
- **e_Actionneur** (enum e_OrdoActionneur)

#### Returns

OS_U16

**Details:**
Critère 1 : type étape Critère 2 : Moment de départ normal Critère 3 : Temps avant annulation     l_TempsActuel        e_Actionneur

### `CreerListeActionEligiblesEtAnnulerLesTestsPerimes`

- Type: **function**

**Summary:** Fonction qui rempli le tableau sG_ListeEligible et qui retourne la variable globale nG_NombreActionEligible initialisée avec le nombre d'éléments présents dans la table. Cette fonction recycle également les tests dont le lancement au moment actuel annule une opération.

#### Parameters

- **l_TempsActuel** (OS_U32)
- **e_Actionneur** (enum e_OrdoActionneur)
- **c_InidicateurFlexPositiveUniquement** (OS_U8)
- **c_IndicCartographieCouronneRougeDeCresol** (OS_U8)
- **e_DernierLaveurUtilise** (enum e_OrdoActionneur)

#### Returns

void

**Details:**
De manière annexe, elle modifie les deux variables globale de moment et de duree de la prochaine utilisation du plateau exploitée pour anticiper les lectures de DO De manière annexe, cette fonction initialise l'indicateur de test en attente dans l'ERP, si un test commence par une action réservée et à mode flexibilité infini. ATTENTION : il faut prendre le sémaphore de la liste des évènements avant l'appel de cette fonction   l_TempsActuel        e_Actionneur        c_InidicateurFlexPositiveUniquement        c_IndicCartographieCouronneRougeDeCresol        e_DernierLaveurUtilise

### `VerifierPossibiliteLancer`

- Type: **function**

**Summary:** Fonction qui retourne un indicateur de possibilité de lancement d'une action et qui retourne le temps prévisionnel de cette action (qui peut être variable s'il y a des alternatives dans la sélection des actionneurs) ainsi que l'actionneur disponible si choix multiples.

#### Parameters

- **pts_StructEvenement** (S_EVENEMENTS *)
- **pts_DureePrevisionnelle** (OS_U32 *)
- **pte_ActionneurChoisi** (enum e_OrdoActionneur *)
- **ptc_NumeroCuveSiRetourLaveurZoneDO** (OS_U8 *)
- **l_TempsActuel** (OS_U32)
- **e_DernierLaveurUtilise** (enum e_OrdoActionneur)

#### Returns

OS_U8

**Details:**
ATTENTION : il faut prendre le sémaphore de la liste des évènements avant l'appel de cette fonction   pts_StructEvenement        pts_DureePrevisionnelle        pte_ActionneurChoisi        ptc_NumeroCuveSiRetourLaveurZoneDO        l_TempsActuel        e_DernierLaveurUtilise

### `NombreLaveursLibres`

- Type: **function**

**Summary:** cette fonction renvoie le nombre de laveurs libres


#### Returns

OS_U8

### `LiberationProchainLaveurOccupeAuMieux`

- Type: **function**

**Summary:** cette fonction renvoie le moment de liberation du premier laveur ou $FFFFFFFF si aucun laveur est occupe


#### Returns

OS_U32

### `AjouterTraceBlocageLavage`

- Type: **function**

**Summary:** cette fonction ajoute une message de blocage de lavage dans la trace ERP

#### Parameters

- **pts_ev** (S_EVENEMENTS *)
- **l_TempsActuel** (OS_U32)

#### Returns

void

**Details:**
pts_ev        l_TempsActuel

### `RecopierLesDonneesDeCuveAUneAutreEtModifierCuveSUrTest`

- Type: **function**

**Summary:** Cette fonction permet de copier les données d'une cuve source vers une cuve destination puis initialisation de la cuve source. Ensuite le test associé passé en paramètre par l'evenement pts_ev est modifié : le numero de cuve associée est modifié sur tous les evenements.

#### Parameters

- **c_CuveSource** (OS_U8)
- **c_CuveDestination** (OS_U8)
- **pts_ev** (S_EVENEMENTS *)
- **c_IndicCartographieCouronneRougeDeCresol** (OS_U8)

#### Returns

void

**Details:**
ATTENTION : il faut prendre le sémaphore de la liste des évènements avant l'appel de cette fonction   c_CuveSource        c_CuveDestination        pts_ev        c_IndicCartographieCouronneRougeDeCresol

### `ProchainDebutPreparationBras`

- Type: **function**

**Summary:** cette fonction permet de rechercher le moment de début de la prochaine préparation bras utilisant un réactif et la prochaine préparation bras utilisant un échantillon.

#### Parameters

- **ptc_IndicUtilisationReactif** (OS_U8 *)
- **ptc_IndicUtilisationEchantillon** (OS_U8 *)
- **ptl_MomentDebutPrepUtilisationReactif** (OS_U32 *)
- **ptl_MomentDebutPrepUtilisationEchantillon** (OS_U32 *)
- **e_ZoneEmplacementEchantillon** (enum e_ZonesEmplacements *)

#### Returns

void

**Details:**
ptc_IndicUtilisationReactif        ptc_IndicUtilisationEchantillon        ptl_MomentDebutPrepUtilisationReactif        ptl_MomentDebutPrepUtilisationEchantillon        e_ZoneEmplacementEchantillon

### `AjouteEvenementTrace`

- Type: **function**

**Summary:** cette fonction permet d'ajouter un evenement dans la trace de l'ERP

#### Parameters

- **pts_ev** (S_EVENEMENTS *)
- **l_TempsActuel** (OS_U32)
- **l_OffsetVariable** (OS_I32)

#### Returns

void

**Details:**
pts_ev        l_TempsActuel        l_OffsetVariable

### `AjouterTraceMargeBras`

- Type: **function**

**Summary:** cette fonction permet d'ajouter une trace bras

#### Parameters

- **pts_ev** (S_EVENEMENTS *)
- **l_TempsActuel** (OS_U32)
- **l_OffsetVariable** (OS_I32)

#### Returns

void

**Details:**
pts_ev        l_TempsActuel        l_OffsetVariable

### `AjouterTraceFinAction`

- Type: **function**

**Summary:** cette fonction permet d'ajouter une fin d'action dans la trace de l'ERP

#### Parameters

- **l_TempsActuel** (OS_U32)
- **e_Contenu** (enum e_ContenuMsgVersExecAuto)
- **e_CompteRendu** (enum e_CompteRenduFinOperation)
- **e_Etape** (enum e_OrdoEtapeAction)

#### Returns

void

**Details:**
l_TempsActuel        e_Contenu        e_CompteRendu        e_Etape

### `AjouterTraceForcageLectureDo`

- Type: **function**

**Summary:** rempli la trace ERP avec les choix multiples du lecteur DO

#### Parameters

- **l_Moment** (OS_U32)
- **c_source** (OS_U8)
- **l_Trace1** (OS_U32)
- **l_Trace2** (OS_U32)

#### Returns

void

**Details:**
l_Moment        c_source        l_Trace1        l_Trace2

### `AjouterTraceChoixMultipleBras`

- Type: **function**

**Summary:** rempli la trace ERP avec les choix multiples du bras

#### Parameters

- **l_Moment** (OS_U32)

#### Returns

void

**Details:**
l_Moment

### `CalculMomentPrevisionnelFinCharge_Automate`

- Type: **function**

**Summary:** cette fonction permet de calculer le moment prévisionnel de fin de la charge de travail automate.

#### Parameters

- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
l_MomentActuel

### `FindeChargeAtteinte`

- Type: **function**

**Summary:** détermine si la fin de charge est atteinte ou non


#### Returns

OS_U8

### `PossibleLancerActionBrasTestNouveauSansCollision`

- Type: **function**

**Summary:** Cette fonction renvoie VRAI si.

#### Parameters

- **n_IndexTable** (OS_U16)
- **l_MomentActuel** (OS_U32)
- **c_InidicateurFlexPositiveUniquement** (OS_U8)

#### Returns

OS_U8

**Details:**
ce n'est pas un nouveau test (flexibilité infinie) c'est un nouveau test (flexibilité infinie) mais il ne collisionne avec aucune autre action bras     n_IndexTable        l_MomentActuel        c_InidicateurFlexPositiveUniquement

### `AjouterChargeDansTraceChargeExec`

- Type: **function**

**Summary:** Cette fonction calcule la charge entre l_Moment et l_DernierMoment puis remet les structures de charge à zéro. L'indicateur d'enregistrement permet d'enregistrer la charge dans la trace charge d'exécution.

#### Parameters

- **l_Moment** (OS_U32)
- **l_DernierMoment** (OS_U32)
- **c_InidicateurEnregistrement** (OS_U8)

#### Returns

void

**Details:**
l_Moment        l_DernierMoment        c_InidicateurEnregistrement

### `TracabiliteDistribution`

- Type: **function**

**Summary:** Effectue une emission de codes utilisés vers la queue du gestionnaire de structure.

#### Parameters

- **** (void)

#### Returns

void

### `Lancer_Action_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction lance la sédimentation module sédimentation sur l'événement désigné par l'index dans le tableau d'éligibilité.

#### Parameters

- **n_IndexTable** (OS_U16)
- **l_MomentActuel** (OS_U32)

#### Returns

void

**Details:**
ATTENTION : il faut prendre le sémaphore de la liste des évènements avant l'appel de cette fonction.   n_IndexTable        l_MomentActuel

### `Choisir_Action_A_Lancer_Module_Sedimentation`

- Type: **function**

**Summary:** cette fonction permet de désigner l'une des actions du tableau des actions éligibles au lancement.

#### Parameters

- **l_TempsActuel** (OS_U32)

#### Returns

OS_U16

**Details:**
l_TempsActuel

### `Gestion_Fin_Action_Module_Sedimentation_Succes`

- Type: **function**

**Summary:** Cette fonction permet d'effectuer des opérations en cas de fin d'action avec succès module sédimentation.

#### Parameters

- **** (void)

#### Returns

void

### `TacheGestExecutionAutomatique`

- Type: **function**

**Summary:** tâche permettant la gestion de l'exécution automatique.

#### Parameters

- **** (void)

#### Returns

void

### `TacheTracePeriodique`

- Type: **function**

#### Parameters

- **** (void)

#### Returns

void

**Details:**
Tache de debug pour envoyer les traces sur un port ethernet

