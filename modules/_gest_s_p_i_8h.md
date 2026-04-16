# GestSPI.h

📄 Back to [Index](../index.md)

---

### `CARFICTIFDECLHORLOGERECDONNEE`

- Type: **define**

### `TIMEOUTEMISSION`

- Type: **define**

### `TIMEOUTRECEPTION`

- Type: **define**

### `CreatSemaRAccesSPI`

- Type: **function**

**Summary:** cette fonction permet de créer le sémaphore ressource accès SPI.

#### Parameters

- **** (void)

#### Returns

void

### `EmiCommandeSPI`

- Type: **function**

**Summary:** cette fonction permet d'envoyer une commande sur la liaison SPI.

#### Parameters

- **c_Commande** (OS_U8)

#### Returns

OS_U8

**Details:**
c_Commande

### `EmiAdresseSPI`

- Type: **function**

**Summary:** cette fonction permet d'envoyer une adresse sur la liaison SPI

#### Parameters

- **n_Adresse** (OS_U16)

#### Returns

OS_U8

**Details:**
n_Adresse

### `GestRecNOctetsDonneeSPI`

- Type: **function**

**Summary:** cette fonction permet de gérer la réception de N octets de données sur la liaison SPI.

#### Parameters

- **ptc_BufDonneeRec** (OS_U8 *)
- **n_NbOctetARec** (OS_U16)

#### Returns

OS_U8

**Details:**
ptc_BufDonneeRec        n_NbOctetARec

### `GestEmiNOctetsDonneeSPI`

- Type: **function**

**Summary:** cette fonction permet de gérer l'émission de N octets de données sur la liaison SPI

#### Parameters

- **ptc_BufDonneeAEme** (OS_U8 *)
- **n_NbOctetAEme** (OS_U16)

#### Returns

OS_U8

**Details:**
ptc_BufDonneeAEme        n_NbOctetAEme

