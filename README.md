# ConvertX by Çağlar

**Berat ÇAĞLAR yazılımıdır.**

Windows için internetsiz dosya dönüştürücü: dosyaları tuşa basılıyken sürükleyip halkadaki bir biçimin üstüne bırakırsın,
dönüştürme kendi bilgisayarında yapılır. Dosya Gezgini'nde sağ tık → "ConvertX ile dönüştür" de çalışır.

ConvertX, [Filee](https://github.com/KnifeLemon/Filee) (Myeonggu Kim (KnifeLemon) ve katkıda bulunanlar, MIT lisansı)
tabanlıdır. Orijinal telif ve lisans metni [LICENSE](LICENSE) dosyasında ve uygulamanın Hakkında sayfasında durur; MIT
lisansı bunun kalmasını şart koşar. Filee'nin kendi açıklaması: [FILEE-README.md](FILEE-README.md).

## Filee'den farkı

- Adı, pencere başlıkları, kurulum, Başlat menüsü, Uygulamalar listesi ve sağ tık menüsü "ConvertX by Çağlar".
- Hakkında sayfasında "Berat ÇAĞLAR yazılımıdır" satırı.
- Kendi kimliği: kurulum kaydı, Program Files\ConvertX, %APPDATA%\ConvertX, Windows 11 menü paketi ve sınıf kimliği
  Filee'den ayrı. Aynı bilgisayarda Filee de kuruluysa birbirlerine karışmazlar.
- Güncellemeler kendi GitHub depomuzdan gelir ve kendi anahtarımızla imzalanır; Filee'nin güncellemesini asla almaz.
- Bağış/sponsor düğmeleri ve "GitHub'da yıldız verin" bildirimi kapalı.

Program klasöründeki iç dosya adları (Filee.exe, filee-cli.exe, komut satırındaki `filee` komutu) şimdilik aynı.

## İlk kurulum (bir kerelik)

1. Depo: **Darkweeber/ConvertCaglar**. Otomatik güncelleme için depo **herkese açık (public)** olmalı;
   özel depoda uygulama yeni sürümleri göremez (kurulum dosyasını yine elle dağıtabilirsin).
2. Depo adresi `Directory.Build.props` içindeki şu satırda (başka bir depoya taşırsan burayı değiştir):

   ```xml
   <FileeRepositoryUrl>https://github.com/Darkweeber/ConvertCaglar</FileeRepositoryUrl>
   ```

   Uygulamanın GitHub bağlantıları ve güncelleyicisi bu tek satırdan beslenir.
3. Depoda **Settings → Secrets and variables → Actions → New repository secret**: adı `CONVERTX_UPDATE_KEY`,
   değeri sana ayrıca verilen `.pem` dosyasının tüm içeriği (`-----BEGIN PRIVATE KEY-----` satırından sonuna kadar).
   Bu, güncellemeleri imzalayan gizli anahtardır: depoya **koyma**, bir yedeğini güvenli bir yerde sakla.
4. Bu klasörü depoya gönder (Git kurulu olmalı):

   ```
   git init -b main
   git add .
   git commit -m "ConvertX by Çağlar"
   git remote add origin https://github.com/Darkweeber/ConvertCaglar.git
   git push -u origin main
   ```

   Gönderince Actions sekmesinde **ConvertX** iş akışı başlar (ilk derleme 20-30 dakika sürebilir).

## Kurulum dosyası almak

- **Deneme derlemesi:** `main`'e her gönderimde GitHub Actions → **ConvertX** iş akışı çalışır. Bitince sayfanın
  altındaki *Artifacts* bölümünden `ConvertX-<sürüm>-windows` indir: içinde `ConvertX-<sürüm>-win-Setup.exe` ve
  taşınabilir zip var.
- **Sürüm yayınlamak:** `Directory.Build.props` içindeki `<Version>` değerini artır, sonra aynı sürümle bir etiket gönder:

  ```
  git tag v2.5.1
  git push origin v2.5.1
  ```

  İş akışı kurulum dosyasını derler, imzalar ve GitHub Releases'a koyar. Kurulu ConvertX'ler birkaç saat içinde
  güncellemeyi görür.

Kurulum dosyası Authenticode ile imzalı olmadığı için Windows ilk açılışta SmartScreen uyarısı gösterebilir
("Ek bilgi → Yine de çalıştır").

## Kendi bilgisayarında derlemek (isteğe bağlı)

.NET 10 SDK ve PowerShell 7 gerekir. Depo kökünde:

```powershell
./build/fetch-fonts.ps1
./build/build-explorer-menu.ps1 -Version 2.5.0
./build/build-installer.ps1 -Version 2.5.0 -Portable
```

Çıktılar `Releases` klasörüne yazılır.

## Lisans

MIT. Bkz. [LICENSE](LICENSE) ve üçüncü taraf bileşenler için [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
İsteğe bağlı indirilen motorların (FFmpeg, LibreOffice, Ghostscript, calibre vb.) her biri kendi lisansındadır.
