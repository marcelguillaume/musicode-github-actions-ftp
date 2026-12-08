# Déploiement FTPS avec GitHub Actions

Workflow GitHub Actions qui déploie une application PHP (Musicode) sur un hébergement mutualisé par FTPS, à chaque push sur `main`.

## Ce que fait le workflow

Fichier : [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)

1. Récupère le code du dépôt.
2. Installe PHP 8.5 et Composer sur le runner GitHub.
3. Vérifie la syntaxe de tous les fichiers PHP de `app/` et `public/`.
4. Installe les dépendances de production (`composer install --no-dev`) : le dossier `vendor/` est construit sur le runner, pas sur le serveur.
5. Envoie par FTPS uniquement les fichiers modifiés depuis le dernier déploiement, avec [SamKirkland/FTP-Deploy-Action](https://github.com/SamKirkland/FTP-Deploy-Action).

Un nouveau push annule le déploiement en cours (`concurrency`). On peut aussi lancer le workflow à la main depuis l'onglet **Actions** (`workflow_dispatch`).

## Mise en place dans votre projet

1. Copiez `.github/workflows/deploy.yml` dans votre dépôt, au même chemin.
2. Dans **Settings > Secrets and variables > Actions**, créez trois secrets :

| Secret         | Valeur                                     |
|----------------|--------------------------------------------|
| `FTP_SERVER`   | adresse du serveur FTPS                    |
| `FTP_USERNAME` | votre utilisateur FTP                      |
| `FTP_PASSWORD` | votre mot de passe FTP                     |

3. Poussez sur `main` et suivez le déploiement dans l'onglet **Actions**.

## Organisation attendue sur le serveur

```
/ (racine du compte FTP)
├── .env          déjà présent, jamais envoyé ni écrasé
├── app/
├── public/       racine du site (DocumentRoot)
├── vendor/
└── composer.json
```

- Le fichier `.env` contient les accès à la base de données. Il est exclu du déploiement : il reste sur le serveur et n'est jamais versionné.
- Les fichiers Docker, le `README.md` et le dossier `.github/` ne sont pas envoyés.
- L'action garde l'état du dernier envoi dans `.ftp-deploy-sync-state.json` à la racine du compte. Supprimez ce fichier pour forcer un envoi complet.

## Adapter le workflow

- Autre branche : modifiez `on.push.branches`.
- Autre dossier de destination : modifiez `server-dir` (il doit se terminer par `/`).
- Fichiers à ne pas envoyer : ajoutez-les dans `exclude`.
- FTP sans TLS : remplacez `protocol: ftps` par `protocol: ftp` (déconseillé, le mot de passe circule en clair).
