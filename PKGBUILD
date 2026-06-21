pkgname=myprogram
pkgver=1.0.0
pkgrel=1
pkgdesc="Моя первая программа на С++ для Arch Linux"
arch=('x86_64')
url="https://example.com"
license=('GPL')
depends=('glibc')
makedepends=('gcc')


source=("main.cpp")

sha256sums=('SKIP')
options=('!debug')

build() {
	cd "$srcdir"
	
	g++ main.cpp -o myprogram
}

package() {
	cd "$srcdir"
	install -Dm755 myprogram "$pkgdir/usr/bin/myprogram"

}
