pkgname=db5.3
pkgver=5.3.28
pkgrel=1
pkgdesc="The Berkeley DB embedded database system v5.3"
arch=('x86_64')
url='https://www.oracle.com/technology/software/products/berkeley-db/index.html'
license=('Sleepycat')
depends=(
    'bash'
    'gcc-libs'
)
source=(https://download.oracle.com/berkeley-db/db-${pkgver}.tar.gz
    # Patches retrieved from Fedora
    db-5.3.21-memp_stat-upstream-fix.patch
    db-5.3.21-mutex_leak.patch
    db-5.3.28-lemon_hash.patch
    db-5.3.28_cve-2019-2708.patch
    db-5.3.28-mmap-high-cpu-usage.patch
    db-5.3.28-atomic_compare_exchange.patch
    # https://lists.debian.org/debian-qa-packages/2024/10/msg00088.html
    db-5.3.28-fcntl-mutexes-bdb4.8.patch
    # Patches retrieved from Gentoo
    db-5.3.28-tls-configure.patch)
sha256sums=(e0a992d740709892e81f9d93f06daf305cf73fb81b545afe72478043172c3628
    80714b9fc9f15f83452e85849897e53526685c5f611cb156decc48ebcac4009d
    0bba53c23da0c15eae7ddf409e0c70f25946d7bcd5565ffcf9df1fadbff3e308
    285e210c4e722b6644f0c7de43fa0ef324881875d3c083aa7b6cad0ed666e8e4
    f538d843acf0708b4a2d15678dfc6ee53b1e4e52a6c6a782dfc1a058395952c6
    45b76375ffab07882df57999a492463e7bed36c25edf3b1d2d5dbca8c11c93ac
    eb58b5764e16c6f81df8ff80964ef2e071ca5cbb9e24d37f45a831107afb68cc
    e253cf0e3ce5df5b06019a066fe811eb7b1bb40df9fba9f289c024a151899a76
    3be0f53795f58508b2b1e289349c03f383c16e295e3c98155074be9fda9b4d4e)

prepare() {
    cd db-${pkgver}

    # use config.guess and config.sub packaged with autoconf
    cp /usr/share/autoconf/build-aux/config.* dist/

    # memp_stat fix provided by upstream
    patch -Np1 -i ${srcdir}/db-5.3.21-memp_stat-upstream-fix.patch
    # fix for mutexes not being released provided by upstream
    patch -Np1 -i ${srcdir}/db-5.3.21-mutex_leak.patch
    # fix for overflowing hash variable inside bundled lemon
    patch -Np1 -i ${srcdir}/db-5.3.28-lemon_hash.patch
    # cve-2019-2708 fixed by mmuzila
    patch -Np1 -i ${srcdir}/db-5.3.28_cve-2019-2708.patch
    # Prevents high CPU usage
    patch -Np1 -i ${srcdir}/db-5.3.28-mmap-high-cpu-usage.patch
    # gcc fix
    patch -Np1 -i ${srcdir}/db-5.3.28-atomic_compare_exchange.patch
    # fix "Support for FCNTL mutexes was removed in BDB 4.8"
    patch -Np1 -i ${srcdir}/db-5.3.28-fcntl-mutexes-bdb4.8.patch
    # fix 'TlsWrapper' was not declared in this scope
    patch -Np1 -i ${srcdir}/db-5.3.28-tls-configure.patch

    # reconfigure due to patched m4 file
    cd dist
    ./s_config
}


build() {
    cd db-${pkgver}/build_unix

      local configure_args=(
        --enable-compat185
        --enable-shared
        --disable-static
        --enable-cxx
        --enable-dbm
        --enable-stl
        ${configure_options}
    )

    export CFLAGS+=" -std=gnu99"

    ../dist/configure "${configure_args[@]}"

    make LIBSO_LIBS=-lpthread
}

package() {
    cd db-${pkgver}/build_unix

    make DESTDIR=${pkgdir} install

    rm -r ${pkgdir}/usr/docs
}
