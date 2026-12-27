# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Base de capitalisation — contexte du projet

## État actuel du dépôt (à mettre à jour)

Au 2026-11-26, la mise en place est terminée (étapes 1 à 6). L'affichage mobile et le lien « plein écran » (`data-router-ignore`) ont été vérifiés par l'utilisateur :
- arborescence de `content/` créée. Chaque dossier de domaine contient un `.gitkeep` pour que git le conserve. Quartz ignore les fichiers commençant par un point (`globby` sans l'option `dot`, vérifié au build), donc un domaine n'apparaît sur le site qu'à sa première fiche. Le `.gitkeep` peut être supprimé dès que le dossier contient une fiche ;
- déploiement : `.github/workflows/deploy.yml` est copié **à l'identique** de `docs/hosting.md`, section GitHub Pages (la même doc que quartz.jzhao.xyz/hosting). Il se déclenche sur un push vers `v5`. Pages est activé avec la source GitHub Actions. Site : https://psand72.github.io/krimpa/ ;
- plugin `@quartz-community/cname` désactivé dans `quartz.config.yaml`. Selon son README, il sert aux domaines personnalisés, et nous n'en avons pas ;
- le dossier est un clone de `jackyzha0/quartz` (Quartz **v5.2.2**). `npx quartz create --template obsidian --strategy new --links shortest --baseUrl psand72.github.io/krimpa` a été exécuté ;
- `quartz.config.yaml` : `pageTitle: "Krimpa"`, `locale: fr-FR`, `analytics: null` (le modèle activait Plausible) ;
- remotes : `origin` = dépôt GitHub public `psand72/krimpa`, `upstream` = `jackyzha0/quartz` (utilisé par `npx quartz upgrade`) ;
- `.github/dependabot.yml`, hérité de Quartz, a été supprimé pour éviter des pull requests automatiques. Les autres workflows de `.github/` ne tournent que sur `jackyzha0/quartz`. Ils sont inertes ici et ont été laissés pour limiter les conflits lors de `npx quartz upgrade` ;
- identité git **locale** au dépôt : `psand72` / adresse noreply GitHub, pour ne pas exposer d'adresse réelle ;
- `content/index.md` est la page d'accueil, avec la liste des domaines en liens vers les pages de dossier (`[[cds/|CDS]]`). Un lien reste en 404 tant que son dossier n'a pas de fiche. Les « fiches récentes » viennent du plugin `@quartz-community/recent-notes`, affiché uniquement sur l'accueil (`condition: is-index`, `limit: 5`) ;

Branche et `sync`, vérifiés dans `quartz/cli/handlers.js` :
- la branche principale s'appelle **`v5`** et ne doit pas être renommée. `npx quartz sync` tire toujours `origin v5` (`QUARTZ_SOURCE_BRANCH` dans `quartz/cli/constants.js`) ;
- `sync` fait `git add .`, un commit (message par défaut `Quartz sync: <date>`, modifiable avec `-m`), puis un **push forcé** (`git push -uf origin <branche>`). Tout fichier non ignoré par `.gitignore` est donc publié.

Le dossier est dans Dropbox, par choix. `node_modules/` et `.quartz/` (plugins) sont exclus de la synchronisation Dropbox par l'attribut étendu `user.com.dropbox.ignored=1`. C'est l'équivalent de `attr -s com.dropbox.ignored -V 1`, la commande indiquée par l'aide Dropbox, mais `attr` n'est pas installé. Il faut le reposer si l'un de ces dossiers est supprimé puis recréé, par exemple après un `rm -rf node_modules` ou une installation sur une nouvelle machine. `.git/` est synchronisé.

## Commandes

Au quotidien :
- `npx quartz build --serve --port 8090 --wsPort 3091` : construit le site et le sert sur http://localhost:8090 pour vérifier. Toujours utiliser le port **8090** pour ce projet (décision du 2026-12-27), pas le port 8080 par défaut, occupé par un autre programme sur la première machine ;
- `npx quartz sync` : commit + push, ce qui déclenche la reconstruction par GitHub Actions. Vérifié en v5 le 2026-12-03 (commit, pull de `origin v5`, push, puis déploiement réussi). `-m "message"` remplace le message par défaut. Pour suivre le déploiement : `gh run list -R psand72/krimpa`. Sans `-R`, `gh` interroge le remote `upstream` (`jackyzha0/quartz`).

Sur une nouvelle machine, ou si `node_modules/` est absent (Node ≥ 22.22, imposé par `engine-strict`) :
- `npm ci`, puis `npx quartz plugin install` (`docs/index.md`) ;
- reposer ensuite l'attribut Dropbox sur `node_modules/` (et `.quartz/` s'il existe).

Tests et contrôles du code de Quartz, utiles seulement si `quartz/` est modifié :
- `npm test` ; un seul fichier : `npx tsx --test quartz/util/path.test.ts` ;
- `npm run check` : types et format Prettier.

## Architecture

- **Ce qui nous appartient** : `content/`, `quartz.config.yaml`, `quartz/styles/custom.scss`, `.github/workflows/deploy.yml` et `CLAUDE.md`. Le reste vient de Quartz : éviter d'y toucher, pour limiter les conflits lors de `npx quartz upgrade`.
- **Configuration** : `quartz.ts` charge `quartz.config.yaml` via `quartz/plugins/loader/config-loader.ts`. Plugins, options et mise en page se règlent dans le YAML.
- **Build** (`quartz/build.ts`) : vide `public/`, liste `content/` selon `ignorePatterns`, analyse le Markdown, filtre les brouillons, puis génère le site.
- **Plugins** : les plugins `@quartz-community/*` et `@quartz-themes/core` sont des paquets npm, donc dans `node_modules/`. `.quartz/plugins/` sert aux plugins git ou locaux ; nous n'en avons pas.
- **Fonctions intégrées** (`quartz/plugins/builtins/`) : en-tête YAML, liens, `draft`, index de recherche et polices. Elles se règlent sous `configuration:`, pas sous `plugins:`.

## Objectif

Base **personnelle** de fiches de référence, consultable à tout moment et depuis n'importe quel appareil (navigateur, mobile).
Ce n'est **pas** un outil de gestion documentaire : pas de workflow de validation, pas de statuts, pas de relecture.

- Mainteneur unique : moi.
- Rédaction : Obsidian.
- Publication : Quartz → GitHub Actions → GitHub Pages.
- Mise à jour : `npx quartz sync` (commit + push), puis reconstruction automatique du site.

## Décisions prises

| Sujet | Décision |
|---|---|
| Visibilité | **Site public** (option A) : fiches sans données client ni information confidentielle |
| Générateur de site | Quartz (v5 au moment du choix, Node ≥ 22) |
| Hébergement | GitHub Pages, déployé par GitHub Actions |
| Flux | Push direct sur la branche principale, sans branches ni pull requests |
| Contrôles | Aucun contrôle bloquant au départ ; à ajouter seulement si un besoin apparaît |
| Fiches générées par script | Optionnel, plus tard (squelette `generateur_fiches` disponible à part) |

## Périmètre du contenu

Les fiches ne contiennent que du savoir générique : aucune donnée client ni information confidentielle. Tout le contenu de `content/` (hors modèles) est donc publiable.

## Organisation du contenu

```
content/
├── index.md          # page d'accueil : domaines + fiches récentes
├── bw/
├── datasphere/
├── cds/
├── s4-embedded/
├── s4-fonctionnel/
├── sac/
├── abap/
├── python/
├── methode/
├── html/             # pages HTML autonomes en .htm (voir « Pages HTML »)
├── private/          # brouillons à relire : ni publiés, ni commités (voir « Brouillons »)
└── templates/        # modèles Obsidian, jamais publiés
```

Conventions :
- un fichier = une fiche ; nom en minuscules, mots séparés par des tirets, sans accents ;
- en-tête YAML minimal : `title`, `description`, `tags`, `date`, `draft` — valeurs texte **entre guillemets** (un YAML invalide bloque tout le build) ;
- `draft: true` pour masquer une fiche en cours ;
- liens entre fiches avec des wikilinks `[[nom-de-fiche]]` ; dans un tableau, échapper la barre de l'alias : `[[fiche\|alias]]` (vérifié au build) ;
- modèles : `content/templates/fiche.md` (fiche standard) et `content/templates/fiche-html.md` (fiche d'accompagnement d'une page HTML).

## Brouillons

`content/private/` est le dossier tampon des brouillons à relire et à mettre en forme. Il est exclu deux fois, vérifié en v5.2.2 :
- du site, par `private` dans `ignorePatterns` (`quartz.config.yaml`) ;
- de git, par `private/` dans `.gitignore`, donc `npx quartz sync` ne l'envoie pas sur le dépôt public.

Ne pas retirer ces deux exclusions. `draft: true` ne suffit pas pour un contenu non relu : la fiche est masquée du site, mais elle est quand même poussée sur le dépôt GitHub public. **Règles de contrôle d'un brouillon avant publication** (décidées le 2026-11-26) :
- lire le brouillon en entier et lister à l'utilisateur les références client ou projet trouvées, avec leurs numéros de ligne ;
- **conserver tels quels** les termes génériques (« projet », « client », « besoin », « métier », « cadrage », « POC »…) et les noms d'éditeurs, de solutions ou de logiciels (SAP, BO, Fivetran, Snowflake, Microsoft…) ;
- **reformuler sans changer le sens** toute phrase contenant un nom qui permet d'identifier une entreprise cliente ou une personne. Par exemple, un responsable nommé est remplacé par son rôle ;
- en cas de doute sur un nom ou un détail, demander à l'utilisateur plutôt que trancher.

## Apparence du site

Choix validés par l'utilisateur le 2026-11-26, après essai en local :
- **thème** : plugin `@quartz-themes/core` avec `theme: AnuPpuccin/AnuPpuccin` (palette pastel Catppuccin), dans `quartz.config.yaml`. Il est téléchargé au build et mis en cache dans `.quartz-cache/`. Avec ce plugin actif, `theme.colors` n'a presque aucun effet (`docs/configuration.md`) ;
  - le thème est désigné par son dépôt GitHub (forme `owner/repo`, prévue par le README du plugin v3.2.1) et non par son nom. Le 2026-12-02, AnuPpuccin a été retiré du registre des thèmes Obsidian (`community-css-themes.json`), et son dépôt est passé de `anubisnekhet/AnuPpuccin` à `AnuPpuccin/AnuPpuccin`. Avec `theme: AnuPpuccin`, le plugin était ignoré au build. Le CSS de la version 1.5.1 téléchargé depuis le nouveau dépôt est identique à celui de la version 1.5.0 validée (vérifié le 2026-12-03). La version n'est pas figée : le build du 2026-12-27 a téléchargé la **1.6.1**, dont l'utilisateur a validé l'apparence le même jour. La version utilisée s'affiche au début du build (`[QuartzTheme] AnuPpuccin …`) ;
- **largeurs**, dans `quartz/styles/custom.scss`. Ce fichier n'est pas dans une cascade layer, donc il l'emporte sur les styles de Quartz et du thème :
  - colonnes latérales à 300 px au lieu de 320 px, sur ordinateur et tablette seulement ;
  - page à 1 900 px au plus, au lieu de 1 500 px (`base.scss`) ;
  - texte de la fiche en pleine largeur. AnuPpuccin le limitait à 700 px (`.markdown-preview-view { max-width: var(--file-line-width) }`) ;
- `custom.scss` fait partie de l'arborescence de Quartz. Un `npx quartz upgrade` pourrait y provoquer un conflit git, facile à résoudre ;
- pour tester un réglage d'apparence : servir le site en local sur le port 8090 (voir « Commandes »).

## Taille des fichiers et limites GitHub

Limites officielles (docs.github.com, pages *GitHub Pages limits* et *About large files on GitHub*, lues le 2026-11-26) :
- site publié : **1 Go** maximum ;
- dépôt : 1 Go recommandé ;
- bande passante : 100 Go par mois (limite souple) ;
- déploiement : 10 minutes maximum ;
- fichier : avertissement au-delà de 50 Mio, **push refusé au-delà de 100 Mio**.

Au 2026-11-26, le site fait 3,8 Mo et le dépôt 41 Mo, surtout l'historique de Quartz. Le risque vient des fichiers binaires (images, PDF, vidéos, pages HTML lourdes) : avec `publishAssets: "all"`, ils sont publiés et restent dans l'historique git, même après suppression.

**Règle (décidée le 2026-11-26)** : avant tout `npx quartz sync`, l'assistant cherche les fichiers de plus de **5 Mo** qui vont partir et les signale à l'utilisateur avant d'envoyer quoi que ce soit :

```bash
find content \( -path content/private -o -path content/.obsidian \) -prune -o -type f -size +5M -print
```

Si un fichier apparaît, proposer de le compresser (JPEG ou WebP pour une image) ou de le retirer. Ne pas l'envoyer sans l'accord de l'utilisateur.

## Obsidian

Le coffre est `content/` : Obsidian ouvre ce dossier, pas la racine du dépôt. Les noms de réglages ci-dessous viennent de l'aide officielle (obsidian.md/help, pages *Templates*, *Manage vaults*, *Settings*), lue le 2026-11-26 :
- **Core plugins → Templates** activé, **Template folder location** = `templates`. Les modèles utilisent `{{title}}` (nom du fichier) et `{{date:YYYY-MM-DD}}` (format personnalisé supporté). Insertion : commande **Templates: Insert template** ;
- **Files and links → Default location for new notes** = **In the folder specified below** → `private`. Toute nouvelle note naît donc en brouillon, ni publiée ni commitée. Une fois prête, on la déplace dans son domaine ;
- **Files and links → Default location for new attachments** = **Same folder as current file** (depuis le 2026-12-27). Une image collée dans un brouillon reste ainsi dans `private/`. Avec la valeur par défaut (racine du coffre), elle serait publiée au prochain `sync`. Au moment de publier une fiche, déplacer ses images avec elle ;
- **Files and links → New link format** = **Shortest path when possible**, ce qui correspond à `markdownLinkResolution: shortest` dans Quartz. **Use Wikilinks** reste activé ;
- `{{title}}` reprend le nom du fichier (minuscules, tirets) : remplacer le `title` par un vrai titre après l'insertion du modèle ;
- `content/.obsidian/` est exclu de git (`.gitignore`) et du site (`ignorePatterns`).
- configuration constatée dans `content/.obsidian/` (synchronisée par Dropbox) : `templates.json` → `folder: templates` ; `app.json` → `newFileLocation: folder`, `newFileFolderPath: private`, `attachmentFolderPath: ./`. Le format de lien suit les valeurs par défaut d'Obsidian ;
- **attention aux plugins qui ont leur propre dossier** : ils ne suivent pas « Default location for new notes ». Leurs fichiers créés hors de `private/` seraient publiés. *Daily notes* a été désactivé pour cette raison (2026-11-26). Avant un `npx quartz sync`, `git status` montre ce qui va partir.

## Pages HTML

Quartz copie les fichiers non-Markdown du dossier `content/` : ils sont en ligne, mais absents de la recherche, des tags, du graphe et de la navigation. Toute page HTML est donc **accompagnée d'une fiche Markdown** qui la rend trouvable.

**Extension `.htm` obligatoire** (vérifié dans le code de v5.2.2). À la copie, `slugifyFilePath` (`@quartz-community/utils`) retire les extensions `.md` **et `.html`**. Un `content/html/<nom>.html` sortirait donc en `public/html/<nom>`, sans extension, et GitHub Pages ne le servirait pas comme une page. L'extension `.htm` est conservée, et la page sort en `public/html/<nom>.htm`.

Convention :
- la page va dans `content/html/<nom>.htm`. Si elle a des fichiers annexes (CSS, JS, images), elle va dans un sous-dossier `content/html/<nom>/index.htm` et le lien vise alors `/html/<nom>/index.htm`. Cette variante n'a pas été testée : c'est une déduction tirée du même code, et un `index.html` y perdrait aussi son extension ;
- la fiche d'accompagnement va dans le dossier de son domaine, **avec le même `<nom>`** : `content/cds/<nom>.md` ;
- la fiche est créée à partir du modèle `fiche-html.md` (tag `page-html`). Le seul marqueur à remplacer est `NOM` ;
- **chemins** (vérifié au build) : écrire `/html/<nom>.htm` dans le lien et dans l'`<iframe>`. Quartz traite `/` comme la racine de `content/` et réécrit le chemin en relatif (`../html/<nom>.htm`), ce qui fonctionne sur le site de projet `/krimpa/`. Ne **pas** écrire `/krimpa/html/…` : Quartz le transformerait en `../krimpa/html/…`, un lien cassé ;
- le lien « plein écran » est une balise HTML `<a … data-router-ignore>`. Sans cet attribut, le routeur SPA de Quartz (`enableSPA: true`) intercepterait le clic et chargerait la page dans son propre gabarit, où ses scripts ne s'exécuteraient pas. Cet attribut est documenté dans `docs/features/SPA Routing.md` ;
- la `description` et le résumé de la fiche sont **le seul texte indexé** par la recherche : y mettre les mots-clés utiles ;
- la page HTML est autonome : CSS et JS intégrés ou en chemins relatifs, bibliothèques externes uniquement depuis un CDN ;
- laisser `publishAssets` à sa valeur par défaut (`"all"`).

## Prochaines étapes

Les fiches générées par script (squelette `generateur_fiches` disponible à part) sont **reportées à une version ultérieure** (décision du 2026-11-26) : ne pas les proposer sans demande.

## Règles de travail pour l'assistant

- Distinguer ce qui est vérifié (source consultée, citée), ce qui relève de connaissances non vérifiées, et ce qui est une déduction.
- Ne jamais inventer de noms d'options, de commandes, de champs de configuration ou d'URL : vérifier dans la documentation officielle de Quartz (quartz.jzhao.xyz) ou dans le code du dépôt.
- Préférer « je ne sais pas » à une réponse approximative ; poser une question si une information manque.
- Rester simple : ne rien ajouter (CI, statuts, workflow) qui n'a pas été demandé.
