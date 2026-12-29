# baseg-retro GRUB teması

`background.png` görseline uyarlanmış tek renkli (monokrom) retro GRUB teması.

- Tema adı / klasör adı: `baseg-retro`
- Paket adı: `baseg-retro-grub-theme`
- Menü metinleri açık gri (`#e6e6e6`), seçili satır beyaz metin ve koyu vurgu ile gösterilir.
- İkonlar gri zemin üzerinde görünür olacak şekilde açık griye (`#e6e6e6`) boyanmıştır.

## Paket olarak derleme ve kurulum

```bash
makepkg -si
```

Sadece paket dosyası üretmek için:

```bash
makepkg -f
```

Üretilen paketi kurmak için:

```bash
sudo pacman -U baseg-retro-grub-theme-*.pkg.tar.zst
```

Paket kurulduğunda tema dosyaları `/boot/grub/themes/baseg-retro/` altına yerleştirilir,
`/etc/default/grub` içindeki `GRUB_THEME` satırı bu temaya ayarlanır ve
`/boot/grub/grub.cfg` otomatik olarak yeniden oluşturulur. `GRUB_GFXMODE` etkin
değilse `1920x1080,auto` olarak eklenir.

Paket kaldırıldığında aktif tema buysa `baseg` kuruluysa ona geçilir; değilse
`GRUB_THEME` boşaltılır ve GRUB yapılandırması yenilenir.

## Elle kurulum

Tema klasörünü `/boot/grub/themes/` altına kopyalayın:

```bash
sudo cp -r baseg-retro /boot/grub/themes/
```

Ardından `/etc/default/grub` dosyasına şu satırı ekleyin:

```bash
GRUB_THEME="/boot/grub/themes/baseg-retro/theme.txt"
```

GRUB yapılandırmasını yenileyin:

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
