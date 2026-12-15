# Maintainer: Johannes Löthberg <johannes@kyriasis.com>
# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Contributor: Alexander F Rødseth <xyproto@archlinux.org>
# Contributor: Daniel Micay <danielmicay@gmail.com>
# Contributor: userwithuid <userwithuid@gmail.com>

pkgname=rust-pgo-data
pkgver=1.100.1
pkgrel=2
epoch=1
pkgdesc="PGO profile used to build Rust"
url=https://www.rust-lang.org/
arch=(
  aarch64
  x86_64
)
license=("Apache-2.0 OR MIT")
_llvmver=23.1.7
makedepends=(
  "clang=$_llvmver"
  "llvm=$_llvmver"
  cmake
  compiler-rt
  curl
  libffi
  libgit2
  libssh2
  lld
  musl
  ninja
  openssl
  perl
  python
  rust
  sqlite
  wasi-libc
  wasm-component-ld
  zlib
)
makedepends_x86_64=(
  aarch64-linux-gnu-gcc
  aarch64-linux-gnu-glibc
  lib32-gcc-libs
  lib32-glibc
  musl-aarch64
)
options=(
  !lto
)
source=(
  "https://static.rust-lang.org/dist/rustc-$pkgver-src.tar.xz"{,.asc}
  "https://github.com/llvm/llvm-project/releases/download/llvmorg-$_llvmver/llvm-project-$_llvmver.src.tar.xz"

  # Patch bootstrap so that rust-analyzer-proc-macro-srv
  # is in /usr/lib instead of /usr/libexec
  0001-bootstrap-Change-libexec-dir.patch

  # Put bash completions where they belong
  0002-bootstrap-Change-bash-completion-dir.patch

  # Fix build with system rustc
  # https://github.com/rust-lang/rust/issues/143735
  0003-bootstrap-Workaround-for-system-stage0.patch

  # Use our *-pc-linux-gnu targets, making LTO with clang simpler
  0004-compiler-Change-LLVM-targets.patch

  # Use our ld.lld
  0005-compiler-Use-ld.lld-by-default.patch

  # Use our target-specific GCCs, like aarch64-linux-gnu-gcc
  0006-compiler-Use-target-specific-GCC-linkers.patch

  # Make the riscv64 musl target behave like the x86_64 musl target
  0007-compiler-Link-riscv64-musl-statically.patch

  # Prefer "lib" over "lib64"
  0008-compiler-Swap-primary-and-secondary-lib-dirs.patch
)
source_aarch64=(bootstrap.aarch64.toml)
source_x86_64=(bootstrap.x86_64.toml)
b2sums=('3e0e6e84d1f7b0ff36b505811c598e34c42d25029ed6b488a41060cb4eea0cceb29271cf1146753270d13e7f27fcff0bc66ffd9083cc9fb68df3e1541be21876'
        'SKIP'
        'ff329786781e35a1aec4ecb25ad2a9b755280c39aa9677ece17bc85a36d25a8482a2e4e58597528b87eb0b50ce35792c4dbdad4a12c04e083879d636e9daf513'
        'f4fe82dd8cf52896b3a9c594c14286d23cb5a86c2a41196549671933ed54822ff4edcecf9937227d6856e4fa5d19986fbb9cf459632e7d5982c2ed9a12cb7789'
        'a5683252408e6063dee096af076aecd74d926245311bb0b5396631184c3dd8895d3ef4b1c2f06eaf0db3b40fcb18fa2fa1b4f0fbf35388abb6c6bc545e944c84'
        '3b7a1f621e231f1e4b378b783a515188da7b16d925584a5bc42cd9327394b72c8305cb1365fa37ef411384a2719f895ecfed71e0c01dc37a450a477ed01be0bd'
        'b5a7180c7d4a380e2aaa056951f0d800bbf8b97748ed963bbbf234bdd82b2cae0f80a3f03476f8c23dddce4179c7f0804762746075a8bac95f6ab7b726a0c98f'
        '5c92e308451a30f0d5e46a742766f5893b8d4e95fdcf72ef1bd71fa98bab1866e72a76943e8d9a570c225388dda61bd9aad6ad5f69a470289f8861ed0d3f5bc4'
        '859806770bed41dca2c48e7ac01f0fe31b9c4811e76eab173a9cac254a8cdfda0c85ae4a01dd7238fa0018d06721bf3bda5d74348e5c296a19ec534c1b8763c9'
        '9e51e3442da85211165afce6c6eef3a89e5ce8d2b026d373a19c533b3ad99efdb7cc60668580536c2e52e8dc58c1a96cd8d2733ffa6f1b438db5df8d495042b6'
        'd5fcda00c46e1e1ea9ed1d269d3ef549d4ad96148d7d0744acd673de802b3bf3747ceec1fa506d3e7c128cdff742410b1e69218d59ef20a5f246755c1bd02694')
b2sums_aarch64=('1fca6ea3e82f520bdbdcea338ad140b8d3a897775ecb28ad59f6a2db8bff3b00950617a7c12c5f930a3b613ecaa0bfd3e8b84c5455b125c23986a9ed161f4eef')
b2sums_loong64=('836768f9f8139a2725746d282bdd66034ba42757f093e602485eeafd614d2ff5ecc5f8691c56ebc9ff6b9b2e125c6e351d56d59cb322e785214e2d0ae37ce584')
b2sums_riscv64=('9680f59ebac22c2918d276b6eed6edace14699dcb1c0fc53149ae87653ffa9409b58c6dbb3713b9faf5ea8e2de1ead562446b955fac8a89b6b89706e30d49931')
b2sums_x86_64=('dbd7b47fb51b75db109f6816a53e9016bfd0a24dcf2d3f30ea5cd4ebfa2c30134d133a3fd70bd8eae4864dc54d02c9c1fcdbaa76ce2fa34b92eaa94e3ef1e55f')
validpgpkeys=(
  108F66205EAEB0AAA8DD5E1C85AB96E6FA1BE5FE  # Rust Language (Tag and Release Signing Key) <rust-key@rust-lang.org>
)

# Make sure the duplication in rust-wasm is found
COMPRESSZST+=(--long)

prepare() {
  cd rustc-$pkgver-src

  local src
  for src in "${source[@]}"; do
    src="${src%%::*}"
    src="${src##*/}"
    src="${src%.zst}"
    [[ $src = *.patch ]] || continue
    echo "Applying patch $src..."
    patch -Np1 < "../$src"
  done

  rm -rf src/llvm-project
  ln -sr "$srcdir/llvm-project-$_llvmver.src" src/llvm-project

  local clangdir
  clangdir="$(clang -print-resource-dir)"
  sed -e "s|%description%|Arch Linux $pkgbase $epoch:$pkgver-$pkgrel|g" \
      -e "s|%clangdir%|$clangdir|g" \
      -e "s|%profraw%|$PWD/build/profraw|g" \
      "$srcdir/bootstrap.${CARCH}.toml" > bootstrap.toml

  mkdir -p "$srcdir/profraw"
}

build() {
  cd rustc-$pkgver-src

  export LIBGIT2_NO_VENDOR=1
  export LIBSSH2_SYS_USE_PKG_CONFIG=1
  export LIBSQLITE3_SYS_USE_PKG_CONFIG=1
  export RUST_BACKTRACE=1
  unset CFLAGS CXXFLAGS LDFLAGS

  python ./x.py build sysroot -j "$(nproc)"

  local host_tuple=$CARCH-unknown-linux-gnu

  # Building cargo is our workload for profiling
  local profraw=$PWD/build/profraw stage2=$PWD/build/$host_tuple/stage2
  LLVM_PROFILE_FILE="$profraw/default_%m_%p.profraw" \
    LD_LIBRARY_PATH="$stage2/lib" RUSTC="$stage2/bin/rustc" \
    cargo build --manifest-path=src/tools/cargo/Cargo.toml

  llvm-profdata merge -o "$srcdir/rustc.profdata" "$profraw"
}

package() {
  install -Dm644 ./*.profdata -t "$pkgdir/usr/lib/pgo-data/rust"
  install -Dt "$pkgdir/usr/share/licenses/$pkgname" -m644 \
    rustc-$pkgver-src/{COPYRIGHT,LICENSE-MIT}
}

# vim:set sw=2 sts=-1 et:
