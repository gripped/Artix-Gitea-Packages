# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Bert Peters <bertptrs@archlinux.org>
# Contributor: Maxime Gauduin <alucryd@archlinux.org>
# Contributor: Alexsandr Pavlov <kidoz@mail.ru>

_name=mime-types
pkgname=ruby-mime-types
pkgver=3.7.1
pkgrel=1
pkgdesc='MIME Content-Type database'
arch=('any')
url='https://github.com/mime-types/ruby-mime-types/'
license=('MIT')
depends=('ruby' 'ruby-mime-types-data')
makedepends=('ruby-rdoc')
checkdepends=('ruby-rake' 'ruby-hoe' 'ruby-minitest'{,-hooks})
options=('!emptydirs')
source=("$pkgname-$pkgver.tar.gz::https://github.com/mime-types/$_name/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('67c5bb338f35f3e1467615874af7f6024960e2f896732c5006517e901fd674f5')

prepare() {
  cd "${pkgname}-${pkgver}"

  # update gemspec/Gemfile to allow newer version of the dependencies
  sed --in-place --regexp-extended 's|~>|>=|g' "${_name}.gemspec"

  # remove ruby-minitest-focus requirement
  sed '/minitest\/focus/d' -i test/minitest_helper.rb

  # trusted releases don't exist yet
  sed '/trusted_release/d' -i Rakefile

  # check() needs History.txt to succeed but it's called CHANGELOG.md
  cp CHANGELOG.md History.txt
}

build() {
  cd "${pkgname}-${pkgver}"

  local _gemdir="$(gem env gemdir)"

  gem build "${_name}.gemspec"

  gem install \
    --local \
    --verbose \
    --ignore-dependencies \
    --no-user-install \
    --build-root "tmp_install" \
    "${_name}-${pkgver}.gem"
}

check() {
  cd "${pkgname}-${pkgver}"

  local _gemdir="$(gem env gemdir)"

  GEM_HOME="tmp_install/${_gemdir}" rake test
}

package() {
  cd "${pkgname}-${pkgver}"

  cp --archive --verbose tmp_install/* "${pkgdir}"

  install --verbose -D --mode=0644 LICENCE.md --target-directory "${pkgdir}/usr/share/licenses/${pkgname}"
}

# vim: ts=2 sw=2 et:
