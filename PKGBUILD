# Contributor: Eli Schwartz <eschwartz@archlinux.org>
# Contributor: Balló György <ballogyor+arch at gmail dot com>

pkgname=python-xapp
_pkgname=python3-xapp
pkgver=3.0.7
pkgrel=1
pkgdesc='Python Xapp Library'
arch=(any)
url='https://github.com/linuxmint/python3-xapp'
license=(LGPL-2.0-or-later)
depends=(
  glib2
  gtk3
  pango
  python
  python-gobject
  python-psutil
  xapp
)
makedepends=(
  git
  meson
)
source=("git+https://github.com/linuxmint/python3-xapp.git#tag=$pkgver")
b2sums=('c5b0efafab90056d0e4d1f0f4e7f1cdf648493a84b5d87e669bef23bf5766f2cd3100b616bbb43a7d2915e68e8b6556604d39cb3b0d6769a212e8644577afafb')

build(){
  artix-meson $_pkgname build
  meson compile -C build
}

package() {
  meson install -C build --destdir="$pkgdir"
}
