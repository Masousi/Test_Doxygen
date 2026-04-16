# GestComAutomatePCIHM.h

📄 Back to [Index](../index.md)

---

### `TAILLEPILETACHEGESTCOMAUTOMATEPCIHM`

- Type: **define**

### `TAILLEMAXMESSAGEAUTOMATEPC`

- Type: **define**

### `INITDIFFBUFFER`

- Type: **define**

### `ATTENTEINTERPROCESSUSEMIREC`

- Type: **define**

### `ATTENTETESTFERMETURECONNEXION`

- Type: **define**

### `PORTAPPLIEMBARQUEECOMIHM`

- Type: **define**

### `PORTIHMCOMAPPLIEMBARQUEE`

- Type: **define**

### `PORTCLIENTCEM`

- Type: **define**

### `PORTENREGISTREMENTCAILLOT`

- Type: **define**

### `PORTCLIENTTRACEFIABBRAS`

- Type: **define**

### `PORTCLIENTTRACETHERMIQUE`

- Type: **define**

### `LONGUEUR_ELEMENT`

- Type: **define**

### `NBOCTETDEBUTIDENTIFVALEURELEMENTINFO`

- Type: **define**

### `NBOCTETENTRE2DEBUTIDENTIFIANT`

- Type: **define**

### `STX`

- Type: **define**

### `ETX`

- Type: **define**

### `SOH`

- Type: **define**

### `TAILLEENROBAGECHAMPSTRUCTINFORMATION`

- Type: **define**

### `TAILLEENROBAGESTRUCTINFORMATION`

- Type: **define**

### `TAILLEMAXMESSAGECOMPTERENDUIMMEDIAT`

- Type: **define**

### `NBMAXSTRUCTINFORMATIONPLANEMPLACEMENTSMESSAGEPCIHM`

- Type: **define**

### `NBMAXSTRUCTINFORMATIONPLANRACKSMESSAGEPCIHM`

- Type: **define**

### `NBMAXSTRUCTINFORMATIONETATDEMANDESPLANANALYSEMESSAGEPCIHM`

- Type: **define**

### `NBMAXSTRUCTINFORMATIONANALYSESTERMINEESPLANANALYSEMESSAGEPCIHM`

- Type: **define**

### `VALEURMAXDIGITPOIDSFORTULONGINT`

- Type: **define**

### `VALEURMAXULONGINTHORSDIGITPOIDSFORT`

- Type: **define**

### `INITCODETOUCHECLAVIERPCIHM`

- Type: **define**

### `TAILLECARACTEREMESURECOAGULATION`

- Type: **define**

### `NBMAXMESURECOAGPREMIERMESSAGEANALYSESTERMINEES`

- Type: **define**

### `NBMAXMESURECOAGMESSAGEDIFFERENTPREMIERANALYSESTERMINEES`

- Type: **define**

### `NBITERATIONSUSPENSIONTACHERECOPIERESULTATDO`

- Type: **define**

### `DUREESUSPENSIONTACHERECOPIERESULTATDO`

- Type: **define**

### `NBITERATIONSUSPENSIONTACHERECOPIERESULTATCOAG`

- Type: **define**

### `DUREESUSPENSIONTACHERECOPIERESULTATCOAG`

- Type: **define**

### `TAILLE_TABLE_TRACE_COMMPCIHM`

- Type: **define**

### `INIT_CPT_NB_DEMANDESANALYSES_EN_ATTENTE`

- Type: **define**

### `TAILLE_TAB_ENREG_INFOS_FIAB_BRAS`

- Type: **define**

### `e_DelimiteurComAutomatePC`

- Type: **enum**


#### Returns



### `e_CoherenceTypeStrInfo`

- Type: **enum**


#### Returns



### `e_TypeQuestion`

- Type: **enum**


#### Returns



### `e_EtatTypeCompteRenduImmediat`

- Type: **enum**


#### Returns



### `e_EtatAcceptationOrdreDirectQuestion`

- Type: **enum**


#### Returns



### `e_MotifRejetOrdreDirectQuestion`

- Type: **enum**


#### Returns



### `@151247317172077224262121124176204134340106007053`

- Type: **enum**


#### Returns



### `nG_TabPileTacheGestComAutomatePCIHM`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16

### `sG_TCBTacheGestComAutomatePCIHM`

- Type: **variable**


#### Returns

OS_TASK

### `sG_SemaRAccesStrGestBufferEtBufferReceptionMessage`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrGestBufferEtBufferReceptionOrdreDirect`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrGestBufferEtBufferEmissionCompteRenduImmediat`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrGestBufferEtBufferEmissionCompteRenduOrdreDirect`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesStrGestBufferEtBufferEmissionReponse`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesTempsDernierCompteRenduImmediat`

- Type: **variable**


#### Returns

OS_RSEMA

### `sG_SemaRAccesIndicateurPerteConnexioIhmAutomate`

- Type: **variable**


#### Returns

OS_RSEMA

### `nG_CodeToucheClavierPCIHM`

- Type: **variable**


#### Returns

OS_U16

### `sG_SemaRAccesCodeToucheClavierPCIHM`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_BufferReceptionMessage`

- Type: **variable**


#### Returns

OS_I8

### `sG_GestBufferReceptionMessage`

- Type: **variable**


#### Returns

S_GESTBUFFERCOMAUTOMATEPC

### `cG_BufferReceptionOrdreDirect`

- Type: **variable**


#### Returns

OS_I8

### `sG_GestBufferReceptionOrdreDirect`

- Type: **variable**


#### Returns

S_GESTBUFFERCOMAUTOMATEPC

### `cG_BufferEmissionCompteRenduImmediat`

- Type: **variable**


#### Returns

OS_I8

### `sG_GestBufferEmissionCompteRenduImmediat`

- Type: **variable**


#### Returns

S_GESTBUFFERCOMAUTOMATEPC

### `cG_BufferEmissionCompteRenduOrdreDirect`

- Type: **variable**


#### Returns

OS_I8

### `sG_GestBufferEmissionCompteRenduOrdreDirect`

- Type: **variable**


#### Returns

S_GESTBUFFERCOMAUTOMATEPC

### `cG_BufferEmissionReponse`

- Type: **variable**


#### Returns

OS_I8

### `sG_GestBufferEmissionReponse`

- Type: **variable**


#### Returns

S_GESTBUFFERCOMAUTOMATEPC

### `sG_SemaRAccesIndicReceptionApplicationEmbarquee`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_IndicReceptionApplicationEmbarquee`

- Type: **variable**


#### Returns

OS_U8

### `sG_SemaRAccesIndicODTransfertElementCodeEnCours`

- Type: **variable**


#### Returns

OS_RSEMA

### `cG_IndicODTransfertElementCodeEnCours`

- Type: **variable**


#### Returns

OS_U8

### `sG_TableTraceCommPCIHM`

- Type: **variable**


#### Returns

OS_U8

### `nG_IndexTableCommPCIHM`

- Type: **variable**


#### Returns

OS_U16

### `cG_IndicCRIElaborationEnvoi`

- Type: **variable**


#### Returns

OS_U8

### `cG_IndicReponseElaborationEnvoi`

- Type: **variable**


#### Returns

OS_U8

### `sG_TempsDernierCompteRenduImmediat`

- Type: **variable**


#### Returns

OS_U32

### `cG_IndicateurConnexionIhmAutomate`

- Type: **variable**


#### Returns

OS_U8

### `nG_CptNbDemandesAnalysesEnAttente`

- Type: **variable**


#### Returns

OS_U16

### `_IFaceId`

- Type: **variable**


#### Returns

OS_INT

### `_IPTCB`

- Type: **variable**


#### Returns

OS_TASK

### `_IPStack`

- Type: **variable**


#### Returns

OS_STACKPTR OS_INT

### `SECTION_DTCMRAM`

- Type: **variable**


#### Returns

OS_STACKPTR OS_I16 nG_TabPileTacheComAutomatePCTraceFiabBras[TAILLEPILETACHEGESTCOMAUTOMATEPCIHM]

### `sG_TCBTacheComAutomatePCTraceFiabBras`

- Type: **variable**


#### Returns

OS_TASK

### `sG_GestMBMessage_Enreg_Infos_Essais_Fiab_Bras`

- Type: **variable**


#### Returns

OS_MAILBOX

### `sG_MBMessage_Enreg_Infos_Essais_Fiab_Bras`

- Type: **variable**


#### Returns

S_MESSAGE_ENREG_INFOS_ESSAIS_FIAB_BRAS

### `CreatSemaRGestComAutoPCIHM`

- Type: **function**

**Summary:** cette fonction permet de créer les sémaphores ressources pour la gestion de la communication entre l'automate et le PC équipé de l'IHM.

#### Parameters

- **** (void)

#### Returns

void

### `InitStackTCPIP`

- Type: **function**

**Summary:** cette fonction permet d'init la pile TCP IP EMNET

#### Parameters

- **** (void)

#### Returns

void

### `InitStrGestBufferEtBufferReceptionMessage`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de gestion du buffer ainsi que le buffer linéaire de réception d'un message en provenance du PC équipé de l'IHM.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrGestBufferEtBufferReceptionOrdreDirect`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de gestion du buffer ainsi que le buffer linéaire de réception d'un ordre direct.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrGestBufferEtBufferEmissionCompteRenduImmediat`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de gestion du buffer ainsi que le buffer linéaire d'émission compte rendu immédiat.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrGestBufferEtBufferEmissionCompteRenduOrdreDirect`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de gestion du buffer ainsi que le buffer linéaire d'émission compte rendu ordre direct.

#### Parameters

- **** (void)

#### Returns

void

### `InitStrGestBufferEtBufferEmissionReponse`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la structure de gestion du buffer ainsi que le buffer linéaire d'émission réponse à une question.

#### Parameters

- **** (void)

#### Returns

void

### `InitPartielleStrGestBufferComAutomatePC`

- Type: **function**

**Summary:** cette fonction permet d'initialiser partiellement une structure de gestion d'un buffer linéaire pour la communication automate/PC équipé de l'IHM.

#### Parameters

- **pts_GestBufferComAutomatePC** (S_GESTBUFFERCOMAUTOMATEPC *)
- **pts_SemaRAccesStrGestBufferComAutomatePC** (OS_RSEMA *)

#### Returns

void

**Details:**
pts_GestBufferComAutomatePC        pts_SemaRAccesStrGestBufferComAutomatePC

### `InitGestComAutoPCIHM`

- Type: **function**

**Summary:** cette fonction permet d'initialiser la gestion de la communication entre l'automate et le PC équipé de l'IHM.

#### Parameters

- **** (void)

#### Returns

void

### `VerifCoherStrInfoPreparationCompteRenduImmediat`

- Type: **function**

**Summary:** cette fonction permet de vérifier la cohérence de la structure d'information reçue et prépare le compte rendu immédiat.

#### Parameters

- **pts_PreparationCompteRenduImmediat** (S_COMPTERENDUIMMEDIAT *)

#### Returns

void

**Details:**
pts_PreparationCompteRenduImmediat

### `PrepMessageCompteRenduImmediat`

- Type: **function**

**Summary:** cette fonction permet de préparer un message compte rendu immédiat.

#### Parameters

- **pts_PreparationCompteRenduImmediat** (S_COMPTERENDUIMMEDIAT *)

#### Returns

void

**Details:**
pts_PreparationCompteRenduImmediat

### `PrepMessageReponseCompteRenduOrdreDirect`

- Type: **function**

**Summary:** cette fonction permet de préparer un message réponse compte rendu ordre direct.

#### Parameters

- **** (void)

#### Returns

void

### `PrepMessageReponseNbEmplLibreAnalysesProtocoles`

- Type: **function**

**Summary:** cette fonction permet de préparer un message réponse lecture nombre d'emplacements libres demandes d'analyses et protocoles.

#### Parameters

- **** (void)

#### Returns

void

### `PrepMessageReponseEtatAnalysesABord`

- Type: **function**

**Summary:** Cette fonction permet de préparer un message réponse lecture état des demandes d'analyse à bord.

#### Parameters

- **n_IndexProchaineStructureAEnvoyer** (OS_U16)

#### Returns

OS_U16

**Details:**
n_IndexProchaineStructureAEnvoyer

### `PrepMessageReponsePlanGestionFlux`

- Type: **function**

**Summary:** Cette fonction permet de préparer un message réponse lecture plan de gestion de flux.

#### Parameters

- **** (void)

#### Returns

void

### `PrepMessageReponseEtatAutomateEtModules`

- Type: **function**

**Summary:** cette fonction permet de préparer un message réponse lecture état automate et modules.

#### Parameters

- **** (void)

#### Returns

void

### `PrepMessageReponsePlanRacks`

- Type: **function**

**Summary:** cette fonction permet de préparer un message réponse lecture plan des racks.

#### Parameters

- **n_IndexProchaineStructureAEnvoyer** (OS_U16)

#### Returns

OS_U16

**Details:**
n_IndexProchaineStructureAEnvoyer

### `PrepMessageReponseIdentifConfigAutomate`

- Type: **function**

**Summary:** cette fonction permet de préparer un message réponse lecture identification et configuration automate.

#### Parameters

- **** (void)

#### Returns

void

### `PrepMessageReponsePlanDisponibiliteChargementReactif`

- Type: **function**

**Summary:** cette fonction permet de préparer un message réponse lecture plan de disponibilité chargement continu réactif.

#### Parameters

- **** (void)

#### Returns

void

### `VerifRetourEtatConnexionValide`

- Type: **function**

**Summary:** renvoie l'état de la connexion avec l'IHM en regardant le TCP Control Block

#### Parameters

- **c_NumeroSocketOuvert** (OS_INT)

#### Returns

OS_U8

**Details:**
c_NumeroSocketOuvert       c_EtatConnexionValide

### `TacheGestComAutomatePCIHM`

- Type: **function**

**Summary:** tâche de gestion de la communication avec le PC équipé de l'IHM.

#### Parameters

- **** (void)

#### Returns

void

### `PrepMessageReponsePlanEmplacements`

- Type: **function**

**Summary:** cette fonction permet de préparer un message réponse lecture plan des emplacements.

#### Parameters

- **n_IndexProchaineStructureAEnvoyer** (OS_U16)

#### Returns

OS_U16

**Details:**
n_IndexProchaineStructureAEnvoyer

### `Creer_Socket_TCP`

- Type: **function**

**Summary:** cette fonction permet de créer une socket de com TCP


#### Returns

OS_INT

### `TacheComAutomatePCTraceFiabBras`

- Type: **function**


#### Returns

void

**Details:**
Cette fonction utilisée dans le cadre de tests fiab bras pour envoyer des traces sur un port ethernet

