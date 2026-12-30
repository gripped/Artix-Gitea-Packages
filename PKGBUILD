# Maintainer: David Runge <dvzrv@archlinux.org>
# Maintainer: Caleb Maclennan <caleb@alerque.com>
# Maintainer: Robin Candau <antiz@archlinux.org>

pkgname=niri
pkgver=26.12
pkgrel=1
pkgdesc="A scrollable-tiling Wayland compositor"
url="https://github.com/niri-wm/niri"
arch=('x86_64')
license=('GPL-3.0-or-later')
depends=(
	cairo
	glib2
	glibc
	hicolor-icon-theme
	libdisplay-info
	libgcc
	libinput
	libpipewire
	libxkbcommon
	mesa
	pango
	pixman
	seatd
	xdg-desktop-portal-impl
)
makedepends=(
	clang
	git
	rust
)
optdepends=(
	"alacritty: a suggested GPU-accelerated terminal emulator"
	"bash: for niri-session script"
	"fuzzel: a suggested Wayland application launcher"
	"mako: a suggested Wayland notification daemon"
	"org.freedesktop.secrets: for apps to rely on secrets portal"
	"swaybg: a suggested Wayland wallpaper tool"
	"swaylock: a suggested Wayland screen locker"
	"gnome-control-center:  for the global shortcuts portal"
	"waybar: a suggested Wayland customizable desktop bar"
	"xwayland-satellite: for running X11 apps in XWayland"
	"xdg-desktop-portal-gtk: a suggested XDG desktop portal"
	"xdg-desktop-portal-gnome: a XDG desktop portal required for screencasting"
)
provides=('wayland-compositor')
source=("git+${url}.git#tag=v${pkgver}")
sha512sums=('77cee635c0559100b16835862f3a65e42f3de6bf37450c2357638bd5fbd57226f76f2de3c1e521950bf6f7890f733a9aa50254413b739e87ef84ba9e02f4c9a5')
b2sums=('ea2bc1788a5cffd496e19beeb06a163fc5c619a1da01f59406bba4c46b569afeb7a41d170dee23952c05e5caf4b3f7a453b70a37310509884d37711757ab95dc')

prepare() {
	cd "${pkgname}"

	cargo fetch --locked --target "$(rustc --print host-tuple)"
}

build() {
  sed -i "s/niri-session/dbus-launch --exit-with-session niri --session/" resources/$pkgname.desktop
	cd "${pkgname}"

	CFLAGS+=(' -ffat-lto-objects')
	cargo build --frozen --release --no-default-features --features "dbus xdp-gnome-screencast"

	# Generate shell completions
	for shell in bash fish zsh; do
		cargo run --frozen --release --bin niri -- \
			completions "${shell}" > "${shell}-completions"
	done
}

check() {
	cd "${pkgname}"

	export XDG_RUNTIME_DIR="$(mktemp -d)"
	export RAYON_NUM_THREADS=1 # required so we can build in environments with _many_ threads
	cargo test --all --exclude niri-visual-tests --frozen
}

package() {
	cd "${pkgname}"

	install -Dm 755 "target/release/${pkgname}" "${pkgdir}/usr/bin/${pkgname}"
	install -Dm 755 "resources/${pkgname}-session" "${pkgdir}/usr/bin/${pkgname}-session"


	install -Dm 644 "resources/${pkgname}.desktop" "${pkgdir}/usr/share/wayland-sessions/${pkgname}.desktop"
	install -Dm 644 "resources/${pkgname}-portals.conf" "${pkgdir}/usr/share/xdg-desktop-portal/${pkgname}-portals.conf"
	install -Dm 644 "resources/${pkgname}.png" "${pkgdir}/usr/share/icons/hicolor/256x256/apps/${pkgname}.png"
	install -Dm 644 "resources/${pkgname}.svg" "${pkgdir}/usr/share/icons/hicolor/scalable/apps/${pkgname}.svg"
	install -Dm 644 resources/rs.bxt.niri.desktop "${pkgdir}/usr/share/applications/rs.bxt.niri.desktop"
	install -Dm 644 resources/default-config.kdl "${pkgdir}/usr/share/doc/${pkgname}/default-config.kdl"
	install -Dm 644 README.md "${pkgdir}/usr/share/doc/${pkgname}/README.md"

	install -Dm 644 bash-completions "${pkgdir}/usr/share/bash-completion/completions/niri"
	install -Dm 644 fish-completions "${pkgdir}/usr/share/fish/vendor_completions.d/niri.fish"
	install -Dm 644 zsh-completions "${pkgdir}/usr/share/zsh/site-functions/_niri"
}
