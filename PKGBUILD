# Maintainer: David Runge <dvzrv@archlinux.org>
# Maintainer: Christian Heusel <christian@heusel.eu>

pkgname=passt
pkgver=2026_12_04.a39d958
pkgrel=1
pkgdesc="Plug A Simple Socket Transport"
arch=(x86_64)
url="https://passt.top/passt/about/"
license=(
  BSD-3-Clause
  GPL-2.0-or-later
)
depends=(glibc)
optdepends=(
  'sh: for demo script'
)
source=(https://passt.top/$pkgname/snapshot/$pkgname-$pkgver.tar.zst)
sha512sums=('9e99412cd7bb37389db2470b5dfc5137ecfce27973acfe6ea4fe3f3da03817f7f964df22869137e5cfec92f1a40d12053ca9a856e1ac9d84d11e46f7ec51d030')
b2sums=('914fc068aa3ae95023375170f45d4a58ec5b12ec355ac483dd1172b1ad1cf79235d9d828a2740a9a36c966ab049a45168c5548ed5d76253fca7ed96488821d0a')

build() {
  make VERSION="$pkgver" -C $pkgname-$pkgver
}

package() {
  make DESTDIR="$pkgdir/" prefix=/usr install -C $pkgname-$pkgver
  install -vDm 644 $pkgname-$pkgver/LICENSES/* -t "$pkgdir/usr/share/licenses/$pkgname/"
}
