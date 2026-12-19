# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Jonas Witschel <diabonas@archlinux.org>

pkgname=jose
pkgver=16
pkgrel=1
pkgdesc='C-language implementation of Javascript Object Signing and Encryption'
arch=(x86_64)
url='https://github.com/latchset/jose'
license=(Apache-2.0)
depends=(
  glibc
  libgcc
  jansson
  openssl
  zlib
)
makedepends=(
  git
  asciidoc
  meson
)
source=("$pkgname::git+$url#tag=v$pkgver")
sha512sums=('d642f8abf6f63c1a1fc2441605783e1133948a4804dc761edfbd4a5a719d8a47636da196e064b558efc52eaf0e298efe5083abe65d3d00d9266a29b8468fd8e9')
b2sums=('2b7b812665bc512c1af416be7cf4f36d6fb4e79fe750e7c0cdf7a1f0564d9f32d3cfcc3c928c851c90ee38bdfe43a16232416fafc3050a2f6d0c364e9621265a')

build() {
	cd "$pkgname"

	meson --prefix=/usr --buildtype=plain build
	meson compile -C build
}

check() {
	cd "$pkgname"

	meson test -C build
}

package() {
	cd "$pkgname"

	DESTDIR="$pkgdir" meson install -C build
}
