<!-- translation-of: README.md sha256:6a2ea5b310b06590330084c05c0064c59669b0b397fddc86abb2c6981ebc9c88 -->
<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: MIT-0 -->

# githelper

[English](README.md)

githelper est un flux de travail Git sécurisé pour les branches thématiques et les pull requests. Il indexe les
modifications avec prudence, valide le message tel qu'il est écrit et pousse sans jamais forcer : l'historique distant
n'est jamais réécrit. Il tient hors de l'index les fichiers générés et les notes privées des agents de programmation
(`.claude/`, `.codex/`), et il refuse de valider sur la branche par défaut.

| Commande | Ce qu'elle fait |
| --- | --- |
| `start <branch>` | Crée une branche thématique à partir de la branche par défaut distante |
| `start <branch> --from <other>` | La crée plutôt à partir d'une autre branche, pour une pull request qui s'appuie sur une autre pas encore fusionnée |
| `update [message]` | Indexe toutes les modifications, valide et pousse ; `--message-file`, `--dry-run`, `--no-push` |
| `push` | Pousse les commits existants sans en créer |
| `sync` | Fusionne la branche par défaut distante dans la branche courante, sans pousser |
| `merge <branch>` | Fusionne une autre branche dans la branche thématique courante, sans pousser |
| `init [message]` | Crée et pousse le premier commit d'un dépôt vide, et refuse un dépôt qui a déjà un commit |
| `repo` | Affiche `owner/name` du dépôt distant, pour `gh pr create --repo "$(githelper repo)"` |
| `status` | Montre la branche, sa branche amont, la branche par défaut et ce qui n'est pas validé |
| `clean` | Retire de l'index les fichiers générés et ignorés |

Une branche thématique typique :

```sh
githelper start feature/name
githelper update --message-file message.txt
githelper sync          # fusionner la branche par défaut, puis tester
githelper push
```

## Installation

Les scripts d'installation compilent githelper avec Go à partir d'une copie du dépôt, puis l'installent. Dans un clone
de ce dépôt :

| Commande | Où va githelper | Chemin |
| --- | --- | --- |
| `./install.sh` | `$HOME/.local/bin/githelper`, le répertoire étant créé s'il manque | ajouté au `PATH` dans le profil du shell de connexion s'il manque |
| `./install.sh -p <dir>` | `<dir>/githelper` ; `<dir>` doit exister, et `sudo` est utilisé s'il n'est pas accessible en écriture, comme `/usr/bin` | ajouté au `PATH` de la même façon |
| `install.cmd` | `%USERPROFILE%\.local\bin\githelper.exe`, les dossiers étant créés s'ils manquent | ajouté au Path de l'utilisateur s'il manque |
| `install.cmd /globalenv` | le même | ajouté au Path de la machine ; nécessite un administrateur |
| `install.cmd /path<dir>`, `/path:<dir>` | `<dir>\githelper.exe` ; `<dir>` doit exister | Path de l'utilisateur, ou Path de la machine avec `/globalenv` |
| `Install-Githelper.ps1` | comme `install.cmd` | comme `install.cmd` |
| `Install-Githelper.ps1 -GlobalEnvironment` | comme `install.cmd /globalenv` | Path de la machine |
| `Install-Githelper.ps1 -Path <dir>`, avec ou sans `-GlobalEnvironment` | comme `install.cmd /path` | Path de l'utilisateur ou de la machine |

`install.sh` écrit dans le profil que lit son shell de connexion : `~/.bash_profile` pour bash (`~/.profile` s'il n'y
en a pas), `~/.zprofile` pour zsh, `~/.config/fish/conf.d/githelper.fish` pour fish, et `~/.profile` pour dash, ksh et
tout autre shell ; chaque répertoire une seule fois. `install.sh` est en `sh` POSIX, pour Linux, macOS et les BSD ;
`Install-Githelper.ps1` nécessite PowerShell 7. Leur aide s'obtient avec `install.sh -h`, `install.cmd /?` ou
`install.cmd /HELP`, et `Install-Githelper.ps1 -Help`. Les options de `install.sh` et de `install.cmd` respectent la
casse, sauf `/HELP` ; celles de `Install-Githelper.ps1` non.

Avec Go seul : `go install github.com/Progmasoft/githelper/cmd/githelper@latest`. githelper appelle `git` directement
avec ses arguments et ne construit jamais de commande shell.

## Licence

[MIT-0](LICENSE.txt). Le code propre de Progmasoft est également couvert par la
[Progmasoft Patent Grant 1.1](PATENTS.md). La participation suit le [Code de conduite](CODE_OF_CONDUCT.md).
