# Maintainer: Sven-Hendrik Haase <svenstaro@archlinux.org>
# Contributor: hexchain <arch at hexchain.org>
pkgname=libkrunfw5
_pkgname=libkrunfw
# Check https://github.com/containers/libkrunfw/blob/main/Makefile#L5 for kernel version
_kver=6.12.115
pkgver=5.6.4
pkgrel=2
pkgdesc="A dynamic library bundling the guest payload consumed by libkrun (v5)"
url="https://github.com/containers/libkrunfw"
arch=('x86_64')
license=('GPL-2.0-only' 'LGPL-2.1-only')
depends=('glibc')
makedepends=('bc' 'python-pyelftools' 'cpio')
conflicts=('libkrunfw')
provides=("libkrunfw=$pkgver")
source=("https://github.com/containers/libkrunfw/archive/refs/tags/v$pkgver/$_pkgname-$pkgver.tar.gz"
        # See https://github.com/libkrun/libkrunfw/blob/v5.6.4/Makefile#L6
        "https://github.com/libkrun/linux/archive/refs/tags/v${pkgver}-${_kver}.tar.gz")
noextract=("linux-${pkgver}-${_kver}.tar.gz")
options=(!debug)  # suppress empty debug package
sha256sums=('5b92b6f2a5ee6a16583bd37014a37794451a00d120fceee104f84404118757d0'
            '050fcea96b607e49f135f270472bc95346c172c9d6df5f9256aeb6f7972675d5')

build() {
  cd "$_pkgname-$pkgver"

  mkdir tarballs
  cp -s "$srcdir/v${pkgver}-${_kver}.tar.gz" tarballs/

  make
}

package() {
  cd "$_pkgname-$pkgver"

  make DESTDIR="$pkgdir" PREFIX=/usr LIBDIR_Linux=lib install

  install -Dm644 LICENSE-GPL-2.0-only "$pkgdir"/usr/share/licenses/$_pkgname/LICENSE-GPL-2.0-only
  install -Dm644 LICENSE-LGPL-2.1-only "$pkgdir"/usr/share/licenses/$_pkgname/LICENSE-LGPL-2.1-only
}
