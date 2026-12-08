# Déploiement FTPS avec GitHub Actions

Workflow GitHub Actions qui déploie une application PHP (Musicode) sur un hébergement mutualisé par FTPS, à chaque push sur `main`.

Tout le code de l'application vit dans le dossier `public/` du dépôt. Son contenu est publié à la racine du site.

## Ce que fait le workflow

Fichier : [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)

1. Récupère le code du dépôt.
2. Installe PHP 8.5 sur le runner GitHub.
3. Vérifie la syntaxe de tous les fichiers PHP de `public/`.
4. Envoie par FTPS le contenu de `public/`, uniquement les fichiers modifiés depuis le dernier déploiement, avec [SamKirkland/FTP-Deploy-Action](https://github.com/SamKirkland/FTP-Deploy-Action).

Un nouveau push annule le déploiement en cours (`concurrency`). On peut aussi lancer le workflow à la main depuis l'onglet **Actions** (`workflow_dispatch`).

Le fichier `.env` (accès à la base de données) est déjà présent sur le serveur : il est exclu du déploiement et n'est jamais écrasé. Ne le versionnez pas.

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
- Autre dossier source ou de destination : modifiez `local-dir` ou `server-dir` (ils doivent se terminer par `/`).
- Fichiers à ne pas envoyer : ajoutez-les dans `exclude`.
- Forcer un envoi complet : supprimez `.ftp-deploy-sync-state.json` sur le serveur.
- FTP sans TLS : remplacez `protocol: ftps` par `protocol: ftp` (déconseillé, le mot de passe circule en clair).
