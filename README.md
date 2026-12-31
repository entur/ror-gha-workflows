# ror-gha-workflows

Reusable GitHub Actions workflows and composite actions for team RoR.

| Path | What it does | Used by |
|------|--------------|---------|
| `.github/workflows/deploy-handover.yml` | Deploys an image built in a public app repo from its internal `<app>-deployment-config` repo | anzu, github-slack-bridge, poiman, servicelinker |
| `.github/workflows/handover-image.yml` | The first half of `deploy-handover.yml`: picks the image and gets it into GAR | geocoder, smart-avvik |
| `.github/workflows/handover-trigger.yml` | The app side: asks `<app>-deployment-config` to deploy the image the run built | none yet |
| `.github/actions/gradle-cache` | Sets up Java and caches Gradle dependencies | geocoder, servicelinker |
| `.github/actions/jreleaser-release` | Publishes a Maven release to Maven Central with JReleaser | netex-java-model `v2.0.x` branches |

Maven libraries release with `entur/gha-maven-central` (see [entur/ror-tasks#49](https://github.com/entur/ror-tasks/issues/49)). The git-flow release and hotfix workflows that were here are removed.

## Deploy handover

`deploy-handover.yml` deploys an image built in a public app repo from its
internal `<app>-deployment-config` repo: it checks the app's build run, copies
its image artifact, scans it, pushes it to GAR and deploys it through dev, tst
and prd with the caller's `Approve` environment. See the comment at the top of
the workflow for the caller, and [entur/ror-tasks#45](https://github.com/entur/ror-tasks/issues/45)
for the setup it assumes. The caller needs a `SLACK_WEBHOOK_URL` secret for
failure alerts and passes it with `secrets: inherit`.

`handover-image.yml` is the first half on its own: it picks the image and gets
it into GAR, for callers with their own deploy steps (geocoder).

`handover-trigger.yml` is the other end: the app calls it after its image build
to start the deploy.

## Versioning

Releases come from release-please (`cd.yml`). Merging its release PR tags `vX.Y.Z` and moves `vX` and `vX.Y` to the same commit, so callers can use `@v1`. Don't push version tags by hand: release-please then fails on the existing tag, and `v1` stays behind.

To release:

1. Merge a `fix:` (patch) or `feat:` (minor) commit to `main`. `chore:` and `docs:` commits do not start a release.
2. release-please opens or updates the PR "chore(main): release X.Y.Z".
3. In that PR, select **Approve workflows to run**. The Actions token opens the PR, so `actionlint` waits for this approval. Merge the PR when `actionlint` passes.

Dependabot updates the actions that the workflows and composite actions use. A PR must pass `actionlint`.

## License

Licensed under the EUPL-1.2. See [LICENSE.txt](LICENSE.txt).
