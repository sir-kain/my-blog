---js
const title = "Réalisations";
const description = "Études de cas : conception et architecture de plateformes numériques pour le service public au Sénégal, reprise de projets legacy pour des clients européens.";
const eleventyNavigation = {
	key: "Réalisations",
	order: 2
};
---
# Réalisations

Pour chaque projet : le problème de départ, ce que j'ai conçu, et les décisions qui comptent. Le code n'est que la dernière étape.

## Études de cas

### Un socle d'outils communs pour le Ministère de la Fonction publique

<p class="cas-meta">Ministère de la Fonction publique, Sénégal · 2026 · Architecte et développeur principal · Go, OpenID Connect (Ory Hydra), LiveKit, ONLYOFFICE, Matrix, GlitchTip, Docker, Traefik</p>

**Le problème.** Chaque application du ministère avait besoin des mêmes briques : connecter les agents, organiser une visio, éditer un courrier à plusieurs, suivre les erreurs. Les refaire dans chaque projet coûte cher et disperse les données.

**Ce que j'ai conçu.** Une plateforme d'outils mutualisés, hébergés par le ministère et intégrables dans n'importe quelle application par une simple iframe :

- **FP-identité** : connexion unique des agents en OpenID Connect, avec code à usage unique par e-mail ou SMS ;
- **FP-visio** : visioconférence ;
- **FP-word** : édition de documents Word à plusieurs ;
- **FP-monitoring** : suivi des erreurs de toutes les plateformes ;
- **FP-chat** : messagerie des agents ;
- **FP-Bot**, en prototype : un assistant qui répond aux questions sur les textes et la carrière des agents, en citant ses sources, avec un modèle d'IA qui tourne sur place.

**Les décisions clés.**

- **Assembler des briques open source éprouvées plutôt que tout réécrire.** Ory Hydra (certifié OpenID) porte le protocole de connexion, LiveKit la visio, ONLYOFFICE l'édition, Matrix le chat, GlitchTip le suivi d'erreurs. Mon code se concentre sur ce qui est propre au ministère.
- **Garder les données au ministère** : tout est auto-hébergé, y compris le modèle d'IA de l'assistant.
- **Un socle commun pour tous les services** (configuration, administration, charte graphique, protection contre le clickjacking), dans un seul dépôt. Un nouvel outil hérite de tout cela dès le premier jour.
- **Une mise en production reproductible** : chaque service se livre par une étiquette Git, via GitHub Actions.

**Où on en est.** La visio, l'édition de documents et le suivi des erreurs sont en production. La connexion unique et le chat sont en ligne. L'assistant est encore en local.

### FP-Services : un moteur de workflow configurable pour les démarches administratives

<p class="cas-meta">Ministère de la Fonction publique, Sénégal · 2026 · Architecte et développeur principal · Laravel, Filament, PostgreSQL, Astro, React</p>

**Le problème.** Chaque démarche administrative (dépôt d'un dossier, traitement, validation d'un courrier, réponse à l'usager) est d'habitude codée à la main, application par application. Ajouter une démarche veut alors dire lancer un nouveau projet.

**Ce que j'ai conçu.** Un moteur où **une démarche est une configuration, jamais du code** : type de demande, formulaire versionné, pièces à fournir, circuit de validation par stations, modèles de lettre. L'usager dépose son dossier sur un portail, les agents le traitent dans un back-office, et le circuit aboutit à une lettre délivrée en PDF.

**Les décisions clés**, chacune écrite dans un dossier de décision (plus de 40 ADR) :

- **Un monolithe modulaire** découpé en neuf domaines métier (organisation, circuit, dossier, commission…) plutôt que des microservices : plus simple à exploiter pour une petite équipe, sans mélanger les responsabilités.
- **Un modèle de données de 37 tables**, avec des formulaires stockés en JSON (jsonb) plutôt qu'un modèle EAV difficile à interroger.
- **L'intégrité garantie par la base de données**, pas seulement par le code.
- **Un journal d'audit en ajout seul**, et le masquage des identités selon le rôle, appliqué côté serveur.
- **La réutilisation du socle d'outils** du ministère pour la connexion, les modèles de lettre, la visio des commissions et le suivi des erreurs.

**Où on en est.** En conception et en développement, sans mise en production pour l'instant. C'est aussi le sujet de mon mémoire de Master 2, avec un premier cas réel à la division DACED du ministère.

### Bewi : reprendre et faire évoluer un gros projet legacy

<p class="cas-meta">Client de TheCodingMachine (Paris), à distance · 2022 – 2026 · Lead technique · Symfony, Vue.js</p>

**Le problème.** Une application ancienne et volumineuse, qui doit continuer à évoluer sans être réécrite.

**Mon rôle.** En tant que lead, je portais les choix techniques, la revue de code et la coordination de l'équipe : stabiliser l'existant, puis le faire évoluer par étapes.

### e-senegal.sn : le portail national des démarches en ligne

<p class="cas-meta">Sénégal Numérique (ex-ADIE) · 2020 – 2022 · Développeur front-end · HTML/CSS, Nuxt (Vue.js), AWS</p>

Portail national des démarches administratives en ligne, d'abord lancé sous le nom Sénégal Services, aujourd'hui [e-senegal.sn](https://e-senegal.sn). Le back-end était un travail d'équipe ; le front-end, je l'ai construit seul en partant d'une page blanche, en environ trois mois : intégration de la maquette en HTML/CSS à la main, puis passage à Nuxt pour la partie dynamique. J'ai aussi travaillé sur le déploiement sur AWS.

En août 2024, une internaute a partagé sur X une page du portail. J'ai répondu « J'ai build ce site de A à Z » : [le post](https://x.com/_sir_kane/status/1829916996718252103) a dépassé les 100 000 vues. La meilleure preuve qu'un service public bien conçu, les gens s'en servent.

### Cloud Resource Manager : provisionner de l'AWS depuis une interface web

<p class="cas-meta">Projet d'examen · 2026 · Laravel, Filament, Terraform, GitLab CI/CD, AWS</p>

Une application qui crée et supprime des ressources AWS (EC2, S3, RDS) sans passer par la console. L'idée d'architecture : l'application ne touche jamais AWS directement, elle **déclenche un pipeline CI/CD** qui exécute Terraform. L'infrastructure reste décrite en code et chaque action est tracée. [Lire le retour d'expérience](/blog/examcloud/).

## Autres projets

- **GIRAFE et e-Service** (Ministère de la Fonction publique, depuis 2022) : évolution du système de gestion des agents de l'État (microservices Java, Angular) et des démarches en ligne des agents.
- **MET et Atlas Blue** (clients de TheCodingMachine, 2022 – 2026) : développement full-stack Symfony / Vue.js.
- **PGDE** (Ministère de la Fonction publique, stage, 2018) : plateforme où les candidats déposent en ligne leur demande d'emploi dans la fonction publique, avec un back-office et des statistiques. Symfony, Sonata Admin.
- **CMSFP** (Centre médico-social de la Fonction publique, stage, 2018) : dossier patient avec consultations, ordonnances, examens, pharmacie et impression en PDF. Symfony.
- **Cargovizion** (2024) : application de suivi de conteneurs maritimes, qui a aussi fait l'objet de mon mémoire de licence.
- **CoinAfrique** (2018 – 2020) : lead front-end d'une plateforme de petites annonces présente dans plusieurs pays d'Afrique.

## Open source

- **[vscode-mediaplayer](https://github.com/sir-kain/vscode-mediaplayer)** : extension VS Code pour écouter podcasts et musique depuis l'éditeur, plus de 7 000 téléchargements.
- Contributions à **Symfony** et **Doctrine**.
- Mes autres projets sont sur [GitHub](https://github.com/sir-kain).
