# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname='ruby-faraday-http-cache'
pkgver=3.0.1
pkgrel=1
pkgdesc='Middleware to handle HTTP caching'
arch=('any')
url='https://github.com/sourcelevel/faraday-http-cache'
license=('Apache-2.0')
depends=(
  ruby
  ruby-faraday
)
makedepends=(
  git
)
checkdepends=(
  ruby-activesupport
  ruby-bundler
  ruby-rake
  ruby-rackup
  ruby-rspec
  ruby-sinatra
  ruby-webrick
)
options=('!emptydirs')
source=("git+${url}.git#tag=v${pkgver}")
sha512sums=('9fdbf7ba4c77e67466b8de71ff96e30f14adbe0409fe4384028af539e2d99c0e2a89071058809d77f8269eeda6e4c03bb4f574945b35f1d890b8992f2fc5d14e')
b2sums=('35fdac95944b8ae37bb2adecdc35c5db6b7797f6aeae847a1d6f48d77d11cda3280c142d863a9f5acdab9e4882a63c53b554719427476a22e321282ff504bc0b')

build() {
  cd faraday-http-cache

  local _gemdir="$(gem env gemdir)"

  gem build --verbose faraday-http-cache.gemspec

  gem install \
    --local \
    --verbose \
    --ignore-dependencies \
    --no-user-install \
    --install-dir "tmp_install${_gemdir}" \
    --bindir "tmp_install/usr/bin" \
    "faraday-http-cache-${pkgver}.gem"

  # remove unrepreducible files
  rm --force --recursive --verbose \
    "tmp_install${_gemdir}/cache/" \
    "tmp_install${_gemdir}/gems/faraday-http-cache-${pkgver}/vendor/" \
    "tmp_install${_gemdir}/doc/faraday-http-cache-${pkgver}/ri/ext/"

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
  cd faraday-http-cache

  local _gemdir="$(gem env gemdir)"

  GEM_HOME="tmp_install${_gemdir}" rake spec
}

package() {
  cd faraday-http-cache

  cp --archive --verbose tmp_install/* "${pkgdir}"

  install --verbose -D --mode=0644 LICENSE* --target-directory "${pkgdir}/usr/share/licenses/${pkgname}"
  install --verbose -D --mode=0644 *.md --target-directory "${pkgdir}/usr/share/doc/${pkgname}"
}

# vim: tabstop=2 shiftwidth=2 expandtab:
