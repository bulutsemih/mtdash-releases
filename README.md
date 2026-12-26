# mtdash: MikroTik Ağ Kontrol Paneli

MikroTik router'ınızı tarayıcıdan, Türkçe ve anlaşılır bir ekranla yönetin. Program kendi bilgisayarınızda çalışır.

Bu sayfada yalnız kurulum dosyaları bulunur. Aşağıdaki bağlantılar her zaman **son sürümü** indirir.

## İndir

| Sistem | Dosya |
|---|---|
| **Windows 10/11** (64 bit, x64) | [mtdash-windows-x64.exe](https://github.com/bulutsemih/mtdash-releases/releases/latest/download/mtdash-windows-x64.exe) |
| **macOS 11 ve üstü** (Apple Silicon, ARM64) | [mtdash-macos-arm64.zip](https://github.com/bulutsemih/mtdash-releases/releases/latest/download/mtdash-macos-arm64.zip) |
| **Linux** (64 bit, x64; Ubuntu 22.04+, Debian 12+) | [mtdash-linux-x64](https://github.com/bulutsemih/mtdash-releases/releases/latest/download/mtdash-linux-x64) |

Dosya özetleri: [SHA256SUMS.txt](https://github.com/bulutsemih/mtdash-releases/releases/latest/download/SHA256SUMS.txt) · Eski sürümler: [Releases](https://github.com/bulutsemih/mtdash-releases/releases)

## Kurulum

**Windows**
1. Dosyayı indirip çift tıklayın.
2. "Windows bilgisayarınızı korudu" uyarısı çıkarsa **Ek bilgi → Yine de çalıştır** deyin. Program henüz imzalı değildir.
3. Panel tarayıcıda kendiliğinden açılır.

**macOS**
1. Zip dosyasını açın, `mtdash.app`'i **Uygulamalar** klasörüne taşıyın.
2. Terminal'de bir kez şu komutu çalıştırın: `xattr -dr com.apple.quarantine /Applications/mtdash.app`
3. `mtdash.app`'e çift tıklayın.

**Linux**
```bash
chmod +x mtdash-linux-x64
./mtdash-linux-x64
```

**Güncelleme:** yeni dosyayı eskisinin üzerine kopyalayın. Ayarlarınız ve lisansınız silinmez.

## Lisans

İlk açılıştan sonra 14 gün, bir router ile ücretsiz deneyebilirsiniz. Lisans için panelde **Bakım → Lisans → Lisans iste** deyin; onaylanınca lisans kendiliğinden kurulur.

---
© TOKAT OTOMASYON · https://www.tokatotomasyon.com · Tüm hakları saklıdır.
