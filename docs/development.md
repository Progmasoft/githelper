<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: MIT-0 -->

# Development

[Français](development_fr-FR.md)

githelper needs Go.

```sh
go vet ./...
go test ./...
gofmt -l .
./install.sh            # or install.cmd, Install-Githelper.ps1
```

CI runs go vet, the tests and gofmt on Linux, Windows and macOS; runs `install.sh` on Linux and macOS (with
ShellCheck) and both Windows scripts on Windows; and checks the workflows with zizmor and actionlint.

Every document has a French translation beside it, `<name>_fr-FR.md`, whose first line holds the SHA-256 of
the English text it translates. CI fails when a document has no translation or changed since it was translated:

```sh
python3 helpers/check-translations.py --language fr-FR
python3 helpers/check-translations.py --language fr-FR --stamp docs/development_fr-FR.md
```

Change the translation together with the English document, then write its new hash with `--stamp`.
