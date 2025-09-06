pkgname=mailcap
pkgver=2.1.54
pkgrel=1
pkgdesc="Helper application and MIME type associations for file types"
arch=('x86_64')
url="https://pagure.io/mailcap"
license=('MIT')
backup=(
    etc/mailcap
    etc/mime.types
    etc/nginx/mime.types
)
source=(https://pagure.io/mailcap/archive/r${pkgver//./-}/${pkgname}-r${pkgver//./-}.tar.gz)
sha256sums=(ff619a62712649f1d51bfdda5c066897d40d75a655ec44847e3553439d5b0458)

build() {
    cd ${pkgname}-r${pkgver//./-}

    make CC="${CHOST}-gcc"
}

package() {
    cd ${pkgname}-r${pkgver//./-}

    make DESTDIR=${pkgdir} install
}
