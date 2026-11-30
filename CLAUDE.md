# seyri-harem-backend

Seyr-i Harem Turizm'in REST API'si: Laravel 12, PHP 8.3+. Ziyaretçi sitesi ve admin paneli (ikisi de `../seyri-harem-frontend` içinde, React) bu API'yi `/api/v1` altından kullanır. API; üyelik, turlar ve kontenjan, rezervasyonlar ve referans kodları, ödeme kayıtları ve admin işlemlerini sunar.

Kararlar ve faz promptları `../seyri-harem-docs` reposundadır. Bir faza başlamadan önce oradaki promptu oku: `prompts/backend/phase-NN-*.md`. Prompt adımları sırasıyla uygulanır; her adım bir commit'tir. Commit ve PR metinlerine Claude etiketi eklenmez (`Co-Authored-By: Claude`, `Claude-Session`, "Generated with Claude Code" yasak).

> **Durum:** Laravel iskeleti henüz kurulmadı (Faz 3). Geliştirme makinesinde PHP 8.3+ ve Composer gerekli (Laravel Herd veya Docker da olur).

## Kalite kapısı

Her commit'ten önce yeşil olmalı:

```
./vendor/bin/pint --test && php artisan test
```

Definition of Done ve git kuralları: `../seyri-harem-docs/workflow.md`.

## Mimari (ADR-0002)

Kod iş alanına göre modüllere bölünür:

```
app/Modules/<Modül>/
  Models/
  Http/Controllers/   ince: Form Request ile doğrula, Action çağır, Resource döndür
  Http/Requests/
  Http/Resources/     API yanıtının tek biçimlendirildiği yer
  Policies/           yetki kuralları
  Actions/            tek amaçlı iş mantığı sınıfları (ReserveSeats, RecordPayment)
  Database/migrations/  Database/factories/  Database/seeders/
  routes.php
  <Modül>ServiceProvider.php   rotaları, migration'ları ve policy'leri kaydeder
```

| Modül | Sorumluluk |
|---|---|
| `Identity` | Kayıt, giriş, şifre sıfırlama, e-posta doğrulama, roller (`customer`, `staff`, `admin`) |
| `Tours` | Tarihli turlar, koltuk kontenjanı, oda modu, oda envanteri ve özellikleri, ek hizmetler, yayın durumu |
| `Bookings` | Rezervasyon, odalar ve yolcular, referans kodu, müsaitlik ve ayırma, tutma süresi, durum geçişleri, oda yerleşimi |
| `Payments` | `PaymentGateway` sürücüleri, ödeme talimatı, ödeme kayıtları |
| `Customers` | Üye ve misafir müşteri görünümü, misafir rezervasyonlarının hesaba bağlanması |
| `Content` | SSS, Bilgi Merkezi yazıları, misafir yorumları, kampanya şeridi |
| `Settings` | İletişim bilgileri, açık ödeme yöntemleri, tutma süresi |
| `Audit` | İşlem günlüğü (durum değişikliği, ödeme, yolcu verisi görüntüleme ve dışa aktarma) |

- Bir modül başka bir modülün modeline doğrudan değil, onun Action'ları veya olayları (events) üzerinden erişir.
- Yeni modül = yeni klasör + ServiceProvider kaydı (`bootstrap/providers.php`).

## Rezervasyon ve ödeme kuralları (ADR-0003, ADR-0005)

Ayrıntılar `../seyri-harem-docs/adr/0003-booking-and-payment.md` ve `0005-hotel-style-booking-and-rooms.md` dosyalarındadır; kodda şunlar korunur:

- Koltuk ve oda ayırma tek transaction içinde ve tur satırı kilitlenerek (`lockForUpdate`) yapılır; eşzamanlı iki istek kontenjanı aşamaz. Bunun testi zorunludur.
- Müsaitlik: özel oda tamamen rezervasyona aittir; paylaşımlı yataklar yalnızca aynı cinsiyetle paylaşılır; bebek koltuk saymaz. Kural frontend `entities` hesabıyla birebir aynıdır.
- Durum geçişleri yalnızca ADR'deki yollardan, tek bir Action üzerinden yapılır ve `Audit`'e yazılır.
- `pending_payment` rezervasyonların süresi zamanlanmış bir işle (scheduler) `expired` yapılır.
- Ödeme yöntemi eklemek = yeni `PaymentGateway` sınıfı + `Settings` kaydı; rezervasyon akışına dokunulmaz.

## API kuralları

- Tüm uçlar `/api/v1` altında, JSON, `snake_case` alanlar. Admin uçları `/api/v1/admin` altındadır.
- Yanıt şekli docs reposundaki `api-contract.md` ile birebir aynıdır; sözleşme değişirse önce orası, sonra kod ve frontend mock'ları güncellenir.
- Liste uçları sayfalı döner (`data`, `meta`, `links`) ve filtreleri query string ile alır.
- Para tutarları tamsayı alt birim (cent) + `currency` alanı olarak saklanır ve döner.
- Tarihler ISO 8601. Uygulama saat dilimi `Europe/Istanbul`.

## Güvenlik ve KVKK

- Kimlik doğrulama Laravel Sanctum SPA modu (HttpOnly çerez + CSRF). Yetki her uçta Policy ile denetlenir; frontend'deki rota koruması güvenlik sayılmaz.
- Pasaport numarası ve doğum tarihi `encrypted` cast ile saklanır.
- Giriş, kayıt, şifre sıfırlama, rezervasyon oluşturma ve rezervasyon sorgulama uçları rate limit'lidir.
- Rezervasyon sorgulama referans kodu + telefon eşleşmesi ister; yalnızca referans koduyla veri dönmez.

## Test

Pest. Her uç için en az bir feature testi (başarılı yanıt şekli, doğrulama hatası, yetkisiz erişim). Test verisi factory'lerle üretilir.
