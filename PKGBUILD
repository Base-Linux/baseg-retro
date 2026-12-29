# Maintainer: baseOS
pkgname=baseg-retro-grub-theme
pkgver=1.0.0
pkgrel=1
pkgdesc='baseg-retro GRUB theme (monochrome, 1920x1080)'
arch=('any')
license=('custom')
depends=('grub')
install="${pkgname}.install"

package() {
  local theme_name='baseg-retro'
  local theme_dir="$pkgdir/boot/grub/themes/$theme_name"

  install -d "$theme_dir/icons"
  install -m644 \
    "$startdir/theme.txt" \
    "$startdir/background.png" \
    "$startdir/1.pf2" \
    "$startdir/2.pf2" \
    "$startdir/item_c.png" \
    "$startdir/selected_item_c.png" \
    "$startdir/terminal_box_c.png" \
    "$theme_dir/"
  install -m644 "$startdir"/icons/*.png "$theme_dir/icons/"

  install -Dm644 "$startdir/README.md" "$pkgdir/usr/share/doc/$pkgname/README.md"
}
