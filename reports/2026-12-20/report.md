---
date: '2026-12-20'
teaser: Seedance 2.6 en 4K, Gemini qui magasine pour toi, Mistral NemoChonk, et le
  vrai portrait des plateformes de paiement en français pour ton SaaS québécois.
title: 'IA cette semaine : la vidéo passe en 4K, les agents prennent le clavier et
  Mistral emprunte gros'
---

## SECTION 1 : ÉTAT DE LA SITUATION

### 1. Création Multimédia (Vidéo, Image & Audio)

**Le topo :** En 2026, générer une vidéo à partir d'un simple texte (du « text-to-video ») est devenu presque banal — le vrai jeu se joue maintenant sur la durée des clips, la résolution et surtout l'audio généré *en même temps* que l'image (fini le doublage après coup). Les gros joueurs sont Google (avec Veo et maintenant « Gemini Omni », un modèle qui gère texte, image, vidéo et son dans une seule interface conversationnelle), ByteDance (Seedance, qui appartient à la même famille que TikTok), Kling AI et Runway. Fait notable : **Sora, le modèle vidéo d'OpenAI, a complètement disparu** — l'appli a fermé le 26 avril 2026 et son API (le service pour développeurs) le 24 septembre 2026. Si tu lis encore un comparatif qui mentionne Sora, il est probablement dépassé.

Un autre concept à connaître : les « crédits ». La plupart de ces outils ne vendent pas un prix fixe par vidéo — tu achètes un solde de crédits qui se vide plus ou moins vite selon le modèle, la durée et la résolution choisis. C'est un peu comme des jetons d'arcade : plus ta vidéo est longue ou détaillée, plus ça mange de jetons.

**Palmarès du moment**

| Rang | Outil | Pourquoi il brille |
|---|---|---|
| 1 | **OpenArt** | Le vrai tout-en-un : image, vidéo ET audio sur un seul solde de crédits, avec un « Mode Director » qui construit des vidéos jusqu'à 5 minutes en gardant les mêmes personnages d'une scène à l'autre. |
| 2 | **Seedance 2.5 (ByteDance)** | Le choix « vitesse commerciale » : clips de 30 secondes avec dialogues et son intégrés nativement, jusqu'à 50 fichiers de référence pour garder une cohérence visuelle. |
| 3 | **Kling 4.0 (Kling AI)** | Le meilleur pour les humains réalistes et le son stéréo multilingue (changement de langue en pleine scène, accents régionaux inclus). |

*Tarification (convertie en CAD) :*

| Outil | Prix US/EUR annoncé | Prix en CAD |
|---|---|---|
| OpenArt | 14 $ US/mois (13 $ US annuel) | 20,20 $ CAD/mois (18,75 $ CAD annuel) |
| Seedance (via Dreamina) | dès 5 $ US/mois | dès 7,21 $ CAD/mois |
| Kling Standard | 8,80 $ US/mois ou 79,20 $ US/an | 12,69 $ CAD/mois ou 114,25 $ CAD/an |
| DomoAI | 13 $ US/mois (9 $ US annuel) | 18,75 $ CAD/mois (12,98 $ CAD annuel) |
| Higgsfield Pro | 43 $ US/mois (23 $ US annuel) | 62,03 $ CAD/mois (33,18 $ CAD annuel) |

---

### 2. Développement, Codage & Intégrations

**Le topo :** Un « IDE » (Integrated Development Environment — en gros, le logiciel où un programmeur écrit son code, comme un traitement de texte mais pour du code) n'est plus juste un éditeur de texte intelligent. La tendance de fond, c'est l'« agent de codage » : au lieu de te suggérer une ligne à la fois, l'IA prend carrément une tâche complète (« corrige ce bogue », « ajoute cette fonctionnalité ») et travaille de façon quasi autonome dans ton projet, parfois même dans un terminal (l'interface en ligne de commande, celle avec juste du texte noir sur fond blanc ou noir). On voit deux familles d'outils émerger : les **IDE agentiques** (Cursor, Windsurf, VS Code + Copilot) où tu restes dans un éditeur visuel, et les **agents de terminal** (Claude Code, Codex) qui fonctionnent « n'importe où » — terminal, Slack, navigateur. JetBrains, le fabricant d'IDE historiques, a même annoncé cette semaine repenser complètement sa stratégie pour s'adapter à cette réalité.

**Palmarès du moment**

| Rang | Outil | Pourquoi il brille |
|---|---|---|
| 1 | **Claude Code (Anthropic)** | Le préféré pour les refontes de code complexes et le débogage profond, grâce à un raisonnement multi-fichiers solide. |
| 2 | **Cursor** | L'IDE le plus populaire « IA-natif » — rapide, intuitif, mais attention à la consommation de crédits dans les journées chargées. |
| 3 | **GitHub Copilot** | Le choix numéro un pour les équipes déjà à fond dans l'écosystème GitHub, avec une facturation simple et unifiée. |

*Tarification (convertie en CAD) :*

| Outil | Prix US annoncé | Prix en CAD |
|---|---|---|
| Claude Code (via Claude Pro) | 20 $ US/mois | 28,85 $ CAD/mois |
| Claude Max (5x) | 200 $ US/mois | 288,50 $ CAD/mois |
| Cursor Pro | 20-40 $ US/mois | 28,85 $ à 57,70 $ CAD/mois |
| GitHub Copilot Pro | 10 $ US/mois | 14,43 $ CAD/mois |
| Windsurf Pro | 15 $ US/mois | 21,64 $ CAD/mois |
| Devin Team | 500 $ US/mois | 721,25 $ CAD/mois |

---

### 3. Plateformes de Paiement (Merchant of Record) pour vendre par abonnement

**Le topo :** Un « Merchant of Record » (MOR) — un revendeur officiel — devient légalement **le vendeur à ta place**. Concrètement, ça veut dire que c'est LUI qui facture ton client, qui calcule la TPS/TVQ (ou la TVA en Europe) selon le pays de l'acheteur, et qui remet cet argent aux gouvernements concernés. Toi, tu reçois un seul versement net, et tu n'as jamais à ouvrir un compte de taxes dans 40 pays différents. C'est l'opposé d'un simple processeur de paiement (comme Stripe « de base ») où TOI restes responsable de la paperasse fiscale partout dans le monde.

Pour un Québécois unilingue francophone qui vend une appli par abonnement, le défi n'est pas juste « qui gère les taxes », mais aussi « est-ce que je vais comprendre l'interface sans passer par Google Traduction à chaque clic ». Et là, la réalité 2026 est mitigée : la plupart des MOR purs (Paddle, Lemon Squeezy, FastSpring) ont des interfaces vendeur en anglais, même si le client final peut parfois payer dans sa langue. Stripe, de son côté, n'est pas né MOR mais pousse fort son nouveau produit « Managed Payments », et son tableau de bord vendeur, lui, **est disponible en français** depuis longtemps — un net avantage pour qui ne veut pas naviguer en anglais au quotidien.

**Palmarès du moment**

| Rang | Plateforme | Bonne pour l'abonnement ? | Simple à utiliser ? | Gère les taxes ? | Interface en français ? |
|---|---|---|---|---|---|
| 1 | **Stripe (Billing + Managed Payments)** | Oui, très complet pour les cycles d'abonnement | Oui — configuration un peu technique au départ, mais tableau de bord agréable | Oui, via Managed Payments (MOR) | **Oui, natif** — le tableau de bord se bascule entièrement en français |
| 2 | **Paddle** | Oui, conçu spécifiquement pour le SaaS par abonnement | Oui, très clé en main | Oui, TVA/taxes dans 200+ pays | Partiel — le paiement du client peut être localisé, mais le back-office vendeur reste en anglais |
| 3 | **FastSpring** | Oui, surtout pour le mid-market et l'entreprise | Moyen — tarifs sur devis, intégration plus lourde à mettre en place | Oui, 190+ pays | Partiel — boutique en ligne multilingue (le français y est inclus), mais interface de gestion en anglais |

*Tarification (convertie en CAD) :*

| Plateforme | Frais annoncés | Équivalent CAD |
|---|---|---|
| Stripe Billing (facturation seule) | 0,7 % du revenu récurrent + ~2,9 % + 0,30 $ US par transaction | ~0,7 % + ~2,9 % + 0,43 $ CAD |
| Stripe Managed Payments (MOR) | ~3,5 % + frais de carte | ~3,5 % + frais de carte (en CAD) |
| Paddle | 5 % + 0,50 $ US par transaction | 5 % + 0,72 $ CAD |
| FastSpring | Tarif sur devis (pas de grille publique) | Sur devis |
| Lemon Squeezy (référence) | 5 % + 0,50 $ US (+1,5 % à l'international) | 5 % + 0,72 $ CAD |

> **Recommandation pour un francophone unilingue au Québec :** si le confort au quotidien dans une interface 100 % en français compte plus que tout pour toi, **Stripe (via Managed Payments)** reste le choix le plus rassurant malgré des frais un peu plus élevés ; si tu es prêt·e à naviguer un back-office en anglais pour économiser sur les frais à long terme et profiter d'un outil mature et éprouvé, **Paddle** demeure la référence du marché.

---

### 4. Productivité & Recherche

**Le topo :** Le réflexe « je googles ça » se fait de plus en plus remplacer par « je demande à mon assistant IA ». Perplexity s'est imposé comme le moteur de recherche conversationnel qui cite ses sources (contrairement à un chatbot classique qui peut inventer des faits — ce qu'on appelle une « hallucination »), pendant que ChatGPT et Claude sont devenus les couteaux suisses du bureau pour écrire, résumer et réfléchir. Une tendance plus récente : les outils ne se contentent plus de répondre, ils **exécutent des tâches** directement (réserver une table, magasiner, fouiller dans ton Gmail) — on bascule tranquillement du chatbot vers l'agent.

**Palmarès du moment**

| Rang | Outil | Pourquoi il brille |
|---|---|---|
| 1 | **Perplexity** | La référence pour la recherche web en temps réel avec sources citées en ligne — idéal quand tu veux une réponse fiable, pas juste un texte généré à vérifier. |
| 2 | **Claude** | Imbattable sur les documents longs : résumer un PDF de 100 pages, garder un ton nuancé sur un texte étendu. |
| 3 | **ChatGPT** | Le plus polyvalent, le plus gros écosystème (plugins, GPTs), parfait comme assistant généraliste « à tout faire ». |

*Tarification (convertie en CAD) :*

| Outil | Prix US annoncé | Prix en CAD |
|---|---|---|
| Perplexity Pro | 20 $ US/mois | 28,85 $ CAD/mois |
| Claude Pro | 17-20 $ US/mois | 24,52 $ à 28,85 $ CAD/mois |
| ChatGPT Plus | 20 $ US/mois | 28,85 $ CAD/mois |
| Notion AI (Business, par membre) | 20 $ US/mois | 28,85 $ CAD/mois |
| Motion (planification IA) | 19 $ US/licence/mois | 27,41 $ CAD/mois |

---

### 5. Agents & Création d'automatisations

**Le topo :** Il faut distinguer deux bêtes différentes. Une **automatisation** (comme dans Zapier, Make ou n8n) exécute une règle écrite d'avance : « si ceci arrive, fais cela ». C'est fiable, prévisible, mais ça casse dès que la situation sort du scénario prévu. Un **agent IA**, lui, comprend une demande en langage naturel et décide lui-même de la marche à suivre — utile quand les cas sont imprévisibles (un courriel ambigu, une demande floue). En 2026, les deux mondes fusionnent : on utilise l'automatisation classique pour les étapes répétitives, et un agent pour les décisions qui demandent du jugement. Fait marquant cette semaine : Anthropic a révélé faire tourner environ 43 000 agents en simultané pour seulement 5 300 employés — et une seule équipe d'agents a demandé 61 435 autorisations humaines en une seule journée. Ça illustre bien le nouveau goulot d'étranglement : ce n'est plus le travail qui manque, c'est le temps humain pour *approuver* ce que les agents proposent de faire.

**Palmarès du moment**

| Rang | Outil | Pourquoi il brille |
|---|---|---|
| 1 | **n8n** | Le choix des profils un peu techniques : open source, auto-hébergeable (tu peux l'installer sur ton propre serveur plutôt que de dépendre d'un cloud), super flexible pour construire des agents sur mesure. |
| 2 | **Make** | L'interface visuelle la plus claire pour construire des scénarios complexes sans écrire une ligne de code. |
| 3 | **Zapier** | Le plus accessible pour les non-techniciens, avec le plus gros catalogue d'intégrations (9000+) du marché. |

*Tarification (convertie en CAD) :*

| Outil | Prix annoncé | Prix en CAD |
|---|---|---|
| n8n Cloud | 20 € US/mois (auto-hébergé : gratuit) | 30,81 $ CAD/mois (ou gratuit en auto-hébergé) |
| Make Core | 9 $ US/mois | 12,98 $ CAD/mois |
| Zapier | Gratuit (100 tâches/mois), payant ensuite | Gratuit puis payant |
| Lindy | 29,99 $ US/mois/utilisateur | 43,26 $ CAD/mois |
| Microsoft Copilot Studio | 200 $ US / 25 000 crédits | 288,50 $ CAD / 25 000 crédits |

---

### 6. Écriture naturelle ("Écrire comme un humain") & Prompts clés

**Le topo :** Les textes générés par IA ont des « tics » reconnaissables — certains mots reviennent sans arrêt (« plonger », « dans un monde où… », l'usage abusif du tiret long —). Deux approches existent pour corriger ça : les **humanizers** (des outils qui réécrivent ton texte généré pour lui enlever cette « saveur IA ») et la méthode manuelle (varier la longueur des phrases, ajouter tes propres exemples vécus). Attention : depuis la mise à jour de Turnitin (le logiciel anti-plagiat utilisé par les écoles) d'août 2025, les textes passés par un humanizer sont parfois détectés *encore plus facilement* — donc une vraie réécriture reste souvent plus sûre qu'un simple passage dans un outil automatique.

**Palmarès du moment**

| Rang | Outil | Pourquoi il brille |
|---|---|---|
| 1 | **Walter Writes** | Le seul qui combine un bon score de contournement de la détection ET une qualité d'écriture qui reste naturelle à la lecture. |
| 2 | **GPTInf** | Le champion du contournement pur (90,7 % selon les tests), mais l'offre gratuite plafonne à 300 mots à la fois. |
| 3 | **StealthWriter** | Le plus radical en contournement (96,2 %), gratuit, mais au prix d'une grammaire parfois bancale — à relire absolument. |

> 💡 **Prompt clé à retenir** pour sonner moins « IA » quand tu écris toi-même avec un assistant :

> « Réécris ce texte comme si tu l'expliquais à un collègue autour d'un café : varie la longueur des phrases, évite les formules du genre "il est important de noter que", n'utilise aucun tiret long, et ajoute un exemple concret tiré de mon secteur. »

*Tarification (convertie en CAD) :*

| Outil | Prix US annoncé | Prix en CAD |
|---|---|---|
| Walter Writes | 8 $ US/mois | 11,54 $ CAD/mois |
| GPTInf | 24,99 $ US/mois | 36,04 $ CAD/mois |
| StealthWriter | Gratuit | Gratuit |

---

### 7. Actualités, Tendances & État de la situation

**Le topo :** Si tu veux retenir un seul mot de 2026, c'est **« agentivité »** (ou « agency » en anglais) — d'ailleurs élu mot de l'année par le dictionnaire Merriam-Webster. L'industrie au grand complet pivote des chatbots qui *répondent* vers des agents qui *agissent* : cliquer, magasiner, appeler, remplir des formulaires, tout ça avec une supervision humaine qui devient le vrai goulot d'étranglement. En parallèle, le financement de l'IA explose : en France seulement, 2026 est devenue la 3e meilleure année de l'histoire pour les levées de fonds en technologie, avec 63 % de tous les montants allant directement à des entreprises d'IA.

**Palmarès des tendances à surveiller cette semaine**

| Rang | Tendance | Pourquoi ça compte |
|---|---|---|
| 1 | **Les agents « grand public » gratuits** | Google, Meta et OpenAI se livrent une vraie course pour mettre un agent capable d'agir (magasiner, appeler, réserver) directement entre les mains du public, gratuitement. |
| 2 | **Le financement massif de l'IA européenne** | Mistral AI continue d'attirer des sommes énormes — preuve que l'Europe ne veut pas rater le train de l'IA générative. |
| 3 | **La gouvernance des agents (qui approuve quoi ?)** | Avec des dizaines de milliers d'agents tournant en parallèle dans certaines entreprises, la vraie question 2026 n'est plus technique mais organisationnelle : qui dit « oui, vas-y » ? |

---

## SECTION 2 : NOUVEAUTÉS DE LA SEMAINE

### 1. Création Multimédia (Vidéo, Image & Audio)

- **Seedance 2.6 vs Kling 4.5 Preview — la bataille 4K contre durée :** ByteDance pousse Seedance 2.6 jusqu'en 4K avec une profondeur de couleur 10 bits (un affichage plus riche en nuances de couleurs), tandis que Kling 4.5 Preview mise sur des clips de 45 secondes avec des dialogues synchronisés sur les lèvres dans des dizaines de langues — y compris un changement de langue *en pleine scène*, un vrai tour de force.
- **PixVerse V7 prend la tête des classements :** lancé cette semaine, PixVerse V7 s'est classé premier en génération texte-vers-vidéo sur le palmarès indépendant Artificial Analysis du 15 décembre, grâce à une nouvelle architecture (« Omni-One ») qui traite texte, image, vidéo et audio ensemble plutôt que par modèles séparés, et une optimisation de calcul qui évite jusqu'à 99 % des calculs inutiles sur les longues vidéos.
- **FLUX MCP change sa tuyauterie :** Black Forest Labs a reconfiguré son serveur FLUX MCP (un protocole qui permet à un agent IA comme Claude ou ChatGPT d'appeler directement un générateur d'images/vidéos) le 17 décembre. Les générations passent maintenant par un système de crédits organisationnels plutôt que l'ancien flux — à surveiller si tu utilises FLUX 3.1 Image ou Vidéo via un agent connecté.
- **Meta pousse fort sur la vidéo générative :** plusieurs démonstrations attribuées à Meta autour de la génération d'images et de vidéos ont circulé cette semaine — à confirmer officiellement, mais le signal est clair : Meta veut sa place dans la course vidéo.

### 2. Développement, Codage & Intégrations

- **JetBrains redéfinit complètement sa stratégie d'IDE :** après 26 ans à bâtir des éditeurs de code, JetBrains admet que les développeurs ouvrent de moins en moins leur IDE — l'IA fait le gros du travail, et l'humain ne fait que réviser. Leur réponse : apporter « l'intelligence du code » directement aux agents, peu importe où ils tournent.
- **JetBrains Kite débarque dans Slack :** un agent IA qui travaille directement dans les fils de discussion Slack — tu le mentionnes (« @Kite »), il enquête sur un bogue, écrit un correctif et ouvre une demande de fusion (pull request). Son « cerveau » utilise Grok pour décider quel agent (Junie, Claude Code ou Codex) délègue le vrai travail de codage.
- **Claude Ship d'Anthropic :** une nouvelle solution agentique qui relit, vérifie et valide elle-même les changements de code produits par d'autres agents — avec de moins en moins d'humains dans la boucle de révision.

### 3. Plateformes de Paiement (Merchant of Record) pour vendre par abonnement

Aucune plateforme n'a annoncé de nouveau support ou interface en français cette semaine précisément — mais quelques signaux utiles pour un vendeur québécois à surveiller :

- **Le vrai coût d'un MOR se précise :** Gigapay publie sa grille — 279 € par mois plus 4,9 % par versement (soit environ 429,83 $ CAD/mois plus 4,9 %), rappelant qu'un MOR facture presque toujours un abonnement ET un pourcentage, rarement un seul des deux.
- **Le débat Stripe vs MOR continue de brasser la communauté francophone internationale :** sur TabNews (communauté brésilienne), des entrepreneurs SaaS discutent exactement de la même question qu'un Québécois se pose — garder Stripe et gérer soi-même les taxes, ou passer à un MOR type Paddle/Polar pour déléguer la paperasse fiscale. Bon rappel que cette décision ne se prend pas à la légère, peu importe où tu es dans le monde.

### 4. Productivité & Recherche

- **Les chouchous de Product Hunt cette semaine :** Buffy (un assistant personnel gratuit et illimité, financé par la pub, qui réserve des tables et magasine pour toi avec ton accord à chaque paiement) a pris la première place, suivi de Bond (qui rassemble tes courriels, messages et notes de réunion en une liste de tâches priorisée).
- **« Skydive » d'OpenAI :** ChatGPT sur Mac peut maintenant littéralement cliquer et taper au clavier à ta place — une tâche qui prenait 11 minutes en prendrait environ 2, selon OpenAI, avec une pause de sécurité avant d'envoyer un message ou de supprimer un fichier.
- **Étude BCE (Banque Centrale Européenne) du 9 décembre :** 56 % des travailleurs européens qui utilisent l'IA disent accomplir plus de tâches, mais les gains de productivité restent inégaux — l'IA seule ne garantit rien sans une vraie adaptation des façons de travailler.

### 5. Agents & Création d'automatisations

- **L'agent Gemini de Google fait peau neuve (3e refonte en 7 mois) :** il peut maintenant passer des appels téléphoniques, magasiner en ligne, surveiller des prix et se connecter à des sites web — gratuit aux États-Unis, au Canada, en Australie et en Corée du Sud, avec une extension prévue ailleurs début 2027. Bonne nouvelle pour nous : **le Canada est dans la première vague.**
- **Les chiffres d'Anthropic donnent le vertige :** environ 43 000 agents Claude tournent en simultané pour 5 300 employés — soit presque 8 agents par personne — et une seule équipe a généré 61 435 demandes d'approbation humaine en une seule journée.
- **Muse de Meta s'étend :** l'assistant IA de Meta débarque en bêta sur les lunettes connectées aux États-Unis, et une version entreprise est prévue pour le premier semestre 2027.
- **DeepSeek V4.1 Flash :** selon ses propres tests, ce modèle chinois ouvert talonne Claude Opus 5.5 en programmation (mais reste loin derrière en mathématiques), pour une fraction du prix — à surveiller dans le contexte d'un projet de loi américain sur les modèles « ouverts » téléchargeables.

### 6. Écriture naturelle ("Écrire comme un humain") & Prompts clés

- **Nouveau prompt viral pour « auto-diagnostiquer » un texte généré par IA :** demander directement à ChatGPT ou Claude de scanner son propre brouillon avec une liste de mots trop utilisés, avant publication — un test rapide, mais imparfait puisque le modèle a tendance à être indulgent envers ses propres tics.

> **Prompt clé à essayer cette semaine :**
> « Analyse ce texte et liste chaque mot ou tournure typique d'un texte généré par IA (ex. : "plonger", "il est essentiel de", tirets longs). Pour chacun, propose une reformulation plus naturelle, comme si je l'avais écrite moi-même en discutant avec un ami. »

- **Rappel important :** depuis la mise à jour Turnitin d'août 2025, les textes passés par un « humanizer » sont parfois repérés plus facilement qu'un simple texte IA non retouché — la vraie réécriture de structure (pas juste de vocabulaire) reste la méthode la plus fiable.

### 7. Actualités, Tendances & État de la situation

- **Mistral AI lance « NemoChonk » :** deux semaines après Mistral Large 4, la pépite française dévoile deux nouveaux modèles de la famille « Mistral 5 », surnommés NemoChonk, annoncés le 17 décembre par le PDG Arthur Mensch.
- **Mistral emprunte plutôt que de lever des fonds :** 229 millions d'euros (environ 352,9 millions $ CAD) en dette bancaire, avec six banques prêteuses (BNP Paribas, Crédit Agricole, Natixis, HSBC, La Banque Postale, Bpifrance) et une garantie de l'État français couvrant la moitié du prêt (114,5 M€, soit environ 176,4 millions $ CAD).
- **Une semaine record pour la French Tech :** 2026 devient la 3e meilleure année de l'histoire pour les levées de fonds technos françaises, avec 63 % des montants allant à des entreprises d'IA. White Circle (supervision d'IA) mène le bal cette semaine avec 55 M€ (environ 84,7 millions $ CAD) levés.
- **Mot de l'année 2026 selon Merriam-Webster :** « agency » (agentivité, ou la capacité d'un système à agir par lui-même) — un symbole clair de là où s'en va l'industrie complète pour l'année à venir.