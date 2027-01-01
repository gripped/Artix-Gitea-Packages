# Maintainer: Robin Candau <antiz@archlinux.org>
# Contributor: Mintsuki <mintsuki@protonmail.com>

pkgname=limine
_pkgname=Limine
pkgver=12.13.0
pkgrel=1
pkgdesc="Modern, secure, portable, multiprotocol bootloader and boot manager"
url="https://github.com/Limine-Bootloader/Limine"
arch=('x86_64')
license=('BSD-2-Clause')
depends=('glibc')
makedepends=('git' 'nasm' 'mtools' 'llvm' 'lld' 'clang')
# The edk2-ovmf-stable-bins release the test suite boots
_ovmfbins=20261229T233443Z
checkdepends=('python' 'qemu-system-x86' 'qemu-system-aarch64' 'qemu-system-riscv' 'qemu-system-loongarch64' 'swtpm' 'libisoburn' 'openssl')
install="${pkgname}.install"
source=("git+${url}.git#tag=v${pkgver}?signed"
        "edk2-ovmf-bins-${_ovmfbins}.tar.xz::https://github.com/osdev0/edk2-ovmf-stable-bins/releases/download/${_ovmfbins}/edk2-ovmf-bins.tar.xz")
sha256sums=('0fa37284e2845d0510d2d67b46761934745c071c4272ea1941988b4e9fe194dc'
            'da824d15ba111554b438cfb0104c204c2e4670d09e47b7a081b1d5cf1609b0b6')
validpgpkeys=('05D29860D0A0668AAEFB9D691F3C021BECA23821'  # Mintsuki <mintsuki@protonmail.com>
              '1F16A33154D764EE578B0D11D9C7A54651D945E6') # Filip Papaj <32012110+hotline1337@users.noreply.github.com> / <denuvo@tuta.io>

prepare() {
	cd "${_pkgname}"
	./bootstrap
}

build() {
	cd "${_pkgname}"
	./configure --prefix=/usr --enable-all --enable-tests
	make
}

check() {
	cd "${_pkgname}"
	# Boot the pinned firmware rather than have make check CHECKFLAGS="-p uefi-x86-64" download the latest
	ln -sfn "${srcdir}/edk2-ovmf-bins" edk2-ovmf-bins
	make check CHECKFLAGS="-p uefi-x86-64"
}

package() {
	cd "${_pkgname}"
  	make DESTDIR="${pkgdir}" install
	install -Dm 644 COPYING "${pkgdir}/usr/share/licenses/${pkgname}/COPYING"
}
