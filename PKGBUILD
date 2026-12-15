# Maintainer: Leonidas Spyropoulos <artafinde@archlinux.org>

# PGO profile for building llvm, installed at
# /usr/lib/pgo-data/llvm/llvm.profdata.
#
# Rebuild on major releases

pkgname=llvm-pgo-data
pkgver=23
pkgrel=1
_llvmver=23.1.7  # LLVM release the profile is trained on
pkgdesc="PGO profile used to build LLVM"
arch=('x86_64')
url="https://llvm.org/docs/HowToBuildWithPGO.html"
license=('Apache-2.0 WITH LLVM-exception')
makedepends=('cmake' 'ninja' 'python')
options=('!debug' '!strip' '!lto')
_source_base=https://github.com/llvm/llvm-project/releases/download/llvmorg-$_llvmver
source=($_source_base/llvm-project-$_llvmver.src.tar.xz{,.sig})
sha256sums=('dad1251bcc0b96000c6dc68097b571b7de9794cb77c30c0adbd35d297de6923c'
            'SKIP')
validpgpkeys=('474E22316ABF4785A88C6E8EA2C794A986419D8A'  # Tom Stellard <tstellar@redhat.com>
              'D574BD5D1D0E98895E3BF90044F2485E45D59042'  # Tobias Hieta <tobias@hieta.se>
              'FFB3368980F3E6BB5737145A316C56D064CACBA5'  # Douglas Yung <douglas.yung@sony.com>
              '71046D1E9C6656BDD61171873E83BABF4A4F9E85') # Cullen Rhodes <cullen.rhodes@arm.com>

build() {
  cd llvm-project-$_llvmver.src
  local s1=$PWD/build-stage1/bin s2=$PWD/build-stage2/bin
  local common_args=(
    -G Ninja
    -DCMAKE_BUILD_TYPE=Release
    -DLLVM_ENABLE_PROJECTS='clang;lld'
    -DLLVM_TARGETS_TO_BUILD=X86
    -DLLVM_HOST_TRIPLE=$CHOST
    -DLLVM_INCLUDE_TESTS=OFF
    -DLLVM_INCLUDE_BENCHMARKS=OFF
    -DLLVM_INCLUDE_EXAMPLES=OFF
    -DLLVM_INCLUDE_DOCS=OFF
    -DLLVM_ENABLE_BINDINGS=OFF
    -DCLANG_DEFAULT_PIE_ON_LINUX=ON
  )

  # Stage 1: GCC-built clang/lld and compiler-rt
  CFLAGS="-O2 -pipe" CXXFLAGS="-O2 -pipe" LDFLAGS="-Wl,-O1" \
  cmake -S llvm -B build-stage1 "${common_args[@]}" \
    -DLLVM_ENABLE_RUNTIMES=compiler-rt \
    -DCOMPILER_RT_DEFAULT_TARGET_ONLY=ON \
    -DCOMPILER_RT_BUILD_CTX_PROFILE=OFF \
    -DCOMPILER_RT_BUILD_GWP_ASAN=OFF \
    -DCOMPILER_RT_BUILD_LIBFUZZER=OFF \
    -DCOMPILER_RT_BUILD_MEMPROF=OFF \
    -DCOMPILER_RT_BUILD_ORC=OFF \
    -DCOMPILER_RT_BUILD_SANITIZERS=OFF \
    -DCOMPILER_RT_BUILD_XRAY=OFF
  ninja -C build-stage1 clang lld llvm-ar llvm-ranlib llvm-profdata runtimes

  common_args+=(
    -DCMAKE_AR="$s1/llvm-ar"
    -DCMAKE_RANLIB="$s1/llvm-ranlib"
    -DLLVM_USE_LINKER=lld
    -DLLVM_ENABLE_RTTI=ON
  )

  # Stage 2: instrumented clang/lld with stage1 clang
  cmake -S llvm -B build-stage2 "${common_args[@]}" \
    -DCMAKE_C_COMPILER="$s1/clang" \
    -DCMAKE_CXX_COMPILER="$s1/clang++" \
    -DCMAKE_C_FLAGS="$CFLAGS -fprofile-update=atomic" \
    -DCMAKE_CXX_FLAGS="$CXXFLAGS -fprofile-update=atomic" \
    -DLLVM_BUILD_INSTRUMENTED=IR \
    -DLLVM_BUILD_RUNTIME=OFF
  ninja -C build-stage2 clang lld
  rm -rf build-stage2/profiles

  # Training: build clang and lld with the instrumented compiler with -g1
  # and no ASLR
  cmake -S llvm -B build-train "${common_args[@]}" \
    -DCMAKE_C_COMPILER="$s2/clang" \
    -DCMAKE_CXX_COMPILER="$s2/clang++" \
    -DCMAKE_C_FLAGS="$CFLAGS -g1" \
    -DCMAKE_CXX_FLAGS="$CXXFLAGS -g1"
  # LLD_IN_TEST: lld otherwise _exit()s without writing its profile
  LLD_IN_TEST=1 setarch -R ninja -C build-train clang lld
  "$s1/llvm-profdata" merge --text -o llvm.proftext build-stage2/profiles
  sed -i "s|^$srcdir/|/build/llvm/src/|" llvm.proftext
  "$s1/llvm-profdata" merge -o "$srcdir/llvm.profdata" llvm.proftext

  # Sanity check
  local named
  named=$("$s1/llvm-profdata" show --all-functions --ic-targets "$srcdir/llvm.profdata" |
    awk -F, '/^[ \t]*\[ *[0-9]+, / { c = $3 + 0; t += c; if ($2 !~ /^ *$/) n += c }
             END { printf "%d", t ? 100 * n / t : 0 }')
  echo "indirect-call targets resolved: $named%"
  (( named >= 90 ))
}

package() {
  install -Dm644 "$srcdir/llvm.profdata" "$pkgdir/usr/lib/pgo-data/llvm/llvm.profdata"
  install -Dm644 llvm-project-$_llvmver.src/llvm/LICENSE.TXT \
    "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
