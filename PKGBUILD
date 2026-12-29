# Maintainer: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Maintainer: Carl Smedstad <carsme@archlinux.org>

pkgname=python-eventlet
pkgver=0.41.4
pkgrel=1
pkgdesc='Highly concurrent networking library'
url='https://eventlet.net'
arch=('any')
license=('MIT')
depends=(
  'python'
  'python-dnspython'
  'python-greenlet'
)
makedepends=(
  'python-build'
  'python-hatch-vcs'
  'python-hatchling'
  'python-installer'
  'python-sphinx'
  'python-sphinxcontrib-apidoc'
)
checkdepends=(
  'python-httplib2'
  'python-psycopg2'
  'python-pyopenssl'
  'python-pytest'
  'python-pyzmq'
)
optdepends=(
  'python-httplib2: non-blocking HTTP support'
  'python-psycopg2: non-blocking PostgreSQL support'
  'python-pyopenssl: non-blocking SSL support'
  'python-pyzmq: non-blocking ZeroMQ support'
)
source=("https://github.com/eventlet/eventlet/archive/$pkgver/${pkgname#python-}-$pkgver.tar.gz"
        "0001-greendns-hide-cryptography-dsa-deprecation-warning.patch")
sha512sums=('b688d42840ceb0195ca2f3d5e2db31e03e57b2155bec90b97a8288ea563912d6a0dbd4a2a1316d5efad9faf38969853a7661f1208d297b74ddf0507397595a0a'
            'a58df8c388b1c07dd865346e98f09a7be03b7be598c25fe9cf0c3db96fd169d1203ce617d27f1c1eade198a85801221789d229a6cdb23f66e0e4f6fe9706ab8a')
b2sums=('21850aef93183303fe6e4025ea203347b1f30d4f188bfc06fea1f81da621efd751f8f2d3f8e6ec8cd3a0f67f5192fedfcbcbb7bdaf0f9440bbcf3a5a06abdeec'
        'cc16c8cd9f53fdff23e7711fc1428fbaa4784509ed919a400a42da35ee0e921f3232191b1acd15ba8433d651753ee3b4a8ccff8176413a72911192b393514177')

prepare() {
  cd ${pkgname#python-}-$pkgver
  # Hide dnspython's DSA deprecation warning during import (upstream #1121)
  patch -Np1 -i ../0001-greendns-hide-cryptography-dsa-deprecation-warning.patch
}

build() {
  cd ${pkgname#python-}-$pkgver
  export SETUPTOOLS_SCM_PRETEND_VERSION=$pkgver
  python -m build --wheel --no-isolation

  python -m venv --system-site-packages doc-env
  doc-env/bin/python -m installer dist/*.whl
  local site_packages=$(doc-env/bin/python -c "import site; print(site.getsitepackages()[0])")
  PYTHONPATH="$site_packages" sphinx-build -d /tmp -b text doc/source doc/build/html
}

check() {
  cd ${pkgname#python-}-$pkgver
  # test_ssl_close already failed under Python3.12 "known regression"
  pytest tests --deselect=tests/ssl_test.py::SSLTest::test_ssl_close 
}

package() {
  cd ${pkgname#python-}-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE

  install -vdm 755 "$pkgdir/usr/share/doc/$pkgname"
  cp -vr doc/build/html "$pkgdir/usr/share/doc/$pkgname"
  cp -vr examples "$pkgdir/usr/share/doc/$pkgname"
}
