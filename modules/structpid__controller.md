# pid_controller

📄 Back to [Index](../index.md)

---

### `ReactifNbPortoir`

- Type: **variable**


#### Returns

enum e_NumReactif

### `p`

- Type: **variable**


#### Returns

float

**Details:**
Coef proportionnel correcteur

### `i`

- Type: **variable**


#### Returns

float

**Details:**
Coef proportionnel integrale

### `cible`

- Type: **variable**


#### Returns

OS_U16

**Details:**
Cible du correcteur

### `output`

- Type: **variable**


#### Returns

OS_U8

**Details:**
Sortie du correcteur

### `enabled`

- Type: **variable**


#### Returns

OS_U8

**Details:**
Permet d'activer/désactiver le correcteur

### `currentFeedback`

- Type: **variable**


#### Returns

OS_U16

**Details:**
Retour du capteur instantané

### `lastFeedback`

- Type: **variable**


#### Returns

OS_U16

**Details:**
Retour du capteur précédent

### `error`

- Type: **variable**


#### Returns

OS_I16

**Details:**
Différence entre cible et capteur instantané

### `lastError`

- Type: **variable**


#### Returns

OS_I16

**Details:**
Différence entre cible et capteur précédente

### `currentTime`

- Type: **variable**


#### Returns

OS_U32

**Details:**
Temps instantané

### `lastTime`

- Type: **variable**


#### Returns

OS_U32

**Details:**
Temps au dernier appel de la fonction PID

### `integraleAccumulateur`

- Type: **variable**


#### Returns

OS_I32

**Details:**
Erreur intégrée

### `limiteAccumulateur`

- Type: **variable**


#### Returns

OS_U16

**Details:**
Valeur limite de l'Erreur intégrée

### `limiteBasseEntree`

- Type: **variable**


#### Returns

OS_U16

**Details:**
Limite basse de la valeur du capteur

### `limiteHauteEntree`

- Type: **variable**


#### Returns

OS_U16

**Details:**
Limite haute de la valeur du capteur

### `limiteBasseSortie`

- Type: **variable**


#### Returns

OS_U8

**Details:**
Limite basse de la sortie du contrôleur

### `limiteHauteSortie`

- Type: **variable**


#### Returns

OS_U8

**Details:**
Limite haute de la sortie du contrôleur

