# Maintainer: Carl Smedstad <carsme@archlinux.org>

pkgbase=python-httpx2
pkgname=(
  python-httpx2
  python-httpcore2
)
pkgver=2.15.0
pkgrel=1
pkgdesc="A next generation HTTP client for Python"
arch=(any)
url="https://github.com/pydantic/httpx2"
license=(BSD-3-Clause)
makedepends=(
  git
  python-build
  python-hatch-fancy-pypi-readme
  python-hatchling
  python-installer
  python-uv-dynamic-versioning
)
checkdepends=(
  python-anyio
  python-brotli
  python-brotlicffi
  python-chardet
  python-click
  python-cryptography
  python-h11
  python-h2
  python-idna
  python-pygments
  python-pytest
  python-pytest-httpbin
  python-pytest-trio
  python-rich
  python-socksio
  python-starlette
  python-trio
  python-trustme
  python-truststore
  python-websockets
  python-werkzeug
  python-wsproto
  uvicorn
)
source=("$pkgbase::git+$url#tag=v$pkgver")
sha512sums=('5eb4daa07bbd4b2948ac4f9cd1fc028c7e4b64d3d55f29d41e263d579724e5a3100c766ce81ac325de7a0304849b57c376ebc93ee7defa44dd99d16d219a63b6')
b2sums=('b684b09545b959ea4e746744b1d4a5b1aa2719d143519223fa353f961acc7b336b5e91e5eefd332ee90542d01a8ffac5788868a4ffd51f08c07dfae04c431a06')

prepare() {
  cd $pkgbase
  # Accept ReadError from a read pending during ASGI WebSocket close on AnyIO 4.16+ (upstream #1354)
  git cherry-pick -n cabbaca8888c32f33371fc85fb86c46cfb571559
}

build() {
  cd $pkgbase
  python -m build --wheel --no-isolation --outdir dist src/httpcore2
  python -m build --wheel --no-isolation --outdir dist src/httpx2
}

check() {
  local pytest_args=(
    -m "not network and not benchmark"
    # These autodetect/charset tests assert the exact result returned by
    # chardet's heuristics, which varies between chardet releases.
    --deselect tests/httpx2/client/test_client.py::test_client_decode_text_using_autodetect
    --deselect tests/httpx2/client/test_client.py::test_client_decode_text_using_explicit_encoding
    --deselect tests/httpx2/models/test_responses.py::test_response_decode_text_using_autodetect
    --deselect tests/httpx2/models/test_responses.py::test_response_no_charset_with_cp_1252_content
    --deselect tests/httpx2/test_decoders.py::test_text_decoder_with_autodetect
    # DeprecationWarning: 'isolated_filesystem' is deprecated and will be removed in Click 9.0. 
    -W ignore::DeprecationWarning
  )

  cd $pkgbase
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest "${pytest_args[@]}"
}

package_python-httpx2() {
  depends=(
    python
    python-anyio
    python-httpcore2
    python-idna
    python-truststore
  )
  optdepends=(
    'python-brotli: for brotli response decompression'
    'python-brotlicffi: for brotli response decompression'
    'python-click: command line client support'
    'python-h2: HTTP/2 support'
    'python-pygments: command line client support'
    'python-rich: command line client support'
    'python-socksio: SOCKS proxy support'
    'python-trio: alternative async library'
    'python-wsproto: WebSocket support'
  )

  cd $pkgbase
  python -m installer --destdir="$pkgdir" dist/httpx2-*.whl
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE.md
}

package_python-httpcore2() {
  pkgdesc="A minimal low-level HTTP client for Python"
  depends=(
    python
    python-h11
    python-truststore
  )
  optdepends=(
    'python-anyio: asyncio support'
    'python-h2: HTTP/2 support'
    'python-socksio: SOCKS proxy support'
    'python-trio: trio async support'
  )

  cd $pkgbase
  python -m installer --destdir="$pkgdir" dist/httpcore2-*.whl
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE.md
}
