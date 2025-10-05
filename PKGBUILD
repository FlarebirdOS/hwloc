pkgname=hwloc
pkgver=2.12.2
pkgrel=1
pkgdesc="Portable Hardware Locality is a portable abstraction of hierarchical architectures"
arch=('x86_64')
url="https://www.open-mpi.org/projects/hwloc/"
license=('BSD-3-Clause')
depends=(
    'glibc'
    'libpciaccess'
    'libtool'
    'ncurses'
    'systemd-libs'
)
makedepends=(
    'cairo'
    'libx11'
    'libxml2'
    'systemd'
)
options=('!docs')
source=(https://www.open-mpi.org/software/hwloc/v${pkgver%.*}/downloads/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(563e61d70febb514138af0fac36b97621e01a4aacbca07b86e7bd95b85055ba0)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --enable-plugins
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
