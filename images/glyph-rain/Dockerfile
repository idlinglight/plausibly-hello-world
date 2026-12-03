# Build context: this folder. Image contract (base, COPY-only, runtime,
# endpoints): CLAUDE.md "Image contract". The base is pinned by its index
# digest (all platforms); the tag beside it names the line it comes from.
FROM nginx/nginx-unprivileged:1.30-alpine-slim@sha256:bb9e3d088ffe714630d4b7bc8f76dd27dd905b24c4436819069555db5fd81e00

COPY nginx.conf /etc/nginx/conf.d/default.conf

# The startup script (its header: what it reads and writes, and why it
# can't fail the start).
COPY --chmod=0755 entrypoint/40-phw-glyphs.sh /docker-entrypoint.d/

COPY site/ /usr/share/nginx/html/

# Served as /version.txt: the build's commit (build arg GIT_SHA).
ARG GIT_SHA=dev
COPY <<EOF /usr/share/nginx/html/version.txt
${GIT_SHA}
EOF
