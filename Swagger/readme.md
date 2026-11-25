# FRW - API

Définition de l'API publique pour intéragir avec FRW.

Version : v1 · OpenAPI 3.1.1 · Contact : MESS - SFPS

> Document généré par `generer-markdown.mjs` à partir de `/openapi/v1.json` du PR (palier `sa`). Ne pas modifier à la main : voir `comment_mettre_a_jour.md`.

## Authentification

| Nom | En-tête | Description |
| --- | --- | --- |
| ApiKey | `X-ApiKey` | Clée API secrète du système autorisé |
| NoPublicSystemeAutorise | `X-NoPublicSystemeAutorise` | Numéro public du système autorisé |
| ClePartenaire | `X-ClePartenaire` | Clé d'authentification du partenaire externe |

## Endpoints

| Méthode | Chemin | Description |
| --- | --- | --- |
| GET | `/api/v1/Document/Telecharger/{nomFichierProtege}` | FRW121 - Télécharger une pièce par nom de fichier protégé |
| POST | `/api/v1/SIS/CreerFormulaireIndividu/{typeFormulaire}` | FRW111 - Créer un formulaire Web pour un individu. |
| POST | `/api/v1/SIS/CreerFormulaireRepriseDifferee/{typeFormulaire}` | FRW117 - Créer un formulaire pour reprise en différée |
| POST | `/api/v1/SIS/DeclencherTransmissionPersonnalisee/{noPublicFormulaire}/{idTransmissionPerso}` | FRW122 - Déclencher une transmission personnalisée via clé de partenaire externe |
| POST | `/api/v1/SIS/ObtenirFormulairesIndividu` | FRW112 - Obtenir la liste des formulaires Web d'un individu |
| POST | `/api/v1/SIS/ObtenirIdentifiantSessionFormulaire/{noFormulairePublic}` | FRW113 - Obtenir un identifiant de session pour un formulaire |
| GET | `/api/v1/SIS/structureFormulaire/{typeFormulaire}` | FRW119 - Obtenir la structure JSON complète d'un formulaire. |
| GET | `/api/v1/SIS/SupprimerFormulaire/{noFormulairePublic}` | FRW114 - Supprimer un formulaire web |

## GET /api/v1/Document/Telecharger/{nomFichierProtege}

**FRW121 - Télécharger une pièce par nom de fichier protégé**

Permet de récupérer une pièce jointe transmise par un citoyen

Authentification : ApiKey (`X-ApiKey`) + NoPublicSystemeAutorise (`X-NoPublicSystemeAutorise`)

### Paramètres

| Nom | Emplacement | Type | Requis | Description |
| --- | --- | --- | --- | --- |
| `nomFichierProtege` | path | `string` | Oui | Nom fichier protégé (provient du contenu du formulaire) |
| `Accept-Language` | header | `string (en-CA \| fr-CA)` | Non | Spécifie la langue préférée pour les réponses (en-CA ou fr-CA) |

### Réponses

| Code | Description | Contenu |
| --- | --- | --- |
| 200 | OK | Aucun corps |
| 400 | Bad Request | `ProblemDetails` |
| 401 | Unauthorized | `ProblemDetails` |
| 404 | Fichier demandé introuvable | `ProblemDetails` |
| 500 | Internal Server Error | Aucun corps |

## POST /api/v1/SIS/CreerFormulaireIndividu/{typeFormulaire}

**FRW111 - Créer un formulaire Web pour un individu.**

Permet de créer un formulaire pour un individu connu par le système autorisé.

Authentification : ApiKey (`X-ApiKey`) + NoPublicSystemeAutorise (`X-NoPublicSystemeAutorise`) **ou** ClePartenaire (`X-ClePartenaire`)

### Paramètres

| Nom | Emplacement | Type | Requis | Description |
| --- | --- | --- | --- | --- |
| `typeFormulaire` | path | `string` | Oui | _Exemple:_ `3003` |
| `X-NoPublicSystemeAutoriseDeleguant` | header | `string` | Non |  |
| `X-IdentifiantUtilisateur` | header | `string` | Non |  |
| `Accept-Language` | header | `string (en-CA \| fr-CA)` | Non | Spécifie la langue préférée pour les réponses (en-CA ou fr-CA) |

### Corps de la requête

Le contenu du formulaire (pour pré-remplissage) ex: `{"form": {"champ1": "val1"} }`

Requis : Oui

- `application/json` : `object (JSON libre)`

  Exemple — Avec pré-remplissage :

  ```json
  {
    "form": {
      "champ1": "val1"
    }
  }
  ```

  Exemple — Vide :

  ```json
  {}
  ```

### Réponses

| Code | Description | Contenu |
| --- | --- | --- |
| 200 | OK | `RetourCreerReprendreFormulaireIndividu` |
| 400 | Bad Request | `ProblemDetails` |
| 401 | Unauthorized | `ProblemDetails` |
| 403 | Forbidden | `ProblemDetails` |
| 500 | Internal Server Error | `corps non typé` |

## POST /api/v1/SIS/CreerFormulaireRepriseDifferee/{typeFormulaire}

**FRW117 - Créer un formulaire pour reprise en différée**

Authentification : ApiKey (`X-ApiKey`) + NoPublicSystemeAutorise (`X-NoPublicSystemeAutorise`)

### Paramètres

| Nom | Emplacement | Type | Requis | Description |
| --- | --- | --- | --- | --- |
| `typeFormulaire` | path | `string` | Oui | _Exemple:_ `3003` |
| `X-NoPublicSystemeAutoriseDeleguant` | header | `string` | Non |  |
| `X-IdentifiantUtilisateur` | header | `string` | Non |  |
| `Accept-Language` | header | `string (en-CA \| fr-CA)` | Non | Spécifie la langue préférée pour les réponses (en-CA ou fr-CA) |

### Corps de la requête

Paramètres

Requis : Oui

- `application/json` : `EntrantCreerFormulaireRepriseDifferee`

### Réponses

| Code | Description | Contenu |
| --- | --- | --- |
| 200 | OK | `RetourCreerFormulaireRepriseDifferee` |
| 400 | Bad Request | `ProblemDetails` |
| 401 | Unauthorized | `ProblemDetails` |
| 500 | Internal Server Error | `corps non typé` |

## POST /api/v1/SIS/DeclencherTransmissionPersonnalisee/{noPublicFormulaire}/{idTransmissionPerso}

**FRW122 - Déclencher une transmission personnalisée via clé de partenaire externe**

Authentification : ClePartenaire (`X-ClePartenaire`)

### Paramètres

| Nom | Emplacement | Type | Requis | Description |
| --- | --- | --- | --- | --- |
| `noPublicFormulaire` | path | `string` | Oui |  |
| `idTransmissionPerso` | path | `string` | Oui |  |
| `X-NoPublicSystemeAutoriseDeleguant` | header | `string` | Non |  |
| `X-IdentifiantUtilisateur` | header | `string` | Non |  |
| `Accept-Language` | header | `string (en-CA \| fr-CA)` | Non | Spécifie la langue préférée pour les réponses (en-CA ou fr-CA) |

### Réponses

| Code | Description | Contenu |
| --- | --- | --- |
| 200 | OK | `corps non typé` |
| 400 | Bad Request | `ProblemDetails` |
| 401 | Unauthorized | `ProblemDetails` |
| 403 | Forbidden | `ProblemDetails` |
| 500 | Internal Server Error | `corps non typé` |

## POST /api/v1/SIS/ObtenirFormulairesIndividu

**FRW112 - Obtenir la liste des formulaires Web d'un individu**

Permet d'obtenir tous les formulaires d'un individu selon les états passés en paramètres.

Authentification : ApiKey (`X-ApiKey`) + NoPublicSystemeAutorise (`X-NoPublicSystemeAutorise`)

### Paramètres

| Nom | Emplacement | Type | Requis | Description |
| --- | --- | --- | --- | --- |
| `X-NoPublicSystemeAutoriseDeleguant` | header | `string` | Non |  |
| `X-IdentifiantUtilisateur` | header | `string` | Non |  |
| `Accept-Language` | header | `string (en-CA \| fr-CA)` | Non | Spécifie la langue préférée pour les réponses (en-CA ou fr-CA) |

### Corps de la requête

Objet de critères de recherche

Requis : Non

- `application/json` : `EntrantRechercherFormulairesSIS?`

  Exemple — Par type de formulaire :

  ```json
  {
    "CodeTypeFormulaire": "3003",
    "EtatsFormulaireRecherche": [
      "T"
    ]
  }
  ```

  Exemple — Par no de confirmation :

  ```json
  {
    "NoConfirmation": 123456
  }
  ```

  Exemple — Tous les formulaires :

  ```json
  {}
  ```

### Réponses

| Code | Description | Contenu |
| --- | --- | --- |
| 200 | OK | `RetourRechercherFormulaires[]` |
| 400 | Bad Request | `ProblemDetails` |
| 401 | Unauthorized | `ProblemDetails` |
| 500 | Internal Server Error | `corps non typé` |

## POST /api/v1/SIS/ObtenirIdentifiantSessionFormulaire/{noFormulairePublic}

**FRW113 - Obtenir un identifiant de session pour un formulaire**

Permet de reprendre un formulaire pour un utilisateur le demandant

Authentification : ApiKey (`X-ApiKey`) + NoPublicSystemeAutorise (`X-NoPublicSystemeAutorise`)

### Paramètres

| Nom | Emplacement | Type | Requis | Description |
| --- | --- | --- | --- | --- |
| `noFormulairePublic` | path | `string` | Oui | Identifiant du formulaire pour lequel créer une session |
| `X-NoPublicSystemeAutoriseDeleguant` | header | `string` | Non |  |
| `X-IdentifiantUtilisateur` | header | `string` | Non |  |
| `Accept-Language` | header | `string (en-CA \| fr-CA)` | Non | Spécifie la langue préférée pour les réponses (en-CA ou fr-CA) |

### Corps de la requête

Contenu à remplacer dans le formulaire à reprendre (Ne permet que de remplacer un contexte ou un objet perso. ne remplace pas le contenu d'un formulaire.)

Requis : Non

- `application/json` : `object (JSON libre)?`

### Réponses

| Code | Description | Contenu |
| --- | --- | --- |
| 200 | OK | `RetourCreerReprendreFormulaireIndividu` |
| 400 | Bad Request | `ProblemDetails` |
| 401 | Unauthorized | `ProblemDetails` |
| 500 | Internal Server Error | `corps non typé` |

## GET /api/v1/SIS/structureFormulaire/{typeFormulaire}

**FRW119 - Obtenir la structure JSON complète d'un formulaire.**

Retourne la liste des champs du formulaire (nom, type, label, obligatoire, valeurs possibles) ainsi qu'un template StructurePreRemplissage prêt à utiliser comme corps JSON lors de l'appel à FRW111.

Authentification : ApiKey (`X-ApiKey`) + NoPublicSystemeAutorise (`X-NoPublicSystemeAutorise`) **ou** ClePartenaire (`X-ClePartenaire`)

### Paramètres

| Nom | Emplacement | Type | Requis | Description |
| --- | --- | --- | --- | --- |
| `typeFormulaire` | path | `string` | Oui |  |
| `vide` | query | `boolean` | Non |  |
| `Accept-Language` | header | `string (en-CA \| fr-CA)` | Non | Spécifie la langue préférée pour les réponses (en-CA ou fr-CA) |

### Réponses

| Code | Description | Contenu |
| --- | --- | --- |
| 200 | OK | `StructureFormulaireDto` |
| 401 | Unauthorized | Aucun corps |
| 403 | Forbidden | Aucun corps |
| 404 | Not Found | Aucun corps |

## GET /api/v1/SIS/SupprimerFormulaire/{noFormulairePublic}

**FRW114 - Supprimer un formulaire web**

Permet de supprimer un formulaire demandé

Authentification : ApiKey (`X-ApiKey`) + NoPublicSystemeAutorise (`X-NoPublicSystemeAutorise`)

### Paramètres

| Nom | Emplacement | Type | Requis | Description |
| --- | --- | --- | --- | --- |
| `noFormulairePublic` | path | `string` | Oui | Identifiant du formulaire à supprimer |
| `X-NoPublicSystemeAutoriseDeleguant` | header | `string` | Non |  |
| `X-IdentifiantUtilisateur` | header | `string` | Non |  |
| `Accept-Language` | header | `string (en-CA \| fr-CA)` | Non | Spécifie la langue préférée pour les réponses (en-CA ou fr-CA) |

### Réponses

| Code | Description | Contenu |
| --- | --- | --- |
| 200 | OK | `corps non typé` |
| 400 | Bad Request | `ProblemDetails` |
| 401 | Unauthorized | `ProblemDetails` |
| 500 | Internal Server Error | `corps non typé` |

## Contrats

Types de données échangés par les endpoints ci-dessus. Les propriétés suivies de `?` acceptent `null`; les noms de propriétés sont ceux du JSON.

### ChampFormulaireDto

| Propriété | Type | Requis | Description |
| --- | --- | --- | --- |
| `nom` | `string` | Non |  |
| `type` | `string` | Non |  |
| `label` | `object (JSON libre)` | Non |  |
| `obligatoire` | `boolean` | Non |  |
| `groupe` | `string?` | Non |  |
| `repetable` | `boolean?` | Non |  |
| `maxOccurrences` | `integer (int32)?` | Non |  |
| `nomDomaine` | `string?` | Non |  |
| `valeursPossibles` | `object?` | Non |  |

### EntrantCreerFormulaireRepriseDifferee

Paramètres de FRW117 - Créer un formulaire pour reprise en différée

| Propriété | Type | Requis | Description |
| --- | --- | --- | --- |
| `jsonData` | `object (JSON libre)` | Non | Contenu du formulaire |
| `motDePasse` | `string` | Oui | Mot de passe de la reprise |
| `dateFin` | `string (date-time)?` | Oui |  |

### EntrantRechercherFormulairesSIS

| Propriété | Type | Requis | Description |
| --- | --- | --- | --- |
| `etatsFormulaireRecherche` | `string[]?` | Non |  |
| `codeTypeFormulaire` | `string?` | Non |  |
| `noConfirmation` | `integer (int32)?` | Non |  |
| `noPublicFormulaire` | `string?` | Non |  |

### ProblemDetails

| Propriété | Type | Requis | Description |
| --- | --- | --- | --- |
| `type` | `string?` | Non |  |
| `title` | `string?` | Non |  |
| `status` | `integer (int32)?` | Non |  |
| `detail` | `string?` | Non |  |
| `instance` | `string?` | Non |  |

### RetourCreerFormulaireRepriseDifferee

| Propriété | Type | Requis | Description |
| --- | --- | --- | --- |
| `noPublicForm` | `string?` | Non |  |
| `noPublicSession` | `string?` | Non |  |
| `noTransactionChiffre` | `string?` | Non |  |

### RetourCreerReprendreFormulaireIndividu

| Propriété | Type | Requis | Description |
| --- | --- | --- | --- |
| `noPublicSession` | `string` | Non |  |
| `noPublicForm` | `string` | Non |  |
| `noTransactionChiffre` | `string` | Non |  |

### RetourRechercherFormulaires

| Propriété | Type | Requis | Description |
| --- | --- | --- | --- |
| `typeFormulaire` | `string?` | Non |  |
| `noPublicForm` | `string?` | Non |  |
| `identifiantUtilisateur` | `string?` | Non |  |
| `titreFrancais` | `string?` | Non |  |
| `titreAnglais` | `string?` | Non |  |
| `dateCreation` | `string (date-time)` | Non |  |
| `dernierEtat` | `string?` | Non |  |
| `dateDernierEtat` | `string (date-time)` | Non |  |
| `dateEpuration` | `string (date-time)` | Non |  |
| `numeroConfirmation` | `integer (int32)?` | Non |  |
| `informationsSupplementaires` | `map<string, string>?` | Non |  |

### StructureFormulaireDto

| Propriété | Type | Requis | Description |
| --- | --- | --- | --- |
| `typeFormulaire` | `string` | Non |  |
| `structurePreRemplissage` | `object` | Non |  |
| `champs` | `ChampFormulaireDto[]` | Non |  |
