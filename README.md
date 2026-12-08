# VOANH AI — Chatbot LLM Free Tier Mistral Évolué

**VOANH AI** est une plateforme d'intelligence artificielle personnelle avancée, entièrement contenue dans **une seule page HTML**. Elle exploite la puissance des modèles **Mistral AI** via leur **Free Tier** généreux, offrant des capacités de chatbot sophistiquées avec mémoire globale, agents spécialisés auto-générés, et gestion complète des données — le tout en local, sans serveur backend.

---

## 🌟 Pourquoi VOANH AI est un Chatbot LLM Évolué ?

Contrairement aux chatbots basiques, VOANH AI intègre des fonctionnalités avancées directement dans son code source :

### 🔧 Architecture Technique Avancée

1. **Single Page Application (SPA) Autonome**
   - Tout le code tient dans **un seul fichier `index.html`** (≈ 3800 lignes)
   - Aucune dépendance serveur : HTML + CSS + JavaScript vanilla
   - Bootstrap 5.3 pour l'UI, Google Fonts pour la typographie cyberpunk
   - IndexedDB intégré pour le stockage local persistant

2. **Intégration Native Mistral AI**
   - Appel direct à l'API `https://api.mistral.ai/v1/chat/completions`
   - Support de **25+ modèles** : 15 modèles Mistral + **10 modèles IA open source** (Llama 3.3, DeepSeek V3/R1, GPT-OSS 120B, Gemma 3) via Groq, OpenRouter et Cerebras
   - Gestion intelligente des tokens et du contexte (jusqu'à 256K tokens pour Codestral)
   - **Réponses en streaming** (SSE) : le texte s'affiche au fur et à mesure de la génération
   - **Rendu Markdown** des réponses (titres, gras, listes, blocs de code, liens) avec échappement HTML sécurisé
   - **Retry automatique avec backoff exponentiel** sur les erreurs 429 (quota) et 5xx
   - Températures adaptatives par modèle (0.42 à 0.48)

3. **Système de Mémoire Globale Persistante**
   - Base de données IndexedDB (`VOANH_AI_DB`) avec 4 stores : `chats`, `agents`, `global_memory`, `settings`
   - La mémoire n'est pas limitée au contexte de conversation : elle persiste entre les sessions
   - Recherche par mots-clés et tags (scoring pondéré par importance)
   - Chaque message peut être sauvegardé manuellement dans la mémoire globale

4. **Génération Automatique d'Agents par IA**
   - Un agent n'est pas un simple preset : c'est une entité autonome générée par **Mistral Large**
   - Le wizard initial utilise un prompt sophistiqué pour créer **20 agents spécialisés** adaptés à votre profil
   - Chaque agent possède : nom, description, instructions détaillées, tags, style de réponse, température personnalisée
   - Les agents sont stockés localement et peuvent être modifiés, dupliqués, exportés

5. **Sécurité & Confidentialité Totales**
   - La clé API Mistral est stockée dans le **localStorage de votre navigateur uniquement** (aucun cookie, aucune transmission à un tiers)
   - **Aucune donnée ne transite vers des serveurs tiers** — uniquement vers `api.mistral.ai`
   - Toutes les conversations, agents et mémoires restent sur votre navigateur

---

## 🚀 Comment Obtenir Votre Clé API Mistral

### Étape 1 : Créer un Compte Mistral AI

1. Rendez-vous sur **[console.mistral.ai](https://console.mistral.ai)**
2. Cliquez sur **"Sign Up"** ou **"Get Started for Free"**
3. Inscrivez-vous avec votre email ou via GitHub/Google

### Étape 2 : Générer Votre Clé API

1. Une fois connecté, accédez à votre **Tableau de Bord (Dashboard)**
2. Dans le menu latéral, cliquez sur **"API Keys"**
3. Cliquez sur **"Create New Key"**
4. Donnez un nom à votre clé (ex: `VOANH-Personal`)
5. **Copiez immédiatement la clé** — elle ne sera affichée qu'une seule fois !
   - Format : `votre_clé_commence_par_` suivi de caractères alphanumériques

### Étape 3 : Vérifier Vos Quotas Free Tier

Mistral offre un **Free Tier généreux** :
- **Gratuit** : Pas de carte bancaire requise
- **Quotas mensuels** : Suffisants pour un usage personnel intensif
- **Modèles inclus** : Mistral Small, Medium, Large, Codestral, Pixtral, etc.
- **Suivi en temps réel** : Consultez `console.mistral.ai → Dashboard` pour voir vos quotas restants

> 💡 **Astuce** : Le Free Tier Mistral est idéal pour le développement et l'usage personnel. Pour un usage professionnel intensif, passez à un plan payant.

---

## 📦 Installation sur le Site

### Méthode 1 : Hébergement Statique (Recommandé)

1. **Téléchargez** le fichier `index.html`
2. **Hébergez-le** sur n'importe quel serveur statique :
   - **GitHub Pages** : Créez un repo, uploadez `index.html`, activez Pages
   - **Netlify / Vercel** : Glissez-déposez le fichier
   - **Votre propre serveur** : Upload via FTP/SFTP
3. **Ouvrez** l'URL dans votre navigateur

### Méthode 2 : Usage Local (100% Offline sauf API)

1. **Enregistrez** `index.html` sur votre ordinateur
2. **Ouvrez** le fichier directement dans Chrome, Firefox, Edge ou Safari
3. **Configurez** votre clé API au premier lancement

### Configuration Initiale (Wizard Intégré)

Au premier lancement, un **wizard en 3 étapes** vous guide :

1. **Étape 1** : Saisissez votre clé API Mistral
   - La clé est validée (min. 20 caractères)
   - Stockée dans le localStorage du navigateur  (purge automatique de tout cookie hérité d'une version antérieure)
   - Statut "ONLINE" affiché immédiatement

2. **Étape 2** : Personnalisez votre IA
   - Nommez votre assistant (ex: `JARVIS`, `ATHENA`, `CODEX`)
   - Définissez son objectif principal (ex: "Assistant de développement full-stack")

3. **Étape 3** : Génération automatique des agents
   - Mistral Large analyse votre profil
   - **20 agents spécialisés** sont créés automatiquement
   - Preview des agents générés avant validation

---

## 🦙 Modèles IA Open Source — Groq, OpenRouter, Cerebras (Tiers Gratuits)

En plus de Mistral, VOANH AI intègre **10 modèles open source (open-weights)** accessibles via trois fournisseurs à **tier gratuit**. Leurs API sont compatibles OpenAI : le streaming, le Markdown et le retry automatique fonctionnent identiquement.

### Fournisseurs & Clés API

| Fournisseur | Modèles Open Source | Clé à obtenir (gratuit) | Endpoint |
|---|---|---|---|
| **Groq** | Llama 3.3 70B, Llama 3.1 8B, GPT-OSS 120B, DeepSeek R1 Distill 70B | [console.groq.com/keys](https://console.groq.com/keys) — bouton *Create API Key* | `api.groq.com` |
| **OpenRouter** | DeepSeek V3 :free, DeepSeek R1 :free, Llama 3.3 70B :free, Gemma 3 27B :free | [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) — *Create Key* | `openrouter.ai` |
| **Cerebras** | Llama 3.3 70B, Llama 3.1 8B (latence minimale) | [cloud.cerebras.ai](https://cloud.cerebras.ai) — *API Keys* | `api.cerebras.ai` |

### Configuration (30 secondes)

1. Ouvrez **⬛ CLÉ API** dans le header
2. Descendez jusqu'à la section **MODÈLES OPEN SOURCE — TIERS GRATUITS**
3. Collez la clé du fournisseur souhaité → **💾** (stockée en localStorage, comme la clé Mistral)
4. Sélectionnez le modèle open source dans le menu de modèles du header

> 💡 La clé Mistral reste la clé principale (wizard + agents auto-générés). Les clés Groq/OpenRouter/Cerebras sont **optionnelles** : chaque modèle n'utilise que la clé de son propre fournisseur, jamais transmise ailleurs.

## 🔑 Gestion des Clés API — Centre de Clés Intégré

La modale « ⬛ ACTIVATION API » est un véritable centre de gestion des clés :

### Validation en temps réel du format

Dès la saisie, chaque clé est validée selon le format officiel de son fournisseur :

| Fournisseur | Format attendu | Exemple |
|---|---|---|
| Mistral AI | 32 caractères alphanumériques, sans préfixe | `4bC9xW2y…` (32) |
| Groq | Commence par `gsk_` | `gsk_abc123…` |
| OpenRouter | Commence par `sk-or-v1-` | `sk-or-v1-0fa7…` |
| Cerebras | Commence par `csk-` | `csk-9m2x…` |

Messages pédagogiques en direct : préfixe incorrect, clé tronquée, espace accidentel, caractères inhabituels — avec la marche à suivre pour corriger.

### Badges d'état et masquage

- **Badge par fournisseur** : `NON CONFIGURÉE` ou `CONFIGURÉE ····1234` (seuls les 4 derniers caractères sont affichés)
- **Bouton œil** 👁 : afficher/masquer la clé pendant la saisie (champ `type=password` par défaut)
- **Suppression** avec confirmation, badge remis à zéro

### Stockage 100% local

Chaque clé est stockée séparément dans le `localStorage` du navigateur (`voanh_mistral_api_key`, `voanh_groq_api_key`, `voanh_openrouter_api_key`, `voanh_cerebras_api_key`), sans cookie, et n'est jamais transmise ailleurs qu'au fournisseur correspondant.

### Guide intégré

La modale contient la procédure d'obtention de chaque clé (30 secondes par fournisseur), les liens directs vers les consoles, et les quotas du free tier Mistral.

### Test de clé en un clic

Chaque carte dispose d'un bouton **🔎 TESTER** qui interroge l'endpoint `/v1/models` du fournisseur avec votre clé et affiche le résultat immédiatement : ✔ clé acceptée (nombre de modèles disponibles), ✖ clé refusée (HTTP 401/403), ⏳ quota atteint (429), ou fournisseur injoignable.

---

## 🛡️ Fiabilité & Partages

### Requêtes robustes

- **Délai d'attente de 60 s** par requête : si un fournisseur ne répond pas, l'attente est interrompue automatiquement avec un message clair (« Délai dépassé — {Fournisseur} ne répond pas ») au lieu de tourner indéfiniment
- **Retry exponentiel** conservé sur les erreurs 429/5xx et les coupures réseau (1 s → 2 s → 4 s)
- **Anti-spam d'envoi** : un délai doux de ~1,2 s entre deux envois, avec un message pédagogique — votre saisie est conservée

### File d'attente hors-ligne

Si vous envoyez un message sans connexion, il est mis en file d'attente locale (`voanh_pending_queue`, jusqu'à 20 messages) et envoyé automatiquement au retour du réseau. Un indicateur d'état hors-ligne est affiché en permanence.

### Partage Discord / Slack

Chaque réponse de l'assistant dispose d'un bouton **⤴ PARTAGER** : renseignez une fois l'URL d'un webhook Discord ou Slack dans la modale ⬛ CLÉ API (validée et stockée localement), puis partagez la réponse en un clic (tronquée à 1 900 caractères pour respecter les limites des deux plateformes).

### Accessibilité & performance

- **Focus trap clavier** dans toutes les modales (Tab cyclique, focus restauré à la fermeture)
- **Contrastes AA** : le vermillon texte passe à 5,36:1 sur papier (token `--cyan-text`)
- **Performance** : `preconnect` vers les CDN de polices, `content-visibility: auto` sur les messages longs

La checklist complète de pré-lancement (responsive 320→1440 px, Core Web Vitals, WCAG AA, états d'erreur) est documentée dans [docs/QUALITY.md](docs/QUALITY.md).

---

## 🏠 Avantages du Local (100% Navigateur)

### 🔒 Confidentialité Maximale
- **Aucun serveur backend** : Vos données ne quittent jamais votre navigateur
- **Clé API sécurisée** : Stockée localement, jamais transmise à des tiers
- **Conformité RGPD** : Pas de collecte de données, pas de tracking

### ⚡ Performance & Réactivité
- **Chargement instantané** : Pas de requêtes serveur hormis l'API Mistral
- **Interface fluide** : CSS optimisé, animations hardware-accelerated
- **Mode offline partiel** : L'interface fonctionne sans connexion (seules les requêtes IA nécessitent internet)

### 💾 Persistance des Données
- **IndexedDB** : Base de données locale robuste (jusqu'à plusieurs Go selon le navigateur)
- **Sauvegarde automatique** : Chaque message, agent et mémoire est persisté immédiatement
- **Export/Import** : Sauvegardez toutes vos données dans un fichier JSON

### 🛠️ Flexibilité Totale
- **Personnalisation illimitée** : Modifiez le CSS, les prompts, les modèles
- **Pas de dépendances** : Aucun npm, pip, ou build system requis
- **Portable** : Copiez-collez le fichier sur une clé USB, utilisez-le partout

---

## 🆓 Avantages du Moteur Free Tier Mistral

### 🎯 Gratuité Réelle
- **Aucune carte bancaire** requise pour commencer
- **Quotas mensuels renouvelés** gratuitement
- **Idéal pour** : Développement, tests, usage personnel, prototypes

### 🧠 Modèles Haute Performance
| Modèle | Force Principale | Contexte | Usage Recommandé |
|--------|------------------|----------|------------------|
| **Mistral Large** (`mistral-large-latest`) | Raisonnement complexe | 128K tokens | Analyses profondes, code avancé |
| **Mistral Medium** (`mistral-medium-latest`) | Ratio qualité/vitesse | 128K tokens | Usage quotidien polyvalent |
| **Codestral** (`codestral-latest`) | Génération de code | 256K tokens | Développement, debugging |
| **Devstral** (`devstral-*-2507`) | Développement full-stack | 128K tokens | Développement, debugging |
| **Pixtral** (`pixtral-*-latest`) | Vision par ordinateur | 128K tokens | Analyse d'images, OCR |
| **Voxtral** (`voxtral-*-2507`) | Traitement audio | 128K tokens | Transcription, analyse sonore |
| **Mistral Small** (`mistral-small-latest`) | Rapidité extrême | 128K tokens | Réponses instantanées |

### 📈 Évolutivité
- **Upgrade seamless** : Passez à un plan payant sans changer de code
- **Multi-modèles** : Switch instantané entre 20+ modèles selon la tâche
- **Contexte étendu** : Jusqu'à 256K tokens (Codestral) pour analyser des documents longs

### 🌍 Écosystème Open
- **Documentation complète** : [docs.mistral.ai](https://docs.mistral.ai)
- **SDK officiels** : Python, Node.js, TypeScript
- **Communauté active** : Discord, GitHub, forums dédiés

---

## 🧠 La Mémoire Globale : Votre Cerveau Numérique Persistant

### Concept

La **Mémoire Globale** est un système révolutionnaire qui dépasse le contexte limité des conversations. Contrairement à la mémoire temporaire d'un chat classique (qui disparaît après chaque session), la mémoire globale de VOANH AI :

- **Persiste indéfiniment** dans IndexedDB
- **Est partagée** entre toutes vos conversations
- **Peut être consultée** à tout moment via le panneau latéral
- **Enrichit les réponses** de l'IA en injectant du contexte pertinent

### Fonctionnement Technique

```javascript
const memory = {
  add: async (content, tags = []) => {
    // Crée une entrée avec id unique, timestamp, importance
    // Stocke dans IndexedDB (store: 'global_memory')
    // Met à jour l'état local et réaffiche la liste
  },
  getAll: async () => {
    // Charge toutes les mémoires depuis IndexedDB
  },
  getRelevant: (query, limit = 5) => {
    // Algorithme de scoring :
    // - +2 points si le contenu contient le mot-clé
    // - +1 point si un tag correspond
    // - +1 point par niveau d'importance
    // Retourne les top N mémoires formatées
  }
};
```

### Utilisation Pratique

#### Ajouter une Mémoire Manuellement
1. Cliquez sur le bouton **⬡ MÉMOIRE** en bas à droite
2. Saisissez un fait important dans le champ input
3. Appuyez sur **+** ou Entrée
4. Exemple : `"L'utilisateur préfère Python pour le backend et React pour le frontend"`

#### Sauvegarder une Réponse de l'IA
1. Après une réponse pertinente, cliquez sur **⬡ MÉMO** sous le message
2. Le contenu (tronqué à 200 caractères) est ajouté automatiquement
3. Toast de confirmation : "Ajouté à la mémoire globale"

#### Consulter la Mémoire
- Panneau latéral droit : liste des **12 dernières mémoires**
- Chaque entrée affiche : contenu + bouton **✕** pour suppression
- Code couleur : violet pour les tags, cyan pour les actions

### Exemple Concret

**Scénario** : Vous développez une application web

1. **Session 1** (Lundi) :
   - Vous dites : "Je crée une app de e-commerce avec Next.js"
   - Vous sauvegardez en mémoire : `"Projet: e-commerce Next.js + Stripe"`

2. **Session 2** (Mercredi) :
   - Vous demandez : "Comment intégrer le paiement ?"
   - L'IA récupère automatiquement la mémoire : `[MEM:projet] Projet: e-commerce Next.js + Stripe`
   - Réponse contextualisée : "Pour votre projet e-commerce Next.js, voici comment intégrer Stripe..."

3. **Session 3** (Vendredi) :
   - Panneau mémoire ouvert : vous voyez tous les faits importants
   - Vous supprimez une mémoire obsolète avec **✕**
   - Vous ajoutez : `"Le client veut un design dark mode cyberpunk"`

---

## 🤖 Création Automatique d'Agents

### Philosophie

Un **Agent** dans VOANH AI n'est pas un simple preset de prompt. C'est une **entité autonome** avec :
- Une **personnalité** définie
- Un **domaine d'expertise** spécialisé
- Des **règles comportementales** strictes
- Un **style de réponse** personnalisé
- Une **température** adaptée à sa tâche

### Processus de Génération Automatique

Lors du premier lancement (ou via le bouton **"✦ GÉNÉRER + D'AGENTS"**), le système :

1. **Analyse votre profil** via le nom et l'objectif saisis
2. **Appelle Mistral Large** avec un prompt sophistiqué :

```javascript
async function generateAgentsWithMistral(apiKey, aiName, aiGoal) {
  const prompt = `Tu es un expert en IA et en architecture de systèmes multi-agents.

L'utilisateur veut créer une IA personnelle nommée "${aiName}" avec l'objectif suivant :
"${aiGoal}"

Génère EXACTEMENT 20 agents spécialisés parfaitement adaptés à ce contexte.
Chaque agent doit avoir une spécialité unique et complémentaire des autres.

Réponds UNIQUEMENT avec un JSON valide...`;

  const res = await fetch("https://api.mistral.ai/v1/chat/completions", {
    method: "POST",
    headers: { "Authorization": `Bearer ${apiKey}`, "Content-Type": "application/json" },
    body: JSON.stringify({
      model: "mistral-large-2512",
      messages: [{ role: "user", content: prompt }],
      temperature: 0.8,
      max_tokens: 8000
    })
  });
  
  // Parse la réponse JSON et retourne les 20 agents
}
```

3. **Parse la réponse JSON** de Mistral
4. **Stocke chaque agent** dans IndexedDB avec un UUID unique
5. **Affiche une preview** des 20 agents générés

### Exemple de Génération

**Profil Utilisateur** :
- Nom : `DEVBOX`
- Objectif : "Assistant de développement full-stack spécialisé en React, Node.js et DevOps"

**Agents Générés (extrait)** :

| Agent | Spécialité | Description |
|-------|------------|-------------|
| **ReactArchitect** | Frontend React | Expert en architecture React, hooks avancés, optimisation des performances |
| **NodeGuardian** | Backend Node.js | Maître des APIs REST/GraphQL, gestion de bases de données, sécurité |
| **DevOpsCommander** | CI/CD & Cloud | Spécialiste Docker, Kubernetes, GitHub Actions, déploiements AWS/Azure |
| **CodeAuditor** | Review & Qualité | Analyse statique, détection de bugs, suggestions de refactoring |
| **DBWizard** | Bases de données | SQL/NoSQL, optimisation de requêtes, modélisation de schémas |
| **SecuritySentinel** | Cybersécurité | Audit de vulnérabilités, bonnes pratiques OWASP, chiffrement |
| **UXOptimizer** | Expérience utilisateur | Accessibilité, performance perçue, design systems |
| **TestMaster** | Tests & QA | Unit tests, E2E, TDD, coverage analysis |
| ... | ... | ... (12 autres agents) |

Chaque agent inclut :
- **Instructions détaillées** (200-400 mots)
- **Tags** pour catégorisation
- **Style de réponse** (concis, détaillé, formel, créatif, pédagogique)
- **Température** adaptée (0.4 pour le code, 0.8 pour la créativité)

---

## 🎯 Utilisation des Agents

### Activer un Agent

1. Cliquez sur le bouton **⚙ AGENT** dans le header
2. Dans la modale, vous voyez :
   - **Liste des agents existants** (avec nom, description, actions)
   - **Boutons** : Importer, Générer + d'agents
   - **Formulaire** de création manuelle
3. Cliquez sur un agent dans la liste pour l'**activer immédiatement**
4. Ou sélectionnez-le via le dropdown **◈ NOM_AGENT** dans le header

### Effet d'un Agent Activé

Une fois activé, l'agent modifie le **prompt système** de toutes vos réponses :

```javascript
function buildSystemPrompt() {
  let prompt = "Tu es un assistant IA utile, précis et respectueux.";
  
  if (state.agent) {
    prompt += `\n\n[AGENT ACTIF: ${state.agent.name}]\n`;
    prompt += `Description: ${state.agent.desc}\n`;
    prompt += `Instructions spéciales:\n${state.agent.instructions}\n`;
    if (state.agent.primer) prompt += `\nNote personnelle: ${state.agent.primer}\n`;
    if (state.agent.forbidden) prompt += `\nInterdictions: ${state.agent.forbidden}\n`;
  }
  
  // Injection de la mémoire globale pertinente
  const lastUserMsg = state.messages.filter(m=>m.role==='user').pop()?.content || "";
  const relevantMemories = memory.getRelevant(lastUserMsg, 5);
  if (relevantMemories.length) {
    prompt += "\n\n[MÉMOIRE GLOBALE PERTINENTE]\n" + relevantMemories.join('\n');
  }
  
  return prompt;
}
```

### Changer d'Agent en Cours de Conversation

- **Sans perdre l'historique** : Switch instantané via le dropdown
- **Adaptation contextuelle** : Le nouvel agent reprend le fil avec sa personnalité
- **Exemple** :
  - Vous discutez avec **ReactArchitect** d'un composant
  - Vous switch sur **DevOpsCommander** pour déployer l'app
  - Vous switch sur **CodeAuditor** pour reviewer le code

### Créer un Agent Manuellement

Dans la modale Agent, remplissez :

1. **Nom** : Court et évocateur (ex: `BioInfoGPT`)
2. **Description** : Spécialité en 1 phrase
3. **Instructions** : Comportement détaillé (ex: "Réponds toujours en français, cite tes sources...")
4. **Tags** : Mots-clés pour recherche (ex: `biologie, génomique, médecine`)
5. **Modèle préféré** : Quel modèle utiliser par défaut avec cet agent
6. **Primer** : Phrase d'introduction type
7. **Avancé** :
   - Température (0 = déterministe, 2 = très créatif)
   - Style de réponse
   - Interdictions (ex: "Ne jamais donner de conseils médicaux directs")

### Actions sur les Agents

| Action | Description |
|--------|-------------|
| **✎ Modifier** | Éditez nom, description, instructions, settings |
| **⎘ Dupliquer** | Créez une copie pour itérer rapidement |
| **⬇ Exporter** | Téléchargez l'agent en fichier JSON |
| **✕ Supprimer** | Effacez définitivement l'agent |
| **⬆ Importer** | Chargez un agent depuis un fichier JSON |

---

## 📊 Utilisation des Data (Conversations, Mémoires, Agents)

### Architecture de Stockage

VOANH AI utilise **IndexedDB** avec 4 stores :

```javascript
const DB_NAME = "VOANH_AI_DB";
const DB_VERSION = 3;

// Stores :
// 1. 'chats' : { id, model, agentId, messages[], title, updated, fav }
// 2. 'agents' : { id, name, desc, instructions, tags, style, temperature, primer, forbidden, created }
// 3. 'global_memory' : { id, content, tags[], created, importance }
// 4. 'settings' : { id, value } (ex: aiConfig, currentChatId)
```

### Navigation dans les Archives

1. Cliquez sur le bouton **📦 ARCHIVES** en bas à gauche
2. Panneau latéral avec :
   - **Barre de recherche** : Filtrer par titre ou contenu
   - **Liste des conversations** : Triées par date, favorites en premier
   - **Indicateurs** : 📌 favorite, ◈ agent actif, 📱 responsive
3. Cliquez sur une conversation pour la **charger**
4. Boutons d'action :
   - **📌** : Basculer en favori
   - **✕** : Supprimer la conversation

### Exemple de Suppression

#### Supprimer une Conversation
```javascript
window.deleteArchiveChat = async id => {
  if (!confirm("Supprimer cette conversation ?")) return;
  await db.delete('chats', id);
  if (state.chatId === id) await newChat();
  await renderArchives();
  toast("Conversation supprimée", "success");
};
```

**Action** :
1. Ouvrez les Archives
2. Survolez une conversation
3. Cliquez sur **✕**
4. Confirmation : "Supprimer cette conversation ?"
5. Toast : "Conversation supprimée"

#### Supprimer un Agent
```javascript
window.deleteAgent = async id => {
  if (!confirm("Supprimer cet agent ?")) return;
  await db.delete('agents', id);
  if (state.agent?.id === id) state.agent = null;
  await loadAgents();
  toast("Agent supprimé", "success");
};
```

#### Supprimer une Mémoire
```javascript
window.memoryDelete = async id => {
  await db.delete('global_memory', id);
  state.globalMemories = state.globalMemories.filter(m => m.id !== id);
  renderMemoryList();
};
```

**Action** :
1. Ouvrez le panneau Mémoire (⬡ en bas à droite)
2. Cliquez sur **✕** à côté d'une entrée
3. La mémoire est instantanément retirée

---

## 💾 Export et Import des Données

### Export Complet (Backup)

**Fonction** : Sauvegardez **toutes** vos données dans un fichier JSON

```javascript
async function exportData() {
  const chats = await db.getAll('chats') || [];
  const agents = await db.getAll('agents') || [];
  const mems = await db.getAll('global_memory') || [];
  const settings = await db.getAll('settings') || [];
  
  const payload = {
    version: "2.0",
    exported: new Date().toISOString(),
    source: "VOANH",
    data: { chats, agents, global_memory: mems, settings }
  };
  
  const blob = new Blob([JSON.stringify(payload, null, 2)], { type:"application/json" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = `voanh-backup-${new Date().toISOString().slice(0,10)}.voanh.json`;
  a.click();
  URL.revokeObjectURL(url);
  
  toast("Données exportées avec succès !", "success");
}
```

**Utilisation** :
1. Ouvrez les **Archives** (📦 en bas à gauche)
2. Cliquez sur **⬇ EXPORTER** dans l'en-tête
3. Téléchargement automatique : `voanh-backup-2025-01-15.voanh.json`
4. Stockez ce fichier en sécurité (cloud, disque dur, clé USB)

**Contenu du fichier** :
```json
{
  "version": "2.0",
  "exported": "2025-01-15T10:30:00.000Z",
  "source": "VOANH",
  "data": {
    "chats": [...],      // Toutes vos conversations
    "agents": [...],     // Tous vos agents personnalisés
    "global_memory": [...], // Toute votre mémoire globale
    "settings": [...]    // Configurations (nom IA, objectifs, etc.)
  }
}
```

### Import Complet (Restore)

**Fonction** : Restaurez un backup précédemment exporté

```javascript
async function importData(file) {
  const text = await file.text();
  const payload = JSON.parse(text);
  const data = payload.data || payload;
  
  let count = 0;
  if (data.chats?.length) {
    for (const c of data.chats) { await db.put('chats', c); count++; }
  }
  if (data.agents?.length) {
    for (const a of data.agents) { await db.put('agents', a); count++; }
  }
  if (data.global_memory?.length) {
    for (const m of data.global_memory) { await db.put('global_memory', m); count++; }
  }
  
  await memory.getAll();
  await loadAgents();
  await renderArchives();
  
  toast(`${count} éléments importés avec succès !`, "success");
}
```

**Utilisation** :
1. Ouvrez les **Archives**
2. Cliquez sur **⬆ IMPORTER** dans l'en-tête
3. Sélectionnez un fichier `.voanh.json` ou `.json`
4. Validation automatique et import
5. Toast : "XX éléments importés avec succès !"
6. **Rafraîchissement** : Conversations, agents et mémoires réapparaissent instantanément

### Export/Import d'un Agent Individuel

**Exporter un agent** :
```javascript
window.exportAgent = async (id) => {
  const ag = await db.get('agents', id);
  const blob = new Blob([JSON.stringify(ag, null, 2)], { type: 'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `agent-${ag.name.replace(/\s+/g,'-')}.json`;
  a.click();
  URL.revokeObjectURL(url);
  toast(`Agent "${ag.name}" exporté`, "success");
};
```

**Importer un agent** :
```javascript
inp.onchange = async (e) => {
  const file = e.target.files[0];
  const text = await file.text();
  const ag = JSON.parse(text);
  if (!ag.name || !ag.desc) throw new Error("Fichier agent invalide");
  ag.id = uuid(); 
  ag.created = now();
  await db.put('agents', ag);
  await loadAgents();
  toast(`Agent "${ag.name}" importé`, "success");
};
```

**Utilisation** :
1. Ouvrez la modale **⚙ AGENT**
2. Cliquez sur **⬆ IMPORTER UN AGENT**
3. Sélectionnez un fichier `agent-NomDeLAgent.json`
4. L'agent apparaît dans la liste, prêt à être activé

### Exemple Complet de Workflow Backup/Restore

**Scénario** : Vous changez d'ordinateur

1. **Sur l'ancien PC** :
   - Ouvrez VOANH AI
   - Archives → ⬇ EXPORTER
   - Récupérez `voanh-backup-2025-01-15.voanh.json`
   - Transférez-le (email, cloud, clé USB)

2. **Sur le nouveau PC** :
   - Ouvrez VOANH AI (nouvelle installation)
   - Configurez votre clé API Mistral
   - Archives → ⬆ IMPORTER
   - Sélectionnez le fichier backup
   - **Magic** : Toutes vos conversations, agents et mémoires réapparaissent !

---

## 🎨 Design & Expérience Utilisateur

### Thème « Atelier Éditorial »

- **Palette de couleurs** : Papier chaud (#f3edde), Encre (#1c1811), Vermillon (#d1401f), Bleu Klein (#1f3fae)
- **Polices** : Fraunces (titres, lettrines), Newsreader (corps de texte), IBM Plex Mono (labels, code)
- **Effets** : Papier millimétré 28 px, grain SVG (feTurbulence), boutons « tampon d'encre » (ombre dure 3 px), modales à double filet imprimé
- **Chat manuscrit** : messages utilisateur en note de marge vermillon italique, réponses de l'assistant en corps imprimé avec lettrine Fraunces
- **Thèmes** : ÉDITION (défaut, papier chaud), NOCTURNE (encre chaude sombre), JOURNAL (papier froid, bleu Klein)
- **Animations** : apparitions échelonnées (bannière « une », messages), masthead en glissement, respect de `prefers-reduced-motion`

### Responsive Design

- **Desktop** : Header fixe, chat scrollable (colonne centrée 880 px), panneaux latéraux (mémoire/archives)
- **Mobile** : Menus collapsibles, tailles fluides (`clamp()`), zones de sécurité Android (`env(safe-area-inset-*)`), hauteur dynamique (`100dvh`/`svh`)
- **Zoom pinch réactivé** sur mobile (viewport sans `maximum-scale`, `viewport-fit=cover`)

### Accessibilité (couche avancée intégrée)

- **ARIA** : zone de chat annoncée (`role="log"`, `aria-live="polite"`), labels sur la saisie et le bouton d'envoi, `enterkeyhint="send"`
- **Navigation clavier** : anneau `:focus-visible` visible, `Escape` ferme modales et menu mobile, raccourci `Ctrl/Cmd+K` pour focus la saisie
- **Hors ligne** : bandeau d'information automatique (`role="status"`) en cas de perte de connexion
- **Liens externes** : `rel="noopener noreferrer"` appliqué par défaut
- **Mouvement réduit** : `prefers-reduced-motion` respecté (animations désactivées)
- **Boutons tactiles** : hauteur minimale 42 px, `touch-action: manipulation`

---

## 🛠️ Personnalisation Avancée

### Modifier les Modèles

Dans le code, éditez le tableau `MODELS` :

```javascript
const MODELS = [
  { id:"mistral-large-latest", name:"🔥 Mistral Large", badge:"🔥 Puissant", ... },
  // Ajoutez/supprimez/modifiez des modèles
];
```

### Changer le Thème

Modifiez les variables CSS dans `:root` :

```css
:root {
  --cyan: #00e5ff;        /* Couleur principale */
  --neon: #00ff9d;        /* Accents */
  --plasma: #ff6b35;      /* Highlights */
  --font-display: 'Orbitron', monospace;
  /* ... */
}
```

### Ajuster les Prompts Système

Éditez la fonction `buildSystemPrompt()` pour modifier le comportement par défaut de l'IA.

---

## 📝 Licence & Crédits

- **Développé par** : VOANH AI Team
- **Moteur IA** : Mistral AI (https://mistral.ai)
- **UI Framework** : Bootstrap 5.3
- **Fonts** : Google Fonts (Orbitron, Share Tech Mono, Exo 2)
- **Licence** : Usage personnel et commercial autorisé

---

## 🆘 Support & Documentation

- **Docs Mistral** : [docs.mistral.ai](https://docs.mistral.ai)
- **Console Mistral** : [console.mistral.ai](https://console.mistral.ai)
- **Issues & Features** : Ouvrez une issue sur le repository GitHub

---

## 🎯 Roadmap

- [ ] Support multimodal avancé (images, audio)
- [ ] Plugins/extensions système
- [ ] Synchronisation cloud optionnelle (chiffrée)
- [ ] Mode collaboration multi-utilisateurs
- [ ] Analytics locaux (stats d'usage, productivité)

---

**VOANH AI** — *Votre Intelligence Artificielle Personnelle, Évoluée, Locale et Gratuite.*

🚀 **Commencez maintenant** : Ouvrez `index.html`, configurez votre clé API Mistral, et laissez l'IA travailler pour vous !
