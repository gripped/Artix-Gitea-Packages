# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Maxime Gauduin <alucryd@archlinux.org>

pkgname=libretro-dolphin
pkgver=20261213.105303.g255dd775a7b3
pkgrel=1
pkgdesc='Nintendo GC/Wii core'
arch=(x86_64)
url=https://github.com/libretro/dolphin
license=(GPL-2.0-only)
groups=(libretro)
depends=(
  bluez-libs
  bzip2
  curl
  enet
  glibc
  glslang
  hidapi
  libgl
  libretro-core-info
  libspng
  libusb
  libx11
  libxi
  lz4
  lzo
  pugixml
  sfml
  xz
  xxhash
  zlib
  zlib-ng
  zstd
)
makedepends=(
  cmake
  git
  libglvnd
  mesa
  ninja
  python
  vulkan-headers
)
source=(
  libretro-dolphin::git+https://github.com/libretro/dolphin.git#commit=${pkgver##*.g}
  git+https://github.com/mutouyun/cpp-ipc.git
  git+https://github.com/weisslj/cpp-optparse.git
  git+https://github.com/fmtlib/fmt.git
  git+https://github.com/ocornut/imgui.git
  git+https://github.com/epezent/implot.git
  git+https://github.com/mgba-emu/mgba.git
  git+https://github.com/zlib-ng/minizip-ng.git
  git+https://github.com/syoyo/tinygltf.git
  git+https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator.git
  git+https://github.com/e-dant/watcher.git
)
b2sums=('bdb2a26921e81f9d06b4a0b9a9d5a65083d4e376320fd20d7c74fe351054c949aee04525aae74ce4bc1949d981cdd6e0fd7d8957013831d2316700dbc5b6c8a8'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP')

prepare() {
  cd libretro-dolphin
  for submodule in Externals/{cpp-ipc/cpp-ipc,cpp-optparse/cpp-optparse,fmt/fmt,imgui/imgui,implot/implot,mGBA/mgba,minizip-ng/minizip-ng,tinygltf/tinygltf,VulkanMemoryAllocator,watcher}; do
    git submodule init ${submodule}
    git config submodule.${submodule}.url ../${submodule##*/}
    git -c protocol.file.allow=always submodule update ${submodule}
  done
}


build() {
  cmake -S libretro-dolphin -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=None \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DENABLE_ANALYTICS=OFF \
    -DENABLE_LTO=ON \
    -DENABLE_QT=OFF \
    -DLIBRETRO=ON \
    -DLIBRETRO_STATIC=ON \
    -Wno-dev
  cmake --build build
}

package() {
  install -Dm 644 build/dolphin_libretro.so -t "${pkgdir}"/usr/lib/libretro/
}

# vim: ts=2 sw=2 et:
