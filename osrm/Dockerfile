# Serves the pre-built Bremen MLD graph over HTTP. The graph itself (bremen-latest.osrm*) is
# built OUTSIDE this image by build-graph.sh and bind-mounted in at runtime (see
# compose.travel-demo.yml) -- this Dockerfile only pins the engine version, it does not bake in
# region data, so rebuilding the graph never requires rebuilding this image.
# OSRM 6.0.0, pinned by digest. The 5.x line is not an option any more: its last image (5.27.1,
# published on ghcr only) is Debian 11 based, and Debian 11's security archive no longer serves
# the fixed packages, so it cannot be brought to zero CRITICAL findings. The graph format changed,
# so the graph in osrm/data must be rebuilt with this same image (osrm/build-graph.sh pins it too).
FROM ghcr.io/project-osrm/osrm-backend:v6.0.0@sha256:729461bcc9ae9e6aafa92c0f93db9b060a32e85d5e72092c01ae4a4a9f1eb564

# Alpine security fixes released after the upstream image was built.
RUN apk upgrade --no-cache

# --algorithm mld is mandatory, not a style choice: exclude=<class> (avoid_highways/avoid_tolls)
# is only implemented for MLD in this OSRM version, not CH (see osrm/REGIONS.md for the live
# verification against router.project-osrm.org that motivated self-hosting at all).
EXPOSE 5000
ENTRYPOINT ["osrm-routed", "--algorithm", "mld"]
CMD ["/data/bremen-latest.osrm"]
