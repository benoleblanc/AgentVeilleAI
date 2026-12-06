---
date: '2026-12-06'
teaser: 'Ton topo hebdo sans jargon : vidéo IA qui dépasse Sora, agents autonomes
  en France, et le vrai portrait des plateformes de paiement en français pour vendre
  ton app.'
title: 'IA 2026 : Grok attaque la vidéo, les Dots d''OpenAI débarquent au Québec (presque),
  pis Lemon Squeezy ferme ses portes'
---

## SECTION 1 : ÉTAT DE LA SITUATION

Salut la gang ! ☕ Cette semaine, on fait le tour complet de l'écosystème IA pour que tu sois à jour sans avoir besoin d'un dictionnaire technique à côté de toi. C'est parti !

---

### 1. Création Multimédia (Vidéo, Image & Audio)

**Le topo pour comprendre où on en est :**

En 2026, générer une vidéo avec l'IA, c'est plus une curiosité de labo — c'est devenu un vrai outil de travail. Mais attention, le marché s'est découpé en **trois familles** qu'il faut distinguer :

1. **Texte vers vidéo** : t'écris une description, l'IA te sort un clip.
2. **Image vers vidéo** : tu pars d'une photo et l'IA l'anime.
3. **Vidéo avec avatar** : un personnage virtuel qui parle (parfait pour des capsules de formation).

Le gros changement cette année, c'est l'**audio natif** : avant, tu générais une vidéo muette pis tu devais ajouter le son toi-même. Astheure, des modèles comme Veo, Kling ou Seedance créent l'image ET le son (dialogues, musique, ambiance) en même temps, dans la même passe. Gros gain de temps.

Côté facturation, la majorité des outils fonctionnent avec des **crédits** — une sorte de monnaie interne que tu achètes et qui se dépense selon la durée et la qualité de ta vidéo (un peu comme des jetons d'arcade).

**Palmarès du moment :**

| Rang | Outil | Pourquoi il gagne | Prix d'entrée (CAD) |
|---|---|---|---|
| 🥇 1 | **Google Veo 3.1** | Le plus polyvalent : qualité cinéma, audio natif, et le plus facile d'accès (appli Gemini, Flow ou API) | ~11,37 $ CAD/mois |
| 🥈 2 | **Seedance 2.5 (ByteDance)** | Le champion de la durée (30 secondes, du jamais-vu) et de la qualité technique brute | Variable selon crédits (via Dreamina, Runway ou Luma) |
| 🥉 3 | **Runway Gen-4.5** | Le véritable "atelier" pour qui veut filmer ET monter au même endroit, avec contrôle de caméra avancé | ~625 crédits pour 52 secondes (tarif à l'usage) |

> 💡 **À retenir** : Sora (le modèle vidéo d'OpenAI) est officiellement hors service depuis mars 2026 — si un comparatif t'en parle encore, il date.

---

### 2. Développement, Codage & Intégrations

**Le topo pour comprendre où on en est :**

Le vocabulaire a changé : on ne parle plus juste d'un "assistant de code" qui te complète une ligne, mais d'**agents de codage** — des IA capables de lire tout ton projet, d'écrire plusieurs fichiers, de lancer des tests et même de livrer une fonctionnalité complète pendant que tu prends ton café. On distingue maintenant :

- Les **IDE** (environnement de développement intégré — ton éditeur de code, genre Word mais pour programmer) **avec agent** : Cursor, Windsurf.
- Les **extensions** dans ton éditeur existant : GitHub Copilot, Cline.
- Les **agents CLI** (ligne de commande — tu tapes des instructions en texte plutôt que de cliquer) : Claude Code, Codex.
- Les **agents cloud** autonomes qui travaillent sur un serveur à distance pendant que tu dors : Devin.

**Palmarès du moment :**

| Rang | Outil | Idéal pour | Prix (CAD/mois) |
|---|---|---|---|
| 🥇 1 | **Claude Code** | Raisonnement complexe et débogage en profondeur | ~28,46 $ CAD (plan Pro, 20 $ US) |
| 🥈 2 | **Cursor** | L'expérience IDE la plus intégrée, "tout-en-un" | ~28,46 $ CAD (plan Pro, 20 $ US) |
| 🥉 3 | **GitHub Copilot** | Le choix sûr, le plus répandu (1,8 million d'abonnés payants) | de 14,23 $ à 27,04 $ CAD (10-19 $ US) |

> ⚠️ Fait cocasse de la semaine : Cursor a été racheté et se présente maintenant comme « **Grok Build** » sur son site, même si l'appli que tu télécharges garde encore l'ancien nom. De la confusion en perspective!

---

### 3. Plateformes de Paiement (Merchant of Record) pour vendre par abonnement

**Le topo pour comprendre où on en est :**

Petit rappel pour les nouveaux : un **Merchant of Record** (MOR), c'est une plateforme qui devient le "vendeur officiel" à ta place. Toi, tu factures via eux, et EUX s'occupent de calculer, collecter et remettre les taxes de vente dans chaque pays (TPS, TVQ, VAT européenne, etc.) — un vrai casse-tête si tu vends ton app à des clients un peu partout dans le monde. C'est différent d'un simple processeur de paiement (comme Stripe standard ou un terminal Interac), où TOI restes légalement responsable des taxes.

**Grosse nouvelle qui touche tout le monde cette semaine : Lemon Squeezy ferme boutique.** La plateforme n'accepte plus de nouveaux clients depuis le 16 novembre 2026, et arrête complètement de traiter les paiements le **31 mars 2027**. Si tu l'utilises, c'est le temps de magasiner un remplaçant.

**⚠️ Constat important pour toi, francophone unilingue :** en fouillant dans toutes les données de cette semaine, **aucune des grandes plateformes MOR (Paddle, Creem, Dodo Payments, Polar, FastSpring) n'annonce explicitement une interface ou un support en français**. C'est de l'anglais presque partout. Stripe, de son côté, est reconnu pour une interface multilingue plus large (incluant historiquement le français) via son produit Stripe Managed Payments, mais ce n'est pas confirmé spécifiquement cette semaine dans nos sources — à vérifier toi-même avant de signer.

**Palmarès du moment :**

| Rang | Plateforme | Bonne pour l'abonnement ? | Simple à utiliser ? | Gère les taxes ? | Interface en français ? |
|---|---|---|---|---|---|
| 🥇 1 | **Paddle** | Oui, conçu pour ça | Oui, API moderne | Oui, partout où ils opèrent | Non confirmé — anglais par défaut |
| 🥈 2 | **Dodo Payments** | Oui, avec frais d'abonnement distincts | Oui | Oui, incluant les frais internationaux | Non confirmé — anglais par défaut |
| 🥉 3 | **Creem** | Oui | Oui, le plus simple des trois | Oui | Non confirmé — anglais par défaut |

**Tableau de tarification (converti en CAD, taux du jour) :**

| Plateforme | Par transaction | Carte hors US | Frais d'abonnement | Frais mensuel |
|---|---|---|---|---|
| Paddle | 5 % + 0,71 $ CAD | Aucun supplément | Aucun | 0 $ |
| Dodo Payments | 4 % + 0,57 $ CAD | +1,5 % | +0,5 % | 0 $ |
| Creem | 3,9 % + 0,57 $ CAD | Aucun supplément | Aucun | 0 $ |
| Polar | 5 % + 0,71 $ CAD (ou 3,8 % + 0,57 $ CAD sur le plan Pro) | +1,5 % | Aucun | 0 $ ou ~28,46 $ CAD/mois |

**📌 Notre recommandation pour toi :** Si le français de l'interface est un critère non-négociable, **ne tiens rien pour acquis** — contacte le support de Paddle ou de Dodo Payments directement par courriel avant de t'inscrire pour confirmer s'ils offrent un minimum de support en français (même si le tableau de bord reste en anglais). En attendant une vraie option 100 % francophone, **Paddle** reste le choix le plus mature et le plus éprouvé pour un premier lancement SaaS à l'international — mais prépare-toi à naviguer en anglais.

---

### 4. Productivité & Recherche

**Le topo pour comprendre où on en est :**

La distinction à retenir : un assistant **généraliste** (ChatGPT, Claude, Gemini) répond à tout, alors qu'un outil de **recherche** (Perplexity, NotebookLM) est optimisé pour fouiller le web ou tes propres documents et te citer ses sources — un peu comme un bibliothécaire ultra-rapide plutôt qu'un ami qui jase de tout.

**Palmarès du moment :**

| Rang | Outil | Force principale | Prix (CAD/mois) |
|---|---|---|---|
| 🥇 1 | **Claude** | Documents longs, analyse nuancée, excellent en rédaction | ~28,46 $ CAD (20 $ US) |
| 🥈 2 | **ChatGPT** | Le plus polyvalent, multimodal (texte, image, voix) | ~28,46 $ CAD (20 $ US) |
| 🥉 3 | **Perplexity** | La référence pour la recherche sourcée en temps réel | ~28,46 $ CAD (20 $ US) |

> 💬 Mention spéciale : **NotebookLM** de Google reste gratuit et excellent pour résumer TES propres documents (PDF, notes) plutôt que de chercher sur le web.

---

### 5. Agents & Création d'automatisations

**Le topo pour comprendre où on en est :**

Un **agent IA**, contrairement à un simple chatbot, ne fait pas juste répondre — il **agit** : il navigue sur le web, remplit des formulaires, envoie des courriels, ou enchaîne plusieurs étapes tout seul. On distingue le **no-code** (tu assembles des blocs visuels, zéro ligne de code, comme Zapier ou Make) du **low-code/technique** (n8n, qui demande un peu plus de logique mais offre plus de contrôle).

**Palmarès du moment :**

| Rang | Outil | Idéal pour | Prix d'entrée (CAD) |
|---|---|---|---|
| 🥇 1 | **n8n** | Équipes techniques qui veulent des agents avancés et l'auto-hébergement (tu gardes tes données chez toi) | ~34,15 $ CAD/mois (24 $ US, cloud) ou gratuit en auto-hébergé |
| 🥈 2 | **Make** | Le meilleur rapport simplicité/prix pour des automatisations visuelles complexes | dès ~12,81 $ CAD/mois (9 $ US) |
| 🥉 3 | **Zapier** | Le plus grand catalogue d'intégrations (plus de 7 000 applications connectées) | ~42,68 $ CAD/mois (29,99 $ US) |

---

### 6. Écriture naturelle ("Écrire comme un humain") & Prompts clés

**Le topo pour comprendre où on en est :**

Les outils d'« humanisation » de texte existent pour reformuler un texte généré par IA afin qu'il sonne moins robotique et évite la détection automatique. Mais attention : la loi européenne (l'**AI Act**, le gros règlement européen sur l'IA) exige maintenant que les textes générés par IA portent une **signature numérique invisible** (un filigrane caché dans le choix des mots). Résultat : utiliser un "humanizer" pour contourner ça pourrait carrément devenir délicat légalement en Europe.

**Palmarès du moment :**

| Rang | Outil | Force | Prix (CAD/mois) |
|---|---|---|---|
| 🥇 1 | **Walter Writes** | Le seul qui combine vrai contournement de détection ET qualité d'écriture préservée | Non précisé — essai disponible |
| 🥈 2 | **Undetectable AI** | Meilleure qualité d'écriture pure (71 % selon les tests) | Essai limité |
| 🥉 3 | **WriteHuman** | Bon équilibre, trois paliers clairs | de 25,61 $ à 68,30 $ CAD (18-48 $ US) |

> 📝 **Prompt clé à retenir pour écrire naturel (sans juste dire "humanise ce texte") :**
> « Réécris ce texte en variant la longueur des phrases, en évitant les tirets cadratins, les énumérations à puces excessives, les formules comme "en conclusion" ou "il est important de noter", et en gardant un ton conversationnel comme si j'expliquais ça à un ami autour d'un café. »

---

### 7. Actualités, Tendances & État de la situation

**Le topo pour comprendre où on en est :**

2026 marque un virage clair : on passe de l'**IA qui répond** à l'**IA qui agit** (l'« IA agentique »). Les grandes entreprises mesurent maintenant le retour sur investissement de leurs projets IA (deux tiers y arrivent, contre seulement un tiers l'an dernier selon KPMG), mais il y a une vraie **fracture** entre grandes entreprises (67 % d'adoption) et PME (34 %) — surtout à cause du coût de l'infrastructure et du manque de compétences internes.

---

## SECTION 2 : NOUVEAUTÉS DE LA SEMAINE

### 1. Création Multimédia

- 🚀 **Grok Imagine (xAI, l'entreprise d'Elon Musk) progresse fort en vidéo** — toujours la version 1.5, mais nettement améliorée en cohérence et en réalisme. Pas encore au niveau de Seedance 2.5, mais à surveiller de près. Réservé aux abonnés payants (Premium, SuperGrok).
- 🎨 **Black Forest Labs lance FLUX 3.1** — génération d'images en seulement 3 secondes.
- 🔊 **Dreamina lance Seed Audio 1.5** — ajoute le son à tes vidéos en une seule passe.
- 🎬 **Kling AI s'associe à Dolby** pour intégrer le Dolby Vision (meilleurs contrastes, couleurs plus riches) dans ses vidéos générées. Aucun détail technique encore sur la disponibilité.
- 🎥 **PixVerse présente C1**, son premier modèle conçu spécifiquement pour la production cinéma (jusqu'à 1080p, 15 secondes avec audio).
- 📈 **PixVerse rejoint les licornes mondiales de l'IA** avec la plus grande levée de fonds en Asie pour la génération vidéo.

---

### 2. Développement, Codage & Intégrations

- 🧩 **IntelliJ LSP atteint la version 1.0** — ça permet une meilleure intégration des agents de codage directement dans l'environnement JetBrains (IntelliJ IDEA, PyCharm, etc.).
- 👋 **JetBrains annonce un plan de départs volontaires** : le PDG confirme que l'entreprise va devenir plus petite et se recentrer sur les agents de codage IA via JetBrains Air, un signe clair de la transformation du métier de développeur.
- 🛠️ **Guide publié par It-Connect** pour distinguer les familles d'outils agentiques : IDE avec agent intégré (Cursor, Windsurf), extensions (Copilot Chat, Cline), et agents cloud (Devin, GitHub Copilot Workspace).
- ⚰️ **Roo Code est maintenant archivé** (depuis le 15 mai 2026) et **Continue** n'est plus maintenu — si tu utilisais l'un de ces deux, c'est le temps de migrer.

---

### 3. Plateformes de Paiement

- 💀 **Confirmation officielle de la fermeture de Lemon Squeezy** : plus aucun nouveau compte depuis le 16 novembre 2026, arrêt total des paiements le 31 mars 2027. Si tu l'utilisais pour vendre ton app, planifie ta migration dès maintenant vers Paddle, Dodo Payments ou Creem.
- 📊 Un comparatif frais publié le 5 décembre 2026 (Pocketsflow) confirme les tarifs actuels des 5 principaux MOR : tous facturent entre 2 % et 5 % par transaction, avec ou sans frais mensuel.
- ⚖️ Rappel juridique important : un MOR n'est pas la même chose qu'un **PayFac** (facilitateur de paiement) — dans un MOR, c'est la plateforme qui est légalement responsable envers le client en cas de litige, pas toi.

---

### 4. Productivité & Recherche

- 🇨🇦 **Pierre AI**, un assistant personnel créé par trois jeunes Québécois de 20 ans, fait les manchettes du Journal de Montréal (1er décembre) : il peut accomplir en quelques minutes des tâches qui prennent normalement plusieurs jours. Une fierté locale à suivre!
- 🏦 **Crédit Agricole** mise sur un assistant IA commun (en partenariat avec Mistral AI) pour éviter la multiplication d'outils IA dans ses différentes divisions.
- 🤖 **Dots d'OpenAI débarque en France** (voir section Agents ci-dessous) — un pas de plus vers des assistants qui travaillent en arrière-plan plutôt que de simplement répondre à tes questions.

---

### 5. Agents & Création d'automatisations

C'est LA grosse nouvelle de la semaine, alors on prend le temps :

- 🟢 **OpenAI lance ses "Dots" en France et dans l'Union Européenne** (2 décembre 2026), deux mois après leur sortie aux États-Unis. Ce sont des agents autonomes — présentés sous forme de petites créatures mignonnes — basés sur **GPT-6 Astra**, capables de réserver un voyage, faire des courses, répondre à des courriels, et se connecter à plus de 4 000 applications (Slack, Gmail, Teams).
  - **Partenaires de lancement en France** : BlaBlaCar, Carrefour, Darty, Fnac, Sephora, Leboncoin.
  - **Condition d'accès** : tu dois avoir 18 ans et être abonné à ChatGPT Plus (~35,43 $ CAD/mois, soit 23 € converti) ou ChatGPT Pro (~158,66 $ CAD/mois, soit 103 €).
  - ⚠️ Limite actuelle : le Dot ne peut pas encore acheter un produit tout seul — il te prévient et c'est toi qui finalises l'achat.
- 🏢 **Salesforce lance Agent Identity et Agent Memory** (3 décembre) — chaque agent IA en entreprise a maintenant sa propre identité et peut partager le contexte client entre humains et machines. Disponibilité générale prévue le 8 décembre.
- 📞 **AWS lance "Resolutions"** pour Amazon Connect — un agent capable de régler un problème de livraison, envoyer une étiquette de retour et initier un remboursement sans intervention humaine, avec basculement vers un humain en cas de pépin.

---

### 6. Écriture naturelle & Prompts clés

- ⚖️ **L'AI Act européen entre en vigueur le 2 décembre 2026** avec deux nouvelles obligations majeures :
  1. ChatGPT, Claude, Gemini, Copilot, Midjourney et Le Chat doivent maintenant **signer numériquement** tout texte, image, son ou vidéo généré (filigrane invisible). Une simple correction orthographique ou mise en forme échappe à l'obligation.
  2. Interdiction des applications de "déshabillage" par IA.
  - **Amende possible : jusqu'à 15 millions d'euros ou 3 % du chiffre d'affaires mondial** pour les entreprises qui ne respectent pas la règle.
  - 🔍 **Faille déjà découverte** : la signature se détecte dans 95 % des cas sur un texte de 400 mots... mais ce taux tombe à **66 %** si un mot sur dix est remplacé par un synonyme. Autrement dit, un petit coup de polissage humain suffit à brouiller les pistes.

> 📝 **Nouveau prompt à tester cette semaine :**
> « Remplace environ 10 % des mots de ce texte par des synonymes naturels, sans changer le sens, pour varier le style d'écriture. »

---

### 7. Actualités, Tendances & État de la situation

- 💸 **OpenAI prévoit un flux de trésorerie négatif de 45 milliards $ US cette année** (environ 64 milliards $ CAD) — presque le double de ses prévisions de février. En parallèle, l'entreprise peinerait à boucler une levée de fonds de 20 milliards $ US sur une valorisation de 1 250 milliards $ US (en baisse par rapport aux ambitions de septembre).
- 🔬 **Discovery Loop**, la nouvelle startup de Jeff Dean (ex-Google) dédiée à accélérer la recherche scientifique par IA, boucle un tour de table d'amorçage de **1,2 milliard $ US** (~1,7 milliard $ CAD), avec des investisseurs individuels prestigieux comme Geoffrey Hinton et Yann LeCun.
- 🏗️ **Hut 8 signe un bail de 18 ans à 7,2 milliards $ US** pour un centre de données destiné à un « développeur de modèles d'IA de pointe ».
- 🇫🇷 **Remanence**, fondée par d'anciens de H Company, lève 30 millions $ US pour transformer les données générées par les agents IA d'entreprise en modèles spécialisés.
- 🇫🇷 **Semaine plus tranquille côté levées de fonds françaises** : seulement 7,5 millions € récoltés (contre 89 millions € l'an dernier à la même période) — un ralentissement notable à surveiller.

---

C'est tout pour cette semaine! Si t'as des questions sur un outil en particulier, n'hésite pas à revenir checker le prochain rapport. D'ici là, bon test de tes agents IA — mais garde un œil dessus, ils ont encore tendance à avoir besoin d'un boss humain! 👋