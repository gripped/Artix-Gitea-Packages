# Maintainer: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Contributor: Ionut Biru <ibiru@archlinux.org>
# Contributor: Douglas Soares de Andrade <douglas@archlinux.org>

pkgbase=mtr
pkgname=('mtr' 'mtr-gtk')
pkgver=0.97
pkgrel=1
pkgdesc='Combines the functionality of traceroute and ping into one tool'
url='https://www.bitwizard.nl/mtr/'
arch=('x86_64')
license=('GPL-2.0-only')
makedepends=(
  'gdk-pixbuf2'
  'glibc'
  'gtk3'
  'jansson'
  'libcap'
  'ncurses'
)
install=mtr.install
source=(https://github.com/traviscross/mtr/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha512sums=('e1f049c7a5fc1f904c104d2c86102ef88871f85226e533bf3816983bcc0527254e83dd22a4d14bcca9fa7c5c61d3f060625ee8117053fe2116c9c7b9268c7057')
b2sums=('98f172cd3abd08a4b4d08221a45413f9a4b7c4ad79bf84068a3691eac388f6eccf50f6143c741d2aa5d1753990e6dac5de8765beb05d00fd426a1ce190934f51')

prepare() {
  (cd ${pkgbase}-${pkgver}
    echo "${pkgver}" > .tarball-version
    autoreconf -fiv
  )
  cp -ra ${pkgbase}-${pkgver}{,-cli}
}

build() {
  (cd ${pkgbase}-${pkgver}-cli
    ./configure \
      --prefix=/usr \
      --without-gtk \
      --sbindir=/usr/bin
    make
  )
  (cd ${pkgbase}-${pkgver}
    ./configure \
      --prefix=/usr \
      --sbindir=/usr/bin
    make
  )
}

package_mtr() {
  pkgdesc='Combines the functionality of traceroute and ping into one tool (CLI version)'
  depends=(
    'glibc'
    'jansson'
    'libcap'
    'ncurses' libncursesw.so
  )
  optdepends=('bash-completion: bash completion support')
  cd ${pkgbase}-${pkgver}-cli
  make DESTDIR="${pkgdir}" install
}

package_mtr-gtk() {
  pkgdesc='Combines the functionality of traceroute and ping into one tool (GTK version)'
  depends=(
    'gdk-pixbuf2' libgdk_pixbuf-2.0.so
    'glib2' libglib-2.0.so libgobject-2.0.so
    'glibc'
    'gtk3' libgtk-3.so
    'jansson'
    'libcap'
    'ncurses' libncursesw.so
  )
  optdepends=('bash-completion: bash completion support')
  conflicts=('mtr')
  provides=("mtr=${pkgver}")
  cd ${pkgbase}-${pkgver}
  make DESTDIR="${pkgdir}" install
}

# vim: ts=2 sw=2 et:
