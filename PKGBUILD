# Maintainer: David Runge <dvzrv@archlinux.org>
# Maintainer: Caleb Maclennan <caleb@alerque.com>

pkgname=tomlplusplus
pkgver=3.5.2
pkgrel=1
pkgdesc="TOML config file parser and serializer for C++17"
arch=(x86_64)
url="https://marzer.github.io/tomlplusplus/"
license=(MIT)
depends=(glibc # libc.so libm.so
         libgcc
         libstdc++)
makedepends=(cmake
             meson)
provides=(libtomlplusplus.so)
source=($pkgname-$pkgver.tar.gz::https://github.com/marzer/$pkgname/archive/refs/tags/v$pkgver.tar.gz)
sha512sums=('ab48c21369626d1cd921416a2bb6947f1303975a628923938a75877ae499cbe7960c706b3a3cbb382c8376b8acfd50a9e3047faa47ee778b85c4198af8875488')
b2sums=('8c1c51c38f6926e14edd9ecace793552bde0d1fd6547e65f8d89e27e45a957f37ac6dd7a9af3717bdd06150f12523736fb5485f2b4ddbdcb25d35b293fee0ec7')

build() {
  artix-meson $pkgname-$pkgver build -Dbuild_lib=true
  ninja -C build
}

package() {
  depends+=(libgcc_s.so
            libstdc++.so)
  meson install -C build --destdir "$pkgdir"
  install -vDm 644 $pkgname-$pkgver/LICENSE -t "$pkgdir/usr/share/licenses/$pkgname/"
}
