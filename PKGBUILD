# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Carl Smedstad <carsme@archlinux.org>
# Contributor: Jason Stryker <public at jasonstryker dot com>
# Contributor: Konstantin Liberty <jon9097 at gmail dot com>

pkgname=protontricks
pkgver=1.15.2
pkgrel=1
pkgdesc="Run Winetricks commands for Steam Play/Proton games among other common Wine features"
arch=('any')
url="https://github.com/Matoking/protontricks"
license=('GPL-3.0-only')
depends=(
  'python'
  'python-pillow'
  'python-vdf'
  'winetricks'
)
makedepends=(
  'git'
  'python-build'
  'python-installer'
  'python-setuptools'
  'python-setuptools-scm'
  'python-wheel'
)
checkdepends=('python-pytest')
optdepends=(
  'yad: GUI for game selection'
  'zenity: GUI for winetricks'
)
source=("git+$url.git#tag=$pkgver")
b2sums=('4a8bdb65fc6fd11ebd023b9237fc2ba4063ad100d1fd9a67b43c10f40c989fc9bae654fea0de548fa8c648945fe2023d86693bfb5905e8ec74e976668ead6f05')

build() {
  cd $pkgname
  python -m build --wheel --no-isolation
}

check() {
  cd $pkgname
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest
}

package() {
  cd $pkgname
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm644 -t "$pkgdir/usr/share/doc/$pkgname" ./*.md

  # We already install the desktop entries, not needed
  rm -v "$pkgdir/usr/bin/protontricks-desktop-install"
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  rm -vr "$pkgdir/$site_packages/protontricks/data/share"
}
