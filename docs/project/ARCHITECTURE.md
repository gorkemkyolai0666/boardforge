# BoardForge — Mimari

## Genel Bakış

BoardForge, Miro'nun evrimsel varyantı olarak NestJS + Prisma + PostgreSQL backend ve Next.js App Router frontend ile inşa edilmiştir.

```
┌─────────────┐     NEXT_PUBLIC_API_URL     ┌──────────────────┐
│  Next.js    │ ──────────────────────────► │  NestJS API      │
│  Frontend   │         /api prefix          │  (port 5110)     │
│  (4110)     │ ◄────────────────────────── │                  │
└─────────────┘         JWT Bearer           └────────┬─────────┘
                                                      │
                                                      ▼
                                             ┌──────────────────┐
                                             │  PostgreSQL      │
                                             │  (Prisma ORM)    │
                                             └──────────────────┘
```

## Veritabanı İlişkileri

```
Organization (Görsel İşbirliği Şirketi) ──┬── Board (Canvas Tahtası) ── Column ── Issue (Sticky Not) ──┬── Comment
                                        │                                                            ├── IssueLabel ── Label
                                        ├── TeamMember                                               ├── Dependency (Connector link)
                                        ├── Sprint (Workshop Oturumu) ── SprintIssue                   └── Ceremony (Şablon Değişiklik Review)
                                        ├── TriageRule (Auto-Arrange Kuralları)
                                        └── AuditLog
```

## Backend Modülleri

| Modül | Sorumluluk |
|-------|------------|
| `auth` | JWT login/register, @HttpCode(200) login |
| `triage` | **Mutasyon 1:** Öğe çakışma inbox, canvas kümeleme, auto-arrange kuralları |
| `cycle-analytics` | **Mutasyon 2:** Yakınsama ısı haritası, convergence score forecast |
| `dependencies` | **Mutasyon 3:** Blast radius radar, şablon değişiklik simulator |
| `boards` | Canvas tahta yönetimi |
| `issues` | Sticky not kartları |
| `sprints` | Workshop oturumu planlama |
| `organizations` | Org CRUD, plan tier limits |
| `settings` | Org ayarları, AI düzenleme kredileri |
| `dashboard` | Canvas ops KPI istatistikleri |

## API Endpoints (Mutasyonlar)

| Endpoint | Açıklama |
|----------|----------|
| `GET /api/triage/inbox` | Öğe çakışma kuyruğu |
| `GET /api/cycle-analytics/heatmap` | Yakınsama severity heatmap |
| `GET /api/dependencies/radar` | Blast radius grafiği |
| `GET /api/dependencies/blast-radius/:id` | Şablon değişikliği cascade etkisi |
| `GET /api/health` | Sağlık kontrolü |

## Frontend Layout

| Route | Açıklama |
|-------|----------|
| `/` | Landing page |
| `/login`, `/register` | Kimlik doğrulama |
| `/dashboard` | KPI özeti |
| `/dashboard/triage` | Öğe çakışma inbox (Mutasyon 1) |
| `/dashboard/cycle-heatmap` | Yakınsama ısı haritası (Mutasyon 2) |
| `/dashboard/dependencies` | Blast radius radarı (Mutasyon 3) |
| `/dashboard/boards` | Canvas tahtaları |
| `/dashboard/issues` | Sticky notlar |
| `/dashboard/settings` | Plan tier, krediler, billing |

## Tasarım Sistemi

Stitch API project `10770196750479191050` — **Deep Navy & Electric Amber**:
- Background: `#0F172A`
- Surface: `#1E293B`
- Primary: `#F59E0B`
- Secondary: `#8B5CF6`
- DM Sans + IBM Plex Mono

## Port Yapılandırması

| Ortam | Backend | Frontend |
|-------|---------|----------|
| Local | 5110 | 4110 |
| Production | 8080 (Railway) | Vercel |

## CORS

Wildcard `*` origin — bootstrap() içinde ilk satırda yapılandırılmış.
