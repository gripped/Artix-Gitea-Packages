# Maintainer: Sven-Hendrik Haase <svenstaro@archlinux.org>
# Contributor: hexchain <arch at hexchain.org>
pkgname=libkrunfw
# Check https://github.com/containers/libkrunfw/blob/main/Makefile#L5 for kernel version
_kver=7.3.6
pkgver=6.0.0
pkgrel=2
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
sha256sums=('1844142c8f79beac0dd47ae700b8a3d756d4d5d2338f9f53967c419d1e7ff4c7'
            '48c99c7297aedd18e1c5014a1a056b810c7d477acd3894cd8312dd0a6d7ac7f1')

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
