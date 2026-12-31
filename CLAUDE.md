# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Reusable GitHub Actions workflows and composite actions for team RoR. Other repos call them by the `v1` tag. See README.md for what each one does and who uses it.

```
.github/
├── workflows/
│   ├── deploy-handover.yml    # REUSABLE: image from a public app repo -> GAR -> dev/tst/prd
│   ├── handover-image.yml     # REUSABLE: the image half of deploy-handover.yml
│   ├── handover-trigger.yml   # REUSABLE: the app side, dispatches to <app>-deployment-config
│   ├── actionlint.yml         # PR check
│   └── cd.yml                 # release-please
├── actions/
│   ├── gradle-cache/          # Java setup and Gradle cache
│   └── jreleaser-release/     # Maven Central publish (netex-java-model v2.0.x branches)
└── dependabot.yml
```

## Changing workflows

1. A change to a reusable workflow or action reaches callers when the release-please PR is merged and moves `v1`. Never push version tags by hand.
2. A removed input, output or file breaks callers on `@v1`. Check the callers in README.md first.
3. Pin third-party actions to a commit SHA with a version comment. `entur/*` actions and workflows stay on their major tag.
4. Run `actionlint` before you push. The PR check runs it too.
