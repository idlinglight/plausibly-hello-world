# `dependabot.yml`

Notes for the Dependabot configuration beside this file. Editing this file
triggers nothing: Dependabot only reacts to `dependabot.yml`. Policy:
CLAUDE.md, "Supply-chain policy". Workflow notes:
[workflows/README.md](workflows/README.md).

- **Switch**: the file's presence on main turns version updates on; no
  settings toggle is involved. Editing it starts an off-schedule run of
  every ecosystem.
- **Deliberately off** (repository settings, verified 2026-10-29):
  Dependabot **alerts** (here they could only ever fire for the pinned
  actions: no package manifests) and **security-update PRs** (they ignore
  the cooldown and bump straight to the newest version, which
  systematically breaks the 3-day rule). Base images never get alerts at
  all; the weekly scan covers that (`workflows/image-scan.md`).
- **Schedules**: base images (`/images/*`) on weekdays at 16:05
  Europe/Vienna (Dependabot's `daily` is Monday to Friday; the time follows
  Vienna's clock through summer time); tool-image pins and actions weekly,
  Fridays 19:00. The weekday run is a trial since 2026-11-13 (owner): until
  then base images were weekly too. With the weekly run, a base tag
  re-pushed less than 3 days before Friday 19:00 waited another week
  (2026-11-13: upstream's extra build of Thursday 2026-11-12). Now a bump
  comes on the first weekday run after the tag's cooldown is over
  ("Cooldown" below: 1 day for base images since 2026-12-11). What to
  expect: upstream rebuilt on Mondays at about 01:00 UTC as of 2026-12,
  so the regular bump should arrive on Tuesdays at about 16:05 (with 3
  days: Thursdays), and a release pushed in the week on the first weekday
  run that finds it a day old. To watch: whether in-week PRs appear at
  all and get merged in the week. Going back is the `schedule` of the
  first docker entry.
- **Why two docker entries**: the tool-image pins stay weekly. grype has
  no cooldown (ghcr.io, below), so a weekday run would open its PR the day
  after each release, held red by `scanner-age` for up to 3 days; a
  BuildKit bump republishes every image. Two entries of one ecosystem are
  allowed as long as their directories differ.
- **Cooldown** is supported for github-actions (default-days only, no
  semver-*-days; GitHub's docs re-checked 2026-10-29). For docker it works
  where the registry gives publication dates: docker.io yes, ghcr.io no
  (the grype pin; `scanner-age` in `workflows/image-scan.md`). Base
  images: 1 day; tool-image pins and actions: 3 days. Why, and how the
  docker one counts: "Base images: tag form and cooldown" below.
- **One PR per dependency**: the docker updates are grouped by dependency
  name in both docker entries, so a base-digest bump for every image
  folder arrives as one PR, while nginx, BuildKit and grype stay separate
  PRs. github-actions has no
  groups: one PR per action.
- **`.github/` is out of reach** for every ecosystem but github-actions:
  creating a PR that changes files under `.github/` fails with 400 "The
  request contains invalid or unauthorized changes"
  ([dependabot-core#15237](https://github.com/dependabot/dependabot-core/issues/15237);
  first seen here 2026-11-04 with the grype bump). The web UI calls it
  "Dependabot can't update vulnerable dependencies without a pinned
  version", which says nothing about the cause. That's why the tool-image
  pins live in `tool-images/` at the root.

## Base images: tag form and cooldown

Since 2026-12-11 the Dockerfiles pin the full version and the digest
(`1.30.9-alpine-slim@sha256:…`; before: the line tag `1.30-alpine-slim`),
and the base images' cooldown is 1 day (before: 3). The owner's two other
repositories with this base made the same change that day.

**What happened**: nginx 1.30.9 (six security fixes) was pushed on
Wednesday 2026-12-09 at 17:53 UTC. All four weekday runs from 12-08 to
12-11 logged "Skipping tag 1.30-alpine-slim due to cooldown period" and
opened no PR:

- Monday 12-07 00:58 UTC: upstream's weekly rebuild (of 1.30.8). Its 3
  days ended on Thursday 00:58, but Wednesday's push had replaced it by
  then: that build was never proposed.
- Wednesday's push was 3 days old on Saturday. There is no weekend run,
  and the next Monday rebuild would have restarted the count: 1.30.9
  would have come on Thursday 12-17 at the earliest, eight days after its
  release. It was bumped by hand on 12-11 instead.

**How the docker cooldown counts** (dependabot-core,
`docker/lib/dependabot/docker/update_checker.rb`, as read on 2026-12-11
for the other repositories; behaviour of a tool that changes, the job log
is the authority):

- The clock is the tag's last push on Docker Hub (`tag_last_pushed`), in
  whole days. Not the build date, not the software's release date. Every
  push of a tag restarts it, rebuilds included.
- A tag inside the cooldown is skipped and the next older tag is tried.
  That is the only fallback: to an older tag, never to an older build of
  the same tag (a registry keeps one digest per tag).
- So a pin on a line tag has one candidate, and it starves when the tag
  is pushed more often than cooldown plus the wait for the next run
  allow. Nothing reports it: no PR, a green run, one line in the job log.

**What the two changes do**:

- **Full version tag**: a release arrives as a tag change ("from
  1.30.9-alpine-slim to 1.30.10-alpine-slim"), a rebuild of the pinned
  release as a digest change, so the PR title says which it is. While the
  newest release is inside its cooldown, Dependabot can still propose the
  pinned tag's own last rebuild. The newest tag of the line is rebuilt
  and pushed again every week like the line tag, so this alone doesn't
  rule out starving. The lint in `_build-image.yml` requires the patch
  number.
- **1 day**: whole days are the only unit. nginx stable's security
  releases 1.30.7 (2026-11-18 17:37 UTC) and 1.30.9 came on Wednesday
  evenings; with 1 day such a release is proposed on Friday at 16:05, a
  Monday rebuild on Tuesday. Only a push in the 24 hours before a run
  waits for the next one.
- **The weighing** (owner, 2026-12-11): the cooldown is there so that a
  tampered or broken release is caught by others first. For an image
  with as many users as the nginx project's own, that is expected within
  hours; the pin is a digest, so nothing arrives outside a PR, and the PR
  run builds and smoke-tests it. Against that stood security fixes
  arriving more than a week late.
- **BuildKit and the actions stay at 3 days**: nothing of theirs is
  served, so a bump there is rarely urgent, and they run in the build.
- **A setting of this entry only**: `cooldown` has no per-dependency day
  values (and no `semver-*-days` for docker), but this repository has the
  base images in a docker entry of their own, so the value doesn't reach
  `moby/buildkit`.

**No PR doesn't mean "nothing new"**. Three places to look:

- The scan's "Base images" table (`workflows/image-scan.md`, "Base age")
  compares the pins with the newest build of their line, and warns once a
  build that isn't pinned is over 3 days old.
- `gh run list --workflow "Dependabot Updates"`, then `gh run view <id>
  --log | grep -E "Skipping tag|Latest version is|No update needed"`.
- `docker buildx imagetools inspect nginx/nginx-unprivileged:1.30-alpine-slim`:
  the line tag always names the newest 1.30 build.

Then bump by hand: tag and index digest in every `images/*/Dockerfile`.

## Reviewing bump PRs

- **`images/*` bases**: a tag change is a new nginx release, a digest
  change alone a rebuild of the same one (newer Alpine packages). A PR
  that changes the tag's shape or drops `-alpine-slim`: close it and bump
  by hand. The image's PR run builds both platforms and
  smoke-tests the contract before merge; green means the new base works.
  The merge publishes `sha-<short7>` and `latest`.
- **`tool-images/buildkit`**: in every caller's paths and in the
  fingerprint, so every image is re-verified on the PR and republished on
  merge.
- **`tool-images/grype`**: runs `scanner-age`, then the scan on the PR.
- **github-actions**: the repository's Actions allowlist is `actions/*` plus
  five `docker/*` actions (owner setting, SHA pinning enforced), so a bump
  can't bring in anything else. Bumps in `_build-image.yml` re-verify
  every image on the PR, but `docker/login-action` and
  `docker/metadata-action` only run in publish: prove them before merge by
  publishing one image from the PR's branch:
  `gh workflow run build-image-branch.yml --ref <branch> -f image=snake`.
  The merge then republishes every image (the `docker/*` pins are in the
  fingerprint); an `actions/checkout` bump republishes none.
