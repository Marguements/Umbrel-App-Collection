# Runner image for the marg-github-runner Umbrel app.
#
# Upstream myoung34/github-runner, plus the X11/OpenGL libraries that Blender's
# Python module (bpy) links against, so jobs that import bpy (for example the
# Skyreach "models" job) don't have to apt-get them on every run.
#
# (libGLdispatch.so.0 comes from libglvnd0 on Ubuntu.)
#
# Built and published to ghcr.io/marguements/umbrel-github-runner by
# .github/workflows/github-runner-image.yml. To change the upstream runner,
# update the FROM digest here, push, then pin the new image digest in
# marg-github-runner/docker-compose.yml and bump the app version.
FROM myoung34/github-runner:ubuntu-noble@sha256:c64d3e0729f51b0a7ad72034589f594ae6d08b75d3adde84619b1c47d4015808

RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      libx11-6 libxrender1 libxxf86vm1 libxfixes3 libxi6 libxext6 \
      libxkbcommon0 libgl1 libglx0 libglvnd0 libsm6 libice6 \
      libxcb1 libxau6 libxdmcp6 \
 && rm -rf /var/lib/apt/lists/*
