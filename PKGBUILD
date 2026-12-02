# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Contributor: Jan de Groot <jgc@archlinux.org>
# Contributor: Ben <ben@benmazer.net>

pkgname=gmime3
pkgver=3.2.16
pkgrel=1
pkgdesc="A C/C++ MIME creation and parser library with support for S/MIME, PGP, and Unix mbox spools"
url="https://github.com/jstedfast/gmime"
arch=(x86_64)
license=(LGPL-2.1-or-later)
depends=(
  glib2
  glibc
  gpgme
  libidn2
  zlib
)
makedepends=(
  docbook-utils
  git
  glib2-devel
  gobject-introspection
  gtk-doc
  vala
)
provides=(libgmime-3.0.so)
source=("git+https://github.com/jstedfast/gmime#tag=$pkgver")
b2sums=('3603c2133c2cfbb1b7a8f1c00b8a4e9586a3dbc49a5a595e69ecae7e6156df9901cb2f5e7c2d185f1a1ae69e47ebf674d0d422a0facdaa960a87b73ab1a71a29')

prepare() {
  cd gmime
  sed -i '/AM_INIT_AUTOMAKE/s/]/ foreign]/' configure.ac
  autoreconf -fvi
}

build() {
  local configure_options=(
    --prefix=/usr
    --sysconfdir=/etc
    --localstatedir=/var
    --enable-crypto
    --enable-gtk-doc
    --disable-static
    --disable-largefile
  )

  cd gmime
  ./configure "${configure_options[@]}"
  sed -i -e 's/ -shared / -Wl,-O1,--as-needed\0/g' libtool
  make
}

check() {
  cd gmime
  make check
}

package() {
  cd gmime
  make DESTDIR="$pkgdir" install
}

# vim:set sw=2 sts=-1 et
