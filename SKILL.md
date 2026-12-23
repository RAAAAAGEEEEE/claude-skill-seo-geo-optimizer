---
name: seo-geo-optimizer
description: >
  Audite puis corrige, dans le code d'un site, sa visibilité dans Google
  (AI Overviews, AI Mode, Discover) et dans les moteurs de réponse IA
  (ChatGPT, Claude, Perplexity, Gemini, Copilot, Mistral) : accès réel des
  crawlers (robots.txt, blocage CDN ou pare-feu, Cloudflare ou Vercel), indexabilité, sitemap, canonical,
  hreflang, JSON-LD, maillage interne et cocon, glossaire, journaux serveur,
  Core Web Vitals, Search Console opérée par l'agent (sitemaps, inspection
  d'URL), découverte des nouvelles URL (sitemap, WebSub, IndexNow), robots
  malveillants et faux trafic (scanners en 444, real_ip derrière Cloudflare,
  statistiques sans trafic interne ni robots), contenu utile de Google pour un
  petit site (pages ville et métier, auteur visible, contenu de masse). Audit complet en une commande,
  rapport daté, diff dans le temps, planifiable ; chaque recommandation porte
  une source datée et une étiquette ESTABLISHED, SUPPORTED ou CLAIMED. À
  utiliser pour « auditer le SEO/GEO », « pourquoi mon site n'est pas cité
  par ChatGPT », « vérifier robots.txt, sitemap, schema, maillage »,
  « quels bots viennent vraiment », « planifier un audit SEO ». Ne fait ni
  prospection ni outreach (skill compagnon `seo`).
license: MIT
compatibility: Python 3.10+ (bibliothèque standard). bash et curl pour deux scripts. Accès réseau sortant vers le site audité. Conçu pour Claude Code ; les scripts s'exécutent aussi seuls.
metadata:
  author: Anto1nx
  version: "2.11.1"
  repository: https://github.com/RAAAAAGEEEEE/claude-skill-seo-geo-optimizer
---

# SEO / GEO Optimizer

Version 2.11.1 (deux fausses alertes corrigées : AggregateOffer validé avec lowPrice et priceCurrency, redirection selon la langue du navigateur notée sans P1), 2.11.0 (guide des liens internes Semrush du 2026-09-10, lu le 2026-11-11 : navigation visible sans JavaScript), 2.10.0 (retours de terrain du 2026-11-10 : `references/retours-terrain-2026-11.md`), connaissances revues le **2026-11-08** (praticiens Paul Vengeons et Laurent Bourrelly, domaines à mot-clé exact et réseaux de sites, délais cités par Google), puis le **2026-11-05** (confiance et hygiène : HTTPS, en-têtes, security.txt, sameAs, lastmod qui suit le vrai changement, d'après deux rapports RoastMyUrl), puis le **2026-11-04** (robots malveillants et faux
trafic, contenu utile de Google mis à jour le 2026-10-05), puis le **2026-10-29**
(Vercel, agents, Google, signaux d'usage), découverte des URL et Search Console le **2026-09-30**
(historique :
[CHANGELOG.md](CHANGELOG.md)). Au-delà de 3 mois, revérifier toute
affirmation datée avant de la ressortir.

## Principe
Google dit lui-même que l'optimisation pour ses fonctions IA « reste du
SEO ». Les autres moteurs de réponse s'appuient eux aussi sur des index de
recherche. L'ordre ne se négocie pas :
**accès → indexation et extrait autorisé → contenu dans le HTML → preuves
vérifiables → balisage exact → performance**. Un site que les crawlers ne
peuvent pas lire a un plafond de zéro. Tout ce qui peut tourner sans humain
passe par `scripts/run_audit.py`. Le jugement et les décisions produit
restent humains.

## Deux règles dures (Antoine, 13/11/2026, après la chute de vuntum.com du 26/10)
1. **Jamais de page vide ou quasi vide envoyée à Google.** Une page sans
   contenu propre (fiche sans données, liste vide, gabarit répété, page en
   attente) est en `noindex` et absente du sitemap tant qu'elle n'a pas de
   contenu utile. Le système de contenu utile de Google juge le site entier :
   des centaines de pages vides font baisser aussi les bonnes pages. Contrôle
   mécanique avant chaque mise en ligne : le sitemap ne contient que des URL
   dont le texte principal dépasse un seuil (à fixer par projet, 150 mots par
   défaut) ; échec = mise en ligne refusée.
2. **Vérifier les sanctions manuelles à chaque audit.** Search Console >
   « Sécurité et actions manuelles » > « Actions manuelles » (et « Problèmes
   de sécurité »). L'API Search Console ne les expose pas : lecture dans le
   navigateur de l'agent, capture datée dans le rapport. « Aucun problème
   détecté » = chute algorithmique (contenu utile, mise à jour principale),
   pas une sanction : on corrige la qualité, pas de demande de réexamen.

## Périmètre
- **Dans** : audit et modification du site courant (code, templates,
  robots.txt, sitemap, meta, JSON-LD, en-têtes, maillage interne), mesure via
  APIs gratuites, audit planifié.
- **Hors** : prospection, netlinking, digital PR, outreach → skill `seo`
  ([citation-engine-skill](https://github.com/RAAAAAGEEEEE/citation-engine-skill),
  commande `/seo`). Rédaction des pages planifiées → skill `redaction`. Production
  massive de contenu → jamais (scaled content abuse).
- Sur un même projet : ce skill d'abord, `/seo` ensuite.

## Quand l'utiliser
- audit SEO/GEO, ou site absent des réponses IA ;
- doute sur robots.txt ou le CDN ;
- migration, ajout de schema, préparation d'un lancement ;
- revue d'un `llms.txt`/RSL ;
- maillage interne ou cocon sémantique ;
- glossaire ou lexique (créer, auditer, lier) ;
- choix des formats de contenu à publier (comparatif, guide d'achat, test,
  fiche technique, données originales, tutoriel…) ;
- journaux serveur : quels crawlers viennent vraiment ;
- nouvelles pages publiées à faire découvrir (Google, Bing et les moteurs
  branchés sur IndexNow), pages non indexées ;
- suivi planifié d'un site.

Pas pour rédiger : la prose en français (articles, pages, fiches) relève
du skill `redaction`, la structure d'une page de vente de `copywriting`.

## Entrées et sorties
- **Entrée** : l'URL du site ; le dépôt du site si des corrections sont
  demandées. Les accès optionnels (PageSpeed, CrUX, Search Console, IndexNow)
  passent **uniquement** par des variables d'environnement
  ([docs/CONFIGURATION.md](docs/CONFIGURATION.md)).
- **Sortie** : `<out-dir>/<hôte>/audit_<AAAAMMJJTHHMMSSZ>.md` et `.json`,
  avec un plan P0/P1/P2 ; `diff_<date>.md` quand un rapport précédent
  existe ; un sitemap proposé et la liste des URLs pour IndexNow quand ils
  s'appliquent.

## Procédure (PLAN → FIX → VERIFY)

1. **Audit automatique**, `python scripts/run_audit.py --site <url> --out-dir <dossier>`.
   - Code de sortie : 0 = aucun P0, 1 = au moins un P0, 2 = accueil
     injoignable (ne rien conclure).
   - Lire en premier les modules `skipped` et `error` : un module absent
     n'est pas un module OK.
   - Détail des étapes : [docs/USAGE.md](docs/USAGE.md).
2. **Explorer** le dépôt : stack, rendu (SSR ou JS client), génération de
   robots.txt, du sitemap, du head/meta, du JSON-LD, des redirections, des
   pages d'erreur et des menus (origine des liens de navigation).
3. **Compléter** avec [checklist.md](references/checklist.md) : réglages de
   comptes, jugement éditorial, carte de la demande et définition canonique
   ([french-practitioners.md](references/french-practitioners.md)).
   - Vocabulaire propre au site (sigles, termes techniques) : proposer un
     glossaire. `glossary_check.py suggest` liste les candidats, `audit`
     contrôle un glossaire existant et ses occasions de liens
     ([glossary.md](references/glossary.md)).
   - Journaux serveur fournis : `crawler_logs.py` (crawlers réels,
     usurpations, 5xx, couverture du sitemap)
     ([automation.md](references/automation.md)).
   - **Planification de contenu** (nouvelles pages, refonte éditoriale) :
     partir de la carte de la demande, puis choisir un format par
     intention avec la table de décision par type de site
     ([content-formats.md](references/content-formats.md)). Un format ne
     se publie que si le site détient la preuve qu'il exige (test réel,
     donnée propre, source datée). Jamais une page par variante de requête.
   - **Mots-clés sous-exploités d'une niche** :
     [keyword-research.md](references/keyword-research.md) ; la matrice de
     suggestions et la lecture de SERP précèdent le choix des formats.
     Tests manuels de praticiens (test d'ouverture, quick wins, faisabilité
     de la SERP, registre des modifications) : même fichier, section
     « Compléments de praticiens », tous CLAIMED.
   - **Proposition d'acheter des domaines à mot-clé exact, de multiplier
     les sites par requête ou promesse de classement en quelques jours** :
     [exact-match-domains.md](references/exact-match-domains.md). Ne jamais
     le recommander ; la décision d'achat revient au propriétaire.
4. **PLAN** : reprendre le plan P0/P1/P2 du rapport. Un constat CLAIMED
   (maillage de praticien, seuils) reste P2. **Attendre le GO** avant de
   coder.
5. **FIX** par lots, un diff à la fois. Les décisions produit restent au
   propriétaire : exposer les options, **ne pas trancher**. Exemples :
   - ouvrir ou fermer des crawlers, opt-out IA Google ;
   - migrer des URLs, désindexer ;
   - restructurer une rubrique en cocon ;
   - soumettre à IndexNow.
6. **VERIFY** : relancer `run_audit.py`. Le `diff_*.md` doit montrer les
   constats résolus. Lancer `validate_schema.py` sur tout JSON-LD touché, et
   `python -m unittest discover -s tests` si un script du skill a changé.
   Pas de « terminé » sans sortie de script.
7. **Planifier** si le propriétaire le demande : cron, Planificateur de
   tâches Windows ou tâche Claude Code
   ([docs/USAGE.md](docs/USAGE.md#planifier-laudit)). La création de la
   tâche est une configuration persistante : **confirmation requise**.

## Mode « hygiène » (robots malveillants, faux trafic, contenu utile)
À lancer en plus de l'audit pour tout site en production, surtout derrière Cloudflare ou avec des
pages ville et métier. Méthode : [bot-traffic-hygiene.md](references/bot-traffic-hygiene.md) (B1 à B14)
et [helpful-content-small-site.md](references/helpful-content-small-site.md) (H1 à H11).
1. `python scripts/hygiene_check.py probes --site <url>` : un `closed` est le bon verdict pour un
   chemin de scanner ; un robot d'aperçu ou de recherche qui n'est pas `ok` est un P1.
2. Si le propriétaire fournit un journal : `hygiene_check.py logs <journal> --internal-ip <ip>`,
   puis `crawler_logs.py` pour les faux robots. Sans journal ni adresse interne : « non mesuré ».
3. `python scripts/hygiene_check.py content --site <url>` : doublons de pages ville, auteur, rafales.
4. Réglages que seul le tableau de bord montre (Bot Fight Mode, « Block AI bots », politique des robots
   IA) : les lister au propriétaire, ne rien activer. Pare-feu d'origine, nginx, fail2ban : décision et
   application du propriétaire.

## Mode « découverte des URL » (après chaque publication, ou chaque jour)
Faire découvrir les nouvelles pages sans navigateur, avec les accès du
propriétaire. Méthode et sources : [url-discovery.md](references/url-discovery.md).
1. **Accès** : si Search Console n'est pas encore branchée, donner au
   propriétaire le tutoriel numéroté de [gsc-access.md](references/gsc-access.md)
   (compte de service ajouté comme Propriétaire, clé hors dépôt, jamais
   affichée). Vérifier avec `python scripts/search_console.py sites`.
2. **Lecture seule d'abord** :
   `python scripts/url_discovery.py --site <url> --gsc-site <propriété> --inspect 50`.
   Lire les étapes `skipped`/`error`, puis les constats : `Sitemap:` absent
   de robots.txt, `lastmod` inexploitable, sitemap non soumis, flux sans hub
   WebSub, nouvelles pages non liées depuis l'accueil. Les correctifs sur le
   site suivent PLAN → FIX → VERIFY.
3. **Annonce** (action externe, accord du propriétaire) : même commande avec
   `--submit` : sitemap re-soumis par l'API s'il a changé, hub WebSub
   notifié, IndexNow des URL changées. Jamais l'Indexing API de Google
   (JobPosting et BroadcastEvent seulement), jamais le ping sitemap (404
   depuis 2023).
4. **Non indexées** : rapport par catégorie (`unknown_to_google`,
   `discovered_not_crawled`, `crawled_not_indexed`, blocages du site). Une
   page bloquée par le site se corrige, elle ne se soumet pas.
5. **Bonus optionnel** : demande d'indexation manuelle de quelques URL
   `to_request` (environ 10 par jour), dans le navigateur de l'utilisateur
   via Claude in Chrome, avec la méthode de
   [url-discovery.md](references/url-discovery.md#bonus--demande-dindexation-manuelle).
   Jamais de saisie d'identifiant, jamais de CAPTCHA.
6. **Planifier** (accord requis, `--submit` compris) :
   [url-discovery.md](references/url-discovery.md#mode-planifiable-tâche-quotidienne).

## Les leviers (détail dans les références)

| Levier | À retenir | Référence |
|---|---|---|
| Accès crawlers | Rôles : engine, search, user, training, token. `Google-Extended` et `Applebot-Extended` ne sont que des jetons ; `Google-Extended` couvre aussi le grounding de l'app Gemini, donc le refuser retire le site de ses réponses (2026-10-15). Plusieurs fetchers « utilisateur » ignorent robots.txt. Depuis le 2026-09-15, Cloudflare bloque par défaut Training et Agent sur les pages avec publicité. | [ai-crawlers.md](references/ai-crawlers.md), [cloudflare-ai-access.md](references/cloudflare-ai-access.md) |
| Hébergeurs statiques (Vercel) | Pare-feu Vercel : règles « AI Bots » et « Bot Protection » inactives par défaut, tous plans ; « AI Bots » sur Deny bloque les robots de citation même si robots.txt les autorise (mode Log pour observer) ; moins fiable derrière un proxy inverse. Observabilité : CLAIMED, à reconfirmer. | [cloudflare-ai-access.md](references/cloudflare-ai-access.md#vercel-ajouté-le-2026-10-29) |
| Google IA | AI Overviews et AI Mode sont en France depuis le 2026-07-22. Conditions : page indexée, extrait autorisé, réglage Search Console « Search generative AI » sur Inclure. Les rapports IA donnent les impressions seulement. Contenu assisté par IA : vérifier titres, méta, schéma et alt, indiquer la méthode (2026-10-01). | [google-ai-features.md](references/google-ai-features.md) |
| Technique / on-page | Une URL inconnue répond 404, jamais 5xx. Un déplacement définitif passe par 301/308. Pas de doublon de langue. Un canonical sur chaque page. Le contenu est dans le HTML initial. | [audit-framework.md](references/audit-framework.md) |
| Maillage / cocon | Google : `<a href>`, au moins un lien vers chaque page importante, ancres descriptives, aucun nombre idéal de liens. Cocon, liens contextuels et profondeur ≤ 3 : méthodes de praticiens, CLAIMED ; Vengeons et Bourrelly (lectures du 2026-11-08) : même fichier, section dédiée, avec leurs divergences et ce qui n'entre pas. | [french-practitioners.md](references/french-practitioners.md) |
| Schema | Rich results FAQ supprimés le 2026-05-07. Dataset ne sert qu'à Dataset Search. `WebSite` porte le nom du site. Pas d'étoiles auto-attribuées, aucun schema « spécial IA ». Gabarits Person + WebSite + Service / SoftwareApplication pour un portfolio. | [schema-templates.md](references/schema-templates.md) |
| Contenu citable | Preuves vérifiables (chiffres, sources, dates), fraîcheur réelle, structure lisible, pas de découpage artificiel. | [evidence.md](references/evidence.md) |
| Formats de contenu | Google ne favorise aucun format en soi : il récompense l'information originale, l'expérience de première main et les sources claires. Tests, comparatifs et classements relèvent du reviews system. FAQ : texte visible oui, rich result non. Les parts de citation par format viennent d'études de vendeurs (CLAIMED), varient selon l'intention et le moteur, et se contredisent. | [content-formats.md](references/content-formats.md) |
| Recherche de mots-clés sans outil payant | Suggestions en matrice, lecture de SERP, Trends, Search Console. Aucun volume fiable et gratuit : signaux relatifs croisés. Une page par intention, preuve propre exigée, publication par lots. Scaled content abuse et doorway abuse : ESTABLISHED (Google, 2024-03-05). | [keyword-research.md](references/keyword-research.md) |
| E-E-A-T / éditeur | Pas un facteur de classement en soi. Auteur désambiguïsé (`author.url`), politiques éditoriales exactes. | [eeat-news.md](references/eeat-news.md) |
| Performance | LCP ≤ 2,5 s, INP ≤ 200 ms, CLS ≤ 0,1, au p75 terrain (CrUX). | [audit-framework.md](references/audit-framework.md#vitesse--core-web-vitals) |
| Indexation | Google : sitemap exact (lastmod vrai), déclaré dans robots.txt et soumis par l'API Search Console ; flux avec WebSub ; lien depuis l'accueil. Ping sitemap mort depuis 2023. Indexing API interdite hors JobPosting/BroadcastEvent. IndexNow pour Bing et les autres, **clé à la racine**. | [indexing-rules.md](references/indexing-rules.md), [url-discovery.md](references/url-discovery.md) |
| Glossaire | Utile pour le SEO si chaque définition est originale et liée depuis les articles (ESTABLISHED, règles générales). Effet sur les citations IA : non démontré. `DefinedTerm` : aucun rich result. | [glossary.md](references/glossary.md) |
| Automatisation | Mesurer, détecter, préparer : oui. Publier du contenu, des liens ou du balisage sans relecture : non (spam policies). Pas de suivi de citations par grounding Gemini ni par scraping de Google (conditions). | [automation.md](references/automation.md) |
| Signaux « pour l'IA » | llms.txt, RSL, aipref, Content Signals : aucun fournisseur ne s'engage à les lire. P2 au mieux. | [licensing-signals.md](references/licensing-signals.md) |
| Agents | MCP, API catalog, WebMCP (brouillon du 2026-10-27, `document.modelContext`), A2A 1.0.0 : impact marginal au 2026-10-29. Accessibilité des pages = interface des agents (effet réel CLAIMED). Atlas : arrêt annoncé, CLAIMED, à reconfirmer. | [agent-discovery.md](references/agent-discovery.md) |
| Domaines et réseaux de sites | Google (Starter Guide, maj 2025-12-10) : les mots-clés du nom de domaine ont « hardly any effect ». Plusieurs sites en variantes légères = *doorway abuse* ; sites multipliés pour cacher l'échelle = *scaled content abuse* ; domaines expirés réutilisés = *expired domain abuse* (ESTABLISHED, spam policies maj 2026-08-28). Promesses « n°1 en 10 jours » : CLAIMED. | [exact-match-domains.md](references/exact-match-domains.md) |
| Liens externes | Évaluer, pas acquérir. `sponsored`, `ugc`, `nofollow` sont des indications. Échange de liens ou de classements, même triangulaire : *link spam*. Désaveu : outil avancé, rarement utile. | [backlinks.md](references/backlinks.md), [spam-policies.md](references/spam-policies.md) |
| Robots malveillants, faux trafic | Chemins de scanners coupés en 444 sans toucher aux bons robots ni aux aperçus de lien (WhatsApp, `facebookexternalhit`) ; `real_ip` derrière Cloudflare ; statistiques sans trafic interne ni robots ; pièges : Bot Fight Mode challenge les appels d'API et ne se contourne pas par règle WAF, « Block AI bots » coupe les moteurs IA voulus. `hygiene_check.py probes` et `logs`. | [bot-traffic-hygiene.md](references/bot-traffic-hygiene.md) |
| Contenu utile (petit site) | Page « creating helpful content » mise à jour le 2026-10-05 (section « Main content » : effort, originalité, talent, exactitude). Pages pour des acheteurs précis, jamais de masse, auteur et expérience visibles, pages ville et métier jamais en doublon, rythme que la relecture suit. `hygiene_check.py content`. | [helpful-content-small-site.md](references/helpful-content-small-site.md) |
| Confiance et hygiène | HTTPS, HSTS, nosniff, Referrer-Policy, security.txt, `sameAs` et contact de l'Organization : P2, **aucun effet de classement démontré** (Google : seuls les Core Web Vitals comptent dans « page experience »). Le contrôle qui compte : `lastmod` du sitemap égal au vrai changement de la page (Google, 2023-06-26). Écartés : ai.txt, preload, SRI, CAA, DNSSEC, SPF/DMARC. `trust_check.py`. | [trust-hygiene.md](references/trust-hygiene.md) |
| Local | API GBP : fiche validée depuis 60 jours ou plus, approbation manuelle. | [google-business-profile.md](references/google-business-profile.md) |
| Retours de terrain | Leçons datées de sites réels (noindex, domaines secondaires, images, local). | [retours-terrain-2026-11.md](references/retours-terrain-2026-11.md) |

## Niveaux de preuve
- **ESTABLISHED** : documentation officielle, ou déclaration du fournisseur
  sur son propre produit.
- **SUPPORTED** : étude indépendante avec données.
- **CLAIMED** : vendeur, blog ou praticien, y compris une étude de vendeur à
  méthode publiée.

Un CLAIMED ne fonde jamais seul une priorité : les règles CLAIMED de
`scripts/audit_rules.py` sont P2, et un test le vérifie.

Chaque constat d'audit est marqué **mesuré** (requête HTTP, CrUX, Search
Console), **inféré** (HTML, code) ou **hypothèse**. Détail :
[data-hygiene.md](references/data-hygiene.md).

## Replis et erreurs
- Schema, liens ou contenu injectés en JavaScript : les scripts ne les voient
  pas. Conclure avec un navigateur ou le Rich Results Test, jamais par
  « absent ».
- Accès crawlers : les user-agents sont simulés depuis votre machine. Un 403
  prouve une règle par user-agent. Un 200 ne prouve pas que le vrai bot
  passe. Confirmer dans les journaux ou le tableau de bord CDN.
- Pas de `<main>`/`<nav>` dans le HTML : les contrôles de liens contextuels
  sont désactivés, et le rapport le dit.
- Crawl incomplet (`--max-pages` atteint) : les orphelines et la profondeur
  sont des estimations, et le rapport le dit.
- CrUX sans données = trafic insuffisant, pas un problème de performance.
- PageSpeed sans clé : le quota partagé est souvent épuisé. Fournir
  `PAGESPEED_API_KEY`, sinon le module est `skipped`.
- Pas d'accès Search Console ni Bing Webmaster Tools : le dire, ne pas
  extrapoler une mesure de citation.
- Page en 403 ou rendue en JS lors d'une vérification de source : noter
  « non vérifié ».
- Journal serveur : un crawler sans liste d'IP publiée (Meta, Amazon) reste
  « non vérifiable », jamais « vérifié ». Format non reconnu : code 2.
- Glossaire : `glossary_check.py` n'insère aucun lien et n'écrit aucune
  définition ; il liste, le propriétaire décide.

## Maintenance du skill
Chaque nouvelle trouvaille SEO/GEO (article, test, incident) met à jour le skill dans la même journée, avec sa
source datée et son étiquette ESTABLISHED, SUPPORTED ou CLAIMED, et une ligne dans `CHANGELOG.md`. Ne
s'ajoute que ce qui est réellement nouveau : comparer d'abord à `references/`. Détail : `CONTRIBUTING.md`.

## Sécurité et confidentialité
- Par défaut, uniquement des **GET publics** vers le site audité. Le crawl
  respecte robots.txt et marque une pause entre les requêtes (`--delay`).
- Rien d'autre ne sort sans accès fourni par l'environnement :
  - `PAGESPEED_API_KEY` / `CRUX_API_KEY` : clé en paramètre d'URL vers les
    API Google ;
  - `GSC_SERVICE_ACCOUNT_FILE` (ou `GSC_ACCESS_TOKEN`) : jeton OAuth vers
    Search Console. Portée lecture seule, sauf `submit-sitemap` et
    `url_discovery.py --submit` (portée `webmasters`) ;
  - `--indexnow-submit` : URLs envoyées à api.indexnow.org et partagées
    avec tous les moteurs participants. C'est une **action externe :
    confirmation requise** ;
  - `url_discovery.py --submit` : sitemap soumis à Google, notification
    POST au hub WebSub déclaré par le flux, URLs à IndexNow. **Action
    externe : confirmation requise**, y compris dans une tâche planifiée ;
  - demande d'indexation manuelle (bonus) : clic dans le navigateur de
    l'utilisateur, en son nom. **Accord requis** ; jamais d'identifiant
    saisi, jamais de CAPTCHA résolu.
- `crawler_logs.py` télécharge les listes d'IP publiques des fournisseurs
  (GET, rien n'est envoyé) ; `--no-verify` l'évite. Les IP du journal sont
  des données personnelles : jamais écrites, seulement comptées ou agrégées
  en /24 et /48.
- Les clés ne passent jamais en argument. Elles ne sont jamais affichées ni
  écrites : le rapport est masqué avant écriture, et un test le vérifie.
  Détail : [docs/PRIVACY_AND_SECURITY.md](docs/PRIVACY_AND_SECURITY.md).
- Ce skill ne modifie aucun réglage de compte (Search Console, CDN, GBP) :
  il liste les réglages, et le propriétaire les change. Seules écritures
  Search Console : la soumission de sitemap et, en bonus, la demande
  d'indexation manuelle.

## Exemples d'invocation
- « Audite le SEO/GEO de ce site et propose un plan » → procédure complète.
- « Pourquoi Perplexity ne nous cite jamais ? » → étape 1, puis
  [ai-crawlers.md](references/ai-crawlers.md).
- « Vérifie notre maillage, on veut un cocon » → étape 1, tableau
  « Cocon / silos » du rapport, puis
  [french-practitioners.md](references/french-practitioners.md).
- « Lance cet audit chaque lundi » → étape 7, après confirmation.
- « Je viens de publier 5 articles, fais-les découvrir » → mode découverte :
  lecture seule, puis `--submit` après accord.
- « Quelles pages ne sont pas indexées, et pourquoi ? » →
  `search_console.py inspect` ; catégories et suites dans
  [url-discovery.md](references/url-discovery.md#inspection--quelles-url-ne-sont-pas-indexées).
- « Branche Search Console pour que tu t'en occupes » → tutoriel de
  [gsc-access.md](references/gsc-access.md), puis `search_console.py sites`.
- « Quels contenus publier pour être classé et cité ? » → carte de la
  demande, puis [content-formats.md](references/content-formats.md) ;
  plan soumis au propriétaire.
- « Faut-il un lexique ? » → `glossary_check.py suggest`, puis
  [glossary.md](references/glossary.md) ; décision au propriétaire.
- « Ajoute le schema produit » →
  [schema-templates.md](references/schema-templates.md), puis
  `validate_schema.py`.

## Exemple de sortie
Sortie réelle de `run_audit.py` sur le site de test du dépôt
(`tests/fixtures/site/`, servi sur 127.0.0.1, exécuté le 2026-09-29, sans
aucune clé) :
```
Resultat : P0=0 P1=4 P2=6 ; 7 page(s), 42 requete(s)
  P1 URL du sitemap en noindex (1) [ESTABLISHED, mesuré]
  P1 Page auditée hors 200 (1) [ESTABLISHED, inféré]
  P1 Lien interne vers une URL en erreur (4xx/5xx) (1) [ESTABLISHED, mesuré]
  P1 Page du sitemap sans aucun lien interne entrant (orpheline) (1) [ESTABLISHED, inféré]
  P2 Page indexable quasi vide (risque de soft 404) (4) [ESTABLISHED, inféré]
  P2 Page fille sans lien vers sa page mère (cocon) (1) [CLAIMED, inféré]
  P2 Ancre générique (« cliquez ici », « en savoir plus ») (1) [ESTABLISHED, inféré]
  P2 Page sans lien contextuel sortant (1) [CLAIMED, inféré]
  P2 <a> sans href exploitable (javascript:, absent) (1) [ESTABLISHED, inféré]
  P2 meta description manquante (1) [ESTABLISHED, inféré]
  module ai_access: ran -- 25 crawlers, 0 bloqué(s)
  module crawl: ran -- 7 page(s) récupérée(s), 6/6 URL(s) du sitemap, 0 lien(s) découvert(s) non visité(s)
  module link_graph: ran -- 13 lien(s) interne(s), 1 rubrique(s)
  module pagespeed: skipped -- PAGESPEED_API_KEY absente
  module indexnow: skipped -- variable INDEXNOW_KEY absente
```
L'URL orpheline est `/lonely.html` : présente dans le sitemap, liée par
aucune page. Les problèmes de ce site sont plantés volontairement pour les
tests.

Sortie réelle de `url_discovery.py` sur le même site (exécuté le
2026-09-30, deuxième passage, `--urls` listant `/lonely.html` comme page
publiée, sans aucun accès ; extrait) :
```
  changes: ran -- 1 nouvelle(s), 0 modifiee(s), 0 retiree(s) ; 1 en attente d'annonce
  linking: ran -- 0/1 nouvelle(s) URL liee(s) depuis l'accueil
  search_console: skipped -- propriete absente (--gsc-site ou GSC_SITE)
  indexnow: skipped -- variable INDEXNOW_KEY absente
  P1 Nouvelle(s) page(s) sans lien depuis l'accueil ni une page de rubrique fournie : ajouter un lien <a href> (bloc « derniers articles », rubrique) (1)
  P2 5 URL(s) sans lastmod : la modification ne peut pas etre signalee
```

## Livrables
- Le rapport `audit_*.md` + `.json` de `run_audit.py`, et `diff_*.md` au
  passage suivant.
- `CHANGELOG_GEO.md` dans le projet audité : chaque modification et son but.
- La sortie de `validate_schema.py` avant de clore une tâche schema.

## Scripts
| Script | Rôle | Accès requis |
|---|---|---|
| [run_audit.py](scripts/run_audit.py) | **Point d'entrée** : audit complet, plan priorisé, correctifs sûrs, diff | optionnel (env) |
| [diff_reports.py](scripts/diff_reports.py) | Évolution entre deux rapports ; sortie 1 si un P0 apparaît | aucun |
| [check_ai_access.py](scripts/check_ai_access.py) | robots.txt (RFC 9309) + accès HTTP par crawler vs navigateur | aucun |
| [generate_report.py](scripts/generate_report.py) | Rapport sur une liste d'URLs choisie | optionnel |
| [validate_schema.py](scripts/validate_schema.py) | JSON-LD vs exigences Google, types retirés, avis auto-attribués | aucun |
| [generate_sitemap.py](scripts/generate_sitemap.py) | sitemap.xml conforme + robots.txt (`--ai-policy open\|search-only`) | aucun |
| [indexnow_submit.py](scripts/indexnow_submit.py) | IndexNow avec contrôle de la clé et de sa portée | `INDEXNOW_KEY` |
| [pagespeed.py](scripts/pagespeed.py) | PageSpeed Insights : labo + terrain | `PAGESPEED_API_KEY` |
| [crux_report.py](scripts/crux_report.py) | Core Web Vitals terrain | `CRUX_API_KEY` |
| [gsc_report.py](scripts/gsc_report.py) | Search Console (web, discover, googleNews, news, image, video) | compte de service |
| [search_console.py](scripts/search_console.py) | Search Console opérée par l'agent : `sites`, `sitemaps`, `submit-sitemap`, `inspect` (URL non indexées, quota 2 000/jour), `mark-requested`, `stats` | compte de service (`GSC_SERVICE_ACCOUNT_FILE`) ou `GSC_ACCESS_TOKEN` |
| [url_discovery.py](scripts/url_discovery.py) | Découverte des nouvelles URL : robots.txt, lastmod, maillage depuis l'accueil, WebSub, sitemap re-soumis, IndexNow, inspection ; planifiable | optionnel (env) ; `--submit` = action externe |
| [hygiene_check.py](scripts/hygiene_check.py) | `probes` (chemins de scanners, robots d'aperçu et de recherche refusés ou défiés), `logs` (scanners, trafic interne, Cloudflare pris pour client, navigateurs sans tête ; comptes seulement), `content` (pages ville en doublon, auteur absent, rafale de dates) | aucun (GET publics du site audité ; journal fourni) |
| [crawler_logs.py](scripts/crawler_logs.py) | Journaux serveur : crawlers réels, IP vérifiées contre les listes des fournisseurs, 5xx, 404, couverture du sitemap ; aucune IP écrite | aucun (lit les listes publiques) |
| [glossary_check.py](scripts/glossary_check.py) | Glossaire : `build` (HTML + JSON-LD depuis un fichier de termes), `audit` (balisage visible, ancres, occasions de liens), `suggest` (termes candidats) | aucun |
| [audit_site.sh](scripts/audit_site.sh), [check_backlinks.sh](scripts/check_backlinks.sh) | Passe curl rapide ; liens suivis/nofollow d'une page | aucun |

Modules partagés :
- [audit_rules.py](scripts/audit_rules.py) : catalogue des règles
  (priorité, étiquette, source) ;
- [linkgraph.py](scripts/linkgraph.py) : maillage et cocon ;
- [sitemaps.py](scripts/sitemaps.py), [htmlsignals.py](scripts/htmlsignals.py),
  [robotstxt.py](scripts/robotstxt.py) ;
- [ai_bots.py](scripts/ai_bots.py) : catalogue des crawlers ;
- [envkeys.py](scripts/envkeys.py) : secrets ;
- [report_markdown.py](scripts/report_markdown.py).

Tests hors ligne, dont un audit complet sur un site de test servi en
127.0.0.1 : `python -m unittest discover -s tests`.

## Évaluations
[evals/evals.json](evals/evals.json) : 10 cas (audit complet, site non cité
par les IA, journaux serveur, schema Product, planification et IndexNow,
glossaire, découverte de nouvelles pages, pages non indexées via Search
Console), au format du skill-creator d'Anthropic (`prompt`,
`expected_output`, `expectations`). Ce sont des critères à faire vérifier
par un relecteur ou par le skill-creator ; ils ne s'exécutent pas seuls.

## Installation
- Personnelle : `~/.claude/skills/seo-geo-optimizer/`.
- Par projet : `.claude/skills/seo-geo-optimizer/`.
- Python 3.10+, bibliothèque standard uniquement.
  `pip install google-auth requests` n'est nécessaire que pour Search
  Console avec un fichier de clé (`GSC_ACCESS_TOKEN` s'en passe).

Voir [docs/INSTALLATION.md](docs/INSTALLATION.md).

## Références et attributions
Méthodes de Laurent Bourrelly et de Stéphane Delgado, citées et étiquetées
dans [french-practitioners.md](references/french-practitioners.md).
Attributions : [docs/LEGAL_AND_ATTRIBUTION.md](docs/LEGAL_AND_ATTRIBUTION.md).

## Trouvailles

Puces datées ajoutées par `/root/scripts/trouvailles_skills.py` (source : comptes rendus des agents).

- 2026-12-14 : des robots à agent Chrome récent chargent la page, le JavaScript et le moteur mais jamais le manifest, le service worker, le worklet audio ni le WebSocket ; exiger un de ces fichiers écarte 239 des 241 adresses de la rafale des 09 et 10/12/2026 sur jeu.motpop.com (/root/handoff/motpop_stats/releve.py). (source : motpop.md)
- 2026-12-22 : des robots (adresses Google Cloud 34.96.x et 35.2xx, navigateur déclaré Chrome ou Safari) lisent les adresses écrites dans un script du site (ici /steam.json?src=c-) et gonflent les « clics » et « visiteurs » : le referer valait le script lui-même (steam.js), 8 lectures sur 8 le 20 et 21/12/2026 (journal nginx de motpop.com) ; écarter les lectures dont le referer est un fichier de script. (source : motpop.md)
- 2026-12-23 : sur jeu.motpop.com du 15 au 22/12/2026, une grande partie des 38 « vrais navigateurs » des journaux nginx sont des robots (lecture de robots.txt, env.js, appsettings.json, ou 25 chargements de index.pck et index.wasm d'un coup le 10/12 sans connexion de jeu) : un entonnoir tiré du seul journal ne se lit qu'après ce tri, et le jeu en solo n'y laisse aucune trace sans signal côté jeu. (source : motpop.md)
