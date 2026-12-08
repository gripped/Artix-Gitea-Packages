# Maintainer: Peter Jung <ptr1337@archlinux.org>
# Maintainer: Robin Candau <antiz@archlinux.org>
# Contributor: Noctalia Team <team@noctalia.dev>

pkgname=noctalia
pkgver=5.6.0
pkgrel=2.1
pkgdesc='A sleek, customizable desktop shell crafted for Wayland'
arch=('x86_64')
url='https://github.com/noctalia-dev/noctalia'
license=('MIT')
depends=(
	'bash'
	'cairo'
	'curl'
	'fontconfig'
	'freetype2'
	'git'
	'glib2'
	'glibc'
	'harfbuzz'
	'hicolor-icon-theme'
	'jemalloc'
	'libgcc'
	'libglvnd'
	'libical'
	'libjxl'
	'libpipewire'
	'libqalculate'
	'librsvg'
	'libsecret'
	'libsndfile'
	'libsodium'
	'libstdc++'
	'libwebp'
	'libwireplumber'
	'libxkbcommon'
	'libxml2'
	'md4c'
	'pam'
	'polkit'
	'pango'
	'sdbus-cpp'
	'tomlplusplus'
	'wayland'
)
makedepends=(
	'meson'
	'nlohmann-json'
	'stb'
	'wayland-protocols'
)
checkdepends=(
	'pipewire'
	'ttf-dejavu'
)
optdepends=(
	"ddcutil: monitor brightness control"
	"power-profiles-daemon: power profile management"
	"upower: battery and power device integration"
)
source=("git+${url}.git#tag=v${pkgver}?signed"
	"fix_test_with_latest_toml++.patch::https://github.com/noctalia-dev/noctalia/commit/455d753c5f9bf4d067bd346ebf41e4d46738042d.patch?full_index=1")
sha256sums=('13d4dce1adecf523a4b4f40beaff02d6e4a95001bb9957c1a88aa44e5c51d63a'
            '44ffa85251e02c25c2f31eabab3bbece2b5fddedf3c1c3f20ee38ef4dd132bf0')
validpgpkeys=(5ED4FA03AA76CA17D2D50CEC19AE90196D0BA986  # Ly-sec (gh) <itslysec@gmail.com>, retrieved from https://github.com/ly-sec.gpg
              4F5283A4B2B96ED8FE4E3E38C07C158BA51C22AA) # Lemmy <lemmy@noctalia.dev>, retrieved from https://github.com/ItsLemmy.gpg

prepare() {
	cd "${pkgname}"
	# Fix tests with latest toml++
	# https://github.com/noctalia-dev/noctalia/commit/455d753c5f9bf4d067bd346ebf41e4d46738042d
	patch -Np1 -i "${srcdir}/fix_test_with_latest_toml++.patch"
}

build() {
	artix-meson "${pkgname}" build
	meson compile -C build

	for shell in bash fish zsh; do
		"./build/${pkgname}" completions "${shell}" > "${shell}-completion"
	done
}

check() {
	export NOCTALIA_APP_ASSETS_DIR="${srcdir}/${pkgname}/assets"
	export NOCTALIA_LIBRARY_ASSETS_DIR="${srcdir}/${pkgname}/lib/assets"
	meson test -C build --print-errorlogs
}

package() {
	meson install -C build --destdir "${pkgdir}"

	install -Dm 644 bash-completion "${pkgdir}/usr/share/bash-completion/completions/${pkgname}"
	install -Dm 644 fish-completion "${pkgdir}/usr/share/fish/vendor_completions.d/${pkgname}.fish"
	install -Dm 644 zsh-completion "${pkgdir}/usr/share/zsh/site-functions/_${pkgname}"

	install -Dm 644 "${pkgname}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
	install -Dm 644 "${pkgname}/README.md" "${pkgdir}/usr/share/doc/${pkgname}/README.md"
}
