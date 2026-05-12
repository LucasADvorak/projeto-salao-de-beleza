# CONST.md — Constraints & Decisões Técnicas
## Sistema Digital Salão de Beleza

---

## 1. Restrições de Negócio

| Restrição | Descrição | Impacto |
|-----------|-----------|---------|
| Budget inicial | Investimento limitado da cliente | Stack open-source + tiers gratuitos priorizados |
| Time to market | Prototipo em < 1 semana | Uso de componentes prontos (shadcn/ui) |
| Operação sem TI | Cliente sem equipe técnica interna | Sistema deve ser autoexplicativo |
| Conectividade | Clientes em regiões com 4G lento | Lighthouse mobile ≥ 90 é mandatório |
| Idioma | Brasil apenas | pt-BR, fuso America/Sao_Paulo hardcoded |

---

## 2. Restrições Legais

### LGPD (Lei 13.709/2018)
- Dados de clientes não podem ser vendidos ou compartilhados com terceiros sem consentimento
- Titular pode solicitar exclusão de dados a qualquer momento
- Logs de acesso devem ser mantidos por mínimo 6 meses
- Política de Privacidade deve estar acessível antes do primeiro cadastro
- Uso de cookies de analytics requer banner de consentimento

### Obrigações antes do launch
- [ ] Política de Privacidade revisada por advogado
- [ ] Termos de Uso publicados
- [ ] Banner de cookies (LGPD-compliant)
- [ ] Formulário de exclusão de dados disponível

---

## 3. Decisões Arquiteturais (ADRs)

### ADR-001: Next.js como framework principal
**Decisão:** Usar Next.js 14 com App Router  
**Motivo:** SSR/SSG nativo para SEO, sem configuração extra. API Routes eliminam necessidade de servidor separado no MVP.  
**Trade-off:** Curva de aprendizado do App Router; workarounds para funcionalidades de Server Components com estado.

### ADR-002: PostgreSQL como banco principal
**Decisão:** PostgreSQL via Railway  
**Motivo:** Relacional (garante integridade de agendamentos), transações ACID para evitar double-booking, extensão pg_trgm para busca futura.  
**Trade-off:** Mais complexo que Firebase/Supabase, mas sem vendor lock-in.

### ADR-003: Sem app nativo no MVP
**Decisão:** PWA ao invés de app nativo  
**Motivo:** 80% do tráfego esperado é mobile web. PWA entrega experiência próxima do nativo sem custo de manutenção de app store.  
**Revisão:** Se demanda de app for validada após 3 meses de operação.

### ADR-004: WhatsApp como canal principal de notificação
**Decisão:** Integração Z-API ou Evolution API para WhatsApp  
**Motivo:** Penetração de 98% do WhatsApp no Brasil. Taxa de abertura de mensagem WhatsApp > 90% vs. e-mail ~20%.  
**Risco:** Meta pode alterar políticas de API a qualquer momento. Fallback obrigatório para e-mail + SMS.

### ADR-005: Sem pagamento no MVP
**Decisão:** Agendamento sem cobrança online no MVP  
**Motivo:** Aumenta atrito no onboarding. Salão prefere confirmar o pagamento presencialmente.  
**Revisão:** Adicionar sinal via Pix na v1.1 se no-show > 15%.

### ADR-006: Monorepo único
**Decisão:** Site público + dashboard admin + API em um único repositório Next.js  
**Motivo:** Equipe pequena, compartilhamento de tipos TypeScript, deploy simplificado.  
**Trade-off:** Build pode ficar lento; separar se team > 4 devs.

---

## 4. Constraints Técnicas

### Performance
- Nenhuma imagem sem lazy loading
- Fontes via `next/font` (sem FOUT)
- Componentes pesados (calendário, gráficos) com dynamic import + loading skeleton
- Queries ao banco sempre com `select` explícito (sem `SELECT *`)
- Índices obrigatórios: `appointments.date`, `appointments.professional_id`, `appointments.client_id`

### Segurança
- Nenhuma chave secreta no frontend ou em código commitado
- Todas as rotas admin protegidas no middleware Next.js
- Inputs sanitizados via Zod antes de chegar ao banco
- Rate limiting em `/api/appointments` e `/api/auth/login`
- Headers de segurança via next.config.js (CSP, X-Frame-Options)

### Acessibilidade
- Todos os formulários com labels associados (htmlFor)
- Contraste mínimo 4.5:1 (WCAG AA)
- Calendário de agendamento navegável por teclado
- Sem informação transmitida apenas por cor

---

## 5. Fora do Escopo (Bloqueado para v1)

Estes itens foram **explicitamente removidos** do MVP para garantir entrega no prazo:

| Feature | Motivo da Exclusão | Versão Prevista |
|---------|-------------------|----------------|
| App nativo iOS/Android | Custo e tempo de desenvolvimento | v2.0 |
| E-commerce (venda de produtos) | Complexidade fiscal (NFe, estoque) | v2.0 |
| Gestão de ponto dos funcionários | Escopo de RH fora do foco | v1.5 |
| Sistema de comissões | Integrações contábeis necessárias | v1.5 |
| Multi-unidade (franquias) | Arquitetura diferente (multi-tenant) | v3.0 |
| Chatbot de IA para agendamento | Custo de LLM + UX não validada | v2.0 |
| Integração com ERPs | Sem demanda validada | Backlog |

---

## 6. Convenções de Código

### Naming
```
Arquivos:   kebab-case          (booking-flow.tsx)
Componentes: PascalCase         (BookingFlow)
Funções:    camelCase           (getAvailableSlots)
Constantes: SCREAMING_SNAKE     (MAX_BOOKING_DAYS)
Tipos/Interfaces: PascalCase    (AppointmentStatus)
```

### Commits (Conventional Commits)
```
feat: adiciona confirmação por WhatsApp
fix: corrige sobreposição de horários simultâneos
chore: atualiza dependências
docs: adiciona JSDoc nos endpoints de analytics
```

### Branch strategy
```
main        → produção (protegida, requer PR)
develop     → staging (deploy automático)
feature/*   → novas funcionalidades
fix/*       → correções
```

---

## 7. Identidade Visual — Tokens Extraídos da Logo

Com base na logo enviada (inicial "R" dourada sobre fundo escuro):

```css
:root {
  /* Primária — Dourado */
  --color-gold-light:    #F5D580;
  --color-gold:          #C9A227;
  --color-gold-dark:     #8B6914;

  /* Secundária — Fundo escuro */
  --color-dark:          #1A1A1A;
  --color-dark-surface:  #242424;
  --color-dark-border:   #333333;

  /* Neutra */
  --color-white:         #FFFFFF;
  --color-gray-100:      #F5F5F5;
  --color-gray-500:      #888888;

  /* Tipografia */
  --font-heading:        'Playfair Display', serif;   /* elegância */
  --font-body:           'Inter', sans-serif;          /* legibilidade */

  /* Border radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 16px;
  --radius-full: 9999px;
}
```

### Paleta de Uso
| Uso | Cor |
|-----|-----|
| CTA principal | `--color-gold` |
| Hover de CTA | `--color-gold-dark` |
| Background hero | `--color-dark` |
| Texto sobre dark | `--color-white` |
| Texto secundário | `--color-gray-500` |
| Cards/superfícies | `--color-dark-surface` |
| Bordas | `--color-dark-border` |
| Background geral (claro) | `--color-gray-100` |
