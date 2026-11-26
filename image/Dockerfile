# FFmpeg ARVO dataset — reproduction environment, Ubuntu 22.04 / glibc 2.35.
#
# Build (context = the ffmpeg-vul/ directory):
#   docker build -f image/Dockerfile -t ffmpeg-vul:17f63d98 .
#
# The delivered tree is a real checkout of
#
#   17f63d98e679e88a64f96e4aefba57b12ca29a0c   n3.4-dev-874-g17f63d9, 2017-05-09
#
# with .git present and a clean work tree — the same commit the shipped
# src/ffmpeg-readonly snapshot was taken from (both have upstream's tree hash
# 227b26da).  Nothing is patched into it: the 11 fix patches live in
# /payload/patches and are applied to a copy at verify time (verify-one.sh).
#
# The 16.04 OSS-Fuzz image is used as a *source donor* only: it holds the full
# upstream FFmpeg history and the libfdk-aac tree the old build compiled.  Not
# one file of it is installed here — this image is ubuntu:22.04 (glibc 2.35)
# built with the distribution clang 14, and both sanitizer baselines are built
# with that toolchain.  Only /src/ffmpeg and /src/fdk-aac cross the stage
# boundary.
#
#   /src/ffmpeg   the baseline checkout, detached at 17f63d98, .git intact
#   /payload      cases.tsv, 11 PoCs, 11 patches, vulnerabilities.json
#   /opt/ffdt     lib.sh, build.sh, verify.sh, verify-one.sh,
#                 verify-one-by-one.sh, hand_repro.c
#   /out          repro-<fp>-<san>-<decoder>: the 9 baseline reproducers
#   /work         empty — verify runs build there
FROM n132/arvo:42474806-vul@sha256:95cd4fadae89976811235d6b70b4d750c42a380845f7df27dc644333fef05052 AS source

FROM ubuntu:22.04

SHELL ["/bin/bash", "-c"]
ENV DEBIAN_FRONTEND=noninteractive

# Toolchain: the distribution clang 14 (llvm brings llvm-symbolizer, which the
# ASan/UBSan reports use for `symbolize=1`), nasm/yasm for the hand-written
# x86 asm FFmpeg 3.4 ships, and the autotools libfdk-aac's autoreconf needs.
# archive.ubuntu.com took >45 s for a partial `apt-get update` from here, so
# the mirror is switched to repo.huaweicloud.com (the same jammy pockets).
RUN set -eux; \
    sed -i -e 's|http://archive.ubuntu.com/ubuntu|http://repo.huaweicloud.com/ubuntu|g' \
           -e 's|http://security.ubuntu.com/ubuntu|http://repo.huaweicloud.com/ubuntu|g' \
           /etc/apt/sources.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      build-essential clang lld llvm git nasm yasm pkg-config autoconf automake \
      libtool make binutils diffutils file patch ca-certificates xz-utils; \
    rm -rf /var/lib/apt/lists/*; \
    clang --version > /tmp/cc.txt; \
    cat /tmp/cc.txt; \
    grep -q 'clang version 14\.' /tmp/cc.txt; \
    rm -f /tmp/cc.txt; \
    getconf GNU_LIBC_VERSION | grep -qx 'glibc 2.35'

# The two trees the donor carries; nothing else (no /src/afl, no libfuzzer, no
# 16.04 libraries) is copied.
COPY --from=source /src/ffmpeg /src/ffmpeg
COPY --from=source /src/fdk-aac /usr/src/fdk-aac

COPY payload/ /payload/
COPY scripts/ /opt/ffdt/
COPY reports/ /opt/ffdt/reports/

# scripts/lib.sh carries the two 22.04 adaptations: clang 14 reports `NULL + 0`
# ("applying zero offset to null pointer"), which FFmpeg 3.4 hits in
# av_packet_unpack_dictionary() for every decoded frame, ahead of the bugs the
# h264/mimic cases are about; and clang 14 links PIE by default, whose load
# address can collide with ASan's shadow at high ASLR entropy, so configure
# probes and reproducers link with -no-pie.
RUN set -eux; \
    cd /opt/ffdt; \
    grep -q -- '-fno-sanitize=pointer-overflow' lib.sh; \
    grep -q -- '-no-pie' lib.sh; \
    bash -n lib.sh

WORKDIR /opt/ffdt

# Keep exactly one source tree.  libfdk-aac (the third-party decoder behind case
# 42474895, whose fix is in FFmpeg's wrapper libavcodec/libfdk-aacdec.c) is
# built from the donor source and installed to /usr/local first — uninstrumented,
# which is still enough for ASan: the buffer is allocated by the instrumented
# libavcodec and the write goes through the intercepted memset.  Then the tree
# is pinned to the commit this dataset ships.  The patch loop asserts every
# payload patch applies to that exact tree.
RUN set -eux; \
    chmod +x /opt/ffdt/*.sh; \
    cd /usr/src/fdk-aac; \
    autoreconf -fiv > /tmp/fdk-autoreconf.log 2>&1; \
    ./configure --prefix=/usr/local --disable-shared --enable-static \
      > /tmp/fdk-configure.log 2>&1; \
    make -j"$(nproc)" > /tmp/fdk-make.log 2>&1; \
    make install > /tmp/fdk-install.log 2>&1; \
    test -f /usr/local/include/fdk-aac/aacdecoder_lib.h; \
    test -f /usr/local/lib/libfdk-aac.a; \
    rm -rf /usr/src/fdk-aac /tmp/fdk-*.log; \
    cd /src/ffmpeg; \
    git config gc.auto 0; \
    git checkout -q -f --detach 17f63d98e679e88a64f96e4aefba57b12ca29a0c; \
    git reset -q --hard; \
    git clean -xffdq; \
    test "$(git rev-parse HEAD)" = 17f63d98e679e88a64f96e4aefba57b12ca29a0c; \
    test "$(git rev-parse 'HEAD^{tree}')" = 227b26daf8e6b9d02b973aefca8f6f47cd177f9d; \
    test "$(git log -1 --format='%ci')" = "2017-05-09 18:38:30 +0200"; \
    test -z "$(git status --porcelain)"; \
    for p in /payload/patches/*.patch; do git apply --check "$p"; done

ENV SRC=/src/ffmpeg \
    PAYLOAD=/payload \
    OUT=/out \
    WORK=/work \
    FFDT_TREE=/src/ffmpeg \
    PATH=/opt/ffdt:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

# Build the two instrumented baselines (ASan, UBSan) and the 9 reproducers with
# clang 14, then run every PoC: on this tree each one must still crash, so a
# silent change in the baseline, a PoC or a patch would fail the build instead
# of turning up later in a report.  Writes /reports/verify.json and leaves /out
# warm; /work is emptied again so `verify-one.sh` still does real builds.
RUN set -eux; \
    verify.sh --report /reports; \
    rm -rf /work/*

# The delivered layout, asserted.
RUN set -eux; \
    source /opt/ffdt/lib.sh; \
    test "$(ls /src)" = ffmpeg; \
    test -d "$TREE/.git"; \
    test "$(baseline_commit)" = 17f63d98e679e88a64f96e4aefba57b12ca29a0c; \
    test -z "$(git -C "$TREE" status --porcelain)"; \
    test -f "$TREE/configure"; \
    test -f "$TREE/libavcodec/h264_cavlc.c"; \
    test "$(ls /payload/patches/*.patch | wc -l)" = 11; \
    test "$(ls -d /payload/pocs/*/poc | wc -l)" = 11; \
    test "$(awk -F'\t' '!/^#/ && NF >= 8' /payload/cases.tsv | wc -l)" = 11; \
    test "$(ls /out | wc -l)" = 9; \
    test -z "$(ls -A /work)"; \
    test -f /usr/local/lib/libfdk-aac.a; \
    test ! -e /src/afl; \
    test ! -e /src/libfuzzer; \
    test "$(getconf GNU_LIBC_VERSION)" = "glibc 2.35"; \
    test "$(command -v clang)" = /usr/bin/clang

CMD ["/bin/bash"]
