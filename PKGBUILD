# Maintainer: kpcyrd <kpcyrd[at]archlinux[dot]org>
# Contributor: Thomas Scholtes <geigerzaehler@axiom.fm>

pkgname=radicle-desktop
pkgver=0.20.0
pkgrel=1
pkgdesc='Radicle desktop app'
url='https://radicle.network/desktop'
arch=('x86_64')
license=('GPL-3.0-only')
depends=(
  'cairo' 'libcairo.so'
  'dbus' 'libdbus-1.so'
  'gdk-pixbuf2' 'libgdk_pixbuf-2.0.so'
  'glib2' 'libgio-2.0.so' 'libglib-2.0.so' 'libgobject-2.0.so'
  'glibc'
  'gtk3' 'libgdk-3.so' 'libgtk-3.so'
  'hicolor-icon-theme'
  'libgcc' 'libgcc_s.so'
  'libsoup3' 'libsoup-3.0.so'
  'radicle'
  'webkit2gtk-4.1' 'libjavascriptcoregtk-4.1.so' 'libwebkit2gtk-4.1.so'
  'zlib' 'libz.so'
)
makedepends=(
  'cargo'
  'cargo-tauri'
  'git'
  'npm'
  'pango'
)
source=(
  "radicle-desktop::git+https://seed.radicle.dev/z4V1sjrXqjvFdnCUbxPFqd5p4DtH5.git#tag=releases/desktop/${pkgver}"
)
sha256sums=('0370977c09c63aa1dd7a026326b04b015df34b5cd82c85a052eaccc5c5527b96')
b2sums=('b0ab128976a36c2eac36ae74929beca4ade52b0cfbdd2a04cc18665826fb7f2806459ab8384d588563001a8449f6bc0acc78a4b4adf79479bcb23576b3cc1fd3')

prepare() {
  cd "${pkgname}/desktop"
  cargo fetch --locked --target host-tuple
  npm ci
}

build() {
  cd "${pkgname}/desktop"
  export CFLAGS+=" -ffat-lto-objects"
  cargo tauri build -b deb --ci
}

package() {
  mv -v "${pkgname}"/desktop/target/release/bundle/deb/radicle-desktop_*/data/usr "${pkgdir}"
}

# vim: ts=2 sw=2 et:
