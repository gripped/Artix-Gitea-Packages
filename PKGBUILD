# Maintainer: Morten Linderud <foxboron@archlinux.org>
# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Maikel Wever <maikelwever@gmail.com>
# Contributor: Asterios Dimitriou <asterios@pci.gr>
# Contributor: Benjamin Asbach <archlinux-aur.lxd@impl.it>
# Contributer: nightuser <nightuser.android at gmail.com>

pkgname=lxd
pkgver=6.10.2
pkgrel=1
pkgdesc="Daemon based on liblxc offering a REST API to manage containers"
arch=('x86_64')
url="https://ubuntu.com/lxd"
license=('AGPL-3.0-only')
depends=(
  glibc
  libgcc
  lxc
  lxcfs
  squashfs-tools
  dnsmasq
  dqlite
  libuv
  ebtables
  sqlite
  libcap
  acl
  qemu-base
  qemu-chardev-spice
  qemu-hw-usb-redirect
  qemu-hw-display-virtio-vga
  qemu-hw-display-virtio-gpu
)
makedepends=(
  go
  git
  tcl
  apparmor
  libseccomp
  udev
)
optdepends=(
    'lvm2: lvm2 support'
    'thin-provisioning-tools: thin provisioning support'
    'btrfs-progs: btrfs storage driver support'
    'minio: storage buckets support'
    'cdrtools: VM support'
    'libudev: unix device hotplug support'
    'apparmor: apparmor support'
)
# options=(!debug)
source=(
  "$pkgname::git+https://github.com/canonical/lxd#tag=lxd-${pkgver}"
        "lxd.sysusers")
sha512sums=('94e2780dc0d25c876c93d30f40e626d0bb8a4f2f69d9d24f7204254757224b307dab25902d5dd7da14f80111fc6911ff6ca6a47e53fa1bb7af3c7d2aa7aba6c3'
            '0ebdb84d23fc590a612fed99ceaade6cdc2fc53f28a5d704f7d0956ce6540d2abbab4d6eb8096013f5a924c44f308b326e57f0b1b179af10304a2329ae40c9d7')
b2sums=('6e9fcccfa8512858068b91000ef882402447605e5a7c728331a385517cbecb40a12d4bd668018b48dc8cca0c5e7b76ca08a883e89fee4bf2520a7ea69a7b83fc'
        '561662b62dce645be024eed8d260653ad8dc7506e3e98fe11ad33ad090f6aa857fdb1a8d6f90e263ac32cecd1508ecdc52e34dd412a0218cbe8ef80456f8b9e8')

prepare() {
  cd "$pkgname"

  # create directory for build output
  mkdir bin

  # verify dependencies
  export GOPATH="${srcdir}"
  go mod verify
}

build() {
  cd "$pkgname"

  export GOFLAGS="-buildmode=pie -trimpath"
  export CGO_LDFLAGS_ALLOW="-Wl,-z,now"

  CGO_LDFLAGS="-static" go build -v -tags "agent" -o bin/ ./lxd-agent/...

  go build -v -tags "netgo" -o bin/ ./lxd-convert/...
  for tool in fuidshift lxc lxd lxd-benchmark lxd-user; do
    go build -v -tags "libsqlite3" -o bin/ ./$tool/...
  done
}

package() {
  cd "$pkgname"

  for tool in fuidshift lxc lxd lxd-agent lxd-benchmark lxd-convert lxd-user; do
    install -v -p -Dm755 "bin/$tool" "${pkgdir}/usr/bin/$tool"
  done

  # Package license
  install -v -Dm644 "COPYING"  "${pkgdir}/usr/share/licenses/${pkgname}/LICENCE"

  # udev files
  install -v -Dm644 "${srcdir}/$pkgname.sysusers" "${pkgdir}/usr/lib/sysusers.d/$pkgname.conf"

  # logs
  install -v -dm700 "${pkgdir}/var/log/lxd"

  # documentation
  install -d "${pkgdir}/usr/share/doc/lxd/"
  rm -rf doc/html
  cp -vr doc/* "${pkgdir}/usr/share/doc/lxd/"

	./bin/lxc completion bash | install -Dm644 /dev/stdin "$pkgdir/usr/share/bash-completion/completions/lxc"
	./bin/lxc completion zsh | install -Dm644 /dev/stdin "$pkgdir/usr/share/zsh/site-functions/_lxc"
	./bin/lxc completion fish | install -Dm644 /dev/stdin "$pkgdir/usr/share/fish/vendor_completions.d/lxc.fish"
}

# vim:set ts=2 sw=2 et:
