# Déploiement FTPS avec GitHub Actions

Workflow GitHub Actions qui déploie une application PHP (Musicode) sur un hébergement mutualisé par FTPS, à chaque push sur `main`.

Tout le contenu du dépôt est publié à la racine du compte FTP, qui est aussi la racine du site. Votre `index.php` doit donc être à la racine du dépôt :

```
index.php
.htaccess
composer.json
controllers/
models/
views/
assets/
```

## Ce que fait le workflow

Fichier : [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)

1. Récupère le code du dépôt.
2. Installe PHP 8.5 et Composer sur le runner GitHub.
3. Vérifie la syntaxe de tous les fichiers PHP du dépôt.
4. Installe les dépendances Composer de production, si le dépôt contient un `composer.json`.
5. Envoie le site par FTPS à la racine du compte, uniquement les fichiers modifiés depuis le dernier déploiement, avec [SamKirkland/FTP-Deploy-Action](https://github.com/SamKirkland/FTP-Deploy-Action).

Un nouveau push annule le déploiement en cours (`concurrency`). On peut aussi lancer le workflow à la main depuis l'onglet **Actions** (`workflow_dispatch`).

## Le fichier .env

Le `.env` est déjà présent sur le serveur, à la racine du compte, à côté de votre `index.php`. Il contient les accès à votre base de données :

```
BDD_HOST=127.0.0.1
BDD_NAME=...
BDD_USER=...
BDD_PASSWORD=...
```

Il est exclu du déploiement et n'est jamais écrasé. Ne le versionnez pas, et lisez l'hôte de la base depuis `$_ENV['BDD_HOST']` plutôt que de l'écrire en dur dans le code.

## Mise en place dans votre projet

1. Copiez `.github/workflows/deploy.yml` dans votre dépôt, au même chemin.
2. Dans **Settings > Secrets and variables > Actions**, créez trois secrets :

| Secret         | Valeur                                     |
|----------------|--------------------------------------------|
| `FTP_SERVER`   | adresse du serveur FTPS                    |
| `FTP_USERNAME` | votre utilisateur FTP                      |
| `FTP_PASSWORD` | votre mot de passe FTP                     |

3. Poussez sur `main` et suivez le déploiement dans l'onglet **Actions**.

## Adapter le workflow

- Autre branche : modifiez `on.push.branches`.
- Code dans un sous-dossier du dépôt : modifiez `local-dir` (il doit se terminer par `/`), par exemple `./src/`.
- Fichiers à ne pas envoyer : ajoutez-les dans `exclude`.
- Forcer un envoi complet : supprimez `.ftp-deploy-sync-state.json` à la racine du compte.
- FTP sans TLS : remplacez `protocol: ftps` par `protocol: ftp` (déconseillé, le mot de passe circule en clair).
