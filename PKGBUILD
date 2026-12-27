# Maintainer: Johannes Löthberg <johannes@kyriasis.com>
# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Contributor: Alexander F Rødseth <xyproto@archlinux.org>
# Contributor: Daniel Micay <danielmicay@gmail.com>
# Contributor: userwithuid <userwithuid@gmail.com>

pkgname=rust-pgo-data
pkgver=1.101.0
pkgrel=1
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
b2sums=('f2eeaff4d11596af2f131a45ed88b7f4ef049cb493f6fdf0c967090ceca69b6891b0627bf56caa9dfce424944f6c72078a6e7ce0e33599b5d383b7875f679225'
        'SKIP'
        'ff329786781e35a1aec4ecb25ad2a9b755280c39aa9677ece17bc85a36d25a8482a2e4e58597528b87eb0b50ce35792c4dbdad4a12c04e083879d636e9daf513'
        '400a24844cdd3b21994a3c24795e1af66a8ab6f8aa233c4c1bf93c6607f599e547ad56cf7086dc468a21709eaad08a8c9020419bf5c59ee39cb57f4e64cc36a6'
        '2f77abfd797d697d68d58849a3d63705acfa48a46b8f36f9110cdd68aeb4c443f14ae4851a611e2ba238cf4993cd6cb8204ae4c749f8acbfcf8731f68ef70f0a'
        '9d3df3f9225871f19b7d971ab10fa9cdbe60c95d86d71988dadfdfa1b99c59689b212ccf33ace6acea8fa9252ea4548a6e6a741e2f7c5d450d7aeedf550ae447'
        'c9189ed5a736649f92902a1c4bc8e475832a3877237a3362f3e9ba09e90b77c8141d239c65cc7b31b6afd6f4399eac5eb394a74efe975280f15095d8f5d4222d'
        'aff7080f825e203d00ea1486e081d1b050ef1cac8e7746845b6d528e859ab3e8d8c917aac3a67871b575cbcb2333fabccfa10ca47840243fbcfdbb5b99f2f871'
        'c1c56695ddfaeedb6046cdecc2bd7d9ee96d56226e76bfa7d8d0895f7f54dd30bb4a47f594bb0973fe8dc52a71c2b8a8245836a2eb8865a7394061bec26169de'
        '9e51e3442da85211165afce6c6eef3a89e5ce8d2b026d373a19c533b3ad99efdb7cc60668580536c2e52e8dc58c1a96cd8d2733ffa6f1b438db5df8d495042b6'
        'd5fcda00c46e1e1ea9ed1d269d3ef549d4ad96148d7d0744acd673de802b3bf3747ceec1fa506d3e7c128cdff742410b1e69218d59ef20a5f246755c1bd02694')
b2sums_aarch64=('79ee1597003b9a3bba3860a06e75014c08f74f75a8f5abd0f7e579677afbbca3f25f86315dde88ad078fab4f44402b5a2c9466ca86a26b8dd3fcb79c06ebef65')
b2sums_x86_64=('9bf8ca31bb35ff90a0e74c73ece790946adfca77b466f1ba9ae813c725c52d9a67676496faadbd57cf303c04aed2321b2422fe3eddefba6d9188dc7763dec815')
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
    setarch -R cargo build --manifest-path=src/tools/cargo/Cargo.toml

  # Profile does not reference $srcdir, no path fixup needed
  llvm-profdata merge -o "$srcdir/rustc.profdata" "$profraw"
}

package() {
  install -Dm644 ./*.profdata -t "$pkgdir/usr/lib/pgo-data/rust"
  install -Dt "$pkgdir/usr/share/licenses/$pkgname" -m644 \
    rustc-$pkgver-src/{COPYRIGHT,LICENSE-MIT}
}

# vim:set sw=2 sts=-1 et:
