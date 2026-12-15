# Release Checklist

Step-by-step release procedure with the non-obvious details ("rat trails") collected
along the way. The short version for users lives in the README ("Automated Builds
and Releases"); this file is for the maintainer.

## 1. Version bump (one commit before the tag)

- `Sources/CMakeLists.txt`: `project(Shprot VERSION X.Y LANGUAGES CXX)` — the only
  place where the version is defined. Everything else (package file names, NSIS
  installer, About dialog, update checker) derives from it.
- `README.md`, `README.ru.md`, `README.zh.md`: the tray menu item example in the
  "New Version Available (X-1 → X)" line. See the "Version bumped" commit for the
  exact pattern.

## 2. Tag

    git tag vX.Y && git push origin vX.Y

- The workflow's `check-version` job fails immediately if the tag does not match
  the project version, before hours of builds.
- The release job runs only for `v*` tags; pushes to `main` produce artifacts only.

## 3. CI build (`.github/workflows/build.yml`)

- Builds the Windows installer (NSIS) and the DEB and RPM packages in parallel;
  unit tests run on all three platforms as part of the same workflow.
- Docker builder images are cached in GHCR keyed by the Dockerfile hash. Only the
  first run after a Dockerfile change is long (Qt build, ~20 minutes on GitHub
  runners).
- Known quirk: when two matrix jobs create *new* GHCR packages simultaneously
  (for example, after renaming an image), one push can fail with
  `error from registry: denied`. Just use "Re-run failed jobs" — without the
  concurrent push it succeeds.
- Artifacts (`package-windows`, `package-deb`, `package-rpm`) belong to the run,
  but the UI shows them per attempt: after "Re-run failed jobs" the artifacts of
  the jobs that did not re-run are visible only in attempt #1 (switch it in the
  "Latest #N" dropdown) or via
  `gh api repos/<owner>/<repo>/actions/runs/<id>/artifacts`.

## 4. Draft release

Once all builds succeed, the release job creates a **draft** release with:

- the three packages,
- `SHA256SUMS` (so users can run `sha256sum -c SHA256SUMS --ignore-missing`),
- build provenance attestations (so users can run
  `gh attestation verify <package file> -R andrew-markin/shprot`),
- auto-generated release notes.

Review the draft and publish it manually.

## 5. After publishing

- `.github/workflows/site.yml` runs on every published release, so the site
  download links point to the new release automatically. No site edits needed
  unless compatibility texts changed.
- The update checker in the app picks the release up from the GitHub API on its
  own (an hour after start, then every 12 hours). Nothing to do.

## 6. winget manifests

The 1.8 submission was merged by hand (PR #456563, 2026-12-15), so
`AndrewMarkin.Shprot` is now in winget. Since then, manifest updates are
automatic: on every published release the workflow
`.github/workflows/winget.yml` runs [winget-releaser][wr], which generates the
manifests (via Komac) from the previous winget version and opens a PR in
`microsoft/winget-pkgs` from the `andrew-markin/winget-pkgs` fork. The only
manual step is merging that PR:

1. Watch for the PR (a comment by the bot appears in
   [winget-pkgs](https://github.com/microsoft/winget-pkgs/pulls); the workflow
   summary in Actions also prints the PR URL via the `pr-url` output).
2. Check the three manifests in the PR diff (version, SHA-256, `ReleaseDate`,
   `ReleaseNotesUrl`, `PrivacyUrl` — must be
   `https://shprot.mayfleet.com/privacy/`, required by winget policy 1.5.1;
   the page lives in `Site/content/privacy.md`).
3. Merge it. The community validator (winget-pkgs-bot) then runs and
   publishes the version, usually within an hour.

The action needs the `WINGET_TOKEN` repository secret: a classic PAT of the
fork account with `public_repo` and `workflow` scopes (`workflow` is required
for syncing workflow files from upstream winget-pkgs; fine-grained tokens are
not supported).

Notes from the manual era, still useful for debugging a failed run:

- The validator accepts exactly one version directory
  (`manifests/a/AndrewMarkin/Shprot/<version>/` with the three YAML files) per
  PR; more than one fails with "The pull request contains more than one
  manifest" and emails validation errors.
- The released `.exe` must exist and be downloadable when the workflow runs,
  so winget-releaser only works with *published* (not draft) releases —
  release.yml already publishes before this workflow triggers.
- If the action misbehaves, manifests can still be made by hand: copy
  `Packaging/winget/manifests/a/AndrewMarkin/Shprot/1.8/` into a new version
  folder, update `PackageVersion`, `ReleaseDate`, `InstallerUrl`,
  `InstallerSha256` (SHA-256 of the released `.exe`), `DisplayVersion`,
  `ReleaseNotesUrl`, and submit via
  `wingetcreate submit` or a PR from the fork. `gh pr edit` may fail on an old
  `gh` (Projects classic deprecation); use
  `gh api -X PATCH repos/microsoft/winget-pkgs/pulls/<n> -f title=...`
  instead.

[wr]: https://github.com/vedantmgoyal9/winget-releaser

## Optional sanity checks before publishing the draft

- Install the RPM on RED OS 7.3 and the DEB on Ubuntu 22.04 in containers and
  start the app under Xvfb.
- Compare the artifact checksums with the local builds from `Release/`.
