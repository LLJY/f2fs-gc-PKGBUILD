# Maintainer: Lucas Lee Jing Yi <lucasleeeeeeeee@gmail.com>

pkgname=f2fs-gc
pkgver=1.0.0
pkgrel=1
pkgdesc="Automatic F2FS garbage collection timer"
arch=('any')
url='https://github.com/LLJY/f2fs-gc'
license=('GPL2')
depends=('bash')
install=f2fs-gc.install
source=("f2fs-gc.sh::https://raw.githubusercontent.com/LLJY/f2fs-gc/master/f2fs-gc.sh"
        "f2fs-gc.service::https://raw.githubusercontent.com/LLJY/f2fs-gc/master/f2fs-gc.service"
        "f2fs-gc.timer::https://raw.githubusercontent.com/LLJY/f2fs-gc/master/f2fs-gc.timer")
sha256sums=('566eb5aabbab2b9058a6c75ecd986230f769d101df7db947726ac40ed68852cb'
            '38615dc9db62f6fee0745b9ba2d25aabaee5f074f4f38b31f4101324b2ef77b6'
            'cd252a6378363922b82ed7ffd86c63ce9e8e94b769ecd14a190aa00fb5d34f3e')

package() {
    install -Dm755 f2fs-gc.sh "$pkgdir/usr/bin/f2fs-gc.sh"
    install -Dm644 f2fs-gc.service "$pkgdir/usr/lib/systemd/system/f2fs-gc.service"
    install -Dm644 f2fs-gc.timer "$pkgdir/usr/lib/systemd/system/f2fs-gc.timer"
}
