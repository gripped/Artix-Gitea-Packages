# Maintainer: Peter Jung <ptr1337@archlinux.org>
# Maintainer: Robin Candau <antiz@archlinux.org>
# Contributor: Noctalia Team <team@noctalia.dev>

pkgname=noctalia
pkgver=5.8.0
pkgrel=1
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
source=("git+${url}.git#tag=v${pkgver}?signed")
sha256sums=('1ee85f4659b4088ac7dce5e273c07a9bc4e9041f6b846b2c26fcc0a9cae5bbf3')
validpgpkeys=(5ED4FA03AA76CA17D2D50CEC19AE90196D0BA986  # Ly-sec (gh) <itslysec@gmail.com>, retrieved from https://github.com/ly-sec.gpg
              4F5283A4B2B96ED8FE4E3E38C07C158BA51C22AA) # Lemmy <lemmy@noctalia.dev>, retrieved from https://github.com/ItsLemmy.gpg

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
