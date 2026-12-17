# Maintainer: Robin Candau <antiz@archlinux.org>
# Contributor: Mintsuki <mintsuki@protonmail.com>

pkgname=limine
_pkgname=Limine
pkgver=12.12.0
pkgrel=1
pkgdesc="Modern, secure, portable, multiprotocol bootloader and boot manager"
url="https://github.com/Limine-Bootloader/Limine"
arch=('x86_64')
license=('BSD-2-Clause')
depends=('glibc')
makedepends=('git' 'nasm' 'mtools' 'llvm' 'lld' 'clang')
# The edk2-ovmf-stable-bins release the test suite boots
_ovmfbins=20261124T171634Z
checkdepends=('python' 'qemu-system-x86' 'qemu-system-aarch64' 'qemu-system-riscv' 'qemu-system-loongarch64' 'swtpm' 'libisoburn' 'openssl')
install="${pkgname}.install"
source=("git+${url}.git#tag=v${pkgver}?signed"
        "edk2-ovmf-bins-${_ovmfbins}.tar.xz::https://github.com/osdev0/edk2-ovmf-stable-bins/releases/download/${_ovmfbins}/edk2-ovmf-bins.tar.xz")
sha256sums=('4c79410c874e79fe24de2c7702d05069d29204e2599edd6c1b38ae1cb0f58ec4'
            '1acdbb3cafd1519729b66d27a89e0d3a688ca592bbfd9d1fb94a92b8f5154bfe')
validpgpkeys=('05D29860D0A0668AAEFB9D691F3C021BECA23821'  # Mintsuki <mintsuki@protonmail.com>
              '6C222EA6B2BD216AA406516AC868F0B6DE38409D') # Kamila Szewczyk <k@iczelia.net>

prepare() {
	cd "${_pkgname}"
	./bootstrap
}

build() {
	cd "${_pkgname}"
	./configure --prefix=/usr --enable-all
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
