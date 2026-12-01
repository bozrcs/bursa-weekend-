# GitHub'a ilk yükleme

1. ZIP'i aç ve terminalde `weekend-bursa` klasörüne geç.
2. GitHub'da boş bir depo oluştur. Örneğin `weekend-bursa`. README, lisans veya gitignore ekleme; dosyalar zaten pakette bulunuyor.
3. Aşağıdaki komutları çalıştır. `KULLANICI_ADIN` yerine GitHub kullanıcı veya kuruluş adını yaz.

```bash
git init
git branch -M main
git add .
git status
git commit -m "Weekend Bursa ilk kaynak kod sürümü"
git remote add origin https://github.com/KULLANICI_ADIN/weekend-bursa.git
git push -u origin main
```

Git ilk kullanımda isim/e-posta isterse kendi bilgilerini tanımla:

```bash
git config user.name "Ad Soyad"
git config user.email "GITHUB_EPOSTAN"
```

Ardından commit ve push komutlarını yeniden çalıştır. GitHub girişinde tarayıcı, Git Credential Manager veya kişisel erişim belirteci kullanılabilir; belirteci dosyaya veya uzak depo URL'sine yazma.

## Daha sonraki değişiklikler

```bash
git add .
git commit -m "Mekan ve planlama güncellemeleri"
git push
```

## Hassas dosya kontrolü

`git add .` sonrasında `git status` listesini kontrol et. `.dev.vars`, `.env`, `node_modules`, `.wrangler`, `.sites-runtime` ve `dist` listede bulunmamalı.

Kaynak kodu GitHub'a yüklemek siteyi otomatik olarak yayınlamaz. Çalıştırma ve barındırma koşulları README.md içinde açıklanmıştır.
