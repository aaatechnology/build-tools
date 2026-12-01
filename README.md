# build-tools

Shared CI workflows and common Gradle build logic for aaatechnology Android app
repos. The workflows were extracted after the same GitHub Actions storage-quota bug
was found independently copy-pasted across six app repos; the Gradle plugin
followed the same pattern after the same versioning/Jacoco/signing boilerplate
turned up duplicated in every app's own `build.gradle.kts` - fixing each once here
means neither can silently drift out of sync per-repo again.

## Workflows

### Product flavours (all three workflows, from 0.14.0)

Every workflow takes `flavors`: `all` (the default: every flavour the app has) or a
comma/space-separated list such as `free,pro`. Nothing else about a flavour is passed
in: the workflows ask Gradle, through this plugin's `printAppInfo` task, for each
selected flavour's applicationId, Firebase app ID (looked up in `google-services.json`
by package name), task names and output paths:

```
./gradlew -q printAppInfo -PappFlavors=all
APP_FLAVORS=free pro
FREE_APPLICATION_ID=com.example.app
FREE_FIREBASE_APP_ID=1:123:android:abc
FREE_DEBUG_ASSEMBLE_TASK=assembleFreeDebug
...
PRO_APPLICATION_ID=com.example.app.pro
...
```

An app **without** product flavours has exactly one flavour, named `default`
(`DEFAULT_APPLICATION_ID`, `DEFAULT_DEBUG_ASSEMBLE_TASK=assembleDebug`, ...), so such an
app needs no flavour configuration at all. The task fails before anything is built when
a requested flavour doesn't exist, a real flavour is named `default`, or
`google-services.json` exists but has no client for a selected flavour's package (its
Firebase upload would otherwise go to another app). Run it locally to see exactly what
CI will use.

To choose flavours when running a workflow by hand, give the caller's
`workflow_dispatch` a `choice` input and pass it on (pull requests and pushes keep the
default `all`):

```yaml
on:
  workflow_dispatch:
    inputs:
      flavors:
        description: 'Flavours'
        type: choice
        options: [ all, free, pro ]
        default: all
...
    with:
      flavors: ${{ inputs.flavors || 'all' }}
```

### Wear OS companion (all three workflows, from 0.18.0)

Every workflow takes `wear_module` (default `wear`; empty turns it off). When the app has
that module (its folder has a `build.gradle(.kts)` and `settings.gradle(.kts)` includes it),
the watch app comes along; an app without one runs exactly as before, so most apps need no
change. The module doesn't apply this plugin (its `printAppInfo` describes the phone app
only): it sets its own version from `-PreleaseVersionName` / `-PreleaseVersionCode` plus a
fixed versionCode offset (Play needs a distinct code per bundle), and its own release signing.

- **CI:** after the phone's build, tests and Firebase upload (all unchanged), builds
  `:<module>:assembleDebug` and runs `:<module>:testDebugUnitTest`, and the PR comment gets a
  "⌚ Wear OS" section in the flavours' format (package, version and versionCode, the result;
  failing tests and Gradle's error when it fails). A failure fails the check at the end, so
  it holds back auto-merge.
- **Internal testing:** builds `:<module>:bundleRelease` (and `assembleRelease`, whose
  `output-metadata.json` gives the watch app's package and versionCode) with the phone's
  version, uploads it to Play's **`wear:internal`** track (skipped when that versionCode is
  already there), attaches the AAB to the GitHub release and adds a "⌚ Wear OS" line to the
  PR comment.
- **Production promote:** promotes the newest `wear:internal` build to **`wear:production`**
  in the phone package it shares, with the same rule (only when newer) and rollout.

A watch build, upload or promotion failure is a warning (in the run and the PR comment), not
a failed release: the phone's upload, tag and GitHub release go ahead. Before the first upload,
add the Wear OS form factor to the app in Play Console (Test and release → Advanced settings →
Form factors), or the `wear:internal` upload is rejected.

### `ci-build-test.yml` (reusable)

For each selected flavour, builds the debug APK, runs unit tests + Jacoco coverage,
and distributes the APK via Firebase App Distribution to that flavour's own Firebase
app; one PR comment covers every flavour and is updated on every run. When the run fails
(from 0.14.1), the comment says which flavour failed, lists its failing unit tests and
Gradle's error, and links to the run and its test and coverage reports (an artifact, only on
failure, kept 3 days); a failure before the build starts (e.g. the Gradle download) is
reported too.
Call it from an app repo's own workflow like:

```yaml
name: CI - Build, Test & Debug APK

on:
  pull_request:
    branches: [ develop, main ]
    paths-ignore:
      - '**.md'
  # Optional: lets anyone retrigger this build by commenting "build-it" on a PR.
  # The job-level `if:` below is what actually filters this down to that keyword -
  # every other issue_comment event falls through without invoking the reusable
  # workflow at all. Omit this whole block if you don't want comment-triggered
  # rebuilds for a given app repo.
  issue_comment:
    types: [ created ]
  workflow_dispatch:

concurrency:
  # Keyed on the PR/issue number for issue_comment events (github.ref is just the
  # default branch there, which would otherwise put every PR's "build-it" comment
  # into the same concurrency group and cancel each other out).
  group: ci-${{ github.workflow }}-${{ github.event.issue.number || github.ref }}
  cancel-in-progress: true

jobs:
  build:
    if: >
      github.event_name != 'issue_comment' ||
      (github.event.issue.pull_request != null &&
       contains(github.event.comment.body, 'build-it'))
    # Required on the caller if this repo's default Actions token permissions
    # (Settings -> Actions -> General -> Workflow permissions) aren't "Read and
    # write" - without it, the reusable workflow's own contents:write/
    # pull-requests:write request gets capped down to the repo default and the
    # call fails at startup with "Invalid workflow file" / "The nested job ...
    # is requesting ..., but is only allowed ...". Harmless to include even when
    # the repo default is already permissive enough.
    permissions:
      contents: write
      pull-requests: write
    uses: aaatechnology/build-tools/.github/workflows/ci-build-test.yml@main
    with:
      app_display_name: Age Calculator
      auto_merge_to_develop: true
    secrets: inherit
```

Required secrets on the calling repo: `CREDENTIAL_FILE_CONTENT`,
`GH_PACKAGES_READ_TOKEN`. `FIREBASE_APP_ID` is now only a fallback for an app with a
single flavour and no `google-services.json`.

`auto_merge_to_develop` (optional, default `false`) queues GitHub's native auto-merge
on any PR targeting `develop` once this job succeeds. It does **not** bypass review -
auto-merge only actually merges once every branch-protection requirement on `develop`
is also satisfied (e.g. an approving review). Two prerequisites on the calling repo,
both admin-only settings:

- Settings → General → Pull Requests → **Allow auto-merge** must be checked, or
  `gh pr merge --auto` fails outright.
- `develop` needs a branch protection rule requiring at least one approving review
  and this workflow's status check (`build / build`), or auto-merge has nothing to
  wait for and merges as soon as the build passes with no review at all.

**UI tests (from 0.15.0):** `run_ui_tests` (optional, default `false`) also runs each
built flavour's instrumented tests (`connected<Variant>AndroidTest`) on an Android
emulator (`reactivecircus/android-emulator-runner`, a `google_apis` x86_64 image at
`ui_test_api_level`, default `36`, with KVM on the standard `ubuntu-latest` runner) and
adds **UI tests** (passed/total, and the failing ones) and **UI test coverage** to each
flavour in the PR comment. It's slow (an emulator boot, then each flavour's suite), so a
caller usually turns it on for release PRs only:

```yaml
    with:
      run_ui_tests: ${{ github.event.pull_request.base.ref == 'main' }}
```

The coverage comes from the plugin's `uiTestJacocoReport` and needs
`android.buildTypes.debug { enableAndroidTestCoverage = true }` in the app; without it the
comment says the report wasn't found. By default the UI tests only report: a failing test
or an emulator that won't start shows ❌ in the comment (and uploads the reports artifact)
but doesn't fail the check. Set `fail_on_ui_test_failure: true` to make it fail.

**Comment-triggered rebuilds:** the `issue_comment`/`if:` block above is entirely the
calling repo's responsibility - this reusable workflow itself doesn't declare or filter
on any trigger (it's `workflow_call`-only), it just needs to resolve the same PR head/
base SHAs a `pull_request` event gets for free, since `issue_comment` only carries the
issue/PR number. See the "Resolve PR context" step in `ci-build-test.yml` for how that
works. A calling repo that omits the `issue_comment` trigger simply never exercises
this path - no changes needed there to stay on the old pull_request/workflow_dispatch-
only behavior.

### `cd-internal-testing.yml` (reusable)

For each selected flavour, builds a signed release App Bundle + APK, uploads the AAB
to that flavour's own package on Play Store Internal Testing, uploads the release APK
to its Firebase app, and - only once every flavour's
upload is confirmed successful - creates the git tag + draft GitHub release that
records the shipped version. Call it on push to `main`:

```yaml
name: CD - Deploy to Internal Testing

on:
  push:
    branches: [ main ]
  workflow_dispatch:

# No cancel-in-progress: a Play Store / Firebase upload should never be killed
# mid-flight. This just queues a second trigger instead of letting two releases
# run concurrently against the same track.
concurrency:
  group: release-play-store-${{ github.ref }}

jobs:
  release:
    # See the note under ci-build-test.yml's example above - required unless this
    # repo's default Actions token permissions are already "Read and write".
    permissions:
      contents: write
      pull-requests: write
    uses: aaatechnology/build-tools/.github/workflows/cd-internal-testing.yml@main
    with:
      app_display_name: Age Calculator
      play_internal_testing_link: ${{ vars.PLAY_INTERNAL_TESTING_LINK }}
    secrets: inherit
```

Required secrets on the calling repo: `ANDROID_KEYSTORE_BASE64`,
`ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`,
`PLAY_SERVICE_ACCOUNT_JSON`, `CREDENTIAL_FILE_CONTENT`, `GH_PACKAGES_READ_TOKEN`
(`FIREBASE_APP_ID` only as the single-flavour fallback).
`play_internal_testing_link` is optional (an org/repo variable, not a secret) -
omit the `with:` line entirely if you don't have one, rather than passing an empty
string. When set, it's posted in the release PR comment and (from 0.17.0) in the
Firebase App Distribution release notes, so testers can open it from the App Tester app.

All selected flavours ship as one version (one tag, one draft GitHub release with each
flavour's AAB and mapping file). The tag and release are only created once **every**
flavour has reached Internal Testing; if one fails, re-run the workflow: flavours whose
versionCode is already on Internal Testing are skipped (Play rejects a duplicate), and
the rest are uploaded. The PR comment lists the Play and Firebase result per flavour.

**Versioning is git-native, not file-based.** The calling app's `app/build.gradle.kts`
must derive `versionCode`/`versionName` from git (see AgeCalculator's for the
pattern: `git rev-list --count HEAD` for versionCode, `git describe --tags` for
versionName, both overridable via `-PreleaseVersionCode`/`-PreleaseVersionName` -
this workflow passes those explicitly for the actual release build). There's no
`version.properties` to keep in sync across branches:

- **The next version** comes from the latest reachable `X.Y.Z` tag plus the release
  PR's declared bump type - see `## Version Bump` in the release PR template
  (`major`/`minor`/`patch`, default `patch`; below), extracted the same way
  `## Release Notes` is. With no tag yet at all, the first release is always `1.0.0`.
- **versionCode** is the calling repo's total commit count (`git rev-list --count`) -
  deterministic from any commit, so `promote-to-production` can reproduce the exact
  same number later purely from a tag, without needing to persist it anywhere.
- **The tag itself is only created after a confirmed successful Play Store upload** -
  a failed release leaves no trace (no orphaned tag or draft release) to clean up;
  the next attempt just recomputes the same next version fresh.

Requires `fetch-depth: 0` on checkout (already set in this workflow) - a shallow
checkout can't see the tags or full commit history this depends on.

**PR templates:** the canonical copies are `templates/PULL_REQUEST_TEMPLATE/default.md`
(feature PRs into `develop`) and `release.md` (release PRs into `main`) in this repo,
versioned with it (each release tag holds the templates as released). GitHub only shows
a PR template from the repo the PR is opened in, so each app repo keeps identical copies
in `.github/PULL_REQUEST_TEMPLATE/` (`release.md` opened with `?template=release.md`) and
updates them from here when it moves to a new build-tools version. `default.md` is
generic: an app with product flavours adds a `## Flavours` section after Test plan, with
one `- [ ] Build <flavour>` box per flavour (what its caller's flavour picker reads); the
Distribution box (`Upload debug APK to Firebase`) is unticked by default.
`release.md` carries the
sections this workflow reads (`## Version Bump`, `## Release Notes`, kept last) and the
"UI tests on device" line: CI runs no instrumented tests, so every release PR records a
full run of every flavour on a connected device, from `develop` as merged.

### `cd-production-promote.yml` (reusable)

Manually promotes the build already sitting on Play Store's Internal Testing track
straight to Production - no rebuild, no re-upload, just a track move via the Play
Developer API. Per selected flavour, it compares the newest versionCode on Internal
Testing with Production's and promotes only when Internal is newer; a flavour already
in Production is reported and left alone. The GitHub release is published once any
flavour was promoted. Deliberately `workflow_dispatch`-only in every caller: a production
rollout is irreversible-ish and user-facing, so it should always need an explicit
human trigger, never an automatic one.

Resolves the release tag to promote from `github.ref_name` when run from an explicit
tag ref (via the "Use workflow from" picker), or from the latest reachable `X.Y.Z`
tag when run from `main` directly - then recomputes that tag's versionCode via
`git rev-list --count <tag>`, reproducing exactly what was used when that release was
built. Also needs `fetch-depth: 0` (already set) for the same reason as above.

**Release notes document (optional, `release_notes_doc`).** Set it to a path such as
`docs/RELEASE_NOTES.md` and, once the release is published, the tag gets a section in that
file, committed straight to `release_notes_branch` (`develop` by default; not `main`, where a
push would start another Internal Testing release, so `main` gets the doc with the next
release). The doc opens with a table (version, date, tag link to the GitHub release, link to
the version's section), then one section per version, newest first: the date, versionCode and
flavours, links to the GitHub release, the release PR and the changes since the previous tag,
the release's notes (the release PR's `## Release Notes`) and the PRs merged since the previous
tag (release PRs into `main` and back-merges left out). The file is created on the first
release; `app_display_name` names it ("File Manager release notes"). The GitHub release then
gets a `📝 Release notes:` link to that section, at the commit that added it. A version already
in the doc is left alone, so promoting the same tag again (a staged rollout raised, another
flavour) adds nothing. Doing it at promotion, not at Internal Testing, keeps drafts (and a
`same` re-release, which builds Play's notes from the draft's) free of the link. A failure here
is reported in the step but doesn't fail the promotion.

```yaml
name: CD - Promote to Production

on:
  workflow_dispatch:
    inputs:
      rollout_percentage:
        description: 'Percent of users to roll out to (1-100). Less than 100 starts a staged rollout.'
        required: true
        default: '100'
      flavors:
        description: 'Flavours to promote'
        type: choice
        options: [ all ]   # e.g. [ all, free, pro ] for an app with flavours
        default: all

# No cancel-in-progress: a production rollout should never be killed mid-flight.
# This just queues a second trigger instead of letting two promotions race against
# the same track.
concurrency:
  group: promote-to-production-${{ github.ref }}

jobs:
  promote:
    # See the note under ci-build-test.yml's example above - required unless this
    # repo's default Actions token permissions are already "Read and write".
    permissions:
      contents: write
      pull-requests: write
    uses: aaatechnology/build-tools/.github/workflows/cd-production-promote.yml@main
    with:
      flavors: ${{ inputs.flavors || 'all' }}
      rollout_percentage: ${{ inputs.rollout_percentage }}
      # Optional: add each published release to a release notes document on develop.
      # release_notes_doc: docs/RELEASE_NOTES.md
      # app_display_name: My App
    secrets: inherit
```

Required secrets on the calling repo: `PLAY_SERVICE_ACCOUNT_JSON`,
`GH_PACKAGES_READ_TOKEN` (it runs Gradle to read the flavours' packages).

### A note on `secrets: inherit`

Every workflow above uses `secrets: inherit` to pass the calling repo's secrets
through automatically instead of listing each one out. It matches **by name**
(case-insensitively): a reusable workflow's `on.workflow_call.secrets` entry
`credential_file_content` is satisfied by a caller secret named
`CREDENTIAL_FILE_CONTENT`, `Credential_File_Content`, etc. - but nothing else. If a
caller doesn't have a secret with a matching name at all, the call fails with
`Secret <name> is required, but not provided while calling` (this bit us once
already - `firebase_credential_file_content` vs. the real `CREDENTIAL_FILE_CONTENT`
secret). When adding a new caller repo, double check its secret names against each
reusable workflow's `on.workflow_call.secrets` block above before assuming
`secrets: inherit` will just work.

## Gradle plugin: `com.aaatech.build-tools`

A precompiled Gradle convention plugin, published from this repo (root
`build.gradle.kts`/`settings.gradle.kts`/`src/main/kotlin/`) to this repo's own
GitHub Packages Maven registry. It replaces the git-versioning, Jacoco, signing,
and common `android { }` scaffolding that used to be hand-rolled in every app
repo's own `app/build.gradle.kts` - see AgeCalculator's `app/build.gradle.kts` for
the reference consumer.

**What it does**, applied after `com.android.application` in an app's `plugins { }`:
- Git-native `versionCode`/`versionName` (`git rev-list --count HEAD` /
  `git describe --tags`), overridable for release builds via
  `-PreleaseVersionCode`/`-PreleaseVersionName` project properties - the same
  mechanism `cd-internal-testing.yml`/`cd-production-promote.yml` already rely on.
- A `printAppInfo` task that prints each product flavour's applicationId, Firebase
  app ID, task names and output paths for the CI/CD workflows (see "Product
  flavours" above).
- Jacoco setup (`jacoco` plugin + `jacocoTestReportUnitOnly` task), reading Kotlin
  classes from AGP's built-in Kotlin compiler output path.
- A `combinedJacocoReport` task (output under
  `build/reports/jacoco/combinedJacocoReport/`) that works with zero config -
  auto-discovers and merges every subproject's own separate unit-test coverage
  run into one report, instead of reading each module's number one at a
  time. The variant defaults to `debug`; an app with product flavors passes
  `-PcoverageVariant=<flavor>Debug` (e.g. `freeDebug`), which `ci-build-test.yml`
  does for each selected flavour, so the right `test<Variant>UnitTest` runs and its
  Kotlin/Java classes and `.exec` data are read. No per-module opt-in beyond that: a module that isn't Android/Kotlin, has
  no tests, or lacks `android.buildTypes.debug { enableUnitTestCoverage = true }`
  (the same flag this plugin's own per-module Jacoco setup relies on) just
  contributes 0% instead of failing the build - it produces no `.exec`/class data
  to merge, so there's nothing to configure or pre-filter.
- A `uiTestJacocoReport` task (from 0.15.0, output under
  `build/reports/jacoco/uiTestJacocoReport/`): the same merge across every subproject,
  but of the instrumented tests' `.ec` data
  (`outputs/code_coverage/<variant>AndroidTest/connected/`), which
  `connected<Variant>AndroidTest` writes when the module sets
  `android.buildTypes.debug { enableAndroidTestCoverage = true }`. It doesn't run the
  connected tests itself (they need a device): run both in one call, e.g.
  `./gradlew connectedFreeDebugAndroidTest uiTestJacocoReport -PcoverageVariant=freeDebug`.
  `printAppInfo` prints each flavour's connected task as `<FLAVOR>_DEBUG_UI_TEST_TASK`.
- Release signing: `signingConfigs["release"]` reads `../key/keystore.properties`
  (the default, `SigningKeyVersion.V2`) or `../key/keystore1.properties`
  (`SigningKeyVersion.V1`) - selected via `appConfig { signingKeyVersion = ... }`
  inside the consumer's `android { }` block. A no-op if the file is absent (e.g. a
  fresh checkout with no local signing key).
- Common `android { }` scaffolding: `compileOptions` (Java 17),
  `buildFeatures { buildConfig; resValues }`.
- `appName`/`enableLog`/`printLog` properties, settable directly inside each
  `buildTypes { debug { ... } }`/`release { ... }` block, generating the
  equivalent `BuildConfig.APP_NAME`/`ENABLE_LOG`/`PRINT_LOG` fields instead of
  manual `buildConfigField(...)` calls.
- **Locale filtering is opt-in, not automatic** - `appConfig { supportedLocales =
  listOf("en", "ta") }` (see below) sets `androidResources.localeFilters` to exactly
  that list, stripping every other locale's resources (including this app's own
  translations) during packaging. Leave it unset (the default) to ship every locale
  as-is, with no filtering at all. **List every locale this app's own resources use**
  - Astrology shipped with `values-ta/*` silently stripped from the packaged app for
    a while because an earlier version of this plugin defaulted to `localeFilters +=
    "en"` unconditionally, and Astrology's `values-ta` strings were never explicitly
    kept. Confirmed via `aapt2 dump resources`/`dump configurations`: the built APK
    had only the default (English) value for `birth_details`, no `ta`-qualified one,
    and no `ta` in the packaged configurations at all - the app couldn't have shown
    Tamil no matter what the UI code did. Only opt into this if you specifically want
    the smaller APK from dropping dependency-only locales (AndroidX, Play Services,
    etc. bundle translations for dozens of languages you likely never asked for).

**Consuming it in an app repo:**
1. Add the GitHub Packages repository to `settings.gradle.kts`'s
   `pluginManagement.repositories`:
   ```kotlin
   maven {
       name = "aaatechBuildTools"
       url = uri("https://maven.pkg.github.com/aaatechnology/build-tools")
       credentials {
           username = System.getenv("GITHUB_ACTOR")
           password = System.getenv("GH_PACKAGES_READ_TOKEN")
       }
   }
   ```
2. Apply it: `id("com.aaatech.build-tools") version "<see build.gradle.kts's
   `version` in this repo for the current published version>"`. If the app supports
   more than one locale, also set (inside the consumer's own `android { }` block):
   ```kotlin
   appConfig {
       supportedLocales = listOf("en", "ta") // every locale this app's own resources use
   }
   ```
   Leave this unset for a single-locale (English) app - no filtering happens by
   default.
3. A `GH_PACKAGES_READ_TOKEN` repo secret (classic PAT, `read:packages` scope,
   created while logged in as the `aaatechnology` account - not a personal
   account, since the credential should be owned by the same account that owns
   this repo). GitHub Packages requires auth to resolve even though this repo is
   public - there's no anonymous pull like Docker Hub/npm. Publishing itself needs
   no extra secret - `GITHUB_TOKEN` already has write access to this repo's own
   packages.
4. Pass `gh_packages_read_token: ${{ secrets.gh_packages_read_token }}`-shaped
   access through to CI: `ci-build-test.yml` and `cd-internal-testing.yml` both
   declare this as a required secret already and set `GITHUB_ACTOR: aaatechnology`
   (hardcoded, not `github.actor` - it must match the token's actual owning
   account) as a job-level `env:` - `secrets: inherit` on the caller side is
   enough as long as the caller repo's secret is named `GH_PACKAGES_READ_TOKEN`.

**Publishing a new version:** every change goes through a PR into `main`, written from
`.github/pull_request_template.md` (summary, changes by area, impact on app repos,
**Version Bump**, test plan, **Release Notes**). Don't edit `version` in
`build.gradle.kts` yourself.

- `.github/workflows/pr-checks.yml` checks the PR on every push and description edit, and
  keeps one comment on it with the results and a link to the run: the description follows
  the template, the bump fits what changed (and the version merging would release),
  `actionlint` on every workflow, and `./gradlew build`. Errors fail the check; warnings
  (e.g. shellcheck style/info notes) are only listed.
- `.github/workflows/publish-plugin.yml` releases on merge: the PR's Version Bump
  (`patch`/`minor`/`major`) applied to the latest `X.Y.Z` tag gives the version, which it
  commits to `main` as `Release X.Y.Z (#PR)`, publishes to GitHub Packages, tags (the same
  tag pins the reusable workflows) and turns into a GitHub release with the PR's Release
  Notes, then comments the result on the PR. `none` releases nothing. A failed release can
  be re-run: it carries on from the PR's release commit. To release without a PR (e.g.
  after a direct push to `main`), run it by hand (`workflow_dispatch`) with a bump.

### `artifact-housekeeping.yml`

Runs daily, deletes Actions artifacts older than `max_age_days` (default 3) across
every repo listed in its `REPOS` env var, so artifact storage never re-accumulates
into another quota exhaustion. Requires a secret on **this** repo:

- `ARTIFACT_CLEANUP_TOKEN` - a personal access token (classic, `repo` scope, or
  fine-grained with Actions read/write) with access to every repo in `REPOS`. The
  default `GITHUB_TOKEN` only has access to this repo, not the others.

Add or remove repos by editing the `REPOS` list in the workflow file.
