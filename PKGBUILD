# Maintainer: Sven-Hendrik Haase <svenstaro@archlinux.org>
# Contributor: hexchain <arch at hexchain.org>
pkgname=libkrunfw
pkgver=6.1.1
# Check https://github.com/containers/libkrunfw/blob/v$pkgver/Makefile for kernel version
_kver=7.3.8
pkgrel=1.3
pkgdesc="A dynamic library bundling the guest payload consumed by libkrun"
url="https://github.com/containers/libkrunfw"
arch=('x86_64')
license=('GPL-2.0-only' 'LGPL-2.1-only')
depends=('glibc')
makedepends=('bc' 'python-pyelftools' 'cpio')
source=("https://github.com/containers/libkrunfw/archive/refs/tags/v$pkgver/$pkgname-$pkgver.tar.gz"
        "https://github.com/libkrun/linux/archive/refs/tags/v$pkgver-$_kver.tar.gz")
options=(!debug)  # suppress empty debug package
sha256sums=('69a3364835934b321156aaaedb198a9c1607fcd28785368c43f3789b8613be44'
            '33fc5bf8c5d37862abc8c0df43c297df25b368fb4b872dad0f4853113a3a04df')

build() {
  cd "$pkgname-$pkgver"

  mv "$srcdir/linux-$pkgver-$_kver" "linux-v$pkgver-$_kver"
  cp config-libkrunfw_$CARCH "linux-v$pkgver-$_kver/.config"
  make -C "linux-v$pkgver-$_kver" olddefconfig

  make
}

package() {
  cd "$pkgname-$pkgver"

  make DESTDIR="$pkgdir" PREFIX=/usr LIBDIR_Linux=lib install

  install -Dm644 LICENSE-GPL-2.0-only "$pkgdir"/usr/share/licenses/$pkgname/LICENSE-GPL-2.0-only
  install -Dm644 LICENSE-LGPL-2.1-only "$pkgdir"/usr/share/licenses/$pkgname/LICENSE-LGPL-2.1-only
}
