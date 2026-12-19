# Maintainer: Sven-Hendrik Haase <svenstaro@archlinux.org>
# Contributor: hexchain <arch at hexchain.org>
pkgname=libkrunfw
# Check https://github.com/containers/libkrunfw/blob/main/Makefile#L5 for kernel version
_kver=7.3.6
pkgver=6.1.0
pkgrel=1.1
pkgdesc="A dynamic library bundling the guest payload consumed by libkrun"
url="https://github.com/containers/libkrunfw"
arch=('x86_64')
license=('GPL-2.0-only' 'LGPL-2.1-only')
depends=('glibc')
makedepends=('bc' 'python-pyelftools' 'cpio')
source=("https://github.com/containers/libkrunfw/archive/refs/tags/v$pkgver/$pkgname-$pkgver.tar.gz"
        # See https://github.com/libkrun/libkrunfw/blob/v6.0.0/Makefile#L6
        "https://github.com/libkrun/linux/archive/refs/heads/libkrunfw-linux-7.3.x.tar.gz")
noextract=("libkrunfw-linux-7.3.x.tar.gz")
options=(!debug)  # suppress empty debug package
sha256sums=('995afb59f13e62bfe35aed0c37d23a6e80ab87650cc29f7f8a72e91806bfd1f6'
            '3d57abeff2c026363af73c532258fc12ef09a3dc800a8f424159147f40dc8eba')

build() {
  cd "$pkgname-$pkgver"

  mkdir tarballs
  cp -s "$srcdir/libkrunfw-linux-7.3.x.tar.gz" tarballs/

  make
}

package() {
  cd "$pkgname-$pkgver"

  make DESTDIR="$pkgdir" PREFIX=/usr LIBDIR_Linux=lib install

  install -Dm644 LICENSE-GPL-2.0-only "$pkgdir"/usr/share/licenses/$pkgname/LICENSE-GPL-2.0-only
  install -Dm644 LICENSE-LGPL-2.1-only "$pkgdir"/usr/share/licenses/$pkgname/LICENSE-LGPL-2.1-only
}
