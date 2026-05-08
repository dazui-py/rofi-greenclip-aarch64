pkgname=rofi-greenclip
pkgver=4.3.1
pkgrel=1
pkgdesc="Clipboard manager to use with rofi - built from source for aarch64"
arch=('aarch64')
url="https://github.com/erebe/greenclip"
license=('BSD')
depends=('gmp' 'libx11' 'libxcb' 'libxau' 'libxdmcp' 'libxss')
makedepends=('git' 'pkgconf')
optdepends=('rofi: rofi integration'
            'fzf: fzf integration'
            'dmenu: dmenu integration')
provides=('greenclip')
conflicts=('greenclip')
source=("git+https://github.com/erebe/greenclip.git"
        "greenclip.service")
sha256sums=('SKIP'
            '85ecca9b6f5903ee53615c09802efd389662ddba7ce1febe34302a6a1d87179e')

build() {
    cd "$srcdir/greenclip"

    export PATH="$HOME/.local/bin:$PATH"
    export STACK_ROOT="$srcdir/.stack-root"

    stack setup
    stack install --local-bin-path "$srcdir/bin"
}

package() {
    install -Dm755 "$srcdir/bin/greenclip" \
        "$pkgdir/usr/bin/greenclip"

    install -Dm644 "$srcdir/greenclip/LICENSE" \
        "$pkgdir/usr/share/licenses/$pkgname/LICENSE"

    install -Dm644 "$srcdir/greenclip.service" \
        "$pkgdir/usr/lib/systemd/user/greenclip.service"
}
