pkgname=perl-uri
pkgver=5.34
pkgrel=1
pkgdesc="Uniform Resource Identifiers (absolute and relative)"
arch=('x86_64')
url="https://metacpan.org/pod/URI"
license=('PerlArtistic')
depends=('perl')
checkdepends=('perl-mime-base32')
options=('!emptydirs')
source=(https://cpan.metacpan.org/authors/id/O/OA/OALDERS/URI-${pkgver}.tar.gz)
sha256sums=(de64c779a212ff1821896c5ca2bb69e74767d2674cee411e777deea7a22604a8)

build() {
    cd URI-${pkgver}

    perl Makefile.PL

    make
}

package() {
    cd URI-${pkgver}

    make DESTDIR=${pkgdir} install
}
