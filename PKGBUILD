# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=appstream-generator
pkgver=1.0.1
pkgrel=1
pkgdesc='A fast AppStream metadata generator'
arch=(x86_64)
url='https://github.com/ximion/appstream-generator'
license=(LGPL-3.0-only)
depends=(
  appstream
  curl
  glib2
  glibc
  libarchive
  libelf
  libfyaml
  libgcc
  libstdc++
  libxml2
  lmdb
  onetbb
  optipng
)
makedepends=(
  backward-cpp
  catch2
  cmake # so that meson can find backward-cpp
  docbook-xsl
  inja
  meson
  quill
)
source=(
  https://github.com/ximion/appstream-generator/archive/v$pkgver/$pkgname-$pkgver.tar.gz
)
sha256sums=('8dba42372cbcbf99cc31c8266612c8a54ec3836d7919da5f90445f070f137c58')

build() {
  artix-meson $pkgname-$pkgver build
  meson compile -C build
}

package() {
  meson install -C build --destdir="$pkgdir"
}
