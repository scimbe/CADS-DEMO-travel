# Plain Node.js -- zero external npm dependencies (node:http + node:test only, matches
# CADS-DEMO-sort/bridge's house style). No Rust build stages needed here: unlike sort's bridge,
# this one never shells out to a channel-grant binary or ct-agent -- its only external calls are
# plain HTTPS to Nominatim/OSRM/LiteLLM.
FROM node:20-slim@sha256:2cf067cfed83d5ea958367df9f966191a942351a2df77d6f0193e162b5febfc0
# Security updates for the Debian layer are applied at build time on top of the digest-pinned base
# (the pinned digest is the newest of the tag, yet Debian security fixes land between base rebuilds).
# npm, corepack and yarn are removed: the bridge has zero npm dependencies and never runs a package
# manager at runtime, so their bundled node_modules (tar, cross-spawn, glob, ...) were pure attack
# surface and the source of most findings in image scans.
RUN apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && rm -rf /var/lib/apt/lists/* \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
           /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack \
           /usr/local/bin/yarn /usr/local/bin/yarnpkg /opt/yarn-*
WORKDIR /app
COPY bridge/package.json ./
COPY bridge/server.js bridge/server.lib.js ./
COPY bridge/lib ./lib
RUN chown -R node:node /app
USER node
EXPOSE 8789
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD node -e "require('http').get('http://127.0.0.1:8789/healthz',r=>process.exit(r.statusCode===200?0:1)).on('error',()=>process.exit(1))"
CMD ["node", "server.js"]
