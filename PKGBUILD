# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Maintainer: Filipe Laíns (FFY00) <lains@archlinux.org>
# Contributor: Simon 'ALSimon' Gilliot <simon@gilliot.fr>
# Contributor: Olivier Biesmans <olivier at biesmans dot fr>
# Contributor: Dobroslaw Kijowski

pkgname=mitmproxy
pkgver=12.3.1
pkgrel=3
pkgdesc='SSL-capable man-in-the-middle HTTP proxy'
arch=(any)
url='https://mitmproxy.org'
license=(MIT)
depends=(
  python
  python-aioquic
  python-argon2-cffi
  python-asgiref
  python-brotli
  python-certifi
  python-cryptography
  python-flask
  python-h11
  python-h2
  python-hyperframe
  python-kaitaistruct
  python-ldap3
  python-mitmproxy-rs
  python-msgpack
  python-publicsuffix2
  python-pyopenssl
  python-pyparsing
  python-pyperclip
  python-requests
  python-ruamel-yaml
  python-sortedcontainers
  python-tornado
  python-typing_extensions
  python-urwid
  python-wsproto
  python-zstandard
  python-bcrypt
)
makedepends=(
  git
  python-build
  python-installer
  python-setuptools
  python-wheel
)
checkdepends=(
  python-hypothesis
  python-parver
  python-pytest-asyncio
  python-pytest-timeout
  python-pytest-xdist
)
provides=(pathod)
conflicts=(pathod)
replaces=(pathod)
source=(
  "$pkgname::git+https://github.com/mitmproxy/mitmproxy#tag=v$pkgver"
  fix-pytest-opts.patch
)
sha512sums=('b3943837e3766413de4caf66de5aebc3f639992720f9fcc2c1bbe7a785ef799b235013f93b70a13d1398a805ba2fcdaa83d97895436a1bc26057c80bf72dcc89'
            'ededd8c815f2d69089111c86436f2b2a3607feb2aa82694b2a772fb952ddd77d52a6cb37af914ac38d628ff4dda5e2c50b9672edb2b52560ff5446fde348d842')
b2sums=('17f9292c370161b011bf06786c3fb326ed264fb55f9444f12f8d795697ad1cc6cbd847cc6adcd618286ce959486100c6293af8d5b0487adad7e76048590db259'
        'b225be51896f8b42ce88ee19e09bbe8cd56bd6455c1ecbb6c914f35ed8c47e5242bfe6af665e3ca783e5a6362be3610929a2baff7e6f0c0a3cf804adf0e50660')

prepare() {
  cd "$pkgname"

  # Allow asgiref 3.13.0 in the Python package metadata.
  # https://github.com/mitmproxy/mitmproxy/pull/8554
  git cherry-pick -n 2f682f3acf22f35907a7f8956adcda22aa8e8fb4

  # Use the upstream TLS fixture with an isolated verification context.
  # https://github.com/mitmproxy/mitmproxy/pull/8568
  git cherry-pick -n 992052ee92d7ff4d240eafbe1afdf87c94b3f080

  # Adapt QUIC and HTTP/3 to the aioquic 1.8 API.
  # https://github.com/mitmproxy/mitmproxy/pull/8593
  git diff 18fdbb1288e854d90bab4efc3fa7757fe3903aa9^ 18fdbb1288e854d90bab4efc3fa7757fe3903aa9 \
    -- mitmproxy test | git apply

  # Backport the QPACK error handling that the aioquic 1.9 update builds on.
  # https://github.com/mitmproxy/mitmproxy/pull/8596
  git diff d05d6645e42fcc7688f174c8e64687f8a8cce72c^ d05d6645e42fcc7688f174c8e64687f8a8cce72c \
    -- mitmproxy test | git apply

  # Adapt HTTP/3 to the aioquic 1.9 API.
  # https://github.com/mitmproxy/mitmproxy/pull/8642
  git diff 046618526875cad96d23043bef78b3ffd422b033^ 046618526875cad96d23043bef78b3ffd422b033 \
    -- mitmproxy test | git apply
  # Allow Arch's aioquic 1.9.2 in the Python package metadata.
  sed -i 's/aioquic>=1\.2\.0,<=1\.2\.0/aioquic>=1.9.0,<=1.9.2/' pyproject.toml

  # ERROR: pyproject.toml: Cannot use both [tool.pytest] (native TOML types)
  # and [tool.pytest.ini_options] (string-based INI format) simultaneously.
  patch -p1 -i "$srcdir/fix-pytest-opts.patch"

  # Allow Tornado 6.6.0 in the Python package metadata.
  sed -i 's/tornado>=6\.5\.0,<=6\.5\.10/tornado>=6.5.0,<=6.6.0/' pyproject.toml

  # Allow Arch's cryptography 51.0.0 in the Python package metadata.
  sed -i 's/cryptography>=42\.0,<=50\.0\.2/cryptography>=42.0,<=51.0.1/' pyproject.toml
}

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  # temporarily install wheel
  python -m installer --destdir=test_dir dist/*.whl
  local _site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  export PATH="test_dir/usr/bin:$PATH"
  export PYTHONPATH="test_dir/$_site_packages:$PYTHONPATH"

  local pytest_opts=(
      --iverride-ini="addopts="
      --deselect test/mitmproxy/addons/test_dns_resolver.py
  )
  
  pytest -vv "${pyetst_opts[@]}"
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}

# vim:set ts=2 sw=2 et:
