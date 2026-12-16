# Maintainer: Sergej Pupykin <pupykin.s+arch@gmail.com>
# Contributor: Pedro Martinez-Julia (pedromj@um.es)
# Contributor: Matt Monaco <net 0x01b dgbaley27>

pkgname=openvswitch
pkgver=4.0.1
pkgrel=1.2
pkgdesc="Production Quality, Multilayer Open Virtual Switch"
url="http://openvswitch.org"
license=('Apache-2.0')
arch=(x86_64)
source=("http://openvswitch.org/releases/openvswitch-$pkgver.tar.gz"
        openvswitch.tmpfiles
        openvswitch-create-conf-db.hook)
depends=(
  bash
  bpftrace
  dpdk
  glibc
  libcap-ng
  openssl
  python
)
sha256sums=('dac1012765ae17e46df3630077bf4a8b589c3db9b4721b0bf83ea787a5ad2a06'
            'e8dc21e50fc886bfd6aa55991bdb3cb66907e11b071045452bb12de01a3ecbd9'
            'b2988d4e64242f10f348324b80510a29787c28c3b3e869cf0c9f9116bc2e86e5')

prepare() {
  cd "$pkgname-$pkgver"
  sed -i \
    -e 's|$(sysconfdir)/bash_completion.d|/usr/share/bash-completion/completions|g' \
    -e '/if grep warning:/d' \
    Makefile.am

  autoreconf -fiv
}

build() {
  cd "$pkgname-$pkgver"
  export CFLAGS="$CFLAGS -ffat-lto-objects"
  ./configure \
    --prefix=/usr \
    --sysconfdir=/etc \
    --localstatedir=/var \
    --with-rundir=/run/openvswitch \
    --sbindir=/usr/bin \
    --with-dpdk=shared \
    PYTHON=/usr/bin/python3
  make
}

package() {
  cd "$pkgname-$pkgver"
  make DESTDIR="$pkgdir" install
  install -Dm0644 ../openvswitch.tmpfiles "$pkgdir/usr/lib/tmpfiles.d/openvswitch.conf"
  install -vDm 644 ../openvswitch-create-conf-db.hook -t "$pkgdir/usr/share/libalpm/hooks/"
  install -dm0755 "$pkgdir/etc/openvswitch"
  rm -rf "$pkgdir"/run
}
