# tool-images

Pin holders: one Dockerfile per image that CI runs from a `run:` step,
never built. A workflow reads the `FROM` line, which must be
digest-pinned (the workflow checks).

**Why Dockerfiles**: Dependabot's github-actions ecosystem only sees
`uses:` lines, so an image referenced from a `run:` step would never be
bumped. As a `FROM` line it gets weekly docker-ecosystem PRs, as the
image folders get theirs, with the cooldown where the registry allows it.

**Why here and not under `.github/`**: Dependabot can't open PRs that
change files under `.github/` for any ecosystem but github-actions
(dependabot-core#15237; it failed that way for the grype bump on
2026-11-04). Moved here in #21.

| Folder | Read by | A bump runs |
| --- | --- | --- |
| `buildkit/` | `_build-image.yml` (the buildx docker-container driver's image; also part of each image's fingerprint) | every caller's paths include it: all images are re-verified on the PR and republished on merge |
| `grype/` (+ `grype.yaml`, mounted read-only) | `image-scan.yml` | `scanner-age` first (release and pinned digest at least 3 days old: Dependabot has no cooldown for ghcr.io), then the scan on the PR, against the published images |

Editing this README triggers nothing (no `paths` match it).

## Grype ignore rules (`grype/grype.yaml`)

Each rule names vulnerability + package + exact installed version, so it
stops matching on its own once the package moves; its `reason` is shown in
every scan summary. Delete a rule once its version is gone from all images
(CLAUDE.md, "Ignore rules").

### CVE-2026-4738 (zlib 1.3.2-r1)

Decided by the repository owner on 2026-11-13.

- **The bug** is out-of-bounds pointer arithmetic in zlib's
  `contrib/infback9` (`inftree9.c`), a decoder for Deflate64. The CVE was
  filed in March 2026 against the copy GDAL bundles (CVSS 4.0 9.4 from the
  reporting CNA; NVD hadn't analysed it as of 2026-11-13). zlib 1.4
  (2026-11-04) lists its fix under this id.
- **Why it doesn't apply here**: `contrib/` isn't part of libz. Alpine
  builds zlib with plain `./configure` and `make`, and the image's
  `libz.so.1.3.2` has no infback9 code (no such string in the file; checked
  in `phw-snake:sha-7700cd6`). The nginx binary imports only `deflate`,
  `deflateEnd`, `deflateInit2_`, `inflate`, `inflateEnd`, `inflateInit2_`
  and `inflateReset`. zlib 1.4's other memory fixes, which have no CVE id,
  are in functions nginx doesn't call (`inflateSync`, `inflatePrime`,
  `deflatePrime`, `inflateGetDictionary`, `inflateBack`,
  `deflateResetKeep`, the `gz*` file functions). The only other zlib users
  in the image are apk-tools/libapk, which never run.
- **Fix status**: fixed in Alpine 1.4-r0, in the 3.24 repository since
  2026-11-06. As of 2026-11-13, no base image had it: upstream's newest
  `nginx/nginx-unprivileged:1.30-alpine-slim` (built 2026-11-12, Alpine
  3.24.4) still shipped 1.3.2-r1, and so did `alpine:3.24`
  (`.github/workflows/image-scan.md`, "When it fails"). The rule stops
  matching once a base bump brings 1.4-r0.
- **Sources**: https://security.alpinelinux.org/vuln/CVE-2026-4738,
  https://www.cve.org/CVERecord?id=CVE-2026-4738,
  https://github.com/OSGeo/gdal/pull/12244,
  https://github.com/madler/zlib/blob/develop/ChangeLog ("Changes in 1.4")

### CVE-2026-140044 (busybox, busybox-binsh, ssl_client 1.37.0-r31)

One CVE, a rule for each of the three packages built from Alpine's
`busybox` source package. Decided by the repository owner on 2026-12-03.

- **The bug** is in Alpine's packaging, not in busybox's code: the OpenRC
  init script for busybox `httpd` (`httpd.initd`, shipped in the package
  `busybox-extras-openrc`) started it without a document root or a user,
  so the service served `/` as root on port 80. Reported for edge's
  1.38.0-r8 (CVSS 4.0 8.7 from the reporting CNA). The fix (aports commit
  670c4c33, 2026-12-01; on 3.24-stable b52cea3a) changes only that script
  and adds a `conf.d` file for it.
- **Why it doesn't apply here**: `busybox-extras-openrc` isn't installed,
  the image has no OpenRC, no `httpd` init script and no `/etc/conf.d`,
  and its busybox has no `httpd` applet (`busybox --list`; checked in
  `phw-snake:sha-75efcb0`). The three packages the scan names hold none
  of the changed files: the finding is by source package.
- **Fix status**: fixed in Alpine 1.37.0-r32, in the 3.24 repository
  since 2026-12-01T09:54Z. As of 2026-12-03 no base image had it:
  upstream's newest `nginx/nginx-unprivileged:1.30-alpine-slim` (built
  2026-11-30) and `alpine:3.24` (3.24.4, built 2026-11-05) shipped
  1.37.0-r31. busybox comes with the `alpine` image
  (`.github/workflows/image-scan.md`, "When it fails"), so the rules stop
  matching once a base bump follows a new `alpine:3.24` image.
- **Sources**: https://www.cve.org/CVERecord?id=CVE-2026-140044,
  https://security.alpinelinux.org/vuln/CVE-2026-140044,
  https://gitlab.alpinelinux.org/alpine/aports/-/commit/670c4c332e98ff2e88db95867c088c82161d1cf5

### Four busybox CVEs of 2026 (busybox, busybox-binsh, ssl_client 1.37.0-r31)

CVE-2026-124747, CVE-2026-38753, CVE-2026-38754 and CVE-2026-38755, each
with a rule for each of the three packages built from Alpine's `busybox`
source package: twelve rules. Decided by the repository owner on
2026-12-21. They failed the scheduled scan of 2026-12-18.

- **Where busybox runs** (read in `phw-snake` and `phw-glyph-rain`
  `sha-2f66678`, linux/amd64): only at the container's start. The
  entrypoint `/docker-entrypoint.sh` runs the scripts in
  `/docker-entrypoint.d/` (the base image's four, plus glyph-rain's
  own) with `/bin/sh`, busybox ash, then `exec`s nginx: a started
  container has nginx processes only (`docker top`), and no image
  defines a health check command. What those scripts read comes from the
  deployment (environment variables, `/etc/resolv.conf`, cgroup files,
  mounted files); nothing a client sends reaches a shell or a busybox
  applet. Whoever sets those values can already replace the container's
  command.
- **CVE-2026-124747** (High from the scan; Red Hat as CNA: CVSS 3.1 7.5,
  "Important"): heap overflow in `wget` when it resumes an FTP download
  and the server reports a file size below the resume offset. Needs
  `wget -c ftp://…` against a hostile or intercepted server. The applet
  exists, but nothing calls it: no `wget` in the entrypoint, the start
  scripts, or any other script in the image.
- **CVE-2026-38753** (CNA score 4.9, local; the scan's High is the
  record's second score, 7.5, as for the next two): use-after-free in awk's `sub()`/`gsub()` when
  evaluating the regex argument changes awk's variable storage. Needs a
  crafted awk program. awk runs with two fixed programs from the base
  image's start scripts: `20-envsubst-on-templates.sh` lists environment
  variable names (at every start; its regex is the deployment's
  `NGINX_ENVSUBST_FILTER`), `15-local-resolvers.envsh` reads
  `/etc/resolv.conf` (only with `NGINX_ENTRYPOINT_LOCAL_RESOLVERS` set).
  Neither calls `sub()` or `gsub()`.
- **CVE-2026-38754** (CNA score 5.1, local): ash reads past a buffer in
  `ifsbreakup()` (field splitting). Per the fix, the state it trusts is
  left stale by an expansion error that the script survives; a later,
  shorter expansion is then split with the old offsets. This is the one
  whose code does run here: ash runs the start scripts. But the scripts
  are fixed, their input is the deployment's (above), and the shell is
  gone before nginx serves a request. The scripts have no `trap`, no
  `${var?}`, no `command` and no xtrace, the usual ways to carry on
  after such an error.
- **CVE-2026-38755** (CNA score 2.9, local; the record says heap
  overflow in `evalcommand()`, the report and Alpine's patch are about
  stack exhaustion in `evalfun()`): a shell function that calls itself
  without end crashes ash instead of raising an error. Needs a crafted
  script. None of the functions in the start scripts calls itself
  (`30-tune-worker-processes.sh`, the same 4,619 bytes as upstream's
  file, checked function by function; nor do the few in the other
  scripts).
- **Not ignored**: CVE-2025-60876 (Medium in the scan, wget accepting
  control characters in a URL) doesn't fail the scan and stays listed.
  The same holds for it: nothing runs wget.
- **Fix status**: fixed in Alpine 1.37.0-r33 (CVE-2026-38754), -r34
  (CVE-2026-38753), both committed to 3.24-stable on 2026-12-16, and
  -r35 (the other two, 2026-12-17). The 3.24 repository had -r35 on
  2026-12-21 (`apk policy busybox`). No base image had it that day:
  upstream's build of 2026-12-21 (`sha256:68069c02…`, the same package
  list as its 2026-12-14 build) and `alpine:3.24` (3.24.4, built
  2026-11-05) shipped 1.37.0-r31. busybox comes with the `alpine` image
  (`.github/workflows/image-scan.md`, "When it fails"), so the rules
  stop matching once a base bump follows a new `alpine:3.24` image.
- **Sources**: the CVE records on https://www.cve.org,
  https://access.redhat.com/security/cve/CVE-2026-124747,
  https://lists.busybox.net/pipermail/busybox/2026-June/092352.html
  (awk), …/092360.html (ash `ifsbreakup()`, v3 of the fix),
  …/092354.html (ash `evalfun()`),
  https://gitlab.alpinelinux.org/alpine/aports/-/commits/3.24-stable/main/busybox
  (ed1bc41a, 6422f83c, 6886ccb0), the entrypoint scripts in
  https://github.com/nginx/docker-nginx-unprivileged/tree/main/entrypoint

### Past rules

Past rules and their analyses are in this file's git history.

The last ones removed were the ten for the OpenSSL advisories of
2026-11-17 and 2026-11-24 (CVE-2026-107493, CVE-2026-107494,
CVE-2026-121482, CVE-2026-124709, CVE-2026-84786, each for `libcrypto3`
and `libssl3` 3.5.9-r1, decided on 2026-12-03), removed on 2026-12-21.
The base bump to upstream's 2026-12-14 build brought 3.5.10-r0; the scan
of 2026-12-18 matched none of the rules in any image.

Before them, the eight for the OpenSSL advisory of 2026-11-10
(CVE-2026-107496, CVE-2026-88823, CVE-2026-95691, CVE-2026-95692, each for
`libcrypto3` and `libssl3` 3.5.9-r0, decided on 2026-11-20), removed on
2026-12-03. The base bump of 2026-11-27 (upstream's 2026-11-23 build)
brought 3.5.9-r1; on 2026-12-03 every image's `latest` had it on both
platforms (read with `apk list -I`).

Before them, CVE-2026-85091 (zlib 1.3.2-r0, decided on 2026-10-29) was
removed on 2026-11-07. The base image had
moved to `nginx/nginx-unprivileged` and brought 1.3.2-r1. The fix was most
likely available under that name before the rule was written: upstream's
2026-10-26 build would have been on Alpine 3.24.3, which shipped 1.3.2-r1.
That build couldn't be inspected any more. The `nginxinc/` name we pinned
was no longer updated (`.github/workflows/image-scan.md`, "Base age").
