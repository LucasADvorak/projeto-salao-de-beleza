# SPEC.md — Especificações Técnicas
## Sistema Digital Salão de Beleza

---

## 1. API Endpoints

### Autenticação
```
POST   /api/auth/login          → JWT access + refresh token
POST   /api/auth/logout         → Invalida sessão
POST   /api/auth/refresh        → Renova access token
GET    /api/auth/me             → Retorna usuário logado
```

### Serviços
```
GET    /api/services            → Lista todos os serviços ativos
GET    /api/services/:id        → Detalhes de um serviço
POST   /api/services            → Cria serviço (admin)
PUT    /api/services/:id        → Atualiza serviço (admin)
DELETE /api/services/:id        → Soft delete (admin)
```

### Profissionais
```
GET    /api/professionals       → Lista profissionais ativos
GET    /api/professionals/:id   → Perfil + especialidades
GET    /api/professionals/:id/availability?date=YYYY-MM-DD&service_id=X
                                → Retorna slots livres no dia
```

### Agendamentos
```
GET    /api/appointments        → Lista (admin: todos | profissional: próprios)
GET    /api/appointments/:id    → Detalhe
POST   /api/appointments        → Cria agendamento (público com dados cliente)
PUT    /api/appointments/:id    → Atualiza status/notas (admin)
DELETE /api/appointments/:id    → Cancela (cliente: até 2h antes | admin: sempre)
```

### Clientes
```
GET    /api/clients             → Lista paginada (admin)
GET    /api/clients/:id         → Histórico completo
POST   /api/clients             → Cadastra cliente
PUT    /api/clients/:id         → Atualiza dados
DELETE /api/clients/:id         → Exclusão LGPD
```

### Analytics (admin)
```
GET    /api/analytics/revenue?period=week|month|year
GET    /api/analytics/appointments?period=...
GET    /api/analytics/top-services?limit=5
GET    /api/analytics/clients?type=new|returning|inactive
GET    /api/analytics/occupancy?professional_id=...
```

---

## 2. Schemas de Request/Response

### POST /api/appointments
**Request:**
```json
{
  "service_id": "uuid",
  "professional_id": "uuid",
  "date": "2026-06-15",
  "time": "14:00",
  "client": {
    "name": "Ana Silva",
    "phone": "11999999999",
    "email": "ana@email.com"
  },
  "notes": "Cabelo sensível, usar produto sem amônia"
}
```

**Response 201:**
```json
{
  "id": "uuid",
  "status": "confirmed",
  "date": "2026-06-15",
  "time": "14:00",
  "service": { "name": "Coloração", "duration_minutes": 120 },
  "professional": { "name": "Carla" },
  "confirmation_code": "SAL-4829"
}
```

### GET /api/professionals/:id/availability
**Response:**
```json
{
  "date": "2026-06-15",
  "professional_id": "uuid",
  "service_duration": 60,
  "available_slots": [
    "09:00", "10:30", "14:00", "15:30", "16:00"
  ],
  "blocked_slots": ["11:00", "12:00", "13:00"]
}
```

---

## 3. Regras de Negócio

### Disponibilidade
- Slot = duração do serviço + 15min de intervalo entre atendimentos
- Um profissional não pode ter dois agendamentos sobrepostos
- Bloqueios de férias/folga têm prioridade sobre agendamentos
- Horário de funcionamento: configurável por dia da semana

### Cancelamentos
- Cliente pode cancelar/reagendar até 2h antes do horário
- Após esse prazo, cancelamento apenas via salão
- No-show registrado após 15min de tolerância

### Notificações (timing)
```
T-0   → Agendamento criado: confirmação imediata
T-24h → Lembrete ao cliente (e-mail + WhatsApp)
T-2h  → Lembrete final (WhatsApp, se disponível)
T+0   → Notificação interna ao salão (novo agendamento)
```

### Regras de Horário
- Agendamentos apenas dentro do horário de funcionamento
- Último horário disponível = fechamento - duração do serviço
- Domingo: verificar config do salão (pode estar fechado)

---

## 4. Estrutura de Pastas (Next.js)

```
/
├── app/
│   ├── (public)/
│   │   ├── page.tsx              ← Home
│   │   ├── servicos/page.tsx
│   │   ├── equipe/page.tsx
│   │   ├── contato/page.tsx
│   │   └── agendar/
│   │       ├── page.tsx          ← Booking flow
│   │       └── confirmacao/page.tsx
│   ├── (admin)/
│   │   ├── dashboard/page.tsx
│   │   ├── agenda/page.tsx
│   │   ├── clientes/page.tsx
│   │   ├── servicos/page.tsx
│   │   ├── profissionais/page.tsx
│   │   └── relatorios/page.tsx
│   └── api/
│       ├── auth/[...nextauth]/
│       ├── appointments/
│       ├── services/
│       ├── professionals/
│       ├── clients/
│       └── analytics/
├── components/
│   ├── ui/                       ← shadcn components
│   ├── booking/                  ← Booking flow components
│   ├── dashboard/                ← Admin components
│   └── site/                     ← Public site components
├── lib/
│   ├── prisma.ts
│   ├── auth.ts
│   ├── validations.ts
│   ├── notifications.ts
│   └── utils.ts
├── prisma/
│   ├── schema.prisma
│   └── migrations/
└── public/
    ├── images/
    └── fonts/
```

---

## 5. Variáveis de Ambiente

```env
# Database
DATABASE_URL="postgresql://..."
REDIS_URL="redis://..."

# Auth
NEXTAUTH_SECRET="..."
NEXTAUTH_URL="https://seusite.com.br"

# Notifications
RESEND_API_KEY="..."
WHATSAPP_API_KEY="..."          # Evolution API / Z-API
TWILIO_ACCOUNT_SID="..."       # SMS fallback
TWILIO_AUTH_TOKEN="..."

# Analytics
NEXT_PUBLIC_GA4_ID="G-XXXXXXX"
SENTRY_DSN="..."

# Storage
CLOUDFLARE_R2_ACCESS_KEY="..."
CLOUDFLARE_R2_SECRET_KEY="..."
CLOUDFLARE_R2_BUCKET="..."

# App
NEXT_PUBLIC_SITE_NAME="Nome do Salão"
NEXT_PUBLIC_SITE_URL="https://seusite.com.br"
SALON_TIMEZONE="America/Sao_Paulo"
BOOKING_LOCK_MINUTES=10
CANCELLATION_LIMIT_HOURS=2
```

---

## 6. SEO Técnico

### Metadata por página
```typescript
// app/(public)/servicos/page.tsx
export const metadata: Metadata = {
  title: 'Serviços | Salão [Nome] — [Cidade]',
  description: 'Conheça nossos serviços: corte, coloração, ...',
  openGraph: {
    images: ['/og-services.jpg'],
  },
}
```

### Schema LocalBusiness
```json
{
  "@context": "https://schema.org",
  "@type": "HairSalon",
  "name": "Nome do Salão",
  "address": { "@type": "PostalAddress", "addressLocality": "..." },
  "telephone": "+55...",
  "openingHours": ["Mo-Sa 09:00-19:00"],
  "priceRange": "$$",
  "image": "https://..."
}
```

---

## 7. Testes

| Tipo | Ferramenta | Cobertura Mínima |
|------|-----------|-----------------|
| Unitários | Vitest | 80% lógica de negócio |
| Integração | Supertest | Todos os endpoints críticos |
| E2E | Playwright | Fluxo de agendamento completo |
| Performance | Lighthouse CI | Score ≥ 90 em CI |
| Acessibilidade | axe-core | 0 violações críticas |
