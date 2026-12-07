# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Lukas Fleischer <lfleischer@archlinux.org>
# Contributor: Mateusz Herych <heniekk@gmail.com>
# Contributor: Thomas Mader <thezema@gmail.com>
# Contributor: Vinay S Shastry <vinayshastry@gmail.com>
# Contributor: tardo <tardo@nagi-fanboi.net>

# TODO rebuild reverse-deps on every pkgver bump
pkgname=astyle
pkgver=3.6.29
pkgrel=1
pkgdesc='A free, fast and small automatic formatter for C, C++, C#, and Java source code'
arch=(x86_64)
url='http://astyle.sourceforge.net/'
license=(LGPL-3.0-only)
depends=(
  glibc
  libgcc
  libstdc++
)
makedepends=(
  git
  jdk8-openjdk
)
optdepends=(java-environment-openjdk)
source=(
  "$pkgname::git+https://gitlab.com/saalen/astyle.git#tag=$pkgver"
  simplify-makefile.patch
)
sha512sums=('0f9b148e72e1b9508aa9ff5a9d51dfde4a2daf204e00fbde96ededeaaf6b1c6a173ec407f2cd5c738b3669cc8b44ed0a713f5e66abd03fba726dd8204bfcf126'
            '5b54f8bf0fa92505caa7a30c1e103d3354cbb49f5fb5e4c17f61a26ff447e05339e74829b0b4d8220f87b64f7c587da0f8714dae304f354d97e5d1f2632ebd21')
b2sums=('83943a2601a93a5d10010ff664909c1977e327e23f94ea8908bded32025c53c73c990b5988964b456780e41541dbb5c90206b107d6aec5418693c7050298cd25'
        'dcc98418f9f99179128c70ceed416190db65923536d4985a9770821b398ea6003b80cda5fe662e2ecfe52f1eb0625e550166ed18225b2a0b4eab75718ee87f04')

prepare() {
  cd "$pkgname"

  patch -p1 -i "$srcdir/simplify-makefile.patch"
}

build() {
  cd "$pkgname/AStyle/build/gcc"

  JAVA_HOME=/usr/lib/jvm/java-8-openjdk make shared release java
}

package() {
  cd "$pkgname/AStyle/build/gcc"

  DESTDIR="$pkgdir" make install
}
