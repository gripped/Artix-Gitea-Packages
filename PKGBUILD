# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Maxime Gauduin <alucryd@archlinux.org>
# Contributor: Frederik “Freso” S. Olesen <freso.dk@gmail.com>

pkgname=python-mediafile
pkgver=0.18.0
pkgrel=1
pkgdesc='Elegant audio file tagging'
arch=(any)
url='https://github.com/beetbox/mediafile'
license=(MIT)
depends=(
  python
  python-mutagen
  python-filetype
)
makedepends=(
  git
  python-build
  python-poetry-core
  python-installer
)
checkdepends=(python-pytest)
source=("$pkgname::git+https://github.com/beetbox/mediafile#tag=v$pkgver")
sha512sums=('7ebac8ee9354f030a6963f8f6968112c7c544323d7d6f64d85834813da57292bab1c73c60f205033b8bb39175e7fd0fecc4e96e94928dd988e8dcfa9ae3a8232')
b2sums=('7b2fd52ecddcbb3eea6e1fad613fa38b4d11391698a1f4ff5bee3e4eed113889718d872df0cc840306b62ac7b177914c36882f72cbd393a6beb6565e1ecd5588')

prepare() {
  cd "$pkgname"

  # https://github.com/beetbox/mediafile/pull/115
  # Fix OpusTest bitrate expectation for Mutagen >= 1.48
  git cherry-pick -n ea45e6eee7107b0ec238908f635d9ef1d842199d
}

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  pytest -v
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}

# vim: ts=2 sw=2 et:
