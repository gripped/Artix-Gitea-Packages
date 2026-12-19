# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Thayne McCombs <astrothayne@gmail.com>

pkgname=dart-sass
pkgver=2.1.0
pkgrel=1
pkgdesc='Sass makes CSS fun again'
arch=(x86_64)
url='http://sass-lang.com/'
license=(MIT)
depends=(glibc)
makedepends=(git dart buf)
options=(!strip)
provides=(sass)
conflicts=(ruby-sass)
_sass_version=3.4.0
source=(
  "$pkgname::git+https://github.com/sass/dart-sass.git#tag=$pkgver"
  "github.com-sass-sass::git+https://github.com/sass/sass.git#tag=embedded-protocol-$_sass_version"
)
sha512sums=('a50a1fcc3e2c2f1a2694fb1fcc78a7cb4721efc74444eb945baeb637bca44cb9e9fd73b2230bb36157546b8fa845e5842bd0d8e5870128ca6bb18b2064e5eeb1'
            '26989a56b4c8b6f9bbe4e26fe017a6223f7f205dc3837da96d35c6918964cf5b12e83e4a02c309293ca4d30750f6a2524632c056989f0a0574b7680947fa8144')
b2sums=('e26293d3962f15070ef4f12c09c3bbc710a95e0452b8d5f149840595876c44131672bf81fccf9a117edf95ad09ac3725655caa52eae0406f825606b9eb86727d'
        '381a420a60e43dc40b03f52efa2d15b01143e997bbe9283ea84ab1d15403a5c43dcc1f3ea9415fcb678b88ea17557f49256ea7454abea393ae467e658fd9ba0c')

prepare() {
  cd "$pkgname"

  mkdir -p build
  ln -sf "$srcdir/github.com-sass-sass" build/language

  # disable analytics
  dart --disable-analytics

  # download dependencies
  dart pub get
}

build() {
  cd "$pkgname"

  UPDATE_SASS_PROTOCOL=false dart run grinder protobuf
  dart compile exe \
    -Dversion=$pkgver \
    -Dprotocol-version=$(cat build/language/spec/EMBEDDED_PROTOCOL_VERSION) \
    -o sass \
    bin/sass.dart
}

package() {
  cd "$pkgname"

  # binary
  install -vDm755 -t "$pkgdir/usr/bin" sass

  # embedded-protocol protobuf file
  install -vDm644 -t "$pkgdir/usr/share/$pkgname" build/language/spec/embedded_sass.proto

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
