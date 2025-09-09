pkgname=xorg-font-xfree86-type1
pkgver=1.0.5
pkgrel=1
pkgdesc="Xorg X11 font xfree86-type1"
arch=('x86_64')
url="http://xorg.freedesktop.org/"
license=('MIT')
groups=('xorg-fonts' 'xorg')
depends=('xorg-mkfontscale')
makedepends=(
    'xorg-font-util'
    'xorg-util-macros'
)
source=(https://www.x.org/pub/individual/font/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(a93c2c788a5ea1c002af7c8662cf9d9821fb1df51b8d2b2c5e0026dfdfea4837)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install

    rm -f ${pkgdir}/usr/share/fonts/X11/Type1/fonts.*
}
