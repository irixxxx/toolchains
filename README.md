# Toolchains

Dockerfiles for the cross-compilation toolchains used by PicoDrive.

## CI

The GitHub Actions workflow in `.github/workflows/docker.yml` builds and
pushes every `Dockerfile-*` listed in its `tc` matrix to:

    ghcr.io/<repository_owner>/toolchain-<tc>

For the Windows AddressSanitizer/UBSan image, the workflow target is
`win32-asan` and the published image is:

    ghcr.io/<repository_owner>/toolchain-win32-asan

## Win32 ASAN toolchain

Build locally (requires an amd64 Docker platform):

    docker build --platform linux/amd64 \
        -f Dockerfile-win32-asan -t toolchain-win32-asan:dev .

Build PicoDrive with ASAN/UBSan:

    docker run --rm --platform linux/amd64 \
        -v "$PWD":/src -w /src toolchain-win32-asan:dev \
        bash -lc './configure --platform=win32 && make ASAN=1'

The image provides both `x86_64-w64-mingw32.static-` and
`i686-w64-mingw32.static-` toolchain prefixes, matching the existing
`ghcr.io/irixxxx/toolchain-win32` container. ASAN binaries require the
runtime DLLs from the target sysroot (`libclang_rt.asan_dynamic-*.dll`,
`libc++.dll`, `libunwind.dll`, etc.) to be placed next to the executable.
