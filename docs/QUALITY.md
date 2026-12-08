# 🧪 VOANH AI — Checklist Qualité Pré-Lancement

Checklist de validation issue du plan d'amélioration UI/UX (§8). À cocher avant chaque publication d'une nouvelle version.

---

## 1. Responsive — points de rupture

| Breakpoint | Cible | Vérifications |
|---|---|---|
| **320 px** | iPhone SE / petits Android | Aucun débordement horizontal ; saisie et bouton d'envoi visibles ; modales scrollables |
| **768 px** | Tablette | Menu mobile fonctionnel ; grilles de cartes clés sur 1–2 colonnes |
| **1024 px** | Petite desktop / iPad paysage | Panneau latéral visible ; 3 colonnes de cartes clés |
| **1440 px+** | Desktop | Contenu centré, largeur max lisible (mesure de ligne ≤ 75 caractères) |

- [ ] `viewport-fit=cover` actif + `env(safe-area-inset-*)` respectés (encoche iPhone)
- [ ] Hauteurs dynamiques `100dvh`/`100svh` (pas de barre coupée sur mobile)
- [ ] Pinch-zoom possible (aucun `user-scalable=no`)
- [ ] Clavier virtuel : la saisie reste visible à l'ouverture (visualViewport / dvh)

## 2. Performance — Core Web Vitals

- [ ] **LCP < 2,5 s** : polices en `preconnect` + `display=swap` ; pas de police bloquante
- [ ] **CLS < 0,1** : `content-visibility: auto` + `contain-intrinsic-size` sur les messages ; dimensions réservées pour les images
- [ ] **INP < 200 ms** : pas de tâche principale > 50 ms pendant la frappe (throttle 1,2 s côté envoi, rendu streaming incrémental)
- [ ] CDN Bootstrap avec SRI ; aucun script tiers non indispensable
- [ ] Test sur réseau bridé « Slow 4G » : première réponse affichée en streaming < 3 s après les en-têtes

## 3. Accessibilité — WCAG 2.1 AA

### Contrastes (mesurés)
- [ ] Texte principal sur papier : `--ink` (#1c1811) sur `--void` (#f3edde) ≥ 12:1
- [ ] Texte accentué : `--cyan-text` (#b03415) sur papier = **5,36:1 (AA)** — ne jamais utiliser le vermillon brut #d1401f pour du texte
- [ ] Thème NOCTURNE : `#e8683f` sur fond sombre ≥ 4,5:1 ; thème JOURNAL : `#1f3fae` ≥ 4,5:1
- [ ] États désactivés identifiables autrement que par la couleur seule

### Clavier
- [ ] Tab / Shift+Tab cyclent dans les modales (focus trap) et n'en sortent jamais
- [ ] À l'ouverture d'une modale : focus sur le premier élément focusable
- [ ] À la fermeture : focus restauré sur l'élément déclencheur
- [ ] `Escape` ferme toute modale active et le menu mobile
- [ ] `Ctrl/Cmd+K` place le focus dans la saisie de message
- [ ] `Enter` envoie, `Maj+Enter` insère un saut de ligne (`enterkeyhint="send"`)

### ARIA & sémantique
- [ ] Conteneur de chat : `role="log"` + `aria-live="polite"` (annonces des nouvelles réponses)
- [ ] Tous les champs de formulaire ont un label ou `aria-label`
- [ ] Indicateur hors-ligne annoncé (rôle `status`)
- [ ] `prefers-reduced-motion` : animations et transitions désactivées
- [ ] Liens externes : `target="_blank"` + `rel="noopener noreferrer"` forcés

## 4. États d'erreur — messages pédagogiques

Chaque erreur doit répondre à : *que s'est-il passé ? que dois-je faire ?*

| Situation | Message attendu |
|---|---|
| Clé absente | « Configurez votre clé API {Fournisseur} d'abord (gratuit : {docs}) » + ouverture modale clés |
| Clé refusée (401/403) | « Clé refusée par {Fournisseur} (HTTP 401) — vérifiez qu'elle est complète et active sur {docs} » |
| Quota (429) | Backoff exponentiel automatique (1 s → 2 s → 4 s), puis message de quota |
| Délai dépassé | « Délai dépassé (60 s) — {Fournisseur} ne répond pas. Vérifiez votre connexion puis réessayez. » |
| Hors ligne | Message mis en file d'attente (`voanh_pending_queue`, max 20) + envoi automatique au retour (`online`) |
| Spam d'envoi | « Un instant — attendez ~1 seconde entre deux envois » (throttle 1 200 ms, saisie conservée) |
| Format de clé invalide | Feedback immédiat dans la carte : préfixe attendu, longueur, espaces détectés |
| Test de clé | Bouton « 🔎 TESTER » → ✔ acceptée (N modèles) / ✖ refusée / ⏳ quota / injoignable |
| Partage webhook | URL invalide → refus avec explication ; échec HTTP → « vérifiez l'URL du webhook » |

- [ ] Aucune erreur brute (stack, JSON brut) exposée à l'utilisateur
- [ ] Toasts auto-dismissibles et non bloquants

## 5. Sécurité

- [ ] Clés en `localStorage` par fournisseur (`voanh_{p}_api_key`), jamais en cookie, jamais envoyées ailleurs qu'à l'API du fournisseur
- [ ] CSP : `connect-src` limité aux 4 fournisseurs + discord.com + hooks.slack.com (partage)
- [ ] Markdown échappé (pas d'injection HTML/JS via les réponses du modèle)
- [ ] UUID régénérés à l'import de données (pas d'IDs forgés)
- [ ] Webhook de partage : validé à la saisie ET revalidé à l'usage ; URL non autorisée purgée du stockage
- [ ] Partage tronqué à 1 900 caractères (limites Discord/Slack)

## 6. Recette finale (harnais jsdom)

```bash
cd /tmp/voanh-test
node smoke.js && node providers.js && node guard.js && node retest.js \
  && node retry.js && node advanced.js && node keysux.js && node plan.js
```

- [ ] Tous les harnais PASS (3 artefacts de harnais connus et documentés : smoke wizard + import UUID, providers modale auto — couverts par retest.js et guard.js)
- [ ] `node --check` OK sur les 2 blocs `<script>` extraits
- [ ] Test manuel navigateur réel (Chrome + Firefox + Safari iOS) sur les 4 breakpoints
