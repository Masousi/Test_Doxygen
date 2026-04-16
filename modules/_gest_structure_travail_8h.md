# GestStructureTravail.h

📄 Back to [Index](../index.md)

---

### `TAILLEPILTACHEGESTSTRUCTURE`

- Type: **define**

### `GESTSTRUCTTAILLEIDENTIFIANTPROTOCOLE`

- Type: **define**

### `GESTSTRUCTNOMBREMESURESDOMAXI`

- Type: **define**

### `NOMBREMAXRESULTATDOPARTRAME`

- Type: **define**

### `GESTSTRUCTNOMBREMAXIDOPARMESSAGE`

- Type: **define**

### `GESTSTRUCTNOMBRECODEUTILISEPARMESSAGE`

- Type: **define**

### `GESTSTRUCTTAILLEZONEMEMOIREQUEUEVERSGESTSTRUCT`

- Type: **define**

### `GESTSTRUCTTAILLEENTETEMESSAGE`

- Type: **define**

### `GESTSTRUCTINTERVALLELECTUREDO`

- Type: **define**

### `INITHEURERECYCLAGE`

- Type: **define**

### `DELAISUSPENSIONTACHEGESTIONNAIRESTRUCTURE`

- Type: **define**

### `INITDECOMPTEURGESTIONALTERNANCEMISEAJOUR`

- Type: **define**

### `NB_MAXI_REACTIF_PROTOCOLE`

- Type: **define**

### `NB_MAXI_PRODUIT_PRETRAITEMENT`

- Type: **define**

### `e_GestStructSourceMessage`

- Type: **enum**


#### Returns



### `e_GestStructContenuMessage`

- Type: **enum**


#### Returns



### `e_GestStructEtatsDemandeAnalyse`

- Type: **enum**


#### Returns



### `e_GestStructProtocoleLecteur`

- Type: **enum**


#### Returns



### `e_GestStructIndicateurArretDemande`

- Type: **enum**


#### Returns



### `e_GestStructTypePrelevement`

- Type: **enum**


#### Returns



### `e_GestStructProduitAssocieAuCodeUtilise`

- Type: **enum**


#### Returns



### `e_Ancillaires`

- Type: **enum**


#### Returns



### `e_TypeTriggers`

- Type: **enum**


#### Returns



### `e_Liste_Flag_Execution_Dosage`

- Type: **enum**


#### Returns



### `e_GestStructEtatEchange`

- Type: **enum**


#### Returns



### `e_GestStructEtatProtocole`

- Type: **enum**


#### Returns



### `e_ModuleFamille`

- Type: **enum**


#### Returns



### `e_MotifRecyclageVolontaire`

- Type: **enum**


#### Returns



### `e_EtatIndicateurFlux`

- Type: **enum**


#### Returns



### `e_MotifRecyclageManque`

- Type: **enum**


#### Returns



### `e_NatureEchantillon`

- Type: **enum**


#### Returns



### `e_PortoirsReactifUtiliseParleDosage`

- Type: **enum**


#### Returns



### `cG_TabZoneMemoireQueueVersGestStruct`

- Type: **variable**


#### Returns

OS_U8

### `sG_TestLePlusPrioritaire`

- Type: **variable**


#### Returns

S_GESTSTRUCTTESTLEPLUSPRIORITAIRE

### `sG_TableauProtocole`

- Type: **variable**


#### Returns

S_GESTSTRUCTPROTOCOLE

### `nG_GestStructCompteurTestsLibres`

- Type: **variable**


#### Returns

OS_U16

### `sG_SemaRAccesTests`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesProtocoles`

- Type: **variable**


#### Returns

OS_RSEMA

### `nG_GestStructCompteurProtocolesLibres`

- Type: **variable**


#### Returns

OS_U16

### `sG_SemaRAccesTestLePlusPrioritaire`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_QueueVersGestionnaireStructure`

- Type: **variable**


#### Returns

OS_Q

### `szG_PileTacheGestionnaireStruture`

- Type: **variable**


#### Returns

char

### `sG_SemaRStrAnalyseTamponIntermediaire`

- Type: **variable**


#### Returns

OS_RSEMA

### `c_IndicTestBichromatique`

- Type: **variable**


#### Returns

OS_U8

### `c_IndicDepassementTrame`

- Type: **variable**


#### Returns

OS_U8

### `sG_TableauTests`

- Type: **variable**


#### Returns

S_GESTSTRUCTDEMANDEANALYSECOMPLETE

### `sG_AnalyseTamponIntermediaire`

- Type: **variable**


#### Returns

S_GESTSTRUCTDEMANDEANALYSECOMPLETE

### `sG_TacheGestionnaireStructure`

- Type: **variable**


#### Returns

OS_TASK

### `sG_PlanGestionFlux`

- Type: **variable**


#### Returns

S_PLANGESTIONFLUX

### `sG_SemaRPlanGestionFlux`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_InformationGestionnaireStructure`

- Type: **variable**


#### Returns

S_INFORMATIONGESTIONNAIRESTRUCTURE

### `sG_SemaRAccesStrInformationGestionnaireStructure`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_Protocole`

- Type: **variable**


#### Returns

S_GESTSTRUCTPROTOCOLE

### `InitPlanGestionFlux`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser le plan de gestion de flux.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrInformationGestionnaireStructure`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure d'information du gestionnaire de structure.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrProtocole`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser une structure protocole.

#### Parameters

- **pts_StrProtocole** (S_GESTSTRUCTPROTOCOLE *)

#### Returns

void

**Details:**
pts_StrProtocole

### `InitStrEtatMotifDemandeAnalyse`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la sous-structure état et motifs d'une structure demande d'analyse.

#### Parameters

- **pts_StrEtatMotif** (S_GESTSTRUCTETATMOTIFDEMANDEANALYSE *)

#### Returns

void

**Details:**
pts_StrEtatMotif

### `InitStrInfoResultatDemandeAnalyse`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser la sous-structure informations et résultats d'une structure demande d'analyse.

#### Parameters

- **pts_StrInfoResultat** (S_GESTSTRUCTINFORESULTATDEMANDEANALYSE *)
- **e_lecteur** (enum e_GestStructProtocoleLecteur)

#### Returns

void

**Details:**
pts_StrInfoResultat        e_lecteur

### `InitStrParamBaseDemandeAnalyse`

- Type: **function**

**Summary:** Cette fonction permet d'initialiser la sous-structure paramètres de base demande d'analyse.

#### Parameters

- **pts_ParamBaseDemandeAnalyse** (S_GESTSTRUCTDEMANDEANALYSEORIGINALE *)

#### Returns

void

**Details:**
pts_ParamBaseDemandeAnalyse

### `InitStrDemandeAnalyse`

- Type: **function**

**Summary:** cette fonction permet d'initialiser une structure demande d'analyse.

#### Parameters

- **pts_StrDemandeAnalyse** (S_GESTSTRUCTDEMANDEANALYSECOMPLETE *)
- **e_lecteur** (enum e_GestStructProtocoleLecteur)

#### Returns

void

**Details:**
pts_StrDemandeAnalyse        e_lecteur

### `InitEtatTableauDemandeAnalyse`

- Type: **function**

**Summary:** cette fonction permet d'initialiser l'état des demandes d'analyse tableau demandes d'analyse.

#### Parameters

- **c_IndicUtilisationSemaphoreProtect** (OS_U8)

#### Returns

void

**Details:**
c_IndicUtilisationSemaphoreProtect

### `CreatSemaRAccesGestionnaireStructures`

- Type: **function**

**Summary:** cette fonction permet de créer les sémaphores ressources du gestionnaire de structures.

#### Parameters

- **** (void)

#### Returns

void

### `CreatQueueVersGS`

- Type: **function**

**Summary:** cette fonction permet de creer la queue de transfert des informations vers le gestionnaire de structure

#### Parameters

- **** (void)

#### Returns

void

### `InitGestionnaireStructure`

- Type: **function**

**Summary:** Cette fonction permet d'effectuer les initialisations générales du gestionaire de structures.

#### Parameters

- **** (void)

#### Returns

void

### `CalculCRCDemandeAnalyseComplete`

- Type: **function**

**Summary:** cette fonction permet de calculer la CRC sur une structure demande d'analyse complète.

#### Parameters

- **ptc_DebutZoneCalculCRC** (OS_U8 *)
- **n_TailleZoneCalculCRC** (OS_U16)

#### Returns

OS_U16

**Details:**
ptc_DebutZoneCalculCRC        n_TailleZoneCalculCRC

### `UtilisationDesorbantDansCeRincage`

- Type: **function**

**Summary:** cette fonction permet de retourner un caractere vrai / faux si le rincage passé en paramètre utilise du desorbant Cette fonction est copiée sur la fonction de rincage du module bras.

#### Parameters

- **e_type_rincage** (enum e_Type_Rincage)

#### Returns

OS_U8

**Details:**
e_type_rincage

### `VerifExecDemandeAnalyse`

- Type: **function**

**Summary:** cette fonction permet de vérifier la possibilité d'exécuter une demande d'analyse et si nécessaire générer les motifs de recyclage.

#### Parameters

- **pts_StrDemandeAnalyse** (S_GESTSTRUCTDEMANDEANALYSECOMPLETE *)
- **pts_MotifRecyclageAnalyseStructure** (S_MOTIFRECYCLAGEANALYSE *)
- **pte_Etat** (enum e_GestStructEtatsDemandeAnalyse *)

#### Returns

OS_U8

**Details:**
pts_StrDemandeAnalyse        pts_MotifRecyclageAnalyseStructure        pte_Etat

### `VerifPossibiliteExecReactif`

- Type: **function**

**Summary:** cette fonction permet de vérifier la possibilité d'exécuter une demande d'analyse par rapport

#### Parameters

- **pts_StrDemandeAnalyse** (S_GESTSTRUCTDEMANDEANALYSECOMPLETE *)
- **e_ProduitConcerne** (enum e_ProduitConcerneContenant)
- **pts_MotifRecyclageAnalyseStructure** (S_MOTIFRECYCLAGEANALYSE *)

#### Returns

void

**Details:**
pts_StrDemandeAnalyse        e_ProduitConcerne        pts_MotifRecyclageAnalyseStructure

### `VerifPossibiliteExecEchantillon`

- Type: **function**

**Summary:** cette fonction permet de vérifier la possibilité d'exécuter une demande d'analyse par rapport à un échantillon.

#### Parameters

- **pts_StrDemandeAnalyse** (S_GESTSTRUCTDEMANDEANALYSECOMPLETE *)
- **pts_MotifRecyclageAnalyseStructure** (S_MOTIFRECYCLAGEANALYSE *)

#### Returns

void

**Details:**
pts_StrDemandeAnalyse        pts_MotifRecyclageAnalyseStructure

### `MAJIndicateursFlux`

- Type: **function**

**Summary:** cette fonction permet de mettre à jour les indicateurs de flux.

#### Parameters

- **** (void)

#### Returns

void

### `ActionsFinDeCharge`

- Type: **function**

**Summary:** cette fonction permet de recycler vers l'IHM toutes les demandes d'analyse en recyclage local.

#### Parameters

- **** (void)

#### Returns

void

### `VerifIndicAnalyseUtiliseDecontSpec`

- Type: **function**

**Summary:** cette fonction permet de verifier et de retourner un indicateur informant de l'utilisation de décontaminant spécifique lors d'un rinçage dans une demande d'analyse donnée.

#### Parameters

- **pts_IdProtocole** (S_GESTSTRUCTIDPROTOCOLE *)
- **n_VolumeEchDilutionPremiereEtape** (OS_U16)

#### Returns

OS_U8

**Details:**
pts_IdProtocole        n_VolumeEchDilutionPremiereEtape

### `TacheGestionnaireStructure`

- Type: **function**

**Summary:** tâche gestionnaire de structure. La tâche attend qu'un message soit prêt dans la queue. Le message a une entête fixe et un contenu variable. L'entête seule est analysée pour déterminer l'émetteur, puis le type du message. Le contenu du message est ensuite typé en consequence pour exploiter le contenu du message. La taille du message n'est pas exploitée. Les fonctions appelées pour effectuer les opérations sur les tests manipulent le sémaphore de protection de la zone des tests.

#### Parameters

- **** (void)

#### Returns

void

### `AjouterResultatDO`

- Type: **function**

**Summary:** cette fonction ajoute un resultat de lecture DO a un test. L'identifiant du test est passe en parametre ainsi qu'une structure de DO unitaire comprenant une valeur de DO et un temps de mesure. Cette fonction manipule les tests qui sont proteges par semaphore. La fonction verifie si le test est bien programme ou en cours avant d'ajouter la mesure. Un index d'ecriture permet de stocker la DO Le temps de mesure est comparé au temps de fin du test pour savoir si le test va passer en etat termine. Le temps effectivement enregistre est le temps absolu recu moins le temps de la 1ere injection du test

#### Parameters

- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **s_DoUnitaire** (S_GESTSTRUCTRESDOUNITAIRE)
- **c_IndicLampeNonStable** (OS_U8)

#### Returns

void

**Details:**
s_IdentifiantUniqueTest        s_DoUnitaire        c_IndicLampeNonStable

### `AjouterResultatLuminescence`

- Type: **function**

**Summary:** cette fonction ajoute un resultat de lecture luminometrique a un test. L'identifiant du test est passe en parametre ainsi que la valeur de mesure Cette fonction manipule les tests qui sont proteges par semaphore. La fonction verifie si le test est bien programme ou en cours avant d'ajouter la mesure. Le test passe automatiquement en etat TERMINE puisqu'une seule mesure par test est possible.

#### Parameters

- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **l_ResultatLuminescence** (OS_U32)
- **c_Indic_Resultat_Calcule** (OS_U8)
- **c_IndicPMLuminometreNonStable** (OS_U8)
- **n_TemperatureAmbianteLuminescence** (OS_U16)

#### Returns

void

**Details:**
s_IdentifiantUniqueTest        l_ResultatLuminescence        c_Indic_Resultat_Calcule        c_IndicPMLuminometreNonStable        n_TemperatureAmbianteLuminescence

### `PointerTest`

- Type: **function**

**Summary:** cette fonction cherche le test dont l'identifiant est passe en parametre et renvoie un pointeur vers la struture de demande d analyse correspondant si elle existe, sinon NULL ATTENTION : cette fonction accede a la zone des tests, protegee par semaphore. C'est a la fonction appelante de prendre le semaphore ressource. Cette fonction est utilisee pour toutes les actions liees a un identifiant de test.

#### Parameters

- **pts_IdTest** (S_GESTSTRUCTIDTEST *)

#### Returns

S_GESTSTRUCTDEMANDEANALYSECOMPLETE *

**Details:**
pts_IdTest

### `ChangerEtat`

- Type: **function**

#### Parameters

- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **e_Etat** (enum e_GestStructEtatsDemandeAnalyse)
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

### `AjouterCodeAncillaireUtilise`

- Type: **function**

**Summary:** cette fonction permet d'enregistrer un code utilise dans la sous structure de stockage du test. La fonction est appelee avec un identifiant de test unique et le code a barre des ancillaires (chaine de caractere avec indicateur de fin). La fonction utilise le semaphore de la zone des tests.

#### Parameters

- **s_AncillaireUtilise** (S_GESTSTRUCTMESSAGECODEANCILLAIRESUTILISE *)

#### Returns

void

**Details:**
s_AncillaireUtilise

### `AjouterTracabiliteLaveur`

- Type: **function**

**Summary:** cette fonction permet d'enregistrer un laveur utilise dans la sous structure de stockage du test. La fonction est appelee avec un identifiant de test unique, un indicateur de validite de chaque lavage et la valeur du laveur utilisé. La fonction utilise le semaphore de la zone des tests.

#### Parameters

- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **e_Laveur** (enum e_ValeurLaveurImpose)
- **e_Lavage_Tracabilite** (enum e_CodeFonctionLaveur)

#### Returns

void

**Details:**
s_IdentifiantUniqueTest        e_Laveur        e_Lavage_Tracabilite

### `ChangerMomentPremiereInjection`

- Type: **function**

**Summary:** cette fonction permet de modifier la variable de moment de premiere injection L'acces aux donnees de test est protege par semaphore.

#### Parameters

- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **l_Temps** (OS_U32)

#### Returns

void

**Details:**
s_IdentifiantUniqueTest        l_Temps

### `ChangerMomentSecondeInjection`

- Type: **function**

**Summary:** cette fonction permet de modifier la variable de moment de premiere injection L'acces aux donnees de test est protege par semaphore.

#### Parameters

- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **l_Temps** (OS_U32)

#### Returns

void

**Details:**
s_IdentifiantUniqueTest        l_Temps

### `ChangerMomentTroisiemeInjection`

- Type: **function**

**Summary:** cette fonction permet de modifier la variable de moment de premiere injection L'acces aux donnees de test est protege par semaphore.

#### Parameters

- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **l_Temps** (OS_U32)

#### Returns

void

**Details:**
s_IdentifiantUniqueTest        l_Temps

### `ChangerDureeLectureDO`

- Type: **function**

**Summary:** cette fonction permet de modifier la durée et le temps de fin des temps lu en DO L'acces aux donnees de test est protege par semaphore.

#### Parameters

- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **l_DureeLectureDO** (OS_U32)
- **l_TempsFin** (OS_U32)

#### Returns

void

**Details:**
s_IdentifiantUniqueTest        l_DureeLectureDO        l_TempsFin

### `AjouterTraceMotifDeRecyclage`

- Type: **function**

**Summary:** cette fonction permet de creer une trace dans la trace CAN des motifs de recyclage

#### Parameters

- **pts_MotifRecyclageAnalyseStructure** (S_MOTIFRECYCLAGEANALYSE *)
- **pts_StrDemandeAnalyse** (S_GESTSTRUCTDEMANDEANALYSECOMPLETE *)
- **c_SourceTrace** (OS_U8)

#### Returns

void

**Details:**
pts_MotifRecyclageAnalyseStructure        pts_StrDemandeAnalyse        c_SourceTrace

### `EnvoyerMessageChargeAncillaireAuGestStruct`

- Type: **function**

**Summary:** cette fonction permet d'envoyer un message sur la charge ancillaire au gestionnaire de structure

#### Parameters

- **s_Volumes_Charge_Ancillaires** (S_PARAM_ELEMENT_VOLUME_CHARGE)
- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **c_IndicateurDilution** (OS_U8)
- **c_RAZVolumesDilutionTest** (OS_U8)

#### Returns

void

**Details:**
s_Volumes_Charge_Ancillaires        s_IdentifiantUniqueTest        c_IndicateurDilution        c_RAZVolumesDilutionTest

### `ModifierChargeAncillaireTest`

- Type: **function**

**Summary:** cette fonction permet de modifier la charge ancillaire d'un test.

#### Parameters

- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **s_Volumes_Charge_Ancillaires** (S_PARAM_ELEMENT_VOLUME_CHARGE)
- **c_IndicateurDilution** (OS_U8)
- **c_RAZVolumesDilutionTest** (OS_U8)

#### Returns

void

**Details:**
s_IdentifiantUniqueTest        s_Volumes_Charge_Ancillaires        c_IndicateurDilution        c_RAZVolumesDilutionTest

### `AjouterCodeUtilise`

- Type: **function**

**Summary:** cette fonction permet d'enregistrer un code utilise dans la sous structure de stockage du test. La fonction est appelee avec un identifiant de test unique, la categorie de produit (permettant de deduire un index de stockage) et le code a barre (chaine de caractere avec indicateur de fin). La fonction utilise le semaphore de la zone des tests.

#### Parameters

- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **e_Produit** (enum e_GestStructProduitAssocieAuCodeUtilise)
- **s_Code** (S_GESTSTRUCTCODEBARRE)

#### Returns

void

**Details:**
s_IdentifiantUniqueTest        e_Produit        s_Code

### `ChangerTiming`

- Type: **function**

**Summary:** cette fonction permet de modifier les deux variables de debut et fin de realisation du test. Ces temps sont transmis par l'ordonnancement. L'acces aux donnees de test est protege par semaphore.

#### Parameters

- **s_IdentifiantUniqueTest** (S_GESTSTRUCTIDTEST)
- **l_TempsDebut** (OS_U32)
- **l_Temps1ereInjectionTest** (OS_U32)
- **l_Temps2emeInjectionTest** (OS_U32)
- **l_Temps3emeInjectionTest** (OS_U32)
- **l_TempsFin** (OS_U32)
- **l_DureeLectureDO** (OS_U32)

#### Returns

void

**Details:**
s_IdentifiantUniqueTest        l_TempsDebut        l_Temps1ereInjectionTest        l_Temps2emeInjectionTest        l_Temps3emeInjectionTest        l_TempsFin        l_DureeLectureDO

### `EnvoyerOrdonnancement`

- Type: **function**

#### Parameters

- **s_TableauProtocole** (S_GESTSTRUCTPROTOCOLE *)
- **pts_Test** (S_GESTSTRUCTDEMANDEANALYSECOMPLETE *)

#### Returns

void

**Details:**
@briefcette fonction permet de mettre a disposition de l'ordonnancement le test le plus prioritaire et son protocole Elle recherche le protocole associe au test puis ecrit les donnes dans la zone partagee La zone d'echange du test le plus prioritaire est protegee par semaphore. Si le test n'existe pas (pointeur nul) ou si le protocole lie a l'analyse n'existe pas, la zone d'echange est Invalidee Quand les donnees sont ecrites, l'indicateur d'echange valide est positionne a actif.   s_TableauProtocole        pts_Test

### `TrouverLeTestLePlusPrioritaire`

- Type: **function**

**Summary:** cette fonction permet de trouver le test le plus prioritaire parmi les tests susceptibles d'etre trites par l'ordonnancement (etat attente) avec les criteres suivants:

#### Parameters

- **** (void)

#### Returns

S_GESTSTRUCTDEMANDEANALYSECOMPLETE *

**Details:**
1er critere : Type de produit traite (calibrantion, controle, blanc, urgence, patient,...) Le blanc a la même priorité que la calibration. 2eme critere : champs priorite du test (permettant un classement par protocole par exemple) genere par l'IHM 3eme critere : ordre d'arrivee du test si calibration, blanc ou controle : ordre dans le portoir spécimens (position 1 = priorité max, position 60 = priorité mini) si le test est urgence ou patient Avec ces criteres de tri, il n'y ne peut y avoir qu'un seul test le plus prioritaire. Si aucun test n'est disponible pour l'ordonnancement alors la fonction retourne NULL La fonction utilise le semaphore d'acces a la zone des tests.

### `PointerProtocole`

- Type: **function**

**Summary:** cette fonction cherche le protocole dont l'identifiant est passe en parametre. Le tableau des protocoles etant local a la tache du gestionnaire de structure, ce parametre est egalement passe. La fonction renvoie un pointeur vers la struture protocole correspondant si elle existe, sinon NULL Cette fonction est utilisee pour toutes les fonctions sur test utilisant des parametres du protocole lie

#### Parameters

- **s_TableauProtocole** (S_GESTSTRUCTPROTOCOLE *)
- **pts_IdProtocole** (S_GESTSTRUCTIDPROTOCOLE *)

#### Returns

S_GESTSTRUCTPROTOCOLE *

**Details:**
s_TableauProtocole        pts_IdProtocole

### `indicPortoirReactifsUtiliseParDosage`

- Type: **function**

**Summary:** Cette fonction retourne le nombre de portoirs réactifs concernés par l'analyse Attention le mutex sur sur la structure S_GESTSTRUCTDEMANDEANALYSECOMPLET doit être pris.

#### Parameters

- **pts_StrDemandeAnalyse** (S_GESTSTRUCTDEMANDEANALYSECOMPLETE *)

#### Returns

enum e_PortoirsReactifUtiliseParleDosage

**Details:**
pts_StrDemandeAnalyse       e_portoirsReactifUtiliseParleDosage Indicateur aucun portoir ou portoir 1 et/ou portoir 2

