# Maintainer: Daniel Bermond <dbermond@archlinux.org>

pkgname=librist
pkgver=0.2.21
pkgrel=2
pkgdesc='A library that can be used to add the RIST protocol to applications'
arch=('x86_64')
url='https://code.videolan.org/rist/librist/'
license=('BSD-2-Clause')
depends=(
    'glibc'
    'libmicrohttpd'
    'lz4'
    'mbedtls3')
makedepends=(
    'cmake'
    'cmocka'
    'meson')
source=("https://code.videolan.org/rist/librist/-/archive/v${pkgver}/${pkgname}-v${pkgver}.tar.bz2"
        '010-librist-disable-multicast-tests.patch'
        '020-librist-use-trimmed-and-hardneded-private-cjson.patch'::'https://code.videolan.org/rist/librist/-/commit/64c151a8005b52a524585efa2b7d2d01c7cc23b6.patch')
sha256sums=('3a177d3b1cf4bf9ed74229c97e1e7571552682a0d441268cf75a6a066b4a813d'
            '2bffea6139facec80450d3959b106d1bec184f8a7c1595c3a5db90d3993e5814'
            'b86c38bbf8a23a1a363b247c6396033ddf0bdace3fdd9fd0182d99410f0e63fd')

prepare() {
    patch -d "${pkgname}-v${pkgver}" -Np1 -i "${srcdir}/010-librist-disable-multicast-tests.patch"
    patch -d "${pkgname}-v${pkgver}" -Np1 -i "${srcdir}/020-librist-use-trimmed-and-hardneded-private-cjson.patch"
}

build() {
    export CFLAGS+=' -isystem/usr/include/mbedtls3'
    artix-meson build "${pkgname}-v${pkgver}" --cmake-prefix-path='/usr/lib/mbedtls3/cmake'
    meson compile -C build
}

check() {
    meson test -C build
}

package() {
    meson install -C build --destdir "$pkgdir"
    install -D -m644 "${pkgname}-v${pkgver}/COPYING" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
