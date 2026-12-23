# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=ruby-protocol-http2
pkgver=0.29.3
pkgrel=1
pkgdesc='A low level implementation of the HTTP/2 protocol'
arch=(any)
url='https://github.com/socketry/protocol-http2'
license=(MIT)
depends=(
  ruby
  ruby-protocol-hpack
  ruby-protocol-http
)
makedepends=(
  git
  ruby-rdoc
)
checkdepends=(
  ruby-bake
  ruby-bake-test
  ruby-bake-test-external
  ruby-bundler
  ruby-covered
  ruby-metrics
  ruby-sus
  ruby-traces
)
options=(!emptydirs)
source=("git+${url}.git#tag=v${pkgver}")
sha256sums=('d688c3797cee3c34fe87c778b260087865b9248355df1d9b3d7d68dc7388a015')

prepare() {
  cd protocol-http2

  # Allow the system gem versions to satisfy runtime dependencies.
  sed -i 's|~>|>=|g' protocol-http2.gemspec

  # Keep release tooling and lint-only dependencies out of the test bundle.
  sed -i \
    -e '/group :maintenance/,/end/d' \
    -e '/rubocop/d' \
    gems.rb
}

build() {
  local _gemdir="$(gem env gemdir)"
  cd protocol-http2
  gem build protocol-http2.gemspec
  gem install \
    --local \
    --verbose \
    --ignore-dependencies \
    --no-user-install \
    --install-dir "tmp_install/$_gemdir" \
    --bindir "tmp_install/usr/bin" \
    protocol-http2-$pkgver.gem
  find "tmp_install/$_gemdir/gems/" \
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
  rm -r tmp_install/$_gemdir/cache
}

check() {
  local _gemdir="$(gem env gemdir)"
  cd protocol-http2
  GEM_HOME="tmp_install/$_gemdir" bake test
}

package() {
  cd protocol-http2
  cp -a tmp_install/* "$pkgdir"/
}
