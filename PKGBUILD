# Maintainer: George Rawlinson
# Contributor: Pekka Ristola <pekkarr [at] protonmail [dot] com>
# Contributor: Caltlgin Stsodaat <contact@fossdaily.xyz>

pkgname=python-rapidfuzz
pkgver=3.14.7.p1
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
  'github.com-taskflow-taskflow::git+https://github.com/taskflow/taskflow'
  remove-version-constraints.patch
)
sha512sums=('56918c9df15288eb90267ba948788c1c048d523cbdcfee1d97bd6afced33c7bdc7b49722e8eba7961251234d46a111380452bfa1875ddb35c01c0889ce46295d'
            'SKIP'
            '233f0a68c9ee74285dd6615f92a2ba1b16d49f1a75b8d1170693fa6acccc1070a3ea86bf3bb82f8e7a6736a4237f57150f4d6f0249770c79fcba7d3cc71b1a6b')
b2sums=('204ee91b20a2c15f1d546c35d73cffdb1a4ac9bfcafc77cf6341e8015603efdabf6443e5bb5ee35e1232dd22314313a49b86f90a05c76148dc35151399498d1b'
        'SKIP'
        'e3fd18970254c9545df086d91423c0de3bd19d7dcf1012cc6959ca7e6e350dbd288432eb10f9e2a1ec707d491f0f2f065898f231d806858d70b53a8ff222c94b')

prepare() {
  cd "$pkgname"

  # prepare git submodules
  git submodule init extern/taskflow
  git config submodule.extern/taskflow.url "$srcdir/github.com-taskflow-taskflow"
  git -c protocol.file.allow=always submodule update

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
