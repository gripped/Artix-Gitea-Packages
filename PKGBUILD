# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=ruby-patron
pkgver=1.2.0
pkgrel=1
pkgdesc='Ruby HTTP client library based on libcurl'
arch=(x86_64)
url='https://github.com/toland/patron'
license=(MIT)
depends=(
  curl
  ruby
)
makedepends=(
  git
  ruby-bundler
  ruby-rake-compiler
  ruby-rdoc
  ruby-rspec
  ruby-yard
)
checkdepends=(
  ruby-async
  ruby-rack
  ruby-puma
)
options=(!emptydirs)
source=(git+https://github.com/toland/patron#tag=v$pkgver)
sha256sums=('5d7e501435e17ef9a1a0249043b9eb66587183cd28b3719e65a2aa78f64aeecd')

prepare() {
  cd patron
  # Cookie and certificate paths still need Pathname after the 1.0 rewrite.
  sed -i "/^require 'uri'$/a require 'pathname'" lib/patron/session.rb
  # Current libcurl requires a SAN on the test certificate.
  openssl req -x509 -new -batch -key spec/support/certs/privkey.pem -sha256 \
    -subj /CN=localhost -addext subjectAltName=DNS:localhost -days 3650 \
    -out spec/support/certs/cacert.pem
}

build() {
  local _gemdir="$(gem env gemdir)"
  cd patron
  rake build
  gem install \
    --local \
    --verbose \
    --ignore-dependencies \
    --no-user-install \
    --install-dir "tmp_install/$_gemdir" \
    --bindir "tmp_install/usr/bin" \
    pkg/patron-$pkgver.gem

  # remove unreproducible files
  rm --force --recursive --verbose \
    "tmp_install${_gemdir}/cache/" \
    "tmp_install${_gemdir}/gems/${_gemname}-${pkgver}/vendor/" \
    "tmp_install${_gemdir}/doc/${_gemname}-${pkgver}/ri/ext/"

  find "tmp_install${_gemdir}/gems/" \
    -type f \
    \( \
      -iname "*.o" -o \
      -iname "*.c" -o \
      -iname "*.so" -o \
      -iname "*.time" -o \
      -iname "gem.build_complete" -o \
      -iname "Makefile" \
    \) \
    -delete

  find "tmp_install${_gemdir}/extensions/" \
    -type f \
    \( \
      -iname "mkmf.log" -o \
      -iname "gem_make.out" \
    \) \
    -delete
}

check() {
  local _gemdir="$(gem env gemdir)"
  cd patron
  GEM_HOME="tmp_install/$_gemdir" rake spec
}

package() {
  cd patron
  cp -a tmp_install/* "$pkgdir"/

  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
