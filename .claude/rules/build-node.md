---
paths:
  - ".github/workflows/build-vuejs.yml"
  - ".github/workflows/build-eclosion*.yml"
  - ".github/workflows/build-teedy*.yml"
---

# Workflows Node (Vue, Angular e-closion, Teedy)

| Workflow | Stack cible | Comportement clé |
|---|---|---|
| `build-vuejs.yml` | Vue.js + serveur Node PM2 | Node via nvm (input `node_version`, default 16.20.2), `git reset --hard`, `npm ci` systématique, génère `.env.server`, `npm run build`, `pm2 reload <pm2_app_name>` (ou `pm2 start` au premier run). Step `Verify server status` qui fait failer le workflow si PM2 n'est pas online. Inputs paramétrables : `node_version`, `pm2_app_name` (default `kryzahub-server`), `pm2_entrypoint` (default `server/index.js`), `server_port` (default `3000`). |
| `build-eclosion.yml` | Angular (legacy) | Node 16.14.0 par défaut (input `node_version`), build via `node_modules/@angular/cli/bin/ng.js build --configuration production`, copie `.htaccess`/`robots.txt`/`sitemap*.{xml,xsl}` (sitemap uniquement sur `main`). Step de déploiement, après le build, qui promeut `dist/` en `releases/<timestamp>/` puis swap atomique du symlink `www`. Inclut des steps `check-files` (en `continue-on-error`, un échec ne bloque pas le déploiement) qui notifient Slack si `.browserslistrc` ou `.eslintrc.json` manquent. Input `releases_to_keep` (default 5). En production, vide le cache du site en fin de déploiement (`/clearcache`, secret optionnel `CLEARCACHE_KEY`, domaine déduit de `PROJECT_PATH_PROD`) ; un échec donne un avertissement sans faire échouer le déploiement. |
| `build-eclosion-v2.yml` | Angular 21+ | Variante moderne. Node 22.17.1 par défaut, build via `npm run build` (suppose `angular.json: defaultConfiguration: "production"` côté consommateur), `check-files` cherche `eslint.config.{js,cjs,mjs}` + `tsconfig.json`. Nouvel input `lint_before_build` (boolean, default false) qui exécute `npm run lint` sur le serveur avant le build avec fail-fast si le script `lint` est absent. Garde stricte sur la version Node post-`nvm use`/`install`. Groupe de concurrence `deploy-eclosion-v2-*` (évite la collision avec v1 pendant la migration). **Prérequis serveur** : `nvm` installé, Node 22 installable. En production, vide le cache du site en fin de déploiement (`/clearcache`, secret optionnel `CLEARCACHE_KEY`, domaine déduit de `PROJECT_PATH_PROD`) ; un échec donne un avertissement sans faire échouer le déploiement. |
| `build-teedy.yml` | Teedy front (Node via nvm serveur) | `npm run build` (staging) ou `npm run build:prod` (prod), même mécanisme `releases/` + symlink que eclosion. Input `releases_to_keep` (default 5). |
| `build-teedy-backend.yml` | Teedy backend | SSH → `git reset --hard origin/<branch>` (pas de build) |

## Déploiement par releases (eclosion, teedy)

Le swap se fait via **`releases/` + symlink atomique** :
1. Le build produit `dist/`.
2. Le step de déploiement déplace `dist/ → releases/<timestamp>/`.
3. Swap atomique : `ln -sfn releases/<timestamp> www-new && mv -Tf www-new www`.
4. Rotation : conserve les N dernières releases (input `releases_to_keep`).

**Migration legacy → symlink** : si `www` est encore un dossier réel (pas un symlink) au premier run de cette version, le workflow détecte le cas, déplace `www → wwwbkp-legacy-<timestamp>`, puis crée le symlink. Migration unique et automatique. Le rollback consiste à `ln -sfn releases/<previous> www` (atomique).

**Préservation du sitemap.xml** : sur `main` uniquement, lu via `readlink -f www` (suit le symlink) avant le swap.
