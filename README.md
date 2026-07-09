# ⚡ EpiasPriceNotifier

EPİAŞ Şeffaflık Platformu'ndan saatlik elektrik takas fiyatlarını (PTF) çekip,
ucuz ve sıfır TL saatleri **Telegram, e-posta ve ntfy.sh** üzerinden bildiren
.NET 8 servisi.

**Durum:** ✅ Production-ready — container'da çalışıyor, self-hosted SigNoz'a
telemetri gönderiyor, Quartz ile her gün 15:00'te otomatik tetikleniyor.

## Neden Bu Proje?

Türkiye'de yüksek tüketim grubunda olan haneler için elektrik fiyatı saatlik
değişiyor. Bazı saatlerde 0 TL/MWh, bazılarında 1500+ TL/MWh. Çamaşır makinesi,
bulaşık makinesi, elektrikli araç şarjı gibi cihazları doğru saatlerde
çalıştırmak ciddi tasarruf sağlıyor — ama EPİAŞ uygulamasını her gün açıp 24
saati incelemek zahmetli. Bu servis bunu otomatikleştiriyor: yarının PTF'i
14:00'te yayınlanır, servis 15:00'te çekip analiz eder, ucuz saatleri
tüm alıcılara bildirir.

## Örnek Bildirim

⚡ ELEKTRİK FİYAT RAPORU
━━━━━━━━━━━━━━━━━━━━━━━
📅 2 Temmuz 2026, Perşembe
🆓 BEDAVA SAATLER
━━━━━━━━━━━━━━━━━━━━━━━
✨ 12:00 — 15:00  (3 saat)
💚 UCUZ SAATLER
━━━━━━━━━━━━━━━━━━━━━━━
Eşik: 0,30 TL/kWh altı
🟢 10:00 — 12:00  (2 saat · ort. 0,18 TL/kWh)
🟢 15:00 — 16:00  (1 saat · ort. 0,22 TL/kWh)
📊 GÜNLÜK ÖZET
━━━━━━━━━━━━━━━━━━━━━━━
🔻 En Ucuz   :  12:00  →  0,00 TL/kWh
🔺 En Pahalı :  20:00  →  1,84 TL/kWh
⚖️  Ortalama  :  0,73 TL/kWh
💡 ÖNERİLER
━━━━━━━━━━━━━━━━━━━━━━━
✅ Çamaşır / Bulaşık Makinesi
10:00 — 16:00 arası (BEDAVA ⚡)
✅ Ütü, Fırın, Isıtıcı
10:00 — 16:00 arası ideal
⛔ Yüksek Tüketimden Kaçın
18:00 — 22:00 arası

## Mimari

[Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html),
bağımlılık yönü içeriye doğru:

Worker (Composition Root + Minimal API + Quartz)
│
├──▶ Application (Use Cases, MediatR + CQRS)
│      │
│      └──▶ Domain (Entities, Value Objects — sıfır bağımlılık)
│
└──▶ Infrastructure (EPİAŞ HTTP client, EF Core, Notification adapters)
│
└──▶ Application (interface'leri implement eder)

### Öne Çıkan Tasarım Kararları

- **CQRS + MediatR** — Command handler pattern, `FetchAndNotifyCheapHoursCommand` → `Handler`. Quartz job ve manuel `/test` endpoint'i aynı command'ı gönderir, tek entry point.
- **Global Exception Handling** — `IExceptionHandler` ile tek merkezi `GlobalExceptionHandler`, exception tipine göre switch expression ile `ProblemDetails` (RFC 7807) response.
- **Multi-Recipient Notification Dispatcher** — Her alıcı kendi kanallarını seçer (`Recipient` value object). Telegram, Gmail SMTP, ntfy.sh paralel gönderim, biri patlasa diğerleri çalışır. `DispatchResult` tüm sonuçları toplar.
- **CAS/TGT Authentication** — EPİAŞ Şeffaflık API'sinin CAS protokolü, memory cache ile TGT yönetimi (100 dk TTL). 401 aldığında TGT invalidate + retry.
- **Idempotency** — SQLite'a her gönderim logu, aynı gün için ikinci tetikleme skip.
- **Observability** — Serilog + OpenTelemetry OTLP exporter → self-hosted SigNoz. Log, trace, metrik tek UI'da. Custom metric'ler: `epias.notifications.dispatched`, `epias.notifications.failed`, `epias.dispatch.duration`.
- **Cross-Environment Safety** — Turkish culture explicit, `DateTimeOffset.DateTime` (LocalDateTime değil), UTF-8 BOM. CI Linux runner'da da Windows dev'de de aynı sonuç.

## Teknoloji Stack

| Katman | Teknoloji |
|---|---|
| Runtime | .NET 8 LTS |
| Host | `WebApplication` (Minimal API + BackgroundService hibridi) |
| Mediator | MediatR 12 (CQRS) |
| Scheduling | Quartz.NET (cron `0 0 15 * * ?`) |
| HTTP | HttpClient + Polly retry/circuit-breaker |
| Persistence | EF Core 8 + SQLite (idempotency log) |
| Health Checks | `AspNetCore.HealthChecks.Sqlite` — `/health` liveness, `/health/ready` readiness |
| Logging | Serilog → OTLP → SigNoz |
| Tracing | OpenTelemetry (AspNetCore + HttpClient + Runtime instrumentation) |
| Telegram | Telegram.Bot |
| Email | MailKit (Gmail SMTP + App Password) |
| Push | ntfy.sh |
| Container | Multi-stage Dockerfile + docker-compose |
| CI | GitHub Actions (build, test, docker build) |
| Test | xUnit + FluentAssertions + NSubstitute + WireMock.Net + WebApplicationFactory |

## Çalıştırma

### Ön Koşullar

- **.NET 8 SDK** (dev)
- **Docker Desktop** (production benzeri container run)
- **Self-hosted SigNoz** (opsiyonel, observability için — [SigNoz Foundry](https://github.com/SigNoz/foundry) ile 5 dakikada kurulur)

### Container ile (Önerilen)

```bash
# Secret'ları doldur
cp .env.example .env
# .env'i editör ile aç, gerçek değerleri koy

# SigNoz ayrıca çalışıyor olmalı (opsiyonel)
# docker network signoz-network exists olmalı

# Worker'ı ayağa kaldır
docker compose up -d --build

# Log'ları izle
docker compose logs -f worker

# Manuel test
curl -X POST "http://localhost:5227/test/run-cheap-hours?date=2026-07-02"
```

### Dev Modunda

```bash
cd src/EpiasPriceNotifier.Worker

# Secret'ları user-secrets'a ekle
dotnet user-secrets set "Epias:Username" "your-username"
dotnet user-secrets set "Epias:Password" "your-password"
dotnet user-secrets set "Notifications:Telegram:BotToken" "..."
dotnet user-secrets set "Notifications:Telegram:ChatIds:User1" "..."
# ...

cd ../..
dotnet run --project src/EpiasPriceNotifier.Worker
```

### Endpoint'ler

| Endpoint | Görev |
|---|---|
| `GET /health` | Liveness — plain text `Healthy` |
| `GET /health/ready` | Readiness — JSON, SQLite reachability |
| `POST /test/run-cheap-hours?date=YYYY-MM-DD` | Manuel tetikleme (dev only) |
| `POST /test/trigger-job` | Quartz job'ı manuel çalıştır |

## Test

47 test, üç katmanda:

```bash
# Hepsi
dotnet test

# Sadece Domain (bağımlılıksız unit)
dotnet test tests/EpiasPriceNotifier.Domain.UnitTests

# Sadece Application (mock'lu unit)
dotnet test tests/EpiasPriceNotifier.Application.UnitTests

# Integration (WireMock + WebApplicationFactory)
dotnet test tests/EpiasPriceNotifier.IntegrationTests
```

## Observability

Container'da çalışırken SigNoz UI'sında (`http://localhost:8080`):

- **Logs** — Structured log'lar, `deployment.environment` = `Production` filter
- **Traces** — Her bildirim tetiklemesi bir root span: `POST /test/run-cheap-hours` → EPİAŞ CAS TGT → EPİAŞ MCP fetch → paralel sender call'lar
- **Metrics** — `epias.notifications.dispatched` (Counter, tags: `channel`, `recipient`), `epias.notifications.failed` (Counter, tags: `channel`, `recipient`, `error_type`), `epias.dispatch.duration` (Histogram, seconds)

## Katkı

Bu proje **trunk-based** çalışır. Direct push yok, her değişiklik PR üzerinden.
Detaylar [CONTRIBUTING.md](CONTRIBUTING.md).

## Lisans

MIT