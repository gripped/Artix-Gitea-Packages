# Maintainer: Balló György <ballogyor+arch at gmail dot com>
# Contributor: Sam Burgos <santiago.burgos1089@gmail.com>
# Contributor: Kyle Laker <kyle@laker.email>

pkgname=warpinator
pkgver=2.0.9
pkgrel=1
pkgdesc='LAN file sender, send and receive files across the network'
arch=(any)
url='https://github.com/linuxmint/warpinator'
license=(GPL-3.0-or-later)
groups=(x-apps)
depends=(
  bash
  dconf
  gdk-pixbuf2
  glib2
  gtk3
  hicolor-icon-theme
  polkit
  python
  python-cairo
  python-cryptography
  python-gobject
  python-grpcio
  python-netifaces
  python-protobuf
  python-pynacl
  python-qrcode
  python-setproctitle
  python-xapp
  python-zeroconf
  xapp
)
makedepends=(
  git
  meson
)
optdepends=('ufw: Open a firewall port for Warpinator')
source=("git+https://github.com/linuxmint/warpinator.git#tag=$pkgver")
b2sums=(fd1be25f3b64d0c8e37f55fd1d951876d5c2e672faf409580013344b6ee8411ca12e0527216907bfb55cbee1d98a2ec09d30d9cfdd5ba50d6999cb98c94ad5d6)

prepare() {
  cd $pkgname

  # Fix hardcoded libexec dir
  sed -i 's|libexec/warpinator|lib/warpinator|' data/org.x.warpinator.policy.in.in
}

build() {
  artix-meson $pkgname build \
    -D bundle-zeroconf=false \
    -D bundle-grpc=false
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"

  python -m compileall -d /usr/lib "$pkgdir/usr/lib"
  python -O -m compileall -d /usr/lib "$pkgdir/usr/lib"
}
