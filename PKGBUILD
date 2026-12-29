# Maintainer: Carl Smedstad <carsme@archlinux.org>
# Contributor: Johannes Löthberg <johannes@kyriasis.com>
# Contributor: Robin Candau <antiz@archlinux.org>
# Contributor: Sergej Pupykin <arch+pub@sergej.pp.ru>
# Contributor: Gilbert Kennen <gilbert firewatcher org>

pkgname=elixir
pkgver=1.20.5
pkgrel=1
pkgdesc="A dynamic, functional language for building scalable and maintainable applications"
url="https://elixir-lang.org"
license=('Apache-2.0')
arch=('any')
depends=('erlang-core')
makedepends=(
  'erlang-compiler'
  'erlang-crypto'
  'erlang-erts'
  'erlang-inets'
  'erlang-kernel'
  'erlang-parsetools'
  'erlang-public_key'
  'erlang-sasl'
  'erlang-stdlib'
  'erlang-tools'
  'erlang-xmerl'
  'git'
)
checkdepends=(
  'erlang-dialyzer'
  'erlang-eunit'
  'rebar3'
)
source=("git+https://github.com/elixir-lang/elixir.git#tag=v${pkgver}")
sha512sums=('2644de6b8aea6972b0c6d27db837af110842a3aa83883322f4ceb333c31ed0fea792a11c45c9434459b0cbe47389568aee2627de2ad0796524c975027ad5a207')

prepare() {
  cd ${pkgname}
  # The test suite runs the primary node as `primary@$(hostname)` and starts a
  # secondary node via :peer.start/1, which names it after the peer's own
  # `inet:gethostname()`. The build chroot's hostname doesn't resolve, so the
  # secondary can't dial back to the origin and its boot times out. Pin both
  # node names to localhost, which always resolves.
  sed -i 's/--sname primary/--sname primary@localhost/g' Makefile
  sed -i 's/:peer.start(%{name: :secondary})/:peer.start(%{name: :secondary, host: ~c"localhost"})/' lib/elixir/test/elixir/test_helper.exs
}

build() {
  cd ${pkgname}
  export REBAR3=/usr/bin/rebar3
  make
}

check() {
  cd ${pkgname}
  export REBAR3=/usr/bin/rebar3
  export ERL_EPMD_PORT=5369
  # The test suite creates git fixtures and needs to write global git config.
  # devtools sets GIT_CONFIG_GLOBAL=/dev/null to prevent this.
  unset GIT_CONFIG_GLOBAL GIT_CONFIG_SYSTEM
  make test
  # The elixir test suite starts up epmd and then doesn't kill it again
  # afterwards.
  epmd -port $ERL_EPMD_PORT -kill
}

package() {
  cd ${pkgname}
  make DESTDIR="${pkgdir}" PREFIX=/usr install
}
