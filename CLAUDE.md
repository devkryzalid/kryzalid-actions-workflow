# kryzalid-actions-workflow

This file provides guidance to Claude Code when working with code in this repository.

## Nature du repo

Bibliothèque centralisée de **reusable GitHub Actions workflows** (`workflow_call`) consommée par les repos clients KRYZALID. Pas de code applicatif : des workflows YAML dans `.github/workflows/`, plus les scripts PHP du workflow de sécurité dans `.github/scripts/`. Les repos clients référencent ces workflows via `uses: devkryzalid/kryzalid-actions-workflow/.github/workflows/<file>.yml@<ref>`.

Conséquence : **toute modification est une modification d'API publique**. Un changement de signature (inputs/secrets), de comportement de build/deploy, ou de path attendu sur le serveur casse potentiellement tous les repos consommateurs. Préférer ajouts rétro-compatibles (nouveaux inputs avec default), ne pas renommer ni supprimer de secret sans audit.

## Workflows disponibles

Tous prennent `inputs.environment` (`staging` | `production`) et le même set de secrets symétriques `*_STAGING` / `*_PROD` (`SSH_PRIVATE_KEY`, `SSH_USER`, `SERVER_HOST`, `PROJECT_PATH`) + `SLACK_WEBHOOK_URL`.

Le détail de chaque workflow (inputs, contrôles, pièges) est dans `.claude/rules/`, chargé quand on touche le fichier : `build-wordpress.md`, `update-wordpress.md`, `build-laravel-craft.md`, `build-node.md`.

| Workflow | Stack cible | Rule |
|---|---|---|
| `build-wordpress.yml` | WP avec thème Kryzaplate, Composer racine, smoke test et VPN de secours opt-in | `build-wordpress.md` |
| `build-wordpress-divi.yml` | WP avec Divi (pas de build front) | `build-wordpress.md` |
| `build-vuejs.yml` | Vue.js + serveur Node PM2 | `build-node.md` |
| `build-eclosion.yml` | Angular (legacy) | `build-node.md` |
| `build-eclosion-v2.yml` | Angular 21+ | `build-node.md` |
| `build-teedy.yml` | Teedy front | `build-node.md` |
| `build-teedy-backend.yml` | Teedy backend | `build-node.md` |
| `build-laravel.yml` | Laravel générique | `build-laravel-craft.md` |
| `build-craft.yml` | Craft CMS 5 | `build-laravel-craft.md` |
| `update-wordpress.yml` | MAJ WP par PR lancées par Kryzawatch | `update-wordpress.md` |
| `security-update-wordpress.yml` | Ancien workflow de MAJ de sécurité (appelants Q2) | `update-wordpress.md` |

## Patterns transverses (à respecter pour cohérence)

### Workflow-level
- **`permissions: contents: read`** (minimum nécessaire — ces workflows utilisent SSH, pas le `GITHUB_TOKEN`).
- **`concurrency:` group** par workflow + environment + repository, avec `cancel-in-progress: false` pour ne jamais interrompre un deploy déjà parti.

### Job-level
- **Le moins de jobs possible** : GitHub facture chaque job arrondi à la minute supérieure, un job de 4 s coûte une minute. Chaque workflow de build fait tout dans un seul job (secrets, build, déploiement, notification). `update-wordpress.yml` et `security-update-wordpress.yml` gardent deux jobs, qui ne tournent jamais sur le même événement (`update` au dispatch, `closed` à la fermeture de la PR).
- **Vérification des secrets** en premier : contrôle la présence des secrets selon `environment` et fail-fast. Tout nouveau workflow doit l'inclure, en step du job principal, jamais en job séparé.
- **Sélection ternaire des secrets** : `${{ inputs.environment == 'staging' && secrets.X_STAGING || secrets.X_PROD }}`. Garder ce pattern (pas de `if:` au niveau job pour switcher).
- **Actions tierces SHA-pinned** avec commentaire de version :
  - `actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd # v6.0.2`
  - `webfactory/ssh-agent@e83874834305fe9a4a2997156cb26c5de65a8555 # v0.10.0`
  - `slackapi/slack-github-action@45a88b9581bfab2566dc881e2cd66d334e621e2c # v3.0.3`
  - `actions/create-github-app-token@bcd2ba49218906704ab6c1aa796996da409d3eb1 # v3.2.0` (workflows de mise à jour)

  Pas de `actions/setup-node` : Node est géré par `nvm` sur le serveur cible, pas sur le runner.

### SSH
- **`ssh-keyscan -H "$SERVER_HOST" >> ~/.ssh/known_hosts`** dans un step dédié, **sans** `StrictHostKeyChecking=no` ensuite. Plus de bypass MITM silencieux. 2 essais de 8 s sur tous les workflows de build : au-delà, l'IP du runner est bloquée et seule une relance (ou le VPN de secours de `build-wordpress.yml`) débloque.
- **Heredoc SSH** : `bash -s -- "$ARG1" "$ARG2" <<'BASH' ... BASH` avec `set -euo pipefail`. Quoter le délimiteur (`'BASH'`) pour empêcher l'expansion locale des `$VAR` — les variables sont passées en arguments positionnels (`$1`, `$2`).
- **Récupération du code** : toujours `git fetch --all --prune` puis `git reset --hard "origin/$BRANCH"`. Jamais `git pull` (non déterministe en présence de modifs locales).


### Notifications Slack
- **`slackapi/slack-github-action@v3.0.3`** avec `webhook:` + `webhook-type: incoming-webhook` + `errors: true` (plus de `SLACK_WEBHOOK_URL` en env var, et un échec de POST fait failer le step au lieu de passer silencieusement).
- **Notification en fin de job principal** : steps en `if: always()`, statut via `job.status != 'success'`. Formatage via Block Kit dans un `attachments[]`.
- **`attachments[].color` croise statut et environnement** : prod `#1d7e2a` succès / `#a01515` échec (saturé), staging `#3ec55c` succès / `#d97706` échec (plus clair), `#f0ad4e` pour les warnings `check-files`.
- **Step `Préparer les variables du message`** (`id: meta`) qui définit `color`, `icon`, `env_label`, `deploy_date`, `commit_msg`, `stack_name`, `stack_logo`, `sha_short` en outputs groupés (`{ ... } >> "$GITHUB_OUTPUT"` pour éviter SC2129).
- **`attachments[].fallback` obligatoire** : Slack ne génère aucun aperçu de notification (push mobile, notif desktop, liste de channels) à partir du contenu des `blocks`. Sans `fallback` — ou sans `text` de premier niveau — l'aperçu est vide. Format retenu : `<icon> <env_label> — <repo> (<branch>) — <actor>`, en texte brut sans mrkdwn. Ne pas utiliser `text` de premier niveau : il s'afficherait comme une ligne visible en doublon du block header.
- **Échappement du commit message** : `head -1 | sed 's/\\/\\\\/g; s/"/\\"/g' | tr -d '\r'` (échappe backslashes et guillemets, retire CR, garde uniquement la première ligne).

### Validation
- **`yamllint .github/workflows/`** ou **`actionlint .github/workflows/*.yml`** avant commit. `actionlint` détecte les variables GHA invalides, les SC* shellcheck, les contextes incorrects.

## Conventions de commit

Conventions de l'agence (`claude-code-guidelines`). Le style emoji-préfixé (`✨ Add …`) n'apparaît plus depuis octobre 2026 : Conventional Commits en anglais, comme le reste de l'historique (`fix(build): …`, `feat(eclosion): …`).

## Branche

`main` est la branche de release ; le travail passe par `dev` puis une PR vers `main`. Les repos consommateurs pinnent souvent `@main` (pas de tag de version) — donc tout merge sur `main` est immédiatement actif en prod ailleurs. Tester localement (ou sur un repo client en staging) avant de merger. **À envisager** : tagger un `v1` stable et migrer progressivement les consommateurs vers `@v1` pour découpler la cadence de cette lib de la prod client.
