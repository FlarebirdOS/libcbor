pkgname=libcbor
pkgver=0.13.0
pkgrel=1
pkgdesc="C library for parsing and generating CBOR, the general-purpose schema-less binary data format"
arch=('x86_64')
url="https://github.com/PJK/libcbor"
license=('MIT')
depends=('glibc')
makedepends=(
    'cmake'
    'cmocka'
)
source=(https://github.com/PJK/libcbor/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(95a7f0dd333fd1dce3e4f92691ca8be38227b27887599b21cd3c4f6d6a7abb10)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=O
        -D CMAKE_C_FLAGS="${CFLAGS} ${CPPFLAGS}"
        -D WITH_TESTS=1
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build --verbose
    cmake --build flarebird-build/test --verbose
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
