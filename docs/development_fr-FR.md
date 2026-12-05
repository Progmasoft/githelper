<!-- translation-of: development.md sha256:7d24925ab9c972fc06568b18b58bdb96decca00d0bf408f35d6a1c275e730a24 -->
<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: MIT-0 -->

# Développement

[English](development.md)

githelper nécessite Go.

```sh
go vet ./...
go test ./...
gofmt -l .
./install.sh            # ou install.cmd, Install-Githelper.ps1
```

La CI lance go vet, les tests et gofmt sous Linux, Windows et macOS ; lance `install.sh` sous Linux et macOS (avec
ShellCheck) et les deux scripts Windows sous Windows ; et vérifie les workflows avec zizmor et actionlint.

Chaque document a une traduction française à côté de lui, `<name>_fr-FR.md`, dont la première ligne contient le
SHA-256 du texte anglais qu'elle traduit. La CI échoue lorsqu'un document n'a pas de traduction ou a changé depuis sa
traduction :

```sh
python3 helpers/check-translations.py --language fr-FR
python3 helpers/check-translations.py --language fr-FR --stamp docs/development_fr-FR.md
```

Modifiez la traduction en même temps que le document anglais, puis écrivez son nouveau hash avec `--stamp`.
