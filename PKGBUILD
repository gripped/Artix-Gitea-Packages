# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: onny <onny@project-insanity.org>

pkgname=python-passlib
pkgver=1.9.6
pkgrel=1
pkgdesc="A password hashing library for Python"
arch=('any')
url="https://github.com/notypecheck/passlib"
license=(BSD-3-Clause)
depends=("python")
optdepends=("python-argon2-cffi: support Argon2 hashes"
            "python-bcrypt: accelerate Bcrypt hashes"
            "python-cryptography: support AES-encrypted TOTP wallet keys"
            "python-scrypt: accelerate SCrypt hashes")
makedepends=('git' 'python-build' 'python-hatchling' 'python-installer')
checkdepends=('python-pytest' 'python-argon2-cffi' 'python-bcrypt' 'python-cryptography'
              'python-django' 'python-scrypt')
source=("git+https://github.com/notypecheck/passlib.git#tag=$pkgver")
sha512sums=('773d74d334deb0b1ac8e9cc5018f6979c88b59b3e264ae2e0e54e4d415a8c5b7895a78b868b644f41572bffadc5d1e4d33900c2a8f0e3091559960e301237db5')

build() {
  cd "$srcdir"/passlib
  python -m build --wheel --no-isolation
}


check() {
  export PASSLIB_TEST_MODE=full

  cd "$srcdir"/passlib
  # Upstream test assumes python-scrypt is absent: https://github.com/notypecheck/passlib/issues/26
  # TOTP cost timing is flaky; functional wallet encryption tests still run.
  pytest \
    --deselect=tests/test_crypto_scrypt.py::BuiltinScryptTest::test_missing_backend \
    --deselect=tests/test_totp.py::AppWalletTest::test_encrypt_cost_timing
}

package() {
  cd passlib
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE "$pkgdir"/usr/share/licenses/$pkgname/LICENSE
}

# vim:set ts=2 sw=2 et:
