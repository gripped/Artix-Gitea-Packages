# Maintainer: Bruno Pagani <archange@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>
# Contributor: Nate Simon <aurpkg (at natesimon.net)>

pkgname=xreader
pkgver=4.6.12
pkgrel=1
pkgdesc='Document viewer for files like PDF and Postscript'
arch=(x86_64)
url='https://github.com/linuxmint/xreader'
license=(GPL-2.0-or-later)
groups=(x-apps)
depends=(
  at-spi2-core
  cairo
  dconf
  gdk-pixbuf2
  glib2
  glibc
  gtk3
  hicolor-icon-theme
  libarchive
  libgcc
  libice
  libsm
  libtiff
  libxml2
  pango
  poppler-glib
  xapp
  zlib
)
makedepends=(
  djvulibre
  git
  glib2-devel
  gobject-introspection
  intltool
  itstool
  libgxps
  libspectre
  meson
  texlive-bin
)
optdepends=(
  'djvulibre: support for djvu files'
  'libgxps: support for xps files'
  'libspectre: support for dvi and ps files'
  'texlive-bin: support for dvi files'
)
source=("git+https://github.com/linuxmint/xreader.git#tag=${pkgver}")
b2sums=('3dd1d83672cdfabe6884b4303bb6bfec7e0231162c473a8b671545e543c123aa07abe8358dc5f2e4fea69b20798b2857e8dc0e7d82df5d31b47359c61388a361')

build() {
  artix-meson $pkgname build \
    --libexecdir=lib/$pkgname \
    -D comics=true \
    -D djvu=true \
    -D dvi=true \
    -D t1lib=true \
    -D pixbuf=true \
    -D help_files=true \
    -D introspection=true
  meson compile -C build
}

package(){
  meson install -C build --destdir="$pkgdir"
}
