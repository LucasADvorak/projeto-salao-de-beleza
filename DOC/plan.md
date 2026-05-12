# PLAN.md — Plano de Execução
## Sistema Digital Salão de Beleza

---

## Cronograma Geral

```
Semana 1     → Setup + Identidade Visual
Semanas 2–3  → Site Institucional + SEO
Semanas 4–6  → Motor de Agendamento
Semanas 7–8  → Dashboard Admin
Semana 9     → Analytics + Relatórios
Semana 10    → Testes + UAT + Lançamento
```

**Data estimada de lançamento:** 10 semanas após kickoff

---

## Fase 0 — Setup (Semana 1)

**Objetivo:** Infraestrutura pronta para desenvolvimento.

### Tarefas
- [ ] Reunião de kickoff com cliente (coleta de dados, senhas, domínio)
- [ ] Registrar/transferir domínio para Cloudflare
- [ ] Setup repositório GitHub (main + develop + feature branches)
- [ ] Configurar CI/CD (Vercel + Railway + GitHub Actions)
- [ ] Inicializar projeto Next.js + Tailwind + shadcn
- [ ] Configurar Prisma + PostgreSQL (local via Docker)
- [ ] Setup Redis local
- [ ] Criar design tokens (cores, tipografia, espaçamento) baseados na identidade visual
- [ ] Criar componentes base: Button, Input, Card, Modal, Badge

**Entregável:** Ambiente de desenvolvimento funcionando, deploy automático na Vercel

---

## Fase 1 — Site Institucional + SEO (Semanas 2–3)

**Objetivo:** Site no ar, indexável e representando o salão.

### Semana 2
- [ ] Home: hero, serviços em destaque, CTA de agendamento
- [ ] Página de serviços com preços e duração
- [ ] Página de equipe (fotos + especialidades)
- [ ] Header responsivo + menu mobile

### Semana 3
- [ ] Página de contato + Google Maps
- [ ] Footer com links e horários
- [ ] SEO: metadata API, sitemap.xml, robots.txt
- [ ] Schema markup LocalBusiness
- [ ] Conectar Google Search Console
- [ ] Google Analytics 4 instalado
- [ ] Performance: imagens next/image, fonts otimizadas
- [ ] Lighthouse CI ≥ 90

**Entregável:** Site live em produção, indexação iniciada no Google

---

## Fase 2 — Motor de Agendamento (Semanas 4–6)

**Objetivo:** Clientes conseguem agendar de forma autônoma.

### Semana 4
- [ ] Schema Prisma completo (Cliente, Profissional, Serviço, Agendamento)
- [ ] API: GET /services, GET /professionals
- [ ] API: GET /professionals/:id/availability (lógica de slots)
- [ ] Lógica de conflito de horários (transação PostgreSQL)

### Semana 5
- [ ] UI do fluxo de booking (4 etapas: serviço → profissional → horário → dados)
- [ ] API: POST /appointments
- [ ] Lock otimista (reserva temporária de 10min)
- [ ] Integração e-mail confirmação (Resend)
- [ ] Integração lembrete 24h (BullMQ)

### Semana 6
- [ ] Integração WhatsApp (Evolution API / Z-API)
- [ ] Página de confirmação com código único
- [ ] Cancelamento/reagendamento pelo cliente
- [ ] Testes E2E do fluxo completo (Playwright)
- [ ] Página de agendamento linkada no site principal

**Entregável:** Motor de agendamento em produção, testado com usuários reais

---

## Fase 3 — Dashboard Admin (Semanas 7–8)

**Objetivo:** Equipe do salão gerencia tudo de um painel.

### Semana 7
- [ ] Autenticação NextAuth (admin, profissional)
- [ ] Dashboard home: agenda do dia, métricas rápidas
- [ ] Visão de agenda (calendário semanal/diário)
- [ ] Gestão de agendamentos (status, notas, reagendamento)
- [ ] Cadastro de serviços (CRUD)

### Semana 8
- [ ] Gestão de profissionais (horários, folgas, bloqueios)
- [ ] Listagem de clientes com histórico
- [ ] Notificações em tempo real (novo agendamento)
- [ ] Relatório básico: receita por período
- [ ] Exportação CSV de relatórios

**Entregável:** Dashboard funcional, equipe treinada

---

## Fase 4 — Analytics + Relatórios (Semana 9)

**Objetivo:** Visibilidade dos dados do negócio.

### Tarefas
- [ ] Dashboard analytics interno (receita, ocupação, top serviços)
- [ ] Gráficos com Recharts (linha de receita, barras de atendimentos)
- [ ] Eventos GA4 customizados (booking_started, booking_completed)
- [ ] Funil de conversão configurado no GA4
- [ ] Heatmap Hotjar configurado (página de agendamento)
- [ ] Relatório semanal automático por e-mail para proprietária
- [ ] Alertas de queda de tráfego (GA4 Intelligence)

**Entregável:** Analytics completo, proprietária recebe relatório automático

---

## Fase 5 — Testes, UAT e Lançamento (Semana 10)

**Objetivo:** Sistema estável e aprovado em produção.

### Testes Técnicos
- [ ] Testes de carga (k6): 100 usuários simultâneos no booking
- [ ] Testes de regressão E2E (Playwright CI)
- [ ] Auditoria de segurança (OWASP básico)
- [ ] Verificação LGPD: política de privacidade, opt-out

### UAT (User Acceptance Testing)
- [ ] 5 clientes reais testam agendamento
- [ ] Equipe do salão testa dashboard por 3 dias
- [ ] Ajustes de UX com base no feedback

### Lançamento
- [ ] DNS apontado para produção
- [ ] SSL ativo e verificado
- [ ] Google Business Profile atualizado com link do site
- [ ] Anúncio nas redes sociais do salão
- [ ] Monitoramento ativo 48h pós-lançamento

**Entregável:** Sistema live em produção, aprovado pela cliente 🎉

---

## Responsabilidades

| Área | Responsável |
|------|------------|
| Design / Identidade Visual | [Designer TBD] |
| Frontend | [Dev Frontend TBD] |
| Backend / API | [Dev Backend TBD] |
| DevOps / Deploy | [Dev Full-stack TBD] |
| SEO / Analytics | [Especialista TBD] |
| Conteúdo (textos, fotos) | **Cliente (salão)** |
| Aprovações e UAT | **Cliente (proprietária)** |

---

## Itens que o Cliente Precisa Fornecer

- [ ] Logotipo em alta resolução (SVG ou PNG transparente)
- [ ] Fotos do salão (mínimo 10, boa iluminação)
- [ ] Fotos dos profissionais (fundo neutro)
- [ ] Fotos de trabalhos (antes/depois)
- [ ] Lista completa de serviços com preços
- [ ] Horários de funcionamento
- [ ] Acesso ao Google Business Profile
- [ ] Domínio (ou autorização para registrar)
- [ ] Depoimentos de clientes (texto ou print)

---

## Orçamento Estimado de Infraestrutura (Mensal)

| Item | Custo estimado |
|------|---------------|
| Vercel Pro | ~R$ 100 |
| Railway (API + DB) | ~R$ 80 |
| Redis (Railway) | ~R$ 30 |
| Resend (e-mail) | Grátis até 3k/mês |
| WhatsApp API (Z-API) | ~R$ 150 |
| Cloudflare R2 (assets) | ~R$ 20 |
| Sentry (monitoring) | Grátis |
| **Total** | **~R$ 380/mês** |

> Nota: Plano básico com Hostinger VPS (~R$ 80/mês) é viável no início; migrar conforme crescimento.
