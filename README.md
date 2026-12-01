# contentdb

Journal des déclarations de la base des contenus de l'OFCE, du CEPII et de l'IFE.

Chaque contenu publié (document de travail, policy brief, blog, revue…) porte un **manifeste** qui le décrit. Pour qu'il entre dans la base des contenus, on le **déclare** ici : un petit fichier JSON qui donne l'adresse de son manifeste. La collecte lit ce journal, télécharge les manifestes et construit la base. Si la base est perdue, rejouer le journal la reconstruit à l'identique.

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

Un document de travail (WP) ou un policy brief (PB) se déclare de lui-même quand on le déploie en production avec `ofceweb::deploy()` ou `ofceweb::publish()`. Une fois le déploiement FTP terminé, `ofceweb` lit le manifeste publié, le valide, puis committe la déclaration sur `main`, au nom de la personne qui déploie (commit `Declare <id>`) :

- une première publication crée `registry/{annee}/{id}.json`, sous l'année de `date_published` du manifeste ;
- une nouvelle version d'un WP modifie ce fichier : nouvelle `manifest_url`, nouveau `pdf_url`, nouveaux `declared_at` et `declared_by` ;
- un redéploiement sans changement d'adresse ne fait aucun commit ;
- un contenu retiré (`status: retired`) n'est **pas** republié par un redéploiement : on le republie à la main (voir plus bas) ;
- rien n'est déclaré si le déploiement FTP échoue, ou si le manifeste publié est invalide.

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

## La collecte de la base

Le workflow **Collecte de la base** (onglet **Actions**) construit la base des contenus à partir de tout le journal et la publie sur le FTP, à l'adresse publique donnée par la variable `CONTENTS_URL` (voir « Réglages »). Cette adresse ne répond qu'après le premier passage réussi. Il se lance :

- à chaque push sur `main` qui modifie `registry/` : une déclaration entre dans la base quelques minutes après son commit (une pull request ne lance pas la collecte, sa fusion oui) ;
- chaque jour à 06:00 UTC, après le rendu du blog : les nouveaux billets du blog entrent dans la base sans nouvelle déclaration ;
- à la demande, par le bouton **Run workflow** du workflow, sans rien saisir.

Chaque passage relit tout le journal et retélécharge tous les manifestes. Un passage réussi remet donc toute la base à jour : il rattrape un passage manqué ou échoué. Deux passages ne tournent jamais en même temps.

### Lire le résultat d'un passage

Le journal de l'étape « Collecter la base » donne le nombre d'enregistrements et la liste des anomalies : manifeste injoignable ou invalide, déclaration refusée, doublon, `parent` qui ne désigne aucun contenu. Une anomalie ne fait pas échouer le passage : un contenu dont le manifeste ne répond pas garde son enregistrement de la base en ligne, ou en est absent s'il n'y était pas.

Un passage échoue (croix rouge, e-mail de GitHub) seulement quand la base n'a pas pu être publiée. La base en ligne reste alors inchangée, et le passage suivant reprend tout.

### Débloquer la collecte quand la base en ligne est corrompue

Chaque passage part de la base en ligne. Si elle ne répond pas ou n'est pas lisible, le passage refuse de publier, pour ne pas perdre les enregistrements qu'il aurait repris. Si la base en ligne est réellement abîmée, tous les passages échouent avec le message « Base en ligne illisible ». Pour débloquer, supprimez `contents.json` du dossier `data/` sur le FTP, puis relancez le workflow avec **Run workflow** : il reconstruit la base sans base précédente.

### Réactiver la collecte quotidienne

GitHub désactive la collecte quotidienne d'un dépôt public qui n'a reçu aucun commit depuis 60 jours. Les collectes au push et à la demande continuent de fonctionner. Pour réactiver la collecte quotidienne : onglet **Actions**, workflow **Collecte de la base**, bouton **Enable workflow**.

### Réglages

Le workflow lit ses accès dans les réglages du dépôt (**Settings → Secrets and variables → Actions**), jamais dans un fichier :

- secrets `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD` : le compte FTP ;
- variable `FTP_DATA_DIR` : le dossier de la base, vu depuis la racine du compte FTP, sans `/` au début ni à la fin ;
- variable `CONTENTS_URL` : l'adresse publique de la base.

Pour lancer la même collecte en local, depuis un clone du dépôt :

```r
res <- ofceweb::collect_contents(".", previous = "contents.json")
res
ofceweb::write_contents(res, "contents.json")
```
