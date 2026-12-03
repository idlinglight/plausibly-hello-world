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

### OpenSSL advisories of 2026-11-17 and 2026-11-24 (libcrypto3, libssl3 3.5.9-r1)

Five CVEs, each with a rule for `libcrypto3` and one for `libssl3` (one
source package, two findings). Decided by the repository owner on
2026-12-03.

- **Severity**: OpenSSL rates all five Low; the scan's High comes from
  the vulnerability database's score.
- **The bugs and why they don't apply here** (imports read with `nm -D`
  from the nginx binary of `phw-snake:sha-75efcb0`, linux/amd64):
  - **CVE-2026-107493**: `PEM_X509_INFO_read_bio_ex()` and its three
    siblings free the entries of a caller-supplied stack on a failed
    read and leave them in it. nginx imports no `PEM_X509_INFO_*`
    function; OpenSSL's own callers pass no stack (the advisory).
  - **CVE-2026-124709**, **CVE-2026-107494**: memory growth in OpenSSL's
    own QUIC stack, driven by a remote peer (rejected streams that are
    never collected; an unbounded queue of RETIRE_CONNECTION_ID frames).
    nginx has its own QUIC implementation; from OpenSSL's QUIC side it
    imports only the TLS callbacks for third-party stacks
    (`SSL_set_quic_tls_*`).
  - **CVE-2026-121482**: quadratic CPU time in `CMS_verify()` /
    `PKCS7_verify()` on a crafted SignedData message, with CRL checking
    enabled. nginx imports no `CMS_*` or `PKCS7_*` function. (It does
    import `X509_STORE_set_flags`, for `ssl_crl`; in TLS the CRLs come
    from the local store, and no TLS is configured.)
  - **CVE-2026-84786**: a NULL dereference in a DANE-enabled TLS client
    on an unusual mix of TLSA records. nginx imports no DANE function.
- **Beyond the imports**: the image's configuration has one plain
  `listen 8080` and no TLS, QUIC, proxying, mail or stream (`nginx -T`),
  so nginx never starts a TLS handshake. The other files linked against
  OpenSSL are `ssl_client` (busybox wget's helper) and `libapk`: neither
  imports `PEM_X509_INFO_*`, CMS, PKCS#7, DANE or QUIC functions, and
  neither runs.
- **Not ignored**: CVE-2026-84785 (Medium in the scan, OpenSSL's QUIC
  stack) and CVE-2026-120666 (no severity in the scan, AES-SIV) don't
  fail the scan and stay listed.
- **Fix status**: CVE-2026-107493 and CVE-2026-124709 are fixed in Alpine
  3.5.9-r2, the other three in 3.5.10-r0, which has been in the 3.24
  repository since 2026-12-01T15:27Z, a day after the build of the base
  we pin. The nginx image doesn't keep the `alpine` image's OpenSSL
  (`.github/workflows/image-scan.md`, "When it fails"), so the fix can
  come with upstream's next build. The rules stop matching once a base
  bump brings a newer OpenSSL.
- **Sources**: https://openssl-library.org/news/secadv/20261117.txt,
  https://openssl-library.org/news/secadv/20261124.txt, the CVE records
  on https://www.cve.org,
  https://security.alpinelinux.org/vuln/CVE-2026-107493 (and the other
  four ids).

### Past rules

Past rules and their analyses are in this file's git history.

The last ones removed were the eight for the OpenSSL advisory of 2026-11-10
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
