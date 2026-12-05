<!-- translation-of: architecture.md sha256:7d202d6cc829d28554c0a31de037685e88dd7a12019dcd27fc12a79850517f00 -->
<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: MIT-0 -->

# Architecture

[English](architecture.md)

| Paquet | Ce qu'il fait |
| --- | --- |
| `cmd/githelper` | Le point d'entrée. |
| `internal/githelper` | Les commandes, construites avec Cobra (`cli.go`) ; les flux de `update`, `push`, `sync`, `start`, `status` (`workflow.go`) et de `start --from`, `merge`, `init`, `repo` (`branches.go`) ; l'hygiène de l'index pour les chemins générés et privés (`hygiene.go`) ; la portée d'un commit (`scope.go`). |
| `internal/console` | La façon dont une commande Git s'affiche comme une étape, avec sa sortie et sa durée. |

Chaque flux atteint Git par l'interface `gitRunner` (`git.go`), qui lance `git` directement avec ses arguments et
jamais par un shell. Les tests la remplacent par un dépôt scénarisé, de sorte que chaque flux est vérifié commande par
commande sans dépôt réel.

Les garde-fous :

- rien n'est validé sur la branche par défaut, sauf le premier commit d'un dépôt vide (`init`) ;
- un push ne force jamais ;
- `sync` et `merge` exigent un arbre de travail propre et ne poussent pas ;
- les fichiers générés et `.claude/`, `.codex/` sont retirés de l'index avant et après l'indexation.
