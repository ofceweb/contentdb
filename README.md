# contentdb

Journal des déclarations, référentiel des auteurs et listes du classement de la base des contenus de l'OFCE, du CEPII et de l'IFE, et liste des sites du sitemap unique du site de l'IFE.

Chaque contenu publié (document de travail, policy brief, blog, revue…) porte un **manifeste** qui le décrit. Pour qu'il entre dans la base des contenus, on le **déclare** ici : un petit fichier JSON qui donne l'adresse de son manifeste. La collecte lit ce journal, télécharge les manifestes et construit la base. Si la base est perdue, rejouer le journal la reconstruit, sauf les contenus dont le manifeste ne répond plus : ceux-là ne se retrouvent que dans les copies de la base (voir « Sauvegardes de la base »).

Le dépôt est public : une déclaration se lit sans jeton, par exemple
<https://raw.githubusercontent.com/ofceweb/contentdb/main/registry/2026/ofce-wp-2026-6-fr.json>.

La base elle-même (`contents.json`) n'est jamais committée ici : elle est publiée sur le serveur par la collecte.

## Une déclaration

Un fichier par contenu, rangé dans `registry/{annee}/{id}.json` :

```json
{
  "id": "ofce-wp-2026-6-fr",
  "manifest_url": "https://www.ofce.fr/wp/2026/6/v0/manifest.json",
  "pdf_url": "https://www.ofce.fr/wp/2026/6/v0/OFCEWP2026-6.pdf",
  "declared_at": "2026-06-15T14:32:00Z",
  "declared_by": "xtimbeau",
  "status": "published"
}
```

| Champ | Contenu |
|---|---|
| `id` | Identifiant du contenu, celui de son manifeste. C'est aussi le nom du fichier, sans `.json`. |
| `manifest_url` | Adresse `https://` du manifeste publié. Pour un contenu versionné, c'est l'adresse de la version publiée (`…/v0/manifest.json`) : une nouvelle version se déclare en changeant cette adresse. |
| `pdf_url` | Adresse `https://` du PDF, ou `null` s'il n'y a pas de PDF. Le champ est obligatoire, même à `null`. |
| `declared_at` | Date et heure de la déclaration, en UTC, au format `AAAA-MM-JJThh:mm:ssZ`. |
| `declared_by` | Votre login GitHub. |
| `status` | `published` (en ligne) ou `retired` (retiré). |

Aucun autre champ n'est admis. Le format complet est le schéma [`declaration-1.0.json`](https://raw.githubusercontent.com/ofceweb/ofceweb/main/inst/schema/declaration-1.0.json) du package `ofceweb`.

### Le rangement

- `{annee}` est l'année de **première publication** du contenu : celle de `date_published` dans son manifeste. Pour le blog (`ofce-blog`), c'est l'année de `date_published` de l'entrée du blog lui-même dans son manifeste collectif.
- L'année ne change plus ensuite : une nouvelle version publiée une autre année reste dans le même fichier.

## Déclarer un contenu

### Au déploiement : automatique pour les documents de travail et les policy briefs

Un document de travail (WP) ou un policy brief (PB) se déclare de lui-même quand on le déploie en production avec `ofceweb::deploy()` ou `ofceweb::publish()`. Une fois le déploiement terminé, `ofceweb` lit le manifeste publié, le valide, puis committe la déclaration sur `main`, au nom de la personne qui déploie (commit `Declare <id>`) :

- une première publication crée `registry/{annee}/{id}.json`, sous l'année de `date_published` du manifeste ;
- une nouvelle version d'un WP modifie ce fichier : nouvelle `manifest_url`, nouveau `pdf_url`, nouveaux `declared_at` et `declared_by` ;
- un redéploiement sans changement d'adresse ne fait aucun commit ;
- un contenu retiré (`status: retired`) n'est **pas** republié par un redéploiement : on le republie à la main (voir plus bas) ;
- rien n'est déclaré si le déploiement échoue, ou si le manifeste publié est invalide.

Ne déclarent **pas** : le staging et GitHub Pages, `render_wp()`/`render_pb()` lancés avec `site2branch = TRUE`, et le workflow `render_and_deploy.yml` lancé depuis l'onglet Actions d'un dépôt de document.

**Si la déclaration n'a pas pu se faire**, par exemple parce que la personne qui déploie n'a pas le droit d'écrire dans ce dépôt, le déploiement reste fait et `ofceweb` affiche un avertissement avec le chemin du fichier et son contenu JSON complet. Deux façons de rattraper :

- un admin committe ce fichier tel quel sur `main` ;
- ou on redéploie le document, une fois le problème réglé : un contenu absent du journal est déclaré au redéploiement.

Un document déployé avant la déclaration automatique se rattrape de la même façon, en le redéployant.

### À la main : les autres contenus

Une publication qui n'existe qu'en PDF (étude et rapport, archive) suit la procédure [Décrire une publication en PDF seul](https://ofceweb.github.io/ofceweb/articles/pdf-seul.html) de la documentation d'`ofceweb` : où publier son manifeste, avec quel identifiant, puis comment le déclarer ici.

Deux façons, équivalentes. Dans les deux cas, le contrôle automatique s'exécute (onglet **Actions**).

**Par commit direct** sur `main` : ajouter le fichier `registry/{annee}/{id}.json`, committer, pousser. Rapide, mais le contrôle s'exécute après coup : si la déclaration n'est pas conforme, elle est déjà dans `main`. GitHub vous prévient alors par e-mail, et vous la corrigez par un nouveau commit.

**Par pull request** : ajouter le fichier sur une branche et ouvrir une pull request. Le contrôle s'exécute sur la pull request, et on ne la fusionne que s'il passe. C'est la façon sûre de déclarer quand on n'est pas certain du format.

## Retirer ou republier un contenu

On ne supprime jamais un fichier. Pour retirer un contenu, on **modifie** son fichier :

- `status` passe à `retired` ;
- `declared_at` prend la date et l'heure du retrait ;
- `declared_by` prend votre login.

Pour le republier, on refait la même chose avec `status: published`. L'historique Git du fichier garde toutes les déclarations successives (`git log -p registry/2026/ofce-wp-2026-6-fr.json`).

## Ce que vérifie le contrôle

À chaque push et à chaque pull request, le contrôle refuse :

- une déclaration qui ne respecte pas le format ci-dessus (champ manquant, valeur hors liste, adresse en `http://` ou relative, date sans `Z`, champ inconnu, fichier qui n'est pas du JSON) ;
- un fichier mal rangé : hors d'un dossier d'année à quatre chiffres, ou dont l'`id` n'est pas égal au nom du fichier ;
- un même `id` déclaré sous deux années ;
- la suppression d'un fichier de `registry/`, y compris son déplacement vers une autre année.

Il rapporte toutes les erreurs ensemble, avec le fichier, le champ et la valeur reçue.

Il ne vérifie **pas** que le manifeste répond ni qu'il est valide : c'est la collecte qui le signale dans son rapport. Pour contrôler un manifeste avant de le déclarer : `ofceweb::validate_manifest("https://…/manifest.json")`.

Pour lancer le contrôle en local, depuis un clone du dépôt :

```r
ofceweb::check_registry(".")
```

## Le référentiel des auteurs

Le fichier `authors.yml` relie les noms d'auteurs, saisis librement dans les manifestes, à un identifiant stable par auteur. La collecte s'en sert pour remplir le champ `author_ids` de la base, que reprennent la base d'équipe de l'institut et les pages d'auteur.

Une fiche par auteur, qu'il soit de l'institut ou extérieur, et aussi pour une signature collective (« Département Analyse et prévision ») ou un pseudonyme :

```yaml
- id: herve-peleraux
  name: Hervé Péléraux
  aliases: [Hervé Péléreaux]
- id: xavier-timbeau
  name: Xavier Timbeau
  orcid: "0000-0002-6198-5953"
```

| Champ | Contenu |
|---|---|
| `id` | Obligatoire. Le prénom puis le nom, en minuscules sans accents, séparés par des tirets : `xavier-timbeau`, `guillaume-allegre`. Pour un homonyme, suffixe `-2`, `-3`… Un `id` ne change jamais. |
| `name` | Obligatoire. Le nom d'affichage actuel. |
| `aliases` | Facultatif. Les autres graphies du nom rencontrées dans les manifestes. |
| `orcid` | Facultatif. L'identifiant ORCID, entre guillemets. |

Aucun autre champ n'est admis : l'email, le statut, le département ou la photo vivent dans la base d'équipe. Le format complet est le schéma [`authors-1.0.json`](https://raw.githubusercontent.com/ofceweb/ofceweb/main/inst/schema/authors-1.0.json) du package `ofceweb`.

### Comment un nom est reconnu

Un nom saisi dans un manifeste est reconnu quand il est égal au `name` ou à l'un des `aliases` d'une fiche, sans tenir compte de la casse, des accents, de la ponctuation (tirets, points, apostrophes) ni des espaces en trop. « Guillaume Allégre », « GUILLAUME ALLEGRE » ou « Guillaume  Allègre » sont reconnus par la fiche « Guillaume Allègre » sans alias. Une faute de frappe (« Hervé Péléreaux ») demande un alias.

### Corriger un nom non reconnu

Le rapport de collecte (voir « Lire le résultat d'un passage ») signale les noms non reconnus (anomalie `author_unknown`), avec le contenu concerné. Pour en corriger un :

- si c'est une autre graphie d'un auteur qui a déjà sa fiche, ajoutez-la à ses `aliases` ;
- sinon, créez sa fiche ;
- si c'est une erreur de saisie (« Vincent Vicard et al. » pour deux auteurs), corrigez le manifeste source.

Le manifeste n'a pas à changer dans les deux premiers cas : un push sur `main` qui modifie `authors.yml` relance la collecte, et le nom est reconnu quelques minutes après.

### Changement de nom

On ne change jamais un `id`. On remplace `name` par le nouveau nom et on ajoute l'ancien aux `aliases` : les contenus signés de l'un ou l'autre nom gardent le même `id`.

### Ce que vérifie le contrôle du référentiel

À chaque push et à chaque pull request qui modifie `authors.yml`, le workflow **Contrôle du référentiel des auteurs** refuse :

- une fiche qui ne respecte pas le format ci-dessus (`id` ou `name` manquant, `id` mal formé, champ inconnu, `orcid` mal formé, fichier qui n'est pas du YAML) ;
- un `id` porté par deux fiches ;
- un nom ou un alias qui désigne deux fiches, une fois casse, accents et ponctuation ignorés ;
- un `id` supprimé ou renommé par rapport à la version précédente du fichier.

Il rapporte toutes les erreurs ensemble, avec la fiche, le champ et le problème. Comme pour une déclaration, un commit direct non conforme entre dans `main` et GitHub vous prévient par e-mail. En attendant la correction, la collecte continue : un contenu dont les auteurs n'ont pas changé garde ses `author_ids`, les autres reçoivent des `null`, et le passage signale une seule anomalie `authors_invalid`.

Pour lancer le contrôle en local, depuis un clone du dépôt :

```r
ofceweb::check_authors("authors.yml")
```

## Les listes du classement

Le fichier `classement.yml` porte les deux listes fermées qui classent les contenus : les **thèmes** (champ `categories` des manifestes) et les **zones** géographiques (champ `region`). Le site les affiche en étiquettes et par un drapeau, et sa recherche filtre par thème et par zone. La liste en service est provisoire : l'institut la remplace par une pull request.

```yaml
themes:
  - fr: Politique budgétaire
    en: Fiscal policy
regions:
  - code: fr
    fr: France
    en: France
```

| Liste | Champ | Contenu |
|---|---|---|
| `themes` | `fr` | Obligatoire. Le libellé français du thème. |
| `themes` | `en` | Obligatoire. Le libellé anglais du thème. Il peut être égal au libellé français (« Agriculture »). |
| `regions` | `code` | Obligatoire. Le code que l'auteur écrit dans `zone` (en-tête d'un document) ou dans `region` (manifeste JSON) : minuscules sans accents, lettres, chiffres et tirets, en commençant par une lettre (`fr`, `eu`, `world`). |
| `regions` | `fr`, `en` | Obligatoires. Les libellés de la zone, pour l'affichage. |

Aucun autre champ n'est admis. Le format complet est le schéma [`classement-1.0.json`](https://raw.githubusercontent.com/ofceweb/ofceweb/main/inst/schema/classement-1.0.json) du package `ofceweb`. Les auteurs trouvent la marche à suivre dans l'article « Classer un contenu » d'`ofceweb`.

### Comment une valeur est reconnue

Pour un thème, l'auteur écrit l'un des deux libellés, quelle que soit la langue du contenu ; pour une zone, son code. La comparaison ignore la casse et les accents, et rien d'autre : `politique budgetaire` est reconnu comme « Politique budgétaire », et `FR` comme `fr`, mais une faute de frappe, un pluriel ou un mot en plus rendent la valeur hors liste. Une valeur reconnue est écrite dans la base dans la forme de la liste ; une valeur hors liste y entre telle qu'elle est écrite, et le rapport de collecte la signale.

### Modifier une liste

On modifie `classement.yml` par une pull request :

- **ajouter** une valeur : ajoutez une entrée ;
- **renommer** un thème : changez son libellé. Les contenus qui portent l'ancien libellé deviennent hors liste, jusqu'à la correction de leur en-tête ;
- **retirer** une valeur : supprimez l'entrée. Les contenus qui l'emploient deviennent hors liste au passage suivant, et le rapport de collecte les liste ou les compte selon leur date.

À la fusion, la collecte se relance : la base et le rapport suivent la nouvelle liste quelques minutes après. Le rendu suivant d'un document ou d'un billet l'utilise aussi, sans nouvelle version d'`ofceweb`.

### Ce que vérifie le contrôle des listes

À chaque push et à chaque pull request qui modifie `classement.yml`, le workflow **Contrôle des listes du classement** refuse :

- une entrée qui ne respecte pas le format ci-dessus (libellé manquant ou vide, code mal formé, champ inconnu, liste manquante, fichier qui n'est pas du YAML) ;
- un libellé qui désigne deux thèmes, casse et accents ignorés, qu'il soit français ou anglais ;
- un code ou un libellé qui désigne deux zones, casse et accents ignorés.

Il rapporte toutes les erreurs ensemble, avec la liste, la position de l'entrée, le champ et le problème. Un commit direct non conforme entre dans `main` : en attendant sa correction, la collecte continue sans toucher aux thèmes ni aux zones, et le passage signale une seule anomalie, dans la section « Classement » du rapport.

Pour lancer le contrôle en local, depuis un clone du dépôt :

```r
ofceweb::check_classement("classement.yml")
```

## La collecte de la base

Le workflow **Collecte de la base** (onglet **Actions**) construit la base des contenus à partir de tout le journal et la publie sur l'hébergement, par SSH, à l'adresse publique donnée par la variable `CONTENTS_URL` (voir « Réglages »). Cette adresse ne répond qu'après le premier passage réussi. Il se lance :

- à chaque push sur `main` qui modifie `registry/`, `authors.yml`, `classement.yml` ou `sitemaps.yml` : une déclaration, une correction du référentiel des auteurs, une modification des listes du classement ou de la liste des sites du sitemap entre dans la base, ou dans le sitemap, quelques minutes après son commit (une pull request ne lance pas la collecte, sa fusion oui) ;
- quatre fois par jour, à 00:17, 06:17, 12:17 et 18:17 UTC : un nouveau billet du blog entre dans la base au passage suivant, sans nouvelle déclaration. GitHub lance souvent ces passages avec retard, et en saute parfois ; le passage suivant rattrape ;
- à la demande, par le bouton **Run workflow** du workflow, sans rien saisir.

Chaque passage relit tout le journal et retélécharge tous les manifestes. Un passage réussi remet donc toute la base à jour : il rattrape un passage manqué ou échoué. Deux passages ne tournent jamais en même temps.

### Lire le résultat d'un passage : le rapport de collecte

Chaque passage produit un rapport de collecte, qui liste ce qu'il y a à corriger, section par section :

- **Base non publiée** : le passage n'a pas remplacé la base en ligne (voir plus bas) ;
- **Sauvegarde en échec** : la base est publiée, mais sa copie dans `data/backups/`, ou le nettoyage des anciennes copies, a échoué (voir « Sauvegardes de la base ») ;
- **Sitemap non mis à jour** : la base est publiée, mais le sitemap unique n'a pas pu être recalculé ou publié ; le sitemap en ligne reste celui du passage précédent (voir « Le sitemap unique ») ;
- **Sitemap d'un site en erreur** : le sitemap d'un site de `sitemaps.yml` ne répond pas ou est illisible ; le sitemap unique garde les adresses de ce site du passage précédent (voir « Le sitemap unique ») ;
- **Manifestes et déclarations en erreur** : manifeste injoignable ou invalide, manifeste qui ne porte pas l'`id` de sa déclaration, doublon, déclaration refusée par le contrôle ;
- **Auteurs non reconnus** : nom absent de `authors.yml`, ou référentiel des auteurs invalide (voir « Corriger un nom non reconnu ») ;
- **Classement** : contenu publié sans `categories`, ou avec un thème ou une zone hors des listes de `classement.yml` (voir « Les listes du classement »), ou listes invalides. Ceux publiés depuis 30 jours au plus sont listés un par un, avec la valeur en cause ; les plus anciens sont seulement comptés, par type de contenu, pour suivre le classement du stock. Un contenu dont tous les thèmes sont hors liste compte comme hors liste, pas comme sans thème. Une zone absente n'est pas signalée : elle est facultative ;
- **Autres anomalies** : `parent` qui ne désigne aucun contenu, base précédente illisible.

Chaque ligne nomme le contenu, son fichier de déclaration et le problème, et chaque section dit comment corriger. Une anomalie ne fait pas échouer le passage : un contenu dont le manifeste ne répond pas garde son enregistrement de la base en ligne, ou en est absent s'il n'y était pas.

Le rapport se lit à deux endroits :

- sur la page de chaque passage, dans l'onglet **Actions** (résumé « Rapport de collecte ») ;
- dans l'issue **Rapport de collecte** du dépôt (étiquette `rapport-de-collecte`), tenue à jour par la collecte.

L'issue ne bouge que quand le rapport change :

- un problème **nouveau**, une base non publiée, une sauvegarde en échec ou un problème de sitemap, ajoute un commentaire qui mentionne les personnes de la variable `REPORT_MENTIONS` : elles reçoivent un e-mail ;
- un problème **résolu**, ou un contenu sans thème ou hors liste qui passe dans le décompte des plus anciens, met à jour la description, sans commentaire ni e-mail ;
- quand il ne reste plus aucun problème listé, un commentaire le dit et l'issue est **fermée**, même s'il reste des contenus anciens sans thème ou hors liste ; un problème qui revient la **rouvre** ;
- une issue fermée à la main alors qu'il reste des problèmes reste fermée tant que le rapport ne change pas ; au premier changement, elle est rouverte et mise à jour, avec un commentaire seulement s'il y a un problème nouveau ;
- un rapport identique au précédent ne touche pas l'issue : pas d'e-mail chaque jour pour le même problème.

Ne créez pas d'autre issue à l'étiquette `rapport-de-collecte` : la collecte utilise la plus ancienne. Une issue au même titre sans l'étiquette est ignorée.

### Quand un passage échoue

Un passage échoue (croix rouge, e-mail de GitHub à l'auteur du push) seulement quand la base n'a pas pu être publiée. La base en ligne reste alors inchangée, et le passage suivant reprend tout. L'échec est aussi signalé dans l'issue du rapport, avec le lien du passage, une seule fois tant qu'il dure. Une sauvegarde ou un sitemap en échec, eux, ne font pas échouer le passage : la base est publiée, et seule l'issue du rapport les signale.

La collecte s'arrête au bout de 20 minutes, alors qu'elle en prend 3 à 4. Quand l'hébergement ne répond plus, elle attendrait sinon chaque manifeste jusqu'à 30 secondes, et bloquerait les passages suivants pendant des heures.

Si le passage échoue avant même que R et `ofceweb` soient installés (réglage manquant, installation en échec), l'étape « Signaler un échec avant le rapport » ajoute à l'issue un commentaire « Passage échoué avant le rapport », lui aussi une seule fois tant que l'échec dure.

Si seule la mise à jour de l'issue échoue (API GitHub indisponible), le passage est en échec avec le message « Rapport de collecte non mis à jour… La base n'est pas en cause » : la base a bien été publiée, et le passage suivant rattrape le rapport, y compris le commentaire et son e-mail s'ils n'étaient pas partis.

### Sauvegardes de la base

Après chaque publication réussie, l'étape « Sauvegarder la base » copie la base publiée dans le dossier `data/backups/` du site de l'IFE, à côté de la base, sous un nom qui porte la date et l'heure UTC du passage, à la minute : `contents-2026-12-15T0617Z.json` pour un passage du 15/12/2026 à 06:17 UTC. Trier les noms les trie par date. Chaque copie se lit à son adresse, `https://ife.eco/data/backups/contents-2026-12-15T0617Z.json`, mais la liste du dossier n'est pas affichée : on trouve les noms par SSH ou dans le gestionnaire de fichiers d'OVH.

Toutes les copies sont gardées 30 jours. Au-delà, seule la première copie de chaque mois reste, sans limite de durée. Les autres sont supprimées par le passage suivant. Un fichier déposé à la main dans `data/backups/` sous un autre nom n'est jamais supprimé.

Un passage qui ne publie pas la base ne fait pas de copie. Si la copie ou le nettoyage échoue, la base reste publiée et le passage réussit ; le rapport de collecte signale la sauvegarde en échec, puis la retire au premier passage dont la sauvegarde réussit.

#### Remettre en ligne la base d'une date donnée

1. Choisissez la copie : la dernière avant le problème, ou celle d'une date où un contenu figurait encore dans la base.
2. Copiez-la à la place de `contents.json`, dans le dossier `data/` du site de l'IFE : par SSH avec le compte principal de l'hébergement (`cp backups/contents-2026-12-15T0617Z.json contents.json` depuis le dossier `data/`), ou par le gestionnaire de fichiers d'OVH.
3. Relancez le workflow avec **Run workflow**.

Le passage relancé part de la base remise en ligne comme base précédente. Il remet à jour tout contenu dont le manifeste répond, et reprend de la copie, tels quels, les contenus dont le manifeste ne répond pas : c'est ce que la copie permet de retrouver. Il ne ramène pas un contenu retiré d'un manifeste qui répond, par exemple un billet retiré du manifeste collectif du blog : ce manifeste remplace tout ce qui venait de lui, et le billet disparaît de nouveau. Un tel contenu reste lisible dans les copies. La base publiée par ce passage est elle-même recopiée, comme toute base publiée : la restauration laisse une trace dans les sauvegardes.

### Le sitemap unique

Les moteurs de recherche trouvent toutes les pages du site de l'IFE depuis un seul sitemap, `https://ife.eco/data/sitemap.xml`, déclaré dans `https://ife.eco/robots.txt`. Ce fichier `robots.txt` est écrit par le dépôt `ife_webhome` (`scripts/sitemap.R`) : il autorise tout le site, interdit `/data/` (la base et ses sauvegardes) sauf le sitemap, et déclare le sitemap. Il ne change pas quand le sitemap change.

Après chaque publication réussie, l'étape « Publier le sitemap » le recalcule. C'est un index qui renvoie vers une partie par source, dans `data/sitemaps/` :

- `base.xml` : une adresse par contenu publié de la base, celle de sa page (celle de son PDF pour une publication en PDF seul), datée de sa modification, sinon de sa publication. Une publication entre donc dans le sitemap au passage qui suit sa déclaration, et un contenu retiré (`status: retired`) en sort ;
- une partie par site de la liste des sites hors base, `sitemaps.yml`, nommée d'après le site (`ofce.xml`, `blog.xml`…) : les adresses du propre sitemap de ce site, pour les pages qui ne sont pas encore dans la base, ou seulement les pages que la liste nomme pour ce site. Le blog ne donne ainsi que ses pages « À propos » et d'accueil en anglais : ses billets viennent de la base seule, et un billet retiré en sort même si le blog le liste encore.

Dans toutes les parties, les adresses en `ofce.fr`, `www.ofce.fr`, `ofce.sciences-po.fr` et `www.ofce.sciences-po.fr` sont réécrites sous `https://ife.eco/ofce/`, et une page écrite `…/index.html` devient `…/`. Une adresse n'apparaît qu'une fois : la base passe d'abord, puis les sites dans l'ordre de la liste. Une adresse d'un site qui n'est pas sous `https://ife.eco/`, ou pas sous le dossier de son sitemap, est écartée : c'est la règle des sitemaps, et c'est en général une adresse fausse, qui se corrige dans le dépôt du site. Le nombre d'adresses écartées s'affiche, par site, dans l'étape « Publier le sitemap » du passage. Le 16/12/2026, c'est le cas du nowcast (une adresse, l'accueil de l'OFCE), de la prévision `prev2609` (adresses sans `prev/prev2609/`) et de `webstat` (adresses en `ofce.github.io`) : leurs adresses entreront d'elles-mêmes une fois leur dépôt corrigé.

Si le sitemap d'un site ne répond pas ou est illisible, la partie de ce site garde ses adresses du passage précédent, et le rapport de collecte signale le site. Si ces adresses du passage précédent ne peuvent pas être relues non plus, l'étape échoue sans rien envoyer, pour ne pas les perdre. Si l'étape échoue autrement, la base reste publiée, le sitemap en ligne reste celui du passage précédent, et le rapport le signale. Dans les deux cas, le passage réussit, et le signalement disparaît au premier passage où tout répond.

#### La liste des sites hors base

`sitemaps.yml` liste les sites dont les pages ne sont pas encore dans la base, un par élément : `name`, en minuscules, chiffres et tirets, qui donne le nom de sa partie (`base` est réservé), et `url`, l'adresse de son sitemap, sous `https://ife.eco/`. Un élément peut avoir aussi `pages`, la liste des seules adresses à reprendre de ce sitemap, écrites sous `https://ife.eco/` comme dans le sitemap unique (`…/` pour une page en `…/index.html`) : c'est le cas d'un site dont les contenus sont dans la base mais pas quelques pages, comme le blog. Une page de `pages` absente du sitemap du site n'entre pas dans le sitemap unique. Une modification de la liste, commitée sur `main`, relance la collecte. Une liste invalide fait échouer l'étape « Publier le sitemap », qui en donne la cause, sans toucher au sitemap en ligne.

- **Ajouter un site** : ajoutez un élément avec son nom et l'adresse de son sitemap.
- **Ajouter une page hors base au blog** (ou à un autre site qui a `pages`) : ajoutez son adresse à la liste `pages` du site ; sinon elle n'entre pas dans le sitemap.
- **Nouvelle prévision** : remplacez l'adresse de l'élément `prev` par celle du sitemap de la nouvelle prévision, par exemple `https://ife.eco/ofce/prev/prev2701/sitemap.xml`. Gardez le nom `prev`.
- **Retirer un site dont les contenus sont entrés dans la base** : supprimez son élément. Au passage suivant, sa partie est supprimée, et ses contenus restent dans le sitemap, tirés de la base. Les pages du site qui ne sont pas des contenus de la base (page d'accueil, « À propos »…) en sortent : ne retirez un site que si elles n'ont plus besoin d'être trouvées par les moteurs, ou une fois qu'elles sont dans la base.

#### Soumettre le sitemap aux moteurs de recherche

Ce n'est pas nécessaire : les moteurs lisent `robots.txt`. Pour suivre l'indexation du site, l'institut peut le soumettre lui-même :

- **Google Search Console** (`https://search.google.com/search-console`) : ajoutez la propriété `ife.eco` (vérification par un enregistrement DNS), puis menu **Sitemaps**, saisissez `https://ife.eco/data/sitemap.xml` et cliquez sur **Envoyer** ;
- **Bing Webmaster Tools** (`https://www.bing.com/webmasters`) : ajoutez le site `https://ife.eco/` (ou importez-le depuis Google Search Console), puis menu **Sitemaps**, **Envoyer un sitemap**, avec la même adresse.

### Débloquer la collecte quand la base en ligne est corrompue

Chaque passage part de la base en ligne. Si elle ne répond pas ou n'est pas lisible, le passage refuse de publier, pour ne pas perdre les enregistrements qu'il aurait repris. Si la base en ligne est réellement abîmée, tous les passages échouent avec le message « Base en ligne illisible ». Pour débloquer, remettez à sa place la dernière sauvegarde, comme décrit dans « Remettre en ligne la base d'une date donnée » : le passage relancé réussit sans perdre les contenus dont le manifeste ne répond pas. Ne supprimez pas `contents.json` : un passage sans base précédente perdrait ces contenus.

### Réactiver la collecte planifiée

GitHub désactive la collecte planifiée d'un dépôt public qui n'a reçu aucun commit depuis 60 jours. Les collectes au push et à la demande continuent de fonctionner. Pour réactiver la collecte planifiée : onglet **Actions**, workflow **Collecte de la base**, bouton **Enable workflow**.

### Réglages

Le workflow lit ses accès dans les réglages du dépôt (**Settings → Secrets and variables → Actions**), jamais dans un fichier :

- secrets `SSH_USER` et `SSH_KEY` : le compte SSH qui publie la base, `ofceslud-contentdb`, et sa clé privée. Le dossier de ce compte est celui de la base : la base est envoyée dans le dossier où arrive le compte. La clé publique correspondante est dans `.ssh/authorized_keys` de ce dossier. Pour changer de clé, on crée une nouvelle paire, on remplace la clé publique par le compte principal de l'hébergement et la clé privée dans le secret `SSH_KEY` ;
- variable `CONTENTS_URL` : l'adresse publique de la base ;
- variable `REPORT_MENTIONS` : les logins GitHub des personnes à prévenir par le rapport de collecte, séparés par des espaces (`xtimbeau autre-login`). Pour prévenir une personne de plus, ajoutez son login : aucun commit n'est nécessaire. Vide, l'issue est tenue à jour sans prévenir personne, et le résumé de chaque passage le signale. Chacun peut aussi suivre l'issue (bouton **Subscribe**) pour en recevoir les commentaires.

Pour lancer la même collecte en local, depuis un clone du dépôt :

```r
res <- ofceweb::collect_contents(".", previous = "contents.json")
res
ofceweb::write_contents(res, "contents.json")
```
