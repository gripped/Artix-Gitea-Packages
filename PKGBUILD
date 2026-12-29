# Maintainer: George Rawlinson
# Contributor: Pekka Ristola <pekkarr [at] protonmail [dot] com>
# Contributor: Caltlgin Stsodaat <contact@fossdaily.xyz>

pkgname=python-rapidfuzz
pkgver=4.0.1
pkgrel=1
pkgdesc='Rapid fuzzy string matching in Python using various string metrics'
arch=(x86_64)
url='https://github.com/rapidfuzz/RapidFuzz'
license=(MIT)
depends=(
  glibc
  libgcc
  libstdc++
  python
)
makedepends=(
  git
  python-build
  python-installer
  python-hatch-fancy-pypi-readme
  cython
  python-scikit-build-core
  rapidfuzz-cpp
)
checkdepends=(
  python-hypothesis
  python-pandas
  python-pytest
)
optdepends=(python-numpy)
source=(
  "$pkgname::git+$url#tag=v$(echo $pkgver | sed 's/\.p/-/')"
  remove-version-constraints.patch
)
sha512sums=('a51b0090833bc507e90dc3185396512d04dda6660120debf88bce074dcab265297ba0b182d55df5b6ad48558a19bb9718e349fbb577d763e12bf82afb3707d28'
            'd47ffce708db42307ffb8b4e1af485fd2df2cec4cde6ef84dd0befb679f56a3b9fdf21bed786777707ec77e7e73120226903f3bfbd58cd5c4f7d3b8bedf6544a')
b2sums=('27eb4cebc44fc5f45c9431bb6382f9335bcecd401d101da9a2ea8c8b19bdf79d2972e0c8f485530fb909fc01fc88ba29ddab59945502a49bff6ee9f0822acfef'
        '3653c8007ae7295d2deaa064a74075a14c0bec9708c9ef9abf0938fe327ae033ba6a55636f0ec0762b1617a8a9478d2cb1867f6881a163903bce2c6961a96b54')

prepare() {
  cd "$pkgname"

  patch -p1 -i "$srcdir/remove-version-constraints.patch"
}

build() {
  cd "$pkgname"

  RAPIDFUZZ_BUILD_EXTENSION=1 \
    python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")

  # install to temporary directory
  python -m installer --destdir="$PWD/tmp_install" dist/*.whl

  PYTHONPATH="$PWD/tmp_install$site_packages" pytest -v

}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # documentation
  install -vDm644 -t "$pkgdir/usr/share/doc/$pkgname" README.md

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
