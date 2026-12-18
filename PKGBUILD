# Maintainer: Antonio Rojas <arojas@archlinux.org>
# Contributor: Sven-Hendrik Haase <svenstaro@archlinux.org>
# Contributor: Imanol Celaya <ornitorrincos@archlinux-es.org>
# Contributor: Lukas Jirkovsky <l.jirkovsky@gmail.com>
# Contributor: Dan Vratil <progdan@progdansoft.com>
# Contributor: thotypous <matiasΘarchlinux-br·org>
# Contributor: delor <bartekpiech gmail com>

pkgbase=qtcreator
pkgname=(qtcreator
         qtcreator-devel)
pkgver=21.0.1
pkgrel=1
pkgdesc='Lightweight, cross-platform integrated development environment'
arch=(x86_64)
url='https://www.qt.io'
license=(GPL-3.0-only)
depends=(
  clang
  clazy
  glib2
  glibc
  libarchive
  libelf
  libgcc
  libstdc++
  litehtml
  llvm-libs
  python
  qt6-base
  qt6-canvaspainter
  qt6-charts
  qt6-declarative
  qt6-httpserver
  qt6-quick3d
  qt6-quicktimeline
  qt6-tools
  qt6-serialport
  qt6-svg
  qt6-tasktree
  qt6-webengine
  sh
  yaml-cpp
)
# syntax-highlighting
makedepends=(
  cmake
  git
  go
  llvm
)
optdepends=(
  'breezy: bazaar support'
  'cmake: cmake project support'
  'gdb: debugger'
  'git: git support'
  'mercurial: mercurial support'
  'mlocate: locator filter'
  'perf: performer analyzer'
  'qt6-doc: integrated Qt documentation'
  'qt6-examples: welcome page examples'
  'valgrind: analyze support'
  'x11-ssh-askpass: ssh support'
)
source=(
  git+https://code.qt.io/qt-creator/qt-creator#tag=v$pkgver
  git+https://code.qt.io/playground/qlitehtml
)
sha256sums=('0af0ed9a8f7470e7917b31434d82bf9cced8da34f12b8e541b6c7bce5b96812a'
            'SKIP')
options=(
  docs
)

prepare() {
  cd qt-creator
  git submodule set-url src/libs/qlitehtml "$srcdir"/qlitehtml
  git -c protocol.file.allow=always submodule update --init src/libs/qlitehtml

# Fix doc build with system litehtml
  rm src/libs/qlitehtml/src/3rdparty/qt_attribution.json
}

build() {
  cmake -B build -S qt-creator \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_INSTALL_LIBEXECDIR=lib \
    -DWITH_DOCS=ON \
    -DBUILD_DEVELOPER_DOCS=ON \
    -DQTC_CLANG_BUILDMODE_MATCH=ON \
    -DCLANGTOOLING_LINK_CLANG_DYLIB=ON \
    -DQLITEHTML_USE_SYSTEM_LITEHTML=ON
  cmake --build build
  cmake --build build --target docs
}

package_qtcreator() {
  DESTDIR="$pkgdir" cmake --install build
# Install docs
  cp -r build/share/doc "$pkgdir"/usr/share

  install -Dm644 qt-creator/LICENSES/* -t "$pkgdir"/usr/share/licenses/qtcreator
}

package_qtcreator-devel() {
  pkgdesc+=' (development files)'
  depends=(qtcreator)
  optdepends=()

  DESTDIR="$pkgdir" cmake --install build --component Devel
}
