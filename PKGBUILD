# Maintainer: Sven-Hendrik Haase <svenstaro@archlinux.org>
# Contributor: hexchain <arch at hexchain.org>
pkgname=libkrunfw5
_pkgname=libkrunfw
# Check https://github.com/containers/libkrunfw/blob/$pkgver/Makefile#L5 for kernel version
_kver=6.12.115
pkgver=5.6.5
pkgrel=1
pkgdesc="A dynamic library bundling the guest payload consumed by libkrun (v5)"
url="https://github.com/containers/libkrunfw"
arch=('x86_64')
license=('GPL-2.0-only' 'LGPL-2.1-only')
depends=('glibc')
makedepends=('bc' 'python-pyelftools' 'cpio')
conflicts=('libkrunfw')
provides=("libkrunfw=$pkgver")
source=("https://github.com/containers/libkrunfw/archive/refs/tags/v$pkgver/$_pkgname-$pkgver.tar.gz"
        "https://github.com/libkrun/linux/archive/refs/tags/v${pkgver}-${_kver}.tar.gz")
options=(!debug)  # suppress empty debug package
sha256sums=('b1ba766982d507bce7036b25abe7382aac156b9b914f63737f3e0c8884f9610f'
            'a8c515bfc34b10c022e636c9c6d06c3d1a23af42f6ae24647493342cee338cf1')

build() {
  cd "$_pkgname-$pkgver"

  mv "$srcdir/linux-$pkgver-$_kver" "linux-v$pkgver-$_kver"
  cp config-libkrunfw_$CARCH "linux-v$pkgver-$_kver/.config"
  make -C "linux-v$pkgver-$_kver" olddefconfig

  make
}

package() {
  cd "$_pkgname-$pkgver"

  make DESTDIR="$pkgdir" PREFIX=/usr LIBDIR_Linux=lib install

  install -Dm644 LICENSE-GPL-2.0-only "$pkgdir"/usr/share/licenses/$_pkgname/LICENSE-GPL-2.0-only
  install -Dm644 LICENSE-LGPL-2.1-only "$pkgdir"/usr/share/licenses/$_pkgname/LICENSE-LGPL-2.1-only
}
