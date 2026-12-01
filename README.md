# Weekend — Bursa Keşif

Bursa’da mekân keşfetmek, yakın çevredeki durakları birleştirerek gün planı oluşturmak ve planları hesaba kaydetmek için hazırlanmış Türkçe web uygulaması.

## Özellikler

- Fotoğraflı mekân kataloğu, kategori ve bölge filtreleri, favoriler.
- Kısa seçimlerle öneriler; isteğe bağlı yapay zekâ ile tercih çözümleme.
- Yakın çevre önerileri, dört durağa kadar kişisel rota ve harita bağlantısı.
- Gün planını isim/tarih ile kaydetme, yeniden açma ve kaldırma.
- “Gittim”, “Beğendim”, “Bilgi yanlış” geri bildirimleri ve yönetici görünümü.
- Deneyimler, grup planları, yöresel lezzetler ve etkinlik bölümleri.
- Mekân ve deneyim yönetimi; durumlar ve sürüm çakışması kontrolleri.

## Teknoloji

TypeScript, React, Next.js App Router uyumlu **Vinext/Vite**, Cloudflare Workers, D1 (SQLite), Drizzle ORM ve Zod. Bu bir statik HTML sitesi değildir; GitHub Pages üzerinde tek başına çalışmaz.

## Yerel çalıştırma

Node.js **22.13 veya üzeri**, npm ve Git gerekir. Komutları projenin kök klasöründe çalıştır:

```bash
npm ci
npm run setup:local
npm run dev
```

Tarayıcıda terminalin gösterdiği adresi aç; varsayılan `http://localhost:5173`.

`setup:local`, bulunmuyorsa `.dev.vars.example` dosyasını `.dev.vars` olarak kopyalar ve yerel D1 veritabanına migration dosyalarını uygular. Var olan ortam dosyasını üzerine yazmaz. Yerel veriler `.wrangler/state` altında tutulur.

Yerel geliştirme giriş ekranı `seedy@sites.test` test kullanıcısını sağlar. Örnek `ADMIN_EMAIL` bu kullanıcıya ayarlıdır. Test kimliği yalnızca yerel geliştirme içindir; gerçek üretim kimlik doğrulaması değildir.

## Ortam ayarları

`.dev.vars` Git'e gönderilmez. Örnek değişkenler:

| Değişken | Açıklama |
|---|---|
| `ADMIN_EMAIL` | Yönetici e-postası. Boşsa yönetici erişimi reddedilir. |
| `OPENAI_API_KEY` | İsteğe bağlı sunucu anahtarı. Olmadan kısa seçimler ve katalog kullanılabilir. |
| `GOOGLE_MAPS_API_KEY` | İsteğe bağlı yol süresi servisi anahtarı. Olmadan harita bağlantıları kullanılabilir. |

Gerçek API anahtarlarını yalnızca yerel `.dev.vars` veya barındırma hizmetinin gizli değişken alanına yaz. Tarayıcıya veya GitHub'a koyma.

## Kontroller ve derleme

```bash
npm run typecheck
npm run test:discovery
npm run build
```

`test:discovery` ayrı, geçici D1 veritabanı ve test kimlikleri kullanır; gerçek kullanıcı verisini değiştirmez. Plan kaydetme/okuma/silme, kullanıcı ayrımı, kaynak denetimi, geçersiz giriş ve geri bildirim testlerini içerir. Diğer geliştirme testleri de `tests/` içinde eksiksiz korunmuştur; bazılarının eski katalog sayılarına ve içeriklerine bağlı beklentileri vardır.

## Veriler ve dosyalar

- `lib/seed.json`: başlangıç mekân kataloğu; dışa aktarma anında 320 kayıt.
- `lib/venue-photos.json` ve `public/photos/`: fotoğraf eşleştirmeleri ve görseller.
- `db/schema.ts` ve `drizzle/`: veritabanı şeması ve migration geçmişi.
- D1'deki kullanıcı favorileri, planları, bildirimleri ve yönetim ekranından yapılan canlı değişiklikler kaynak kod değildir; bu pakete dahil değildir. D1 kayıtları çalışma anında başlangıç kataloğunun üzerine uygulanır.
- `docs/DEVELOPMENT_HISTORY.md` ve `RELEASE_NOTES.md`: geçmiş geliştirme notlarıdır; güncel kurulum için bu README esas alınmalıdır.

Yeni migration üretmek için `npm run db:generate`. Önceden uygulanmış migration dosyalarını değiştirme.

## Yayına alma

Mevcut uygulama ChatGPT Sites ortamına göre geliştirilmiştir. `.openai/hosting.json` içinde D1 bağlama adı korunmuş, mevcut canlı projeye yanlışlıkla dağıtım yapılmaması için proje kimliği kaldırılmıştır. Yeni Sites projesine bağlarken yeni proje kimliği ve ortam değişkenleri tanımlanmalıdır.

Başka bir Cloudflare Workers ortamında yayınlamak için gerçek D1 bağlaması, migration uygulaması ve güvenilir kimlik doğrulama katmanı ayrıca yapılandırılmalıdır. `oai-authenticated-user-*` başlıkları üretimde yalnızca güvenilir sunucu tarafından eklenmeli; istemciden gelen aynı başlıklar kabul edilmemelidir. Yerel taklit giriş üretim kimlik doğrulamasının yerine geçmez. `ADMIN_EMAIL` tek başına giriş sistemi değildir.

`wrangler.local.json` yalnızca yerel veritabanı hazırlığı içindir; üretim dağıtım dosyası değildir. GitHub'a yüklemek, uygulamayı otomatik olarak yayınlamaz.

## Sınırlar

Canlı hava ve açık/kapalı bilgisi, rezervasyon ve ödeme etkin değildir. Harita/API anahtarları olmadan mevcut kontrol bağlantıları ve hazır öneriler kullanılabilir. Fotoğrafların kaynak ve kullanım bilgileri kayıtlarda korunmuştur; herkese açık bir depo oluşturmak kullanım haklarını genişletmez.

## GitHub

İlk yükleme komutları `GITHUB_KOMUTLARI.md` içindedir. Özel depo ile başlamak uygundur. Bu paket Git geçmişi, anahtarlar, `.env`, bağımlılık klasörü, derleme çıktısı ve canlı kişisel veritabanı içermez.
