# AI Sales Lead Qualification Agent

Agent de qualification de prospects construit avec **n8n**, un modèle local **Ollama (llama3.2:3b)** et **Google Sheets** comme CRM simulé.
Mini-projet S10, Applications professionnelles en Agentic AI, ENSET Mohammedia, Master TNPEIC (2026-2027).

**Binôme XX** : [Nom Prénom 1], [Nom Prénom 2]

## Problème résolu

Une équipe commerciale reçoit des demandes par formulaire. Ce workflow qualifie chaque prospect avec un score explicable, évite les doublons, prépare un e-mail de suivi et exige une **validation humaine** avant tout envoi.

## Fonctionnement

1. Un formulaire n8n collecte : nom, entreprise, e-mail, service, budget (MAD), rôle dans la décision, urgence, délai, description du besoin, consentement.
2. Le LLM local résume le besoin et note son **adéquation** avec l'offre (0 à 25).
3. Un nœud Code calcule le **score sur 100** avec des règles fixes :

| Critère | Points |
|---|---|
| Budget | 25 / 18 / 10 / 3 |
| Rôle dans la décision | 20 / 12 / 6 / 0 |
| Urgence | 15 / 10 / 5 / 0 |
| Délai | 15 / 10 / 5 / 0 |
| Adéquation (LLM) | 0 à 25 |

   Priorité : **chaud** (70 et plus), **tiède** (40 à 69), **froid** (moins de 40).
4. Google Sheets : lecture pour détecter un doublon par e-mail, puis ajout du prospect.
5. Le LLM rédige un e-mail dont le ton dépend de la priorité.
6. Un nœud Wait suspend le workflow jusqu'à **Approuver** ou **Refuser**.
7. Le statut est mis à jour dans la feuille : `message approuvé` ou `message refusé, non envoyé`. L'envoi est **simulé** : aucun e-mail réel n'est envoyé.

Si l'e-mail existe déjà, le workflow s'arrête sur le nœud **Doublon détecté** sans rien écrire.

## Architecture

```
Formulaire → Normaliser champs → Extraction besoin (LLM) → Parser réponse LLM
→ Calcul du score → Chercher doublon CRM → Doublon ?
   ├─ non → Ajouter au CRM → Rédaction message (LLM) → Lien de validation
   │        → Validation humaine → Approuvé ? → CRM : approuvé / CRM : refusé
   └─ oui → Doublon détecté (arrêt)
```

## Prérequis

- Docker
- Ollama avec le modèle `llama3.2` (`ollama pull llama3.2`)
- Un compte Google (de préférence un compte dédié au projet)

## Installation

### 1. Lancer n8n

```bash
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Ouvrez http://localhost:5678.

### 2. Préparer Ollama

```bash
ollama pull llama3.2
ollama run llama3.2   # chauffe le modèle, puis /bye
```

Dans n8n, la credential Ollama utilise l'URL `http://host.docker.internal:11434` (n8n dans Docker).

### 3. Créer le CRM Google Sheets

Créez une feuille `crm_leads` avec, en ligne 1 et **sans espace ni majuscule** :

`nom | entreprise | email | service | budget | score | priorite | statut | date`

### 4. Connecter Google Sheets

Dans Google Cloud Console : créez un projet, activez **Google Sheets API** et **Google Drive API**, configurez l'écran de consentement (ajoutez votre Gmail comme utilisateur test), puis créez un **ID client OAuth (Application Web)** avec l'URI de redirection :

`http://localhost:5678/rest/oauth2-credential/callback`

Dans n8n, créez la credential **Google Sheets OAuth2 API** avec ce Client ID et ce Client Secret.

### 5. Importer le workflow

Dans n8n : **Workflows > Import from file**, choisissez `workflow/AI_Sales_Lead_Qualification_Agent.json`. Reliez ensuite les credentials Ollama et Google Sheets, et sélectionnez votre feuille `crm_leads` dans les trois nœuds Google Sheets.

## Exemple d'utilisation

Cliquez sur **Execute workflow**, puis remplissez le formulaire :

| Champ | Valeur |
|---|---|
| Nom complet | Karim Benali |
| Entreprise | AtlasTech SARL |
| E-mail professionnel | karim.benali@atlastech.test |
| Service demandé | Solution IA / automatisation |
| Budget (MAD) | 60000 |
| Rôle dans la décision | Décideur final |
| Urgence du besoin | Haute |
| Délai souhaité | Moins d'un mois |
| Description du besoin | Nous voulons automatiser le tri de nos demandes clients avec un agent IA connecté à notre CRM et à notre messagerie. |

Résultat attendu : score environ 85, priorité **chaud**, ligne ajoutée dans la feuille. Le workflow attend ensuite votre décision : ouvrez le champ `lien_validation` du nœud **Lien de validation** dans un navigateur et choisissez **Approuver** ou **Refuser**.

## Scénarios testés

| Scénario | Résultat |
|---|---|
| Nominal (Karim, Approuver) | score 85, chaud, statut `message approuvé` |
| Refus (Yassine, Refuser) | score 8, froid, statut `message refusé, non envoyé` |
| Doublon (Karim, même e-mail) | aucune ligne ajoutée, aucun message, aucune validation demandée |

Captures dans le dossier `screenshots/`.

## Limites

- Ollama sur CPU : environ 4 minutes par exécution complète.
- Le LLM 3B renvoie parfois un JSON entouré de balises ; un JSON invalide fait échouer le nœud d'analyse.
- La note d'adéquation peut varier d'une exécution à l'autre (25 points sur 100 au maximum).
- Doublons détectés sur l'e-mail exact uniquement.
- Pas de branche d'erreur dédiée si Ollama est arrêté.
- Envoi d'e-mail simulé, validation par lien manuel, OAuth Google en mode test.

## Améliorations possibles

GPU ou modèle plus rapide, Structured Output Parser avec nouvelle tentative, branches d'erreur et Error Trigger, détection de doublons avancée, vrai CRM et envoi Gmail après approbation, notification du validateur.

## Sécurité

Données **fictives** uniquement. Aucun secret, mot de passe ou clé API dans ce dépôt : les credentials sont à recréer dans votre instance n8n.
