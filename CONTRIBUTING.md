# Contributing to EpiasPriceNotifier

Bu proje **trunk-based development** kullanır. Bütün değişiklikler `main`
branch'ine PR üzerinden gelir; doğrudan push yoktur.

## Workflow

1. **Yeni branch aç** — anlamlı bir isimle:
   - `feature/<topic>` — yeni özellik
   - `fix/<topic>` — bug fix
   - `chore/<topic>` — bağımlılık güncellemesi, küçük refactor
   - `docs/<topic>` — sadece dokümantasyon

2. **Atomik commit'ler** yap. Tek commit'te birden fazla değişiklik
   olmamalı. Mesajlar [Conventional Commits](https://www.conventionalcommits.org)
   formatında olmalı:
feat(scope): summary < 72 chars
fix(scope): summary
test(scope): summary
build(scope): summary
ci(scope): summary
docs(scope): summary
refactor(scope): summary

3. **Push** + **PR aç**.

4. **CI yeşil olana kadar bekle**:
   - `CI / Build & Test` — tüm test'ler geçmeli
   - `CI / Docker Build` — Worker image build edilebilmeli

5. **Squash merge** — PR'daki bütün commit'ler tek commit'e birleşir,
   detaylı bir özet PR description'ından çıkarılır.

6. Merge'den sonra **branch silinir** (otomatik, GitHub ayarı).

## Branch Protection

`main` branch koruma altındadır:

- **Direct push yasak** — değişiklikler sadece PR ile.
- **CI required check** — tüm CI job'ları yeşil olmadan merge yok.
- **No force push** — git history yeniden yazılamaz.
- **No deletion** — main branch silinemez.

## Lokal Geliştirme

```bash
# Repo klonla
git clone https://github.com/senagul/EpiasPriceNotifier.git
cd EpiasPriceNotifier

# Secret'ları doldur
cp .env.example .env
# .env'i editör ile aç, EPİAŞ credentials + Telegram bot token + Gmail
# app password + ntfy topic ekle

# Container'da çalıştır
docker compose up -d --build

# Veya dev modunda
dotnet user-secrets set "Epias:Username" "your-username" --project src/EpiasPriceNotifier.Worker
# ...diğer secret'lar
dotnet run --project src/EpiasPriceNotifier.Worker

# Test'leri çalıştır
dotnet test
```

## Code Style

- **Naming**: PascalCase tip ve method'lar, camelCase parametre ve local'ler
- **Namespace**: `EpiasPriceNotifier.<Layer>` (Domain, Application, Infrastructure, Worker)
- **Async**: `Async` suffix mecburi
- **Exception handling**: Custom exception type'ları `Application.Common.Exceptions`'da
- **Test naming**: `MethodUnderTest_Scenario_ExpectedBehavior`

## Test Stratejisi

- **Domain.UnitTests** — saf domain logic, dependency yok
- **Application.UnitTests** — handler'lar mocked dependency ile (NSubstitute)
- **IntegrationTests** — WebApplicationFactory + WireMock (gerçek HTTP yok)

## Observability

Lokal SigNoz instance: http://localhost:8080

OTLP endpoint container'dan: `signoz-ingester-1:4317`
Dev'den (Docker'sız): `localhost:4317`

## Sorular

Issue açın veya PR'da bekleyen sorular için inline yorum bırakın.
