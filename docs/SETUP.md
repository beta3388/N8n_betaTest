# Guide de Configuration - Automatisation Email n8n

## Vue d'ensemble du workflow

```
Email entrant (IMAP)
    → Filtre anti-boucle
        → Extraction des données
            → Classification IA (Claude)
                → Routage par catégorie
                    ├── Spam        → Log uniquement
                    ├── Support     → Réponse support (24h)
                    ├── Commercial  → Réponse commerciale (48h)
                    ├── Réclamation → Réponse prioritaire (4h)
                    └── Autre       → Réponse générique (2j)
                        → Envoi SMTP
                            → Journal Google Sheets
```

## Credentials à configurer dans n8n

### 1. Compte Email IMAP (lecture des emails entrants)
- **Type**: IMAP
- **Champs requis**:
  - Host: `imap.gmail.com` (ou votre fournisseur)
  - Port: `993`
  - User: votre adresse email
  - Password: mot de passe d'application (Gmail: Compte > Sécurité > Mots de passe des applications)
  - SSL: activé

### 2. Anthropic API Key (classification et génération IA)
- **Type**: HTTP Header Auth
- **Nom du header**: `x-api-key`
- **Valeur**: votre clé API Anthropic (https://console.anthropic.com)

### 3. Compte Email SMTP (envoi des réponses)
- **Type**: SMTP
- **Champs requis**:
  - Host: `smtp.gmail.com` (ou votre fournisseur)
  - Port: `587`
  - User: votre adresse email d'envoi
  - Password: mot de passe d'application
  - SSL/TLS: STARTTLS

### 4. Google Sheets OAuth (journal des traitements) — Optionnel
- **Type**: Google Sheets OAuth2
- Nécessite une application Google Cloud avec l'API Sheets activée
- Créer une feuille avec l'onglet "Journal" et les colonnes:
  `date | expediteur | sujet | categorie | statut | resume | priorite`

## Variables d'environnement n8n

Dans les paramètres n8n > Variables, définir:

| Variable | Description | Exemple |
|----------|-------------|---------|
| `SENDER_EMAIL` | Email d'envoi des réponses | `support@votre-domaine.com` |
| `GOOGLE_SHEET_ID` | ID de la feuille Google Sheets | `1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms` |

## Import du workflow

1. Dans n8n, aller dans **Workflows** > **Import from file**
2. Sélectionner `workflows/email-auto-reply.json`
3. Configurer les credentials pour chaque nœud (icône de clé)
4. Définir les variables d'environnement
5. Activer le workflow avec le bouton **Active**

## Catégories détectées automatiquement

| Catégorie | Délai de réponse | Exemple |
|-----------|-----------------|---------|
| `support` | 24 heures | Problèmes techniques, aide |
| `commercial` | 48 heures | Demandes de prix, partenariats |
| `reclamation` | 4 heures | Plaintes, insatisfactions |
| `information` | 48 heures | Questions générales |
| `spam` | Ignoré | Publicités, phishing |
| `autre` | 2 jours ouvrés | Tout le reste |

## Personnalisation des réponses

Les prompts IA se trouvent dans les nœuds **Génération Réponse \***. Modifier le champ `system` pour adapter le ton, les délais, le nom de l'entreprise, etc.

## Sécurité

- Le filtre anti-boucle bloque les emails avec `x-auto-response-suppress`, les sujets contenant "Auto-Reply", "Out of Office", etc.
- Les adresses `noreply@*` et `mailer-daemon@*` sont ignorées
- Les spams détectés ne reçoivent aucune réponse

## Modèle IA utilisé

Le workflow utilise `claude-haiku-4-5-20251001` (rapide et économique).
Pour de meilleures réponses, remplacer par `claude-sonnet-4-6` dans chaque nœud de génération.
