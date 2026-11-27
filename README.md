# FinanceAi — Controle financeiro pessoal por conversa e áudio com IA

> **Repositório Vitrine (Case Study & Arquitetura)**  
> Este é o repositório público de apresentação do **FinanceAi**, um SaaS em produção ([usefinanceai.com.br](https://usefinanceai.com.br) | [app.usefinanceai.com.br](https://app.usefinanceai.com.br)).  
> Por tratar-se de um produto comercial ativo com usuários e cobrança reais, o código-fonte completo permanece em **repositório privado**. **Recrutadores e avaliadores técnicos** podem solicitar acesso temporário de leitura (`Read`) ou agendar um walkthrough ao vivo pelo código.

---

## Visão Geral

O **FinanceAi** substitui planilhas e formulários longos por uma interface de conversa e voz (estilo mensageiro). O usuário envia mensagens como *"Almoço 38 reais"*, *"Tênis 600 em 3x"* ou *"Netflix 55,90 todo dia 10"*, e a IA classifica categorias, gera parcelas mensais, agenda recorrências, calcula saldo e entrega diagnósticos financeiros em tempo real.

---

## Arquitetura do Sistema

```mermaid
flowchart LR
    U[Usuário Web / PWA iOS & Android] -->|HTTPS| C[Caddy Reverse Proxy]
    C -->|usefinanceai.com.br| L[Landing Page + SEO + Legal]
    C -->|app.usefinanceai.com.br| W[PWA Expo / React Native Web]
    C -->|api.usefinanceai.com.br| A[API FastAPI]
    A --> DB[(PostgreSQL + Alembic)]
    A --> IA[Groq LLM + Whisper PT-BR]
    IA -->|Fallback automático| GM[Gemini Flash Lite]
    A --> MP[Mercado Pago - Recorrente & Pix]
    A --> RS[Resend E-mail]
```

---

## Destaques de Engenharia

- **Pipeline de IA Resiliente (Groq + Fallback Gemini):**
  - Roteamento de intenções (`REGISTRAR_GASTO`, `REGISTRAR_GANHO`, `ATUALIZAR_SALDO`, `RESUMO_MES`, `ANALISE_FINANCEIRA`, `REGISTRAR_RECORRENCIA`, etc.) separado da extração estruturada em JSON.
  - Fallback automático para `gemini-flash-lite-latest` em caso de indisponibilidade do provedor principal.
  - Transcrição de voz via `whisper-large-v3-turbo` parametrizada para português brasileiro e formatação monetária.
- **Segurança Aplicada & LGPD:**
  - Autenticação com **JWT** (Access + Refresh Token), hash bcrypt e **Google OAuth**.
  - Proteção contra força bruta na recuperação de senha (bloqueio HTTP `429` após 5 tentativas inválidas).
  - Isolamento estrito de dados entre usuários (**anti-IDOR** em transações, parcelamentos e recorrências).
  - Rotas administrativas e de serviço protegidas por segredo compartilhado (`INTERNAL_API_KEY` com comparação em tempo constante) e lista de e-mails administradores (`ADMIN_EMAILS`).
  - Limite de upload de áudio (10 MB → `413`), `/docs` e `/openapi.json` desabilitados em produção e exclusão definitiva de conta e dados (LGPD).
- **Monetização & Observabilidade (`/admin`):**
  - Paywall de plano **Free** (30 mensagens/mês) vs. **FinanceAi Pro** (ilimitado + áudio + análise IA), integrado ao **Mercado Pago** (assinatura recorrente e Pix 30 dias via webhook).
  - Painel administrativo em produção com métricas em tempo real: assinantes Pro ativos, MRR estimado, taxa de churn, cadastros, acessos únicos (DAU/WAU/MAU), gráfico de 7 dias, gestão manual de planos e captura automática de erros HTTP `5xx` no banco.
- **Qualidade & CI/CD:**
  - Suíte automatizada em **`pytest`** (15 testes cobrindo autenticação, segurança, paywall, IDOR, LGPD, admin e validação de dados).
  - Deploy contínuo via **GitHub Actions** para **AWS EC2** com **Docker Compose**, **PostgreSQL**, migrações **Alembic** e **Caddy** com HTTPS automático.

---

## Stack Tecnológica

- **Backend:** Python 3.14, FastAPI, SQLAlchemy 2, PostgreSQL, Alembic, Pydantic, HTTPX, Groq SDK, Pytest.
- **Frontend / PWA:** Expo, Expo Router, React Native / React Native Web, TypeScript.
- **Infraestrutura & SEO:** Docker Compose, Caddy, AWS EC2, GitHub Actions, Open Graph, JSON-LD, Sitemap/Search Console.

---

## Capturas de Tela

> *(Adicione aqui 3 a 4 prints do app em `prints/`: Landing Page, Chat por voz/parcelamento, Dashboard financeiro e Painel Admin)*

```markdown
![Landing Page](prints/landing.png)
![Chat FinanceAi](prints/chat.png)
![Painel Admin](prints/admin.png)
```

---

## Contato & Acesso ao Código

- **Produto no ar:** [https://usefinanceai.com.br](https://usefinanceai.com.br)
- **GitHub:** [@Neto311](https://github.com/Neto311)
- **Contato:** `suporte@usefinanceai.com.br` *(solicite acesso de leitura ao repositório privado ou agende uma apresentação técnica)*
