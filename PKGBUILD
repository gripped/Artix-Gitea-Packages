# Maintainer: Alexander Epaneshnikov <alex19ep@archlinux.org>
# Contributor: Brad Fanella <cesura@archlinux.org>
# Contributor: Martin Wimpress <code@flexion.org>

pkgname=atril
pkgver=1.28.8
pkgrel=1
pkgdesc="A document viewer for MATE"
arch=(x86_64)
url='https://github.com/mate-desktop/atril'
license=(GPL-2.0-or-later)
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
  libgepub
  libice
  libsecret
  libsm
  libsynctex
  libtiff
  libxml2
  mate-desktop
  pango
  poppler-glib
  webkit2gtk-4.1
)
makedepends=(
  caja
  djvulibre
  git
  glib2-devel
  gobject-introspection
  gtk-doc
  libgxps
  libspectre
  mate-common
  texlive-bin
  yelp-tools
)
optdepends=(
  'caja: Document Properties extension'
  'djvulibre: Djvu support'
  'libgxps: XPS support'
  'libspectre: DVI and PS support'
  'texlive-bin: DVI support'
)
groups=(mate-extra)
source=(
  "git+https://github.com/mate-desktop/atril.git#tag=v$pkgver"
  git+https://github.com/mate-desktop/mate-submodules.git
)
b2sums=(
  493b00b3108580398eb82243f82e6694181c0d0a5d64baaeac3bfaca5f160118329f8ce83c5e56e7fda0b23f98da1396919639a87f3dcdaa1a229ba5c248dd3d
  SKIP
)

prepare() {
  cd $pkgname

  git submodule init
  git config submodule.mate-submodules.url "$srcdir/mate-submodules"
  git -c protocol.file.allow=always submodule update

  autoreconf -fiv
}

build() {
  cd $pkgname
  ./configure \
    --prefix=/usr \
    --libexec="/usr/lib/$pkgname" \
    --sysconfdir=/etc \
    --localstatedir=/var \
    --enable-pixbuf \
    --enable-introspection \
    --enable-gtk-doc
  make
}

package() {
  cd $pkgname
  make DESTDIR="$pkgdir" install
}
