# Maintainer: Carl Smedstad <carsme@archlinux.org>
# Contributor: Evangelos Foutras <foutrelis@archlinux.org>
# Contributor: Diogo Ferreira <diogo@underdev.org>

pkgname=cloc
pkgver=2.12
pkgrel=1
pkgdesc="Count lines of code"
arch=('any')
url="https://github.com/AlDanial/cloc"
license=('GPL-2.0-or-later')
depends=(
  'perl'
  'perl-algorithm-diff'
  'perl-regexp-common'
  'perl-parallel-forkmanager'
)
makedepends=('git')
checkdepends=('cpio' 'dpkg' 'unzip' 'zip')
source=("git+$url.git#tag=v$pkgver")
b2sums=('e0edfa1fdd8869617f481524b8458a77a6112c5c36a2a512356f17e961485660fbff1d526fc2d3225bb4b23174a4f1cc4620cf423761102bb983b37683a4b392')

check() {
  cd $pkgname/Unix
  make test-perl test-pod
  ./t/00_C.t
  # ./t/02_git.t # Clones git repo / requires network access
  ./t/01_opts.t
  ./t/03_archive.t
}

package() {
  cd $pkgname/Unix
  make DESTDIR="$pkgdir" install
}
