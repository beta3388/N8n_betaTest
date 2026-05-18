# Plan de lancement — Activité d'automatisation IA avec n8n

> De zéro connaissance à une activité rentable. Feuille de route complète.

---

## Vue d'ensemble

**Concept** : Proposer aux PME et TPE des automatisations sur mesure basées sur n8n + IA.
Tu deviens l'intermédiaire entre les outils puissants (n8n, ChatGPT, Claude) et les entreprises
qui n'ont pas les ressources pour les maîtriser.

**Modèle** : Freelance / micro-entreprise dans un premier temps, puis agence si ça scale.

**Avantage concurrentiel** : Marché en pleine explosion, peu de concurrents spécialisés en France,
barrière technique réelle qui te protège une fois maîtrisée.

---

## PHASE 0 — Fondations techniques (Mois 1–3)

> Objectif : devenir opérationnel sur n8n et les bases de l'IA appliquée.

### Apprendre n8n (4–6 semaines)

**Semaines 1–2 : Les bases**
- Installer n8n en local via Docker : `docker run -it --rm --name n8n -p 5678:5678 n8nio/n8n`
- Suivre la documentation officielle : https://docs.n8n.io
- Créer ses 5 premiers workflows simples :
  - Trigger webhook → envoi email
  - Formulaire → Google Sheets
  - RSS feed → Slack notification
  - Timer → API call → Notion
  - Gmail → filtre → réponse automatique

**Semaines 3–4 : Intermediate**
- Nœuds IF / Switch / Merge / Loop
- Authentification OAuth2 (Gmail, HubSpot, Slack…)
- Gestion des erreurs et retry
- Variables d'environnement et credentials sécurisés
- HTTP Request node (appels API custom)

**Semaines 5–6 : IA Integration**
- Nœud OpenAI / Claude dans n8n
- Prompt engineering pour des cas métier
- Extraction de données depuis des emails / PDFs avec IA
- Chatbot simple avec mémoire de conversation
- RAG basique (question sur une base de connaissance)

**Ressources gratuites :**
- YouTube : "n8n tutorial" → chaînes de Leon van Zyl, Liam Ottley
- Discord officiel n8n : https://discord.gg/vWwMVThbxq
- Templates n8n : https://n8n.io/workflows/

### Apprendre l'IA appliquée (en parallèle)

- Créer un compte OpenAI et tester l'API
- Créer un compte Anthropic (Claude) et tester
- Comprendre : tokens, coût, modèles disponibles
- Prompt engineering : rôle system, few-shot, chain-of-thought
- Cas d'usage business : classification, extraction, résumé, génération

### Setup technique personnel

- [ ] Instance n8n personnelle sur Render (gratuit, ce repo est déjà prêt !)
- [ ] Domaine : acheter `tonprenom-automatisation.fr` (~10€/an sur OVH)
- [ ] Email pro : Google Workspace (~6€/mois) ou Zoho Mail (gratuit)
- [ ] Notion pour organiser tes projets clients
- [ ] Loom pour enregistrer des démos vidéo

---

## PHASE 1 — Structure légale & administrative (Mois 1)

> Parallèle à la formation. Ne pas attendre d'être "prêt" pour créer son statut.

### Choix du statut : Micro-entreprise (recommandé pour démarrer)

**Pourquoi micro-entreprise :**
- Création en 24h sur autoentrepreneur.urssaf.fr
- Zéro comptable nécessaire au départ
- Charges calculées sur le CA réel (22% en prestations de services)
- Plafond : 77 700€/an (largement suffisant pour démarrer)
- Peut évoluer en SASU si ça scale

**Étapes :**
1. Aller sur https://www.autoentrepreneur.urssaf.fr
2. Choisir activité : "Conseil en systèmes et logiciels informatiques" (code APE 6202A)
3. Remplir le formulaire (15 minutes)
4. Numéro SIRET reçu sous 1–4 semaines

### Documents à préparer

- **CGV (Conditions Générales de Vente)** : Indispensable. Modèle gratuit sur le site de l'AE.
- **Contrat de prestation** : Définit le périmètre, les livrables, les délais, la propriété intellectuelle.
- **Factures** : Utiliser Freee, Facture.net (gratuit) ou Pennylane (~25€/mois si tu veux un vrai outil).
- **Compte bancaire pro** : Shine ou Qonto recommandés (~9€/mois, obligatoire au-delà de 10k€ de CA).

### Protections importantes

- Mentionner "Auto-entrepreneur non soumis à TVA (article 293B du CGI)" sur tes factures tant que tu restes sous les seuils.
- Souscrire à une RC Pro (responsabilité civile professionnelle) dès les premiers clients : ~150–300€/an (Hiscox, AXA).
- Tous tes contrats doivent mentionner les données personnelles et la conformité RGPD.

---

## PHASE 2 — Offre & Positionnement (Mois 2–3)

> Avant de chercher des clients, savoir exactement quoi vendre.

### Choisir une niche (important !)

**Ne pas essayer de cibler tout le monde.** Choisir 1 ou 2 secteurs pour les 6 premiers mois :

| Niche | Pourquoi intéressant |
|-------|---------------------|
| Agences immobilières | Beaucoup de leads, emails, CRM mal utilisés |
| Cabinets de conseil / expertise | Reportings chronophages |
| E-commerce PME | Gestion commandes, SAV, réseaux sociaux |
| Agences marketing | Social media, reporting clients |
| Professions libérales (médecins, avocats) | Prise de RDV, relances, dossiers |

**Recommandation pour démarrer** : Agences immobilières ou e-commerce. Douleurs bien connues, budget disponible, ROI mesurable.

### Les 3 offres à proposer (reprises sur le site)

**Starter — 490€**
- 1 workflow
- 3 outils connectés
- Support 30 jours
- Idéal pour convaincre un premier client

**Business — 1 490€**
- 5 workflows
- IA intégrée
- Formation équipe
- Support 90 jours

**Entreprise — Sur devis**
- Tout inclus + hébergement dédié
- À ne pas proposer avant d'avoir 5 clients Business dans le portfolio

### Workflows "best sellers" à maîtriser en priorité

1. **Qualification de leads automatique** : Formulaire → IA → CRM + notif Slack
2. **Réponse email intelligente** : Gmail → IA → brouillon de réponse → validation humaine
3. **Rapport hebdomadaire auto** : Agrégation de données → PDF → envoi email
4. **Chatbot SAV WhatsApp** : WhatsApp Business → IA → réponses + escalade
5. **Automatisation réseaux sociaux** : Notion → génération contenu IA → Buffer/LinkedIn

---

## PHASE 3 — Acquisition des premiers clients (Mois 3–6)

> La partie la plus difficile. Être méthodique et constant.

### Stratégie en entonnoir

```
LinkedIn (notoriété) → Réseau personnel (premières ventes) → Référencement (long terme)
```

### Canal 1 : LinkedIn (principal)

**Profil à optimiser :**
- Photo pro + bannière avec ta proposition de valeur
- Titre : "J'automatise vos processus métier avec l'IA | n8n | Gagnez 10h/semaine"
- À propos : storytelling + 3 résultats concrets + CTA

**Routine de contenu (3x/semaine) :**
- Lundi : Problème métier + solution automation (exemple : "5h perdues chaque semaine à copier-coller des données ?")
- Mercredi : Cas pratique / démo courte (vidéo Loom de 2 min)
- Vendredi : Apprentissage / tip n8n ou IA

**Prospection directe :**
- 10 messages personnalisés par jour MAX (éviter le spam)
- Template de message : "Bonjour [Prénom], j'ai vu que vous travaillez dans [secteur]. J'aide des entreprises comme [la leur] à automatiser [problème spécifique]. Est-ce que vous seriez ouvert à un appel de 20 min pour voir si ça pourrait vous faire gagner du temps ?"

### Canal 2 : Réseau personnel

**À faire dès maintenant :**
- Envoyer un message à 30 personnes de ton réseau pour leur annoncer ton activité
- Demander s'ils connaissent des entreprises qui pourraient avoir besoin de toi
- Offrir un audit gratuit pour les 5 premiers contacts

### Canal 3 : Groupes Facebook / Slack / Discord

- Rejoindre des groupes d'entrepreneurs français
- Répondre aux questions sur l'automatisation et l'IA
- Partager du contenu de valeur AVANT de vendre

### Canal 4 : Apporteurs d'affaires

- Partenariats avec des développeurs web, agences marketing, consultants qui ne font pas d'automatisation
- Commission : 10-15% sur le premier projet apporté

### Premier client : stratégie

**Les 2 premières semaines :** Trouver 1 client pilote à tarif réduit (ou gratuit) pour :
- Avoir un retour terrain
- Créer un cas d'étude
- Obtenir un témoignage video

**Comment le trouver :** Réseau proche, association pro locale, chambre de commerce.

---

## PHASE 4 — Croissance & Scale (Mois 6–12)

### Objectifs financiers réalistes

| Période | CA mensuel cible | Clients actifs |
|---------|-----------------|----------------|
| Mois 3-4 | 500–1 500€ | 1-2 |
| Mois 5-6 | 2 000–4 000€ | 3-5 |
| Mois 7-12 | 5 000–10 000€ | 6-12 |

### Ajouter des revenus récurrents

**MRR (Monthly Recurring Revenue) = stabilité**

- **Forfait maintenance** : 150–400€/mois par client pour monitoring + évolutions
- **Abonnement support** : Réponse garantie sous 4h, correctifs inclus
- **Formation continue** : Sessions mensuelles de 1h avec l'équipe client

**Objectif** : 2 000€/mois de MRR à 6 mois = sécurité financière de base.

### SEO & Contenu long terme

- Créer un blog sur le site : articles "comment automatiser X avec n8n"
- Viser des requêtes longue traîne : "automatisation emails immobilier", "chatbot WhatsApp PME"
- 1 article/semaine suffit

### Monétisation des compétences acquises

- **Templates n8n** à vendre sur Gumroad (19–99€ pièce)
- **Formation en ligne** : cours sur Teachable / Udemy
- **Groupe de mastermind** : communauté payante d'entrepreneurs qui automatisent

---

## PHASE 5 — Développement de l'infrastructure

### Stack technique recommandée (coût mensuel estimé)

| Outil | Usage | Coût |
|-------|-------|------|
| n8n Cloud | Workflows clients (ou self-hosted sur VPS) | 20€/mois |
| VPS Hetzner | Hébergement n8n self-hosted | 4€/mois |
| OpenAI API | GPT-4 pour les workflows IA | Variable (~0,01€/call) |
| Anthropic API | Claude pour certains cas | Variable |
| Google Workspace | Email pro + Drive | 6€/mois |
| Notion | Gestion projets & docs | Gratuit |
| Loom | Démos vidéo | Gratuit |
| Calendly | Prise de RDV | Gratuit |
| Qonto | Compte bancaire pro | 9€/mois |

**Total fixe mensuel : ~40-60€** pour commencer.

### Pour les clients : 2 options d'hébergement n8n

1. **n8n Cloud** (simple) : Le client a son propre compte, vous gérez les workflows
2. **Self-hosted sur VPS** (pro) : Vous déployez sur un VPS Hetzner/OVH dédié au client

---

## Checklist de lancement

### Semaine 1
- [ ] Commencer la formation n8n (1h/jour minimum)
- [ ] Créer la micro-entreprise sur autoentrepreneur.urssaf.fr
- [ ] Acheter un nom de domaine
- [ ] Personnaliser et déployer ce site vitrine

### Semaine 2–3
- [ ] Installer n8n en local avec Docker
- [ ] Créer 10 workflows de pratique
- [ ] Optimiser profil LinkedIn
- [ ] Rédiger les CGV et le contrat type

### Semaine 4
- [ ] Premier post LinkedIn
- [ ] Contacter 30 personnes du réseau
- [ ] Définir la niche cible
- [ ] Préparer le deck de présentation (5 slides max)

### Mois 2
- [ ] Maîtriser les 5 workflows "best sellers"
- [ ] Avoir eu 1 appel de découverte
- [ ] Publier 8 posts LinkedIn
- [ ] Rejoindre 3 groupes d'entrepreneurs

### Mois 3
- [ ] Premier client (payant ou pilote)
- [ ] Premier cas d'étude rédigé
- [ ] Témoignage client obtenu
- [ ] Atteindre 500 abonnés LinkedIn

---

## Ressources essentielles

### Apprendre n8n
- **Documentation officielle** : https://docs.n8n.io
- **Templates** : https://n8n.io/workflows/
- **Discord** : https://discord.gg/vWwMVThbxq
- **YouTube** : Rechercher "n8n tutorial 2024"

### Apprendre l'IA appliquée
- **Prompt Engineering Guide** : https://www.promptingguide.ai/fr
- **OpenAI Cookbook** : https://cookbook.openai.com
- **YouTube** : "AI automation n8n"

### Business & Juridique
- **URSSAF auto-entrepreneur** : https://www.autoentrepreneur.urssaf.fr
- **Modèles CGV** : https://www.service-public.fr
- **RC Pro** : Hiscox, AXA Pro, Allianz

### Communautés
- **LinkedIn** : Groupes "Entrepreneurs France", "SaaS France"
- **Facebook** : "Entrepreneurs du numérique", "No-code France"
- **Reddit** : r/n8n, r/nocode, r/automate

---

## Conseils clés pour réussir

1. **Commence à vendre AVANT d'être "prêt"** — Tu apprendras 10× plus vite avec de vrais projets.
2. **Choisis une niche dès le début** — "Automatisation pour tout le monde" ne convainc personne.
3. **Documente tout** — Chaque workflow créé = un cas d'étude potentiel.
4. **Facture correctement** — Sous-estimer son travail est l'erreur #1 des débutants.
5. **Construis des relations, pas juste des transactions** — Les meilleurs clients reviennent et recommandent.
6. **La récurrence est ta priorité** — Un client à 300€/mois vaut mieux que 5 projets one-shot à 300€.
7. **N'attends pas la perfection** — Le premier workflow livré, même imparfait, vaut plus que le workflow parfait jamais livré.

---

*Plan créé en mai 2025. Le marché de l'automatisation IA évolue vite — reste curieux et adapte-toi.*
