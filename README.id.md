# Obsidian Veil extras

[English](README.md)

Alat opsional untuk tema Omarchy [Obsidian Veil](https://github.com/ramaanindyaa/omarchy-obsidian-veil-theme). Dipisah dari repo tema karena tema Omarchy tidak boleh membawa skrip atau hook. Tema tetap berjalan tanpa alat ini; alat ini menambahkan yang tidak bisa dibawa `omarchy theme install`.

## Pasang

### Cara 1 — tema + extras

```bash
omarchy theme install https://github.com/ramaanindyaa/omarchy-obsidian-veil-theme
git clone https://github.com/ramaanindyaa/obsidian-veil-extras.git ~/obsidian-veil-extras
~/obsidian-veil-extras/scripts/enable-extras.sh --all
```

Perintah pertama memasang tampilan inti dan langsung menerapkannya. `enable-extras.sh` dijalankan sekali saja dan memasang yang tidak bisa dibawa `omarchy theme install`:

| Opsi | Isi |
| --- | --- |
| `--hook` | Hook `theme-set` resmi Omarchy: border 1 px, sudut 5 px, animasi 120–180 ms, terminal & Files solid, font menu IBM Plex Sans. Menghapus ikon folder graphite lama (Omarchy 4.6 memakai Adwaita untuk semua tema) |
| `--wallpapers` | Mengunduh Pilulae, Discus, Cubus (Resend) ke `~/.config/omarchy/backgrounds/obsidian-veil/` |
| `--typography` | Font VS Code & foot (lihat bawah), dengan backup |
| `--all` | Semuanya (default) |

### Wallpaper otomatis saat install/uninstall

Setelah hook terpasang (`--hook`, cukup sekali per perangkat), wallpaper ikut tema tanpa langkah tambahan:

| Wallpaper | Saat `omarchy theme install` / `theme set obsidian-veil` | Saat `omarchy theme remove obsidian-veil` |
| --- | --- | --- |
| 1, 5 (di repo) | ikut ter-clone | ikut terhapus bersama folder tema |
| 2–4 Resend, dan 6–8 bila file aslinya ada di `~/Pictures/obsidian-veil/` (tidak di repo) | hook mengunduh dan membangunnya di latar belakang bila belum ada (memakai file asli di `~/Pictures/obsidian-veil/` bila tersedia); bila gagal, dicoba lagi paling cepat 1 jam kemudian pada `theme set` berikutnya | dihapus oleh hook pada pergantian tema berikutnya atau saat login berikutnya (hook post-boot `50-obsidian-veil-cleanup`), karena `omarchy theme remove` tidak punya hook sendiri |

Yang dihapus hanya file yang dibuat proyek dan belum kamu ubah. Wallpaper yang sedang tampil tidak dihapus sampai kamu menggantinya. File asli di `~/Pictures/obsidian-veil/` tidak pernah disentuh. Log unduhan: `~/.local/state/obsidian-veil/auto-wallpapers.log`. Untuk mematikan unduhan otomatis: `touch ~/.local/state/obsidian-veil/no-auto-wallpapers`.

Di perangkat baru, hook belum ada sampai `enable-extras.sh` dijalankan sekali; `omarchy theme install` sendiri tidak bisa memasang hook.

Kenapa perlu langkah kedua? Demi keamanan, Omarchy membuang semua `*.lua` dari tema hasil clone git. Karena itu dekorasi Hyprland disimpan di `extras/hyprland-extras.lua`. Hook yang dipasang `enable-extras.sh` menambahkannya ke `hyprland.lua` tema aktif setiap kali Obsidian Veil diterapkan. Saat pindah ke tema lain, file itu dibuat ulang sehingga dekorasi ikut hilang. Catatan: `omarchy theme update` bisa membawa perubahan isi `extras/hyprland-extras.lua` dari repo ini.

### Cara 2 — satu perintah, dengan backup dan rollback otomatis

```bash
git clone https://github.com/ramaanindyaa/obsidian-veil-extras.git ~/obsidian-veil-extras
~/obsidian-veil-extras/scripts/install.sh            # tambahkan --dry-run untuk melihat rencana
```

`install.sh` melakukan langkah berikut:
1. Mencatat tema, wallpaper, dan pengaturan VS Code yang aktif ke `~/.local/state/obsidian-veil/`.
2. Memasang hook.
3. Menjalankan `omarchy theme install`.
4. Menjalankan `enable-extras.sh --wallpapers --typography`.
5. Memasang Black Ribbons sebagai wallpaper awal.
6. Memeriksa `hyprctl configerrors`, dan rollback otomatis bila ada error baru.

Opsi: `--local <folder>` (clone tema dari working copy lokal), `--url <git-url>`, `--no-extras`.

## Alat

- `apply.sh`: menerapkan tema dengan cek error.
- `validate.sh [--installed]`: cek statis file tema dan, dengan `--installed`, tema dan hook yang terpasang.
- `build.sh`: merender ulang `vscode-theme.json` dan wallpaper. Secara default menulis ke tema yang terpasang; set `OV_THEME_SRC` ke working copy repo tema saat mengembangkannya.

Menambah wallpaper baru: taruh file asli di `~/Pictures/obsidian-veil/`, tambahkan satu baris di daftar `WALLPAPERS` pada `build.sh`, lalu jalankan `build.sh`. Hasilnya masuk ke `backgrounds/`.

## Folder clone extras

Simpan folder `~/obsidian-veil-extras`: hook membaca `extras/hyprland-extras.lua` dan `enable-extras.sh` dari sana. Update dengan `git -C ~/obsidian-veil-extras pull`. Bila folder ini dihapus, tema tetap jalan tetapi dekorasi tambahan berhenti; jalankan `rollback.sh` dulu bila ingin melepas semuanya.

## Ganti tema dan update Omarchy

**Ganti tema.** Dekorasi Obsidian Veil hanya ada selama tema ini aktif:

| Aksi | Hasil (diuji) |
| --- | --- |
| Ganti ke tema lain (menu atau `omarchy theme set`) | Border, sudut, animasi, opacity, bar, dan menu kembali ke milik tema itu; VS Code ikut tema itu |
| Kembali ke Obsidian Veil | Semua fitur muncul lagi otomatis lewat hook; wallpaper terakhir diingat Omarchy |
| Ganti tema beruntun dengan cepat | Aman: hook menunggu lock `omarchy-theme-set` dan hanya bekerja bila Obsidian Veil masih aktif |
| `omarchy theme bg next`, `hyprctl reload`, `omarchy theme refresh` | Fitur tetap aktif, tidak dobel |
| Login ulang / reboot | Fitur tetap aktif (file tema aktif disimpan), font menu terbaca sejak shell mulai |

Yang tetap terbawa ke tema lain: font VS Code/foot (pengaturan aplikasi, bukan tema). Font menu IBM Plex Sans juga bertahan sampai login ulang.

**Update Omarchy.** `omarchy update` dan migrasinya tidak menghapus tema pengguna, hook, maupun wallpaper pengguna. Beberapa migrasi menjalankan `omarchy theme refresh`, yang memicu hook sehingga fitur dipasang lagi. Risikonya ada pada versi Omarchy berikutnya yang mungkin mengubah titik integrasi (format override shell, variabel font menu, template border, mekanisme hook). Untuk memeriksanya:

```bash
~/obsidian-veil-extras/scripts/check-compat.sh        # read-only
~/obsidian-veil-extras/scripts/enable-extras.sh --update-check   # opsional: jalankan otomatis setelah setiap omarchy update
```

Opsi kedua (sudah dipasang di laptop ini) memasang `check-compat.sh` sebagai hook `post-update`. Hook itu hanya mengirim notifikasi bila ada yang rusak, dan dilepas oleh `rollback.sh`. Bila ada yang GAGAL, tampilan inti biasanya tetap jalan; jalankan `omarchy theme set tokyo-night` bila perlu, lalu perbaiki repo. Bila template VS Code Omarchy berubah, `check-compat.sh` memberi tahu: jalankan `scripts/build.sh`, commit, push, lalu `omarchy theme update`.

## Rollback

```bash
~/obsidian-veil-extras/scripts/rollback.sh --dry-run
~/obsidian-veil-extras/scripts/rollback.sh                 # atau: --to tokyo-night bila tidak ada backup
```

Rollback melakukan langkah berikut:
1. Kembali ke tema dan wallpaper sebelumnya lewat `omarchy theme set`, yang juga mengembalikan VS Code, terminal, GTK, dan Brave.
2. Menghapus hook, wallpaper Resend yang dibuat, dan clone tema. Masing-masing hanya dihapus bila masih persis seperti saat dipasang; bila sudah berubah, isinya dipindah ke folder backup.
3. Mengembalikan baris font VS Code dan foot.

`settings.json` VS Code tidak pernah ditimpa. Backup tidak pernah dihapus. Rollback bisa dijalankan dari TTY (`Ctrl+Alt+F3`). Font menu Plex Sans masih bertahan di lingkungan Hyprland sampai login ulang.

Rollback darurat manual: `omarchy theme set tokyo-night`.

## File yang disentuh

| Oleh | Path |
| --- | --- |
| `omarchy theme install` | `~/.config/omarchy/themes/obsidian-veil/` (clone git) |
| `enable-extras.sh` | `~/.config/omarchy/hooks/theme-set.d/50-obsidian-veil-extras`, `~/.config/omarchy/backgrounds/obsidian-veil/`, `~/.cache/obsidian-veil/wallpapers/` |
| `typography.sh` | 7 key font di `~/.config/Code/User/settings.json`, baris `font=` di `~/.config/foot/foot.ini` |
| skrip proyek | `~/.local/state/obsidian-veil/` (backup mode 700, manifest) |
| `omarchy theme set` (resmi) | `~/.local/state/omarchy/current/*`, `colorTheme` VS Code + `~/.vscode/extensions/omarchy-theme/`, `~/.claude/themes/omarchy.json`, gsettings, kebijakan warna Brave, tema Obsidian/fcitx5 |

Tidak disentuh: `~/.config/hypr/*`, `~/.config/omarchy/shell.json`, alias `monospace` fontconfig, keybinding, monitor, input, idle/lock.

