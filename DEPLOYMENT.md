# BoardForge — Deployment

## Ortam Değişkenleri

### Backend (Railway)

| Değişken | Açıklama |
|----------|----------|
| `DATABASE_URL` | PostgreSQL bağlantı dizesi (Railway internal) |
| `JWT_SECRET` | JWT imzalama anahtarı |
| `PORT` | `8080` (Railway production) |
| `FRONTEND_URL` | `https://boardforge.vercel.app` |

### Frontend (Vercel)

| Değişken | Açıklama |
|----------|----------|
| `NEXT_PUBLIC_API_URL` | `https://boardforge-backend-production.up.railway.app/api` |

## Provisioning

```bash
# Railway + PostgreSQL + Backend
bash scripts/provision-railway.sh backend/.railway/config.json

# Vercel frontend
npx ts-node scripts/provision-vercel.ts
```

## Portlar (Local)

- Backend: `5110`
- Frontend: `4110`

## Demo Hesap

- E-posta: `demo@boardforge.com.tr`
- Şifre: `demo123456`

## Gerekli Harici Anahtarlar (.env.example)

| Anahtar | Amaç | Zorunlu |
|---------|------|---------|
| `STRIPE_SECRET_KEY` | Ödeme işleme | Production için |
| `STRIPE_WEBHOOK_SECRET` | Webhook doğrulama | Production için |
| `OPENAI_API_KEY` | AI auto-arrange önerileri | Opsiyonel |
| `SMTP_HOST` / `SMTP_USER` / `SMTP_PASS` | E-posta bildirimleri | Opsiyonel |

**Not:** Deployment credential'ları yalnızca GitHub Actions organization secrets (`GH_PAT`, `RAILWAY_API_TOKEN`, `VERCEL_TOKEN`) üzerinden sağlanmalıdır.
