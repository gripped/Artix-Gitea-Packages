# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-curl_cffi
pkgver=0.17.0
_curl_version=curl-8_23_0
_curl_impersonate_version=2.3.3
pkgrel=1
pkgdesc='Python FFI binding for curl-impersonate'
arch=(x86_64)
url='https://github.com/lexiforest/curl_cffi'
license=(MIT)
depends=(
  glibc
	"curl-impersonate=${_curl_impersonate_version}"
	python
	python-certifi
	python-cffi
	python-eventlet
	python-gevent
	python-typing_extensions
  python-rich
)
makedepends=(
  git
	python-build
	python-installer
	python-setuptools
	python-wheel
	python-python-multipart
	unzip
)
optdepends=(
  'python-orjson: speed and memory optimized JSON parsing'
  'python-markdownify'
  'python-lxml-html-clean'
  'python-readability-lxml'
)
source=(
	"$pkgname::git+$url#tag=v$pkgver"
  "${_curl_version}.tar.gz::https://github.com/curl/curl/archive/${_curl_version}.tar.gz"
  "curl-impersonate::git+https://github.com/lexiforest/curl-impersonate#tag=v${_curl_impersonate_version}"
	use-system-curl-impersonate.patch
  no-download.patch
)
sha512sums=('8fc30d2cb53e9efcd022db5964fa0ccada08539e624682bdeab17a1f4950dd71cba909a17696ee57f8885d11c22e06db70db0fbfd13a486d1aabd6f2e1dba226'
            'e1003f374675a6ae50463995a6c705208c4247120093f1fcccf030847161235b3dfc0e40927114ccbc5b4530893990ccb96ec15400ffe4bcb275d26a0499f10e'
            '0a9d9bf5e37c9764c331616ea402e51292cc4f8aedae81575059ade865bd898a409f73d87f3093fb78b766945addac34ddf374cefaa84459a477f0931e1066a8'
            'df42149e099b777475e77620271cfaa1244638aaece17d79247b2591dacd0c6a3ddfb4920cdd1c7b095c2ccd468289a3b05b5d31858a065168744b6fb7065940'
            '7f2892c4e5f58c94ae650491372aff478a019d196582c135d4842daca3a10d8d7363ed16531e0e4d75f3caf3ca6dbb2c932c286844a9a0b39e1c1f747b1c144c')
b2sums=('5d484e5396d68086bbcf30c1c726c084a2294615ea6fea0235bf2c2c50d41215517aa611e758f64e93ffb32f2f0cc65400c9d538173de92e3a839975d333644b'
        '1093af533a85ee0f5d63f3b60840ccb18e88db6bf0c5eddf313e126109ad7d9e1afbd9f0e25a60f327f94bf4600c387d5420cabc857609af69cea2da3f113d3e'
        'e31ab4c066a9177c6c7bbef28fc2ac081505a145397855c4686654f239b6f8856c10a141e18bcd57c954075b259b05040d8efdacb79ef40cad2559b8ad76e8fe'
        'c76ea2720adc2aa8c9a4a39a3a64df692802d8222dec679e406c5820694559b178f68e3ccd9cb609125c1c37bfe12fe056adf4e547c316db5f8b700f21e390d0'
        '39e18f44147a9affc1a1374d1cc28158f3362403763509d74192da8997cda477c1b52ba19b02fbf8145c34e1a2d7e26a3e40dd4c85523d1be05a17a0d3cc9c3b')

prepare() {
  cd "$pkgname"

  # use system curl-impersonate
  patch -p1 -i "$srcdir/use-system-curl-impersonate.patch"

  # shuffle around dependencies to match folder structure expected in Makefile
  mv "$srcdir/curl-${_curl_version}" "${_curl_version}"
  mv "$srcdir/curl-impersonate" "curl-impersonate-${_curl_impersonate_version}"

  # patch Makefile for file verification
  patch -p1 -i "$srcdir/no-download.patch"
  sed \
    -e "s/@CURL_IMPERSONATE_VERSION@/${_curl_impersonate_version}/" \
    -e "s/@CURL_VERSION@/${_curl_version}/" \
    -i Makefile \
    -i scripts/build.py

  make preprocess
}

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
