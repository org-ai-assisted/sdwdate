## SPDX-FileCopyrightText: ENCRYPTED SUPPORT LLC <adrelanos@kicksecure.com>
## SPDX-License-Identifier: AGPL-3.0-or-later

## AI-Assisted

## ClusterFuzzLite Python Dockerfile.
## https://google.github.io/clusterfuzzlite/build-integration/python-lang/

## Image: gcr.io/oss-fuzz-base/base-builder-python -- the canonical Python base
## for OSS-Fuzz / ClusterFuzzLite, published by Google's OSS-Fuzz project. The
## language guide tells integrators to use this exact path:
##   https://github.com/google/oss-fuzz/tree/master/infra/base-images/base-builder-python
##   https://google.github.io/oss-fuzz/getting-started/new-project-guide/python-lang/
##
## The digest MUST match across our Python CFLite packages (privleap, sdwdate,
## helper-scripts) -- a developer-meta-files-tests check FAILS if they diverge.
## The ubuntu-20-04 tag matches clusterfuzzlite-run-fuzzers:v1's ABI (glibc
## 2.31), so binaries built here load in the run container. :latest is Ubuntu
## 24.04 and does not match. The tag also keeps Dependabot on 20.04. Do not move
## to ubuntu-24-04 without also forking CFLite's run image (see
## google/clusterfuzzlite#145 / #146).
FROM gcr.io/oss-fuzz-base/base-builder-python:ubuntu-20-04@sha256:1ac95f57d27cc13515d26919d24ae225ebb08016db8ecd190efa335fc3c1edf8

## The fuzz harnesses + corpus live in org-ai-assisted/dist-ai (the single
## source for sdwdate's test/fuzz logic), NOT this package. Clone them at build
## time: the CFLite build context is this repo's git tree, so a workspace
## checkout never reaches the COPY below. dist-ai is public; @ai is the org's
## live integration line (master lags), matching every reusable-workflow caller.
## build.sh compiles the SAME atheris harnesses the in-process
## sdwdate-tests-fuzz-atheris lane runs.
RUN git clone --depth 1 --branch ai \
      https://github.com/org-ai-assisted/dist-ai "$SRC/dist-ai"

## Drop in the pinned portable CPython 3.13.5 + build toolchain from dist-ai's
## single source (usr/share/clusterfuzzlite-lib), so the fuzzers freeze under the
## SAME interpreter users run (Debian Trixie's 3.13.5). sdwdate's plain-3.x
## parsers also parse under the base 3.11, but freezing under 3.13.5 keeps
## interpreter fidelity with production. build.sh puts /opt/python/bin on PATH.
RUN bash "$SRC/dist-ai/usr/share/clusterfuzzlite-lib/install-portable-cpython.sh"

COPY . $SRC/sdwdate
COPY .clusterfuzzlite/build.sh $SRC/build.sh
WORKDIR $SRC/sdwdate
