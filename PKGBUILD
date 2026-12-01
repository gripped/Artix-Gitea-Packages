# Maintainer: Sergej Pupykin <pupykin.s+arch@gmail.com>
# Contributor: Mark Coolen <mark.coolen@gmail.com>
# Contributor: Tom Newsom <Jeepster@gmx.co.uk>
# Contributor: Kevin Piche <kevin@archlinux.org>

pkgname=squid
pkgver=7.8
pkgrel=2
pkgdesc='Full-featured Web proxy cache server'
arch=('x86_64')
url='http://www.squid-cache.org'
depends=('openssl' 'pam' 'perl' 'libltdl' 'libcap' 'nettle' 'gnutls' 'libnsl' 'libxml2'
	'tdb')
makedepends=('krb5' 'libldap')
optdepends=('libldap')
license=('GPL-2.0-only')
options=('emptydirs')
backup=('etc/squid/squid.conf'
	'etc/squid/cachemgr.conf'
	'etc/squid/errorpage.css'
	'etc/squid/mime.conf')
validpgpkeys=('EA31CC5E9488E5168D2DCC5EB268E706FF5CF463'
	      'B06884EDB779C89B044E64E3CD6DBF8EF3B17D3E'
	      '29B4B1F7CE03D1B1DED22F3028F85029FEF6E865')
source=("https://github.com/squid-cache/squid/releases/download/SQUID_${pkgver/./_}/squid-$pkgver.tar.xz"
        "https://github.com/squid-cache/squid/releases/download/SQUID_${pkgver/./_}/squid-$pkgver.tar.xz.asc"
        'squid.pam'
        'squid.tmpfiles'
        'squid.sysusers'
        'squid-7.7-openssl-4.patch::https://github.com/squid-cache/squid/commit/144a59fec3d7a4bd7f0c3e71934156e1a56ebabc.patch'
        'squid-7.7-nettle-4.patch')
sha256sums=('52cd716f568faccbd3e237d77fd3518cbfe1548dfa2ebd8871b5a112e8ab0063'
            'SKIP'
            '11fb388f8679fd6461e0de006810ea608a3686fffda16904b0ed71f412be499c'
            '495f54e51f6ec1e4dce87090d76718aea1eb37559c4439d876dd39598163062a'
            'b13c6c17ba8d24fa9414ba3c0aa92863dccce720930a0dd53acc1c0e32041e5a'
            '01fa935cabe668d2cc367df4c05e60f9bcb307b38ebb49faf287427997d71079'
            '098d862ca537f23c6aca53ee0413d4ba6e8159917aba4aa155f07d3018915286')

prepare() {
  cd "$srcdir/$pkgname-$pkgver"
  # Fix OpenSSL 4 compatibility: https://github.com/squid-cache/squid/pull/2501
  patch -p1 -i ../squid-7.7-openssl-4.patch

  # nettle >= 4 treats base64_decode_update()'s length as the destination capacity
  patch -p1 -i ../squid-7.7-nettle-4.patch
  # ASN1_STRING_set() copies the DER buffers; release the originals.
  sed -i '/ASN1_STRING_set(.*ext_der, ext_len);/s/^\([[:space:]]*\).*/&\n\1OPENSSL_free(ext_der);/' src/ssl/gadgets.cc
}

build() {
  cd "$srcdir/$pkgname-$pkgver"


  ./configure \
    --prefix=/usr \
    --sbindir=/usr/bin \
    --datadir=/usr/share/squid \
    --sysconfdir=/etc/squid \
    --libexecdir=/usr/lib/squid \
    --localstatedir=/var \
    --with-logdir=/var/log/squid \
    --with-pidfile=/run/squid.pid \
    --enable-auth \
    --enable-auth-basic \
    --enable-auth-ntlm \
    --enable-auth-digest \
    --enable-auth-negotiate \
    --enable-removal-policies="lru,heap" \
    --enable-storeio="aufs,ufs,diskd,rock" \
    --enable-delay-pools \
    --enable-arp-acl \
    --with-openssl \
    --enable-snmp \
    --enable-linux-netfilter \
    --enable-ident-lookups \
    --enable-useragent-log \
    --enable-cache-digests \
    --enable-referer-log \
    --enable-arp-acl \
    --enable-htcp \
    --enable-carp \
    --enable-epoll \
    --with-large-files \
    --enable-arp-acl \
    --with-default-user=proxy \
    --enable-async-io \
    --enable-truncate \
    --enable-icap-client \
    --enable-ssl-crtd \
    --disable-arch-native \
    --disable-strict-error-checking \
    --enable-wccpv2
  make
}

package() {
  cd "$srcdir"

  make -C "$pkgname-$pkgver" DESTDIR="$pkgdir" install

  chmod 07755 "$pkgdir"/usr/lib/squid/basic_pam_auth

  install -Dm644 "$srcdir/squid.pam" "$pkgdir/usr/lib/pam.d/squid"
  install -Dm644 "$srcdir/squid.tmpfiles" "$pkgdir/usr/lib/tmpfiles.d/squid.conf"
  install -Dm644 "$srcdir/squid.sysusers" "$pkgdir/usr/lib/sysusers.d/squid.conf"
  rm -rf "$pkgdir/run" "$pkgdir"/var/{cache,log,run}
}

# vim: ts=2 sw=2 et ft=sh
