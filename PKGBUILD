# Maintainer: Leonidas Spyropoulos <artafinde@archlinux.org>

pkgname=memray
pkgver=1.21.0
pkgrel=2
pkgdesc="A memory profiler for Python"
arch=('x86_64')
url="https://github.com/bloomberg/memray"
license=('Apache-2.0')
depends=('python' 'libunwind' 'python-rich' 'python-jinja' 'lz4' 'ipython' 'python-textual' 'libelf')
makedepends=('git' 'cmake' 'ninja' 'python-scikit-build-core' 'python-build' 'python-installer' 'python-wheel' 'cython' 'npm' 'python-pkgconfig')
checkdepends=('npm' 'python-pytest' 'python-pytest-textual-snapshot')
source=("git+$url.git#tag=v${pkgver}?signed")
sha512sums=('8b0dd1b81c42e9c7f8f0ac581016c58d79abdce963bed76c84a07d0f39958a76b537cc2c842e9bb5aeb33e852595edc7b055c1ad0a7653e051e47220aadc677f')
validpgpkeys=('A035C8C19219BA821ECEA86B64E628F8D684696D'   # Pablo Galindo Salgado <pablogsal@gmail.com>
              'F8C887A85001AA63AAE944BC8AB9921EA97C9108')  # Matt Wozniski <godlygeek@gmail.com>

build() {
  cd "${pkgname}"

  export DIST_NAME='Arch Linux'
  export DIST_PACKAGE="$pkgver-$pkgrel"
  export CFLAGS+=" -ffat-lto-objects"
  export CXXFLAGS+=" -ffat-lto-objects"

  make build-js build-vendor
  python -m build --wheel --no-isolation -C build-dir="${srcdir}/build"
}

check() {
  cd ${pkgname}
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  # Deselect pytest-textual-snapshot SVG comparison tests which fail due to newer version
  test-env/bin/python -m pytest -vvv \
    --log-cli-level=info -s \
    -k "not TestTUILooks and not test_tui_basic and not test_tui_pause \
        and not test_tui_gradient and not test_merge_threads \
        and not test_unmerge_threads" \
    tests
}

package() {
  cd "${pkgname}"

  python -m installer --destdir="${pkgdir}" dist/*.whl

  install -Dm 644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

# vim: ts=2 sw=2 et:
