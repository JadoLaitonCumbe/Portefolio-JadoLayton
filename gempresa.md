# GEmpresa-JLC — Gestão Empresarial Híbrida

GEmpresa-JLC é uma plataforma de gestão empresarial híbrida da JLC-tech built with Python. It combines a web application for online access with a lightweight desktop prototype that can record basic financial movements locally and queue them for synchronization when an internet connection is available.

> **Project status:** Base nacional em evolução. It is not production-ready accounting software and has not been certified for legal, tax, or accounting compliance.

## Project goals

- Explore a web-based workflow for registering a company and signing in.
- Provide a basic dashboard for a company's financial movements.
- Record income and expense entries with amounts stored as integer cents.
- Prototype offline data entry in a desktop client using SQLite.
- Send queued desktop events to the server through an authenticated synchronization endpoint.
- Practice security, validation, tenant separation, testing, and operational tooling.

## Current features

- Company registration with pending approval, followed by administrator approval and web login.
- Session-based access to the dashboard, with server-side checks for blocked companies.
- Basic income/expense entry and a financial summary.
- A desktop prototype built with Tkinter and a local SQLite database.
- Device activation using a single-use, expiring activation code, atomic activation and device-token revocation.
- Authenticated event submission and change-feed retrieval through `/api/sync/push` and `/api/sync/pull` for financial transaction records.
- Device token storage through the operating-system credential vault (`keyring`) in the Desktop client.
- Platform administration, employee accounts, department and role foundations.
- Basic company scoping for stored transactions.
- CSRF protection for web forms, basic security headers, and process-local request throttling.
- A health endpoint at `/health`.
- Smoke tests, a SQLite backup script, and a small health-endpoint concurrency test.

Features are limited to what is currently implemented in this MVP. The Desktop now pushes queued financial events and pulls server-side financial transaction changes. It does not yet synchronize every ERP entity, and it does not provide a full conflict-resolution interface.

## Technology stack

- **Python 3.11+**
- **FastAPI** — web application and API
- **SQLite** — development/server database and local desktop storage
- **Jinja2** — HTML templates
- **Tkinter** — desktop user interface (usually included with Python on Windows)
- **pytest** and **HTTPX** — automated tests

## Repository structure

```text
gempresa_jlc/
├── app/
│   ├── main.py              # FastAPI routes and application logic
│   ├── db.py                # SQLite connection and schema initialization
│   ├── security.py          # Password, secret, activation and timestamp helpers
│   ├── templates/           # HTML pages
│   └── static/              # CSS and static assets
├── scripts/
│   ├── backup_sqlite.py     # Consistent SQLite backup utility
│   ├── backup_sqlite_encrypted.py # Optional encrypted backup utility
│   ├── restore_sqlite_encrypted.py # Integrity-checked restore utility
│   └── load_test.py         # Basic concurrent /health check
├── tests/
│   └── test_smoke.py        # Smoke and security-related tests
├── desktop_client.py        # Tkinter desktop/offline prototype
├── requirements.txt
├── requirements-r2.txt     # Optional PostgreSQL/Redis/Celery/crypto dependencies
├── .env.example
└── README.md
```

## Requirements

- Python 3.11 or newer
- `pip`
- Tkinter, if you want to run the desktop client (commonly bundled with Python for Windows; on some Linux distributions it must be installed separately)


## Testar no GitHub Codespaces (v2.5.0)

O repositório inclui `.devcontainer/devcontainer.json`. Ao criar um Codespace, o ambiente usa Python 3.11, instala `requirements.txt` e cria um `.env` privado com uma chave aleatória de desenvolvimento. O `.env` e a base SQLite ficam fora do Git através do `.gitignore`.

1. Envie o conteúdo desta pasta para um repositório GitHub (não envie `.env`, ficheiros `.db`, `.venv` ou credenciais).
2. No GitHub, abra o repositório e seleccione **Code → Codespaces → Create codespace on main** (ou escolha a branch de teste).
3. Aguarde a preparação inicial do ambiente.
4. No terminal do Codespace, execute:

```bash
.venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

5. Abra a porta **8000** no separador **Ports**. O encaminhamento está configurado como privado.
6. Teste a aplicação e a documentação da API em `/docs` (disponível em modo de desenvolvimento).
7. Para executar os testes automatizados:

```bash
.venv/bin/pytest -q
```

**Ambiente apenas para testes:** use dados fictícios. Não introduza dados reais de clientes ou funcionários. Não altere `APP_SECRET_KEY` depois de guardar segredos cifrados na base de dados. Faça backup antes de testar migrações ou actualizações. Não publique este Codespace na Internet nem o trate como ambiente de produção.

## Run the web application locally

### 1. Open the project folder

In a terminal, change to the `gempresa_jlc` directory — the folder containing `requirements.txt`.

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux/macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure the environment

Copy `.env.example` to `.env`.

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

**Linux/macOS**

```bash
cp .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Put the generated random value in `.env` as `APP_SECRET_KEY`. Use at least 32 characters and do not keep the example placeholder. Keep `.env` private and never commit it to GitHub.

The example also contains `DATABASE_PATH` and `APP_MODE`. For local development, `APP_MODE=development` is appropriate. Production deployment requires additional configuration and security work; do not expose this MVP directly to the public internet as-is.

### 5. Start the server

```bash
uvicorn app.main:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser. Register a test company and sign in. Interactive API documentation is enabled in development only, at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

## Run the desktop prototype

Keep the web server running, then open a second terminal in the project folder and run:

```bash
python desktop_client.py
```

For local testing, use `http://127.0.0.1:8000` as the server URL. Register a company in the web application, obtain the activation code from the application flow, and enter it in the desktop client. The desktop prototype stores movements in a local SQLite database and can submit queued entries when the server is reachable.

For a publicly hosted server, use an HTTPS URL. The desktop client intentionally only permits plain HTTP for localhost testing.

## Run tests

From the project folder, with the virtual environment activated:

```bash
pytest -q
```

## Optional operational scripts

### Create a SQLite backup

```bash
python scripts/backup_sqlite.py --source ./business_hybrid.db --dest ./backups
```

The backup is **not encrypted**. Store it in a protected location and do not publish it or commit it to a repository.

### Run the basic health-endpoint concurrency check

Start the server first, then run:

```bash
python scripts/load_test.py --url http://127.0.0.1:8000/health --requests 500 --concurrency 25
```

This only exercises `/health`; it is not a full load test and does not prove the system can support production traffic.

## Security notes

- Configure a strong, random `APP_SECRET_KEY` before starting the app.
- Never commit `.env`, database files, activation codes, device tokens, or real company/customer data.
- Use HTTPS/TLS for remote deployments.
- The current rate limiter is process-local and is not shared between multiple server instances.
- The desktop client's local settings and database require protection on the computer where they are stored.

## Known limitations and work still required

This repository is a prototype, not a production-ready or certified business/accounting platform. Before real-world deployment, it needs a security and architecture review, including at least:

- PostgreSQL or another production-grade database strategy, migrations, connection pooling, and concurrency testing.
- Multi-factor authentication, stronger account recovery, granular roles/permissions, and a shared rate limiter.
- A reviewed secret/token storage strategy for the desktop client.
- Complete two-way synchronization, conflict-resolution workflows, retry/recovery handling, and end-to-end offline tests.
- Encrypted backups, off-server copies, and verified restore drills.
- Comprehensive audit logging and authorization/isolation tests.
- Production deployment configuration, monitoring, error handling, and load tests for actual business workflows.
- Review of applicable Mozambican accounting, tax, privacy, and business requirements before using it for real financial records.

## Learning and portfolio use

This project can be presented as a personal software-development project demonstrating work on a Python/FastAPI application, SQLite persistence, a Tkinter desktop prototype, basic API authentication, offline event queuing, and automated smoke tests. Describe only the parts you personally implemented and can explain or demonstrate. Clearly label unfinished items as planned or in progress.

## License

No license is specified in this repository yet. Add a license file before allowing others to reuse or distribute the project.

---

## GEmpresa-JLC Hybrid R1.1–R1.4 (incremental ERP foundation)

This revision extends the original R1 without claiming that every ERP domain is already a finished accounting/ERP product.

### Implemented in this revision

- Company lifecycle: new registrations are `pending`; platform administrator can approve (`active`), block (`blocked`) or return them to pending.
- Platform administrator bootstrap through `ADMIN_USERNAME` and `ADMIN_PASSWORD` environment variables. The first admin is created only when no admin exists. Use a unique password of at least 16 characters and protect deployment secrets.
- Employee accounts with company-scoped email, department and role (`owner`, `admin`, `finance`, `hr`, `sales`, `operations`, `viewer`); employee login and server-side role checks on selected sensitive operations.
- Device activation protected by a database write lock (`BEGIN IMMEDIATE`), conditional one-time consumption, HTTPS requirement outside localhost and activation rate limiting.
- Company-scoped device listing and revocation. Revoked tokens cannot push or pull synchronization changes.
- Desktop device token is stored using the operating system credential vault through Python `keyring`, not in the local SQLite settings table. A working OS keyring backend is required; activation fails closed if the vault cannot save the token.
- Server change feed and Desktop pull for financial transactions, alongside existing Desktop push/idempotency. This is the first bidirectional transaction-sync slice, not yet a complete conflict-resolution engine for every ERP entity.
- Foundations for strategic plans, departments, employees, cash sessions, payable/receivable documents, customers, suppliers, products/stock, projects and synchronization change records.
- Finance exports in PDF and XLSX, plus basic cash open/close endpoints.
- Additional security regression tests.

### Run locally

1. Create a virtual environment and install `pip install -r requirements.txt`.
2. Copy `.env.example` to `.env`; set `APP_SECRET_KEY` to a cryptographically random value of at least 32 characters.
3. Set `ADMIN_USERNAME` and `ADMIN_PASSWORD` before the first startup to create the first platform administrator. Do not commit `.env`.
4. Start with `uvicorn app.main:app --reload`.
5. Use `POST /api/admin/login` with JSON username/password, then `GET /api/admin/companies` and `POST /api/admin/companies/{id}/status` with `{"status":"active"}` to approve a company.
6. Company users can manage devices at `GET /api/devices` and revoke one with `POST /api/devices/{device_id}/revoke`.
7. Run tests with `pytest -q`.

### ERP API foundations

- Strategy: `POST/GET /api/strategy/plans`
- Departments: `POST/GET /api/departments`
- Employees: `POST/GET /api/employees`, `POST /api/employee/login`
- Finance documents: `POST/GET /api/finance/documents` (`payable` / `receivable`)
- Cash: `POST /api/cash/open`, `POST /api/cash/{session_id}/close`
- CRM: `POST/GET /api/customers`
- Suppliers: `POST/GET /api/suppliers`
- Products/stock catalogue: `POST/GET /api/products`
- Projects: `POST/GET /api/projects`
- Reports: `GET /reports/finance.pdf`, `GET /reports/finance.xlsx`
- Device sync: `POST /api/sync/push`, `GET /api/sync/pull?device_id=...&after_id=...`

### Not yet production-complete (must not be represented as finished)

- PostgreSQL is not yet the active persistence backend; current schema and queries remain SQLite-specific. `requirements-r2.txt` contains optional R2 packages only.
- Redis-backed distributed rate limiting, Celery workers, distributed sessions, production observability and automated encrypted off-site backups are not yet wired into runtime.
- Full double-entry accounting, chart of accounts, tax compliance, payroll calculations, recruitment workflows, attendance, sales invoicing, purchase orders, marketing campaigns, legal/compliance registers, AI decision support, and comprehensive KPI dashboards remain future modules.
- The role model is an initial authorization layer; every future endpoint and object-level operation must receive an explicit permission policy and tests.
- Sync currently covers the financial transaction stream. Other entity types need versioned payload schemas, tombstones, conflict policies, retry/dead-letter handling and restore/replay tests before broad rollout.
- Load tests in the original project are smoke-level only; no capacity claim (including 5,000 businesses or thousands of concurrent users) is made by this revision.

### Deployment warning

Do not expose this SQLite MVP as a multi-tenant production service. Complete the PostgreSQL migration, distributed rate limits, backups/restore drills, monitoring, MFA for platform administrators, permission matrix, penetration testing and realistic load tests first.

Encrypted backup utilities (optional R2 dependency `cryptography`): generate a Fernet key once with `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`, store it outside the application host as `BACKUP_ENCRYPTION_KEY`, then run `python scripts/backup_sqlite_encrypted.py`. Restore only to a new destination with `python scripts/restore_sqlite_encrypted.py BACKUP.sqlite3.fernet RESTORED.sqlite3`. Keep the key separately; losing it makes backups unrecoverable. These scripts are not yet a scheduled off-site backup service.


## Evolução nacional — painel de Administração Geral e RBAC

- Abra `/admin` para aceder ao painel web do Administrador Geral (credenciais iniciais definidas por `ADMIN_USERNAME` e `ADMIN_PASSWORD` antes do primeiro arranque).
- O painel permite aprovar, colocar pendente ou bloquear empresas. O diretório administrativo suporta pesquisa e paginação através de `GET /api/admin/companies`.
- `GET /api/admin/overview` apresenta indicadores agregados de empresas, funcionários, dispositivos e movimentos.
- O registo empresarial recolhe província, distrito, setor e dimensão; o proprietário pode registar filiais em `POST /api/branches`.
- Os perfis empresariais incluem proprietário, administrador, diretor, financeiro, RH, vendas, compras, inventário, operações, marketing, funcionário e consulta. O proprietário/administrador configura exceções no painel `/empresa/permissoes`; a API de permissões também está disponível em `/api/permissions/roles` e exige CSRF.
- Redis é usado para rate limiting partilhado quando `REDIS_URL` está configurado. Em `APP_MODE=production`, Redis passa a ser obrigatório para as rotas protegidas por rate limiting.
- `GET /ready` é a verificação de prontidão; `/health` continua a ser a verificação básica de vida.

Leia `docs/ARQUITETURA_ESCALA_NACIONAL_MOZ.md` antes de qualquer implantação nacional. A aplicação ativa continua com SQLite. O SQL PostgreSQL em `migrations/postgresql/001_core.sql` e o ficheiro `deploy/docker-compose.infrastructure.yml` são referências de migração/infraestrutura e **não** significam que o backend já esteja ligado ao PostgreSQL ou pronto para alta disponibilidade.

## Release 1.1.0 — Smart Sales & Inventory

A versão 1.1.0 acrescenta Ponto de Venda web (`/vendas`), carrinho, pagamentos, descontos, baixa automática do stock, contas a receber para crédito/parciais, PDF comercial, histórico e resumo de vendas. Consulte `RELEASE_NOTES_v1.1.0.md` para endpoints e limitações.


## Release 1.2.0 — Advanced Inventory

A v1.2.0 amplia o módulo de stock (`/estoque`) com catálogo melhorado (categoria/código de barras), stock mínimo e alertas, movimentos manuais auditados, receção de lotes com validade, acompanhamento de lotes, dedução FIFO de lotes rastreados nas vendas, inventário físico com sessão e ajuste automático das diferenças, além de histórico recente. Consulte `RELEASE_NOTES_v1.2.0.md`.

## v1.4.0 — Business Intelligence & Reports

A versão 1.4.0 inclui um painel de Inteligência Empresarial em `/relatorios`, com filtros por período, KPIs, vendas diárias, produtos por faturação, métodos de pagamento, clientes devedores, despesas por categoria e alertas de stock mínimo. Os relatórios podem ser exportados para CSV e PDF. Indicadores de lucro e resultado são estimativas operacionais e não substituem contabilidade certificada.

## Release 1.6.0 — Notifications & Automation

- Central de alertas web em `/notificacoes` e feed JSON em `GET /api/notifications`.
- Alertas de stock mínimo, validade de lotes (30 dias e vencidos), contas financeiras vencidas, vendas e pagamentos.
- Scanner de alertas executado em background (intervalo via `NOTIFICATION_SCAN_INTERVAL_SECONDS`, default 1800s, mínimo 300s).
- Marcação de alertas como lidos, contagem no Dashboard e deduplicação por estado/fingerprint.
- Entrega opcional por SMTP e webhook; configure `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` e/ou `GEMPRESA_NOTIFICATION_WEBHOOK` no `.env`. O envio externo deve ser ativado em `/notificacoes`.
- WhatsApp requer endpoint/provedor/API de terceiros; nesta release é disponibilizado webhook genérico, não integração direta.
- Para instalação com múltiplos workers, mover o scanner para um scheduler/worker dedicado é recomendado.


## v1.7.0 — CRM & Compras
- Carteira CRM em `/crm` com segmentação, NUIT, contactos, código e limite de crédito registado.
- Gestão de compras em `/compras`: criar pedido, aprovar e receber mercadoria.
- Recepção de pedido aprovado incrementa stock e guarda histórico do preço pago.
- API: `/api/purchase-orders`, `/api/procurement/price-history`, `/api/customers`.
- Limites: crédito ainda não bloqueia vendas; venda POS ainda não guarda associação a cliente; não há recepção parcial nem RFQ nesta versão.

## Release 1.8.0 — Commercial Integration & Credit Control

- CRM now displays actual customer-linked POS history and purchased products.
- Credit and partial sales to customers are constrained by customer credit limits.
- Quotations support multi-item lines, price override, discounts, validity dates, notes and status tracking.
- Quotations UI: `/cotacoes`.
- APIs: `POST/GET /api/quotations`, `GET /api/quotations/{id}`, and `POST /api/quotations/{id}/status`.
- When a receivable generated from a POS sale is paid, the sale's paid amount/status is synchronized so credit-limit availability reflects repayments.

## Latest release — v1.9.0

Commercial Documents & Returns: accepted quotations can convert to sales; quotation PDF is available; returns and refunds are traceable; returned stock is restored, with tracked-lot returns quarantined pending inspection. New web page: `/devolucoes`. API endpoints include `POST /api/quotations/{id}/convert`, `GET /api/quotations/{id}/pdf`, `POST /api/sales/{id}/returns` and `GET /api/returns/sales`.

The generated PDFs are commercial documents and are **not fiscal certification**. Confirm applicable Mozambique tax/legal requirements before production deployment.

## v2.0.0 — Enterprise Multi-Branch
A versão 2.0.0 acrescenta a página `/empresa/filiais`, cadastro de armazéns por filial, consulta de saldo localizado e fluxo de transferência com despacho e recepção. Consulte `RELEASE_NOTES_v2.0.0.md` para os endpoints. O stock legado global ainda não foi convertido em stock por armazém; a migração de POS, vendas, compras e operações de stock será incremental.

## v2.1.0 — Advanced Analytics & Forecasting

- Dashboard analytics com receitas, despesas, saldo, vendas, cobranças, devoluções e stock baixo.
- Vendas mensais e top produtos por receita/margem estimada.
- Indicadores de transferências por filial.
- Estimativa simples de vendas do próximo mês pela média mensal histórica (não constitui previsão estatística avançada).
- API `GET /api/analytics/summary?months=6` e página `/analytics`.

## v2.1.0 — Advanced Analytics & Forecasting
A versão acrescenta a página `/analytics` e o resumo `GET /api/analytics/summary?months=6` com KPIs financeiros, vendas mensais, top produtos, devoluções, stock baixo, transferências e estimativa simples de vendas para o mês seguinte.

## v2.2.0 — Integration Hub & API Ecosystem

- Página `/integracoes` para gestão de API keys, webhooks, eventos e entregas.
- API de parceiros read-only com scopes: `GET /api/integrations/v1/company`, `/products` e `/sales`.
- API keys em Bearer, armazenamento hash, expiração e revogação.
- Webhooks HMAC-SHA256 para `sale.created`, `quotation.converted`, `purchase.received`, `stock.low` e `payment.received`.
- Segredos webhook cifrados com Fernet derivado de `APP_SECRET_KEY`; requer dependência `cryptography`.
- Logs e limitador 300 chamadas/minuto por key; Redis recomendado/necessário em produção conforme configuração de rate limit.
- CSRF e permissão `integrations.manage` nas alterações de gestão.
- Limitações: API externa read-only; webhooks síncronos sem retry durable/queue. Veja `RELEASE_NOTES_v2.2.0.md`.


## v2.3.0 — Enterprise Security & Identity

- MFA TOTP para login empresarial e login de funcionário; códigos de recuperação de uso único.
- Segredos TOTP cifrados em repouso; códigos de recuperação armazenados em hash.
- Configuração empresarial em `/empresa/seguranca`; funcionário configura o seu próprio MFA em `/empresa/mfa`.
- MFA é confirmado com código autenticador; desactivação exige senha e código actual.
- Timeout de sessão por inactividade (30 minutos) e máximo absoluto (8 horas). Configure `SESSION_IDLE_TIMEOUT_SECONDS` e `SESSION_ABSOLUTE_TIMEOUT_SECONDS` no ambiente.
- Recomendação: use HTTPS em produção, APP_SECRET_KEY forte e guarde recovery codes fora do computador de trabalho.
- Testes automatizados: 48.


## Workflow Engine & Advanced Automation — v2.4.0

- Motor de aprovações por etapas para compras, despesas, descontos, crédito e processos de RH.
- Regras configuráveis por tipo de processo, perfil aprovador, ordem, valor mínimo e prazo (SLA).
- Tarefas pendentes filtradas por perfil, decisões com observações e auditoria.
- Integração do fluxo de aprovação com pedidos de compra e obrigações financeiras associadas.
- Notificações de submissão, avanço de etapa, decisão e tarefas atrasadas; eventos webhook de workflow.
- Página de gestão em `/workflows`; APIs em `/api/workflows`.

As regras novas aplicam-se a novos pedidos. Aprovações históricas não são reescritas pela migração.


## v2.5.0 — Operational Integration & Workflow Builder

- Integração efectiva de aprovação de descontos positivos no POS: autorização ligada ao carrinho exacto e de utilização única.
- Aprovação de crédito quando a exposição projectada de um cliente ultrapassa o limite; validação repetida no checkout.
- Alterações de RH (`activate`, `deactivate`, `change_role`, `change_department`) aplicadas apenas após aprovação final.
- Delegações temporárias entre funcionários activos e elegíveis, com revogação e limite máximo de 180 dias.
- Regras por intervalo mínimo/máximo, SLA e perfil de escalonamento.
- Página `/workflows` ampliada e APIs operacionais POS/RH/delegações.
- Migração SQLite aditiva e compatível.
- 59 testes automatizados aprovados.

Consulte `RELEASE_NOTES_v2.5.0.md` e `docs/WORKFLOW_BUILDER_v2.5.0.md` para APIs, exemplos, actualização e limitações conhecidas.
