# seyri-harem-backend

Seyr-i Harem Turizm'in REST API'si ve yönetim paneli: Laravel 12, PHP 8.3+. Frontend (`../seyri-harem-frontend`) bu API'yi `/api/v1` altından okur; yöneticiler tur, fiyat, SSS ve yazıları panelden yönetir.

Kararlar ve faz promptları `../seyri-harem-docs` reposundadır. Bir faza başlamadan önce oradaki promptu oku: `prompts/backend/phase-NN-*.md`. Prompt adımları sırasıyla uygulanır; her adım bir commit'tir.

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
  Actions/            tek amaçlı iş mantığı sınıfları (ListUpcomingTours, CreateInquiry)
  Database/migrations/  Database/factories/  Database/seeders/
  routes.php
  <Modül>ServiceProvider.php   rotaları ve migration'ları kaydeder
```

Modüller: `Tours`, `Packages`, `Inquiries`, `Faq`, `Articles`, `Testimonials`, `Settings`.

- Bir modül başka bir modülün modeline doğrudan değil, onun Action'ları veya olayları (events) üzerinden erişir.
- Yeni modül = yeni klasör + ServiceProvider kaydı (`bootstrap/providers.php`).

## API kuralları

- Tüm uçlar `/api/v1` altında, JSON, `snake_case` alanlar.
- Yanıt şekli docs reposundaki `api-contract.md` ile birebir aynıdır; sözleşme değişirse önce orası, sonra kod ve frontend mock'ları güncellenir.
- Liste uçları sayfalı döner (`data`, `meta`, `links`).
- Para tutarları tamsayı alt birim (kuruş/cent) + `currency` alanı olarak saklanır ve döner.
- Tarihler ISO 8601. Uygulama saat dilimi `Europe/Istanbul`.
- Başvuru (inquiry) ucu rate limit'lidir ve KVKK onayı zorunludur.

## Yönetim paneli

Filament önerilir; Faz 4'te ADR ile kesinleşir. Panel yalnızca yetkili kullanıcılara açıktır.

## Test

Pest. Her uç için en az bir feature testi (başarılı yanıt şekli + doğrulama hatası). Test verisi factory'lerle üretilir.
