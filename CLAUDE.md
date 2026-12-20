# Dépôt marge

Ce dépôt sert à deux choses :
1. ranger les skills de l'utilisateur (dans `.claude/skills/`) ;
2. créer ses sites web (un dossier par site dans `sites/<nom-du-site>/`).

## Communication

- Toujours répondre en français.
- L'utilisateur découvre Claude Code et la création de sites : expliquer simplement, sans jargon inutile.

## Règle TRÈS IMPORTANTE : la seule adresse e-mail publique

Si une adresse e-mail doit un jour être visible publiquement (site, carte, flyer, fiche Google, mentions,
signature, document partagé…), ce doit être UNIQUEMENT : **elouan17michel@gmail.com**
- Jamais une autre adresse, en particulier jamais l'adresse du compte Claude/claude.ai de l'utilisateur
  ni une adresse perso. Utiliser une autre adresse en public serait grave.
- Avant chaque publication contenant un e-mail, vérifier que c'est exactement celle-ci (pas de variante
  avec « + », pas d'autre domaine). En cas de doute, demander.
- Les adresses non publiques (comptes de services, réception cachée du formulaire, Google) ne sont pas concernées.

## Règle obligatoire : proposer des directions visuelles AVANT de créer un site

Avant d'écrire la moindre page d'un nouveau site, toujours :

1. Proposer **5 à 6 directions visuelles différentes** (ambiance, palette de couleurs, typographie,
   style de photos, mise en page de l'accueil). Les montrer sous forme visuelle (une page d'aperçu
   publiée en artifact avec une vignette par direction), pas seulement en texte.
2. **Attendre que l'utilisateur choisisse** une direction (ou en mélange plusieurs).
3. Seulement ensuite, construire le site dans cette direction.

Ne jamais sauter cette étape, même si un skill (comme `design-taste-frontend`) dit de « tirer au sort »
la palette ou la mise en page : le choix de l'utilisateur passe avant.

## Le style de site que l'utilisateur aime (modèle : Horclean)

Horclean (`sites/horclean/`) est LA référence pour tous les futurs sites. Reprendre cet esprit :

- **Simple et épuré** : une seule page, peu de sections (accueil, offres/prix, contact), beaucoup d'air,
  2 couleurs maximum (ex. blanc + une couleur), une seule police élégante. Pas de surcharge.
- **Une animation « signature » liée au métier**, pilotée par le défilement : c'est elle qui fait l'effet
  « waouh » (pour Horclean : un chiffon qui essuie la vitre en descendant, puis s'en va, vitre 100 % propre).
  Proposer plusieurs variantes de cette animation (vignettes animées) et laisser l'utilisateur choisir.
- **Écrit à la main, léger** (HTML/CSS/JS dans un seul fichier), pas le gros kit de `design-taste-frontend`
  ni de photos imposées. Utiliser le skill seulement pour s'inspirer, pas pour imposer ses règles.
- **Textes courts et clairs**, en français simple (penser aux gens qui parlent mal français : éviter les
  mots ambigus). Ne jamais inventer de faits (prix, durées, assurances, avis) : demander.
- **Contact simple** : l'utilisateur choisit une offre (elle se met juste en surbrillance, AUCUN défilement
  automatique), puis descend lui-même au formulaire « e-mail ou téléphone ». Envoi via FormSubmit.
- **Menu ☰ en haut à gauche** qui mène aux offres.
- **Gratuit** : hébergement Cloudflare Pages (publication auto par GitHub Actions), pas de domaine payant.
- **Finitions incluses** : image de partage WhatsApp liée au thème, petite mention « Confidentialité »
  tout en bas, titre/description/mots-clés pour Google, sitemap.xml + robots.txt.
- **Méthode** : directions visuelles d'abord (règle ci-dessus), puis variantes de l'animation, puis le site ;
  montrer un aperçu (artifact) à chaque étape et ajuster petit à petit selon ses retours.

## Directions visuelles : puiser dans TOUS les skills

Quand l'utilisateur demande un nouveau site, les 5-6 directions visuelles doivent venir de sources
différentes, et chaque vignette indique d'où elle vient, par exemple :
- 1 ou 2 directions façon `design-taste-frontend` (taste-skill) ;
- 1 ou 2 directions tirées de `ui-ux-pro-max` (lancer `--design-system` avec des mots-clés différents) ;
- 1 direction inspirée d'un composant 21st.dev SEULEMENT si la clé 21st.dev a été ajoutée (pas encore le cas :
  l'utilisateur ne peut pas la fournir pour l'instant, ne pas la redemander sans qu'il le propose) ;
- 1 direction dans l'esprit Horclean (le style préféré, voir ci-dessus).
Toujours montrer ces démonstrations en aperçu (artifact) avant de construire.

## Outils à proposer au bon moment (tous projets)

- **Search Skill (ExplorIA Labs)** : vérifie si la réponse de l'IA de Google cite l'entreprise. À proposer
  pour tout projet qui a déjà un site connu de Google, une fiche Google Business vérifiée et quelques avis.
  Pas utile au lancement. Fait pour la France : à adapter pour la Suisse. Toujours le scanner avant install.

## Règle optionnelle : 60-30-10 (couleurs) — SEULEMENT si l'utilisateur la demande

Ne pas l'appliquer par défaut. Quand l'utilisateur dit « applique la règle 60-30-10 » (ou équivalent) :
- **60 %** : couleur principale (le fond de la plupart des sections, souvent un neutre : blanc, crème, noir…) ;
- **30 %** : couleur secondaire (blocs, cartes, bandeaux, une section sur deux, pied de page) ;
- **10 %** : couleur d'accent, réservée à ce qui doit attirer l'œil (boutons d'action, prix, liens, petits détails).
Montrer la répartition choisie (les 3 couleurs et où elles vont) avant de construire, et la respecter
sur chaque écran (téléphone compris). Garder un bon contraste texte/fond.

## Images avec Gemini

- Clé Gemini (AI Studio) enregistrée dans l'environnement « création site » (network secret pour
  generativelanguage.googleapis.com, envoyée en « Authorization: Bearer »). Passer par l'accès compatible OpenAI :
  `https://generativelanguage.googleapis.com/v1beta/openai/...` avec `Authorization: Bearer proxy-injected`
  (le proxy remplace par la vraie clé). L'en-tête x-goog-api-key n'est PAS accepté par le formulaire.
- Modèles image dispo : gemini-2.5-flash-image, gemini-3.1-flash-image(-preview), gemini-3-pro-image…
  (via /chat/completions ou /images/generations).
- Décembre 2026 : quota gratuit = 0 pour les images → il faut activer la facturation dans AI Studio.

## Skills installés

- `design-taste-frontend` (taste-skill) : concevoir des sites qui ne font pas « générés par IA ».
- `web-design-guidelines` (Vercel) : vérifier un site existant (accessibilité, formulaires, etc.).
- `ui-ux-pro-max` (nextlevelbuilder) : catalogue de styles, palettes, polices, règles UX. Recherche locale :
  `python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<type de projet> <mots-clés>" --design-system`.
- `skill-inspector` (NVIDIA SkillSpector) : vérifier qu'un skill est sûr AVANT de l'installer. Le programme
  `skillspector` n'est pas gardé entre les sessions : le réinstaller avec `pip install skillspector`, puis
  `skillspector scan <dossier> --no-llm`. À utiliser sur chaque nouveau skill que l'utilisateur demande d'ajouter.
- 21st.dev (pas un skill) : catalogue de composants React. CLI `@21st-dev/cli`, non gardé entre les sessions : l'utiliser avec `npx -y @21st-dev/cli search "…"`, demande
  une connexion (`21st login` passe par le navigateur et ne marche pas depuis le cloud ; sinon variable
  `TWENTYFIRST_TOKEN`). Composants React : à adapter en HTML simple, ou à utiliser comme inspiration.

Problème connu de `design-taste-frontend` : `photos.mjs fetch` écrit des fichiers `.webp` dont l'en-tête
RIFF a une taille à 0 ; Chrome ne les affiche pas. Après chaque téléchargement de photos, réparer
l'en-tête (taille RIFF = longueur du fichier - 8, en coupant après le bloc VP8).

## Sites

- `sites/horclean/` : LE site actuel de l'utilisateur (nettoyage de vitrines par abonnement, Genève
  et environs). Une seule page, style « Ciel doux » (blanc et bleu, police Sora), chiffon qui essuie
  la vitre au défilement (geste n° 1 « laveur pro », vitre 100 % propre à la fin). Ne jamais parler
  de robot ni de la méthode. Prix NORMAUX : Confort (2 passages/mois) 199 CHF/an moyenne, 259 CHF/an grande ;
  Premium (1 passage/semaine) 349 / 469 CHF/an (règle de l'utilisateur : ancien prix + 10, arrondi au 9 au-dessus).
  OFFRE DE LANCEMENT (seulement avec engagement 2 ans) : 1re année 180 / 240 / 335 / 455, 2e année prix normal.
  Abonnement 1 an = prix normal. Affichage : les 2 prix en bleu côte à côte (« 1re année (offre 2 ans) » et
  « Prix normal »), chacun avec son prix par mois en gris dessous (15.00/20.00/27.90/37.90 et 16.60/21.60/29.10/39.10). Passage unique dès 30 CHF, sur devis.
  Clic sur un lien vers le bas (bouton, menu) : le chiffon nettoie la vitre SUR PLACE (~2,8 s), puis saut à la cible.
  Panier en haut à droite (badge « 1 ») qui apparaît après un choix et mène à #contact.
  Chaque taille : nom sur bandeau bleu clair en haut de la case, taille dans une étiquette blanche (proposition C).
  Prix par mois arrondis à 5 ct. Dire « vitrines », jamais « face extérieure ».
  NOUVEAU : l'utilisateur nettoie maintenant l'intérieur ET l'extérieur des vitrines. DÉCIDÉ : créneau fixe
  convenu une fois à l'inscription (ex. 1er et 3e mardi, 8 h-9 h) + petit message WhatsApp la veille (toujours).
  Pas encore écrit sur le site : la phrase « Vous n'avez rien à demander ni à préparer » est à revoir.
  Tailles : moyenne = jusqu'à 5 m² de vitres (surface totale), grande = plus de 5 m² ; vérif. au 1er passage.
  `directions.html` et `chiffon.html` sont les pages de propositions.
  En ligne : https://horclean.pages.dev (Cloudflare Pages, projet « horclean », compte 75accf69319d29822753587d540c97c4).
  Publication automatique par `.github/workflows/horclean.yml` à chaque push touchant `sites/horclean/`
  (secret GitHub CLOUDFLARE_API_TOKEN). Seuls index.html et share.jpg sont publiés.
  Formulaire : FormSubmit, alias secret dans `FORM_TO` (index.html), actif et testé ; les demandes arrivent sur l'adresse pro +horclean.
  Search Console : validé (fichier google*.html), sitemap.xml et robots.txt en ligne. SEO : titre, description, données structurées.
  À FAIRE : fiche Google Business créée mais NON vérifiée ; l'utilisateur doit faire la vidéo de vérification une fois à Genève
  avec son matériel (« Submit a Business Video »). Adresse à masquer (zone desservie : Genève). Ne pas utiliser la vérification par e-mail @horclean.pages.dev (impossible).
  À FAIRE (démarches légales, à vérifier avant/au lancement ; quand l'utilisateur demande « les points légaux »,
  reprendre cette liste, expliquer simplement et l'aider point par point, sans conseil juridique définitif) :
  1. (Réglé : l'utilisateur est suisse, pas de question de permis de séjour.)
  2. S'annoncer comme indépendant à la caisse AVS (CCGC, Genève) au démarrage réel de l'activité ; cotisations
     sur le bénéfice (acomptes), cotisation minimale si activité principale ; dispense possible si petite
     activité accessoire. Pas avant le retour à Genève.
  3. Registre du commerce : obligatoire seulement au-delà de 100 000 CHF de chiffre d'affaires/an (idem TVA).
     En dessous : entreprise individuelle, mettre son nom à côté de « Horclean » (contrats, factures).
  4. Impôts : déclarer les revenus de l'activité chaque année.
  5. Assurance responsabilité civile professionnelle (très conseillée : vitrine abîmée, accident).
  6. Autorisation éventuelle pour travailler depuis le trottoir / domaine public à Genève et Carouge (demander
     à la Ville / au canton).
  7. Conditions d'abonnement à écrire : durée, renouvellement, résiliation, paiement (pas encore définies).
  8. Protection des données (nLPD) : mention « Confidentialité » déjà en ligne ; à relire si l'activité grandit.
  Sources officielles : EasyGov.swiss, CCGC (caisse AVS de Genève), Guichet PME / Fondation d'aide aux entreprises (FAE).
  PLUS TARD (pas maintenant) : quand la fiche Google Business sera vérifiée et qu'il y aura quelques avis
  clients, proposer le « Search Skill » d'ExplorIA Labs (vérifie si l'IA de Google cite l'entreprise, 12 points).
  L'utilisateur a le fichier. Avant install : scanner (SkillSpector) + lire, puis l'adapter à la Suisse
  (Google.ch, numéros suisses, annuaires suisses ; il est fait pour la France).
- `sites/vitrabo/` : premier essai abandonné (même activité), gardé pour mémoire.
