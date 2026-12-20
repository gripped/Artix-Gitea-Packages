# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Bert Peters <bertptrs@archlinux.org>

_name=rspec-rerun
pkgname=ruby-$_name
pkgver=1.2.0
pkgrel=1
pkgdesc='rerun failed RSpec examples for brittle tests'
url='https://github.com/dblock/rspec-rerun'
arch=('any')
license=('MIT')
depends=(
  ruby
  ruby-rspec
)
makedepends=(
  git
  ruby-rdoc
)
checkdepends=(
  ruby-bundler
  ruby-rake
)
options=('!emptydirs')
source=(${pkgname}::git+https://github.com/dblock/${_name}.git#tag=v$pkgver)
sha512sums=('e8e25b49ba5d3201bcbdf66fdda57c290a779d3ff8fa31f9ebe8e52bada7948cc4aa721dc8bae6b558e8b967d13dc5639176c758855558f9b3ae44fe171b5b46')
b2sums=('dd1a1703d1d381405aa7ba9da5a9d9a2cca9d7f63060c22f018842975393ebfd21c15788e5658363fe068ea261593e844157a7db37132b9b4eec03c891e1bef8')

prepare() {
  cd $pkgname

  # update gemspec/Gemfile to allow newer version of the dependencies
  sed --in-place --regexp-extended 's|~>|>=|g' "${_name}.gemspec"

  # Don't depend on rubycop, it's just linting
  sed --in-place '/rubocop/Id' "${_name}.gemspec" Gemfile

  # Delete other unused dependencies
  sed --in-place -e '/commonmarker/d' -e '/ruby-gem-release/d' Gemfile
}

build() {
  cd $pkgname

  local _gemdir="$(gem env gemdir)"

  gem build "${_name}.gemspec"

  gem install \
    --local \
    --verbose \
    --ignore-dependencies \
    --no-user-install \
    --install-dir "tmp_install/${_gemdir}" \
    --bindir "tmp_install/usr/bin" \
    "${_name}-${pkgver}.gem"

  # remove unrepreducible files
  rm --force --recursive --verbose \
    "tmp_install/${_gemdir}/cache/" \
    "tmp_install/${_gemdir}/gems/${_name}-${pkgver}/vendor/" \
    "tmp_install/${_gemdir}/doc/${_name}-${pkgver}/ri/ext/"

  find "tmp_install/${_gemdir}/gems/" \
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

  find "tmp_install/${_gemdir}/extensions/" \
    -type f \
    \( \
      -iname "mkmf.log" -o \
      -iname "gem_make.out" \
    \) \
    -delete
}

check() {
  cd $pkgname

  local _gemdir="$(gem env gemdir)"

  GEM_HOME="tmp_install/${_gemdir}" rspec
}

package() {
  cd $pkgname

  cp --archive --verbose tmp_install/* "${pkgdir}"

  install --verbose -D --mode=0644 LICENSE.md --target-directory "${pkgdir}/usr/share/licenses/${pkgname}"
  install --verbose -D --mode=0644 *.md --target-directory "${pkgdir}/usr/share/doc/${pkgname}"
}
