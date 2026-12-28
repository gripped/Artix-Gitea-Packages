# Maintainer: Robin Candau <antiz@archlinux.org>
# Contributor: Morten Linderud <foxboron@archlinux.org>
# Contributor: hexchian <i at hexchain dot org>

pkgbase=crun
pkgname=(crun krun)
pkgver=1.32
pkgrel=3.1
pkgdesc="A fast and lightweight fully featured OCI runtime and C library for running containers"
url="https://github.com/containers/crun"
license=('LGPL-2.1-or-later')
arch=('x86_64')
provides=('oci-runtime')
makedepends=(
  'criu'
  'git'
  'go-md2man'
  'json-c'
  'libblake3'
  'libcap'
  'libkrun1'
  'libseccomp'
  'libtool'
  'python'
  'udev'
)
source=(
  "git+https://github.com/containers/crun.git#tag=$pkgver?signed"
)
validpgpkeys=(
  'AC404C1C0BF735C63FF4D562263D6DF2E163E1EA' # Giuseppe Scrivano <gscrivano@gnu.org>
  'C2428CD75720FACDCF76B6EA17DE5ECB75A1100E' # Kir Kolyshkin <kolyshkin@gmail.com>
)
sha256sums=('7bf012302273e77541037bd99c34022b9ca3c9601a961c34b698e7eec03fdc26')

build() {
    cd "$pkgname"
    ./autogen.sh
    ./configure --disable-systemd \
        --prefix=/usr \
        --enable-shared \
        --enable-dynamic \
        --with-python-bindings \
        --with-libkrun
    make
}

package_crun() {
    depends=(
      'criu'
      'json-c'
      'libblake3'
      'libcap'
      'libseccomp'
      'libudev'
    )

    make -C "$pkgname" DESTDIR="$pkgdir" install
    rm -v "$pkgdir/usr/bin/krun"

    mkdir -vp "krun/"
    mv -v "$pkgdir/usr/share/man/man1"/krun.1* "krun/"
}

package_krun() {
    pkgdesc="crun based OCI runtime using libkrun to run containerized programs in isolated KVM environments"
    depends=(
      'crun'
      'libkrun1'
    )

    mkdir -pv "$pkgdir/usr/bin"
    ln -sv crun "$pkgdir/usr/bin/krun"

    cd "$pkgname"
    mkdir -pv "$pkgdir/usr/share/man/man1/"
    mv -v krun.1* "$pkgdir/usr/share/man/man1/"
}
