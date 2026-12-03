# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Maintainer: Laurent Carlier <lordheavym@archlinux.org>

pkgname=directx-shader-compiler
pkgver=1.10.2611
pkgrel=1
pkgdesc="Compiler for HLSL to DXIL (DirectX Intermediate Language)"
url="https://github.com/microsoft/DirectXShaderCompiler"
arch=(x86_64)
license=(
  NCSA
  'Apache-2.0 WITH LLVM-exception' # HLSL headers
)
depends=(
  glibc
  libgcc
  libstdc++
)
makedepends=(
  clang
  cmake
  git
  libxml2
  ninja
  python
)
options=(
  # https://gitlab.archlinux.org/archlinux/packaging/packages/directx-shader-compiler/-/work_items/1
  !lto
)
source=(
  "$pkgname::git+$url#tag=v${pkgver}"
  "directx-headers::git+https://github.com/microsoft/DirectX-Headers"
  "git+https://github.com/KhronosGroup/SPIRV-Headers"
  "git+https://github.com/KhronosGroup/SPIRV-Tools"
  0001-Install-more-components.patch
  0002-clang-format-some-headers.patch
)
b2sums=('c052b030afde25cef3fc7287b28cdb60b2c6e991e781d61a753ef5a928c3257b365653fe88f5d20b4ad9e893c7da3838b9ca739a13c0ef70af0201aa03015bb1'
        'SKIP'
        'SKIP'
        'SKIP'
        '18ba439c561fb3751b2b1eec416e0665229fd4ffd1e7d7837fa07ffb8f72b826cc99b3519e44636d920951982ad3cb5d4e4ce5b8fbd4da1e7647ba1633aa5add'
        'f1dc2a7fec8418480532f1103714d3a69191d7cc7413430e2bebdbd80c7e61c280be1f4f352246aa81b43569f95229f6bed95377db0e7b44b5a0c6d0e1d70bf4')

prepare() {
  cd $pkgname

  # Install more components
  # https://gitlab.archlinux.org/archlinux/packaging/packages/directx-shader-compiler/-/issues/2
  git apply -3 ../0001-Install-more-components.patch

  # Fix build
  git apply -3 ../0002-clang-format-some-headers.patch

  git submodule init
  git submodule set-url external/DirectX-Headers "$srcdir/directx-headers"
  git submodule set-url external/SPIRV-Headers "$srcdir/SPIRV-Headers"
  git submodule set-url external/SPIRV-Tools "$srcdir/SPIRV-Tools"
  git -c protocol.file.allow=always -c protocol.allow=never submodule update
}

build() {
  local cmake_options=(
    -C $pkgname/cmake/caches/PredefinedParams.cmake
    -D CMAKE_BUILD_TYPE=None
    -D CMAKE_INSTALL_PREFIX=/usr
    -D CMAKE_INSTALL_SYSCONFDIR=/etc
    -D CMAKE_SKIP_INSTALL_RPATH=ON
    -D HLSL_INCLUDE_TESTS=OFF
    -D HLSL_OFFICIAL_BUILD=ON
    -D LLVM_BUILD_TOOLS=OFF
    -D LLVM_ENABLE_LTO=OFF
    -D LLVM_INCLUDE_TESTS=OFF
  )

  cmake -B build -S $pkgname -G Ninja "${cmake_options[@]}"
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --build build --target install-distribution
  install -Dm644 $pkgname/LICENSE.TXT -t "$pkgdir/usr/share/licenses/$pkgname"
  ln -sr "$pkgdir/usr/include/hlsl/LICENSE.txt" -t "$pkgdir/usr/share/licenses/$pkgname"
}

# vim:set sw=2 sts=-1 et:
