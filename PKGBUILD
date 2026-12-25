# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Maintainer: Filipe Laíns (FFY00) <lains@archlinux.org>
# Contributor: Simon 'ALSimon' Gilliot <simon@gilliot.fr>
# Contributor: Olivier Biesmans <olivier at biesmans dot fr>
# Contributor: Dobroslaw Kijowski

pkgname=mitmproxy
pkgver=12.3.2
pkgrel=2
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
  fix-hyperframe-settings-fuzz.patch
)
sha512sums=('530213c44dd41cf41734b1c2b1e0ab507da6b7380656c795d68457554030ed20951044578a253b8dd3b73f9c113a24b1cf3c883a5fe9053e3e605a9e4c498a4a'
            'ededd8c815f2d69089111c86436f2b2a3607feb2aa82694b2a772fb952ddd77d52a6cb37af914ac38d628ff4dda5e2c50b9672edb2b52560ff5446fde348d842'
            '83faa96addb98d97e6f6bfabf582549c8bc3accc3f6d15195b0f0ad497a2405bc7f3137d3ff0934e4413588f10c5d846f80163fe2ed364f2b74e11db0a6ea111')
b2sums=('d4899055265079b5250ddf387ee218a3635a4d28c695751cd481af7b1965e6da14199c8217bc3de3881177229137233d99a219182f53c27dd4659cd7be954602'
        'b225be51896f8b42ce88ee19e09bbe8cd56bd6455c1ecbb6c914f35ed8c47e5242bfe6af665e3ca783e5a6362be3610929a2baff7e6f0c0a3cf804adf0e50660'
        '649922e79db71eec4220f619de872362d6eb1974622778dab398df57171707238f17387272d403f969b5bc8e4a3a5823023533cc3715914fe243eca0b12ebd7b')

prepare() {
  cd "$pkgname"

  # ERROR: pyproject.toml: Cannot use both [tool.pytest] (native TOML types)
  # and [tool.pytest.ini_options] (string-based INI format) simultaneously.
  patch -p1 -i "$srcdir/fix-pytest-opts.patch"

  # Hyperframe 6.2 validates SETTINGS values, which breaks invalid fuzz inputs.
  # https://github.com/python-hyper/hyperframe/pull/182
  patch -p1 -i "$srcdir/fix-hyperframe-settings-fuzz.patch"

  # Allow Arch's dependency versions in the Python package metadata.
  sed -i \
    -e 's/aioquic>=1\.9\.3/aioquic>=1.9.2/' \
    -e 's/bcrypt>=5\.0\.0,<=5\.0\.0/bcrypt>=5.0.0,<=5.1.0/' \
    -e 's/cryptography>=43\.0,<=50\.0\.2/cryptography>=43.0,<=51.0.1/' \
    -e 's/hyperframe>=6\.0,<=6\.1\.0/hyperframe>=6.0,<=6.2.0/' \
    -e 's/tornado>=6\.5\.0,<=6\.6\.1/tornado>=6.5.0,<=6.6.2/' \
    pyproject.toml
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
       --override-ini="addopts="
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
