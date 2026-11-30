# AGRO Smart Enterprise V3

Plataforma SaaS agropecuária para gestão de explorações, animais, dispositivos IoT, telemetria, alertas, automação, financeiro, subscrições e auditoria.

## Stack
- PHP 8.2+
- MySQL 8+/MariaDB compatível
- PDO + prepared statements
- HTML/CSS/JavaScript
- REST API para ESP32
- Sessões seguras + CSRF + RBAC + isolamento multi-tenant

## Instalação
1. Crie a base `agro_smart` e importe `database/schema.sql`.
2. Copie `.env.example` para `.env`.
3. Defina uma `APP_KEY` e `DEVICE_KEY_PEPPER` aleatórias e fortes.
4. Configure MySQL e HTTPS.
5. Gere um hash de administrador com `password_hash()` e use `database/first_admin.sql.example`.
6. Aponte o DocumentRoot do Apache para `public/`.
7. Configure os cron jobs em `cron/`.
8. Execute `tests/syntax.sh` antes do deploy.

## Segurança
- Segredos não são guardados no Git.
- Cada dispositivo IoT possui credencial individual.
- O servidor guarda somente o hash HMAC da credencial IoT.
- Todas as operações de utilizador passam por tenant + RBAC.
- Operações mutáveis da sessão usam CSRF.
- Login e endpoints IoT possuem rate limiting.
- Comandos físicos expiram e devem ser validados também pelo firmware.

## Produção
HTTPS, backups MySQL, monitorização de logs, restauração testada, firewall, atualização de PHP/MySQL e gestão segura de segredos são obrigatórios antes do go-live.

## IoT
Consulte `docs/API-IOT.md` para o contrato do ESP32.

## Login multi-tenant (Phase 1)

O login usa o **slug da organização**, além do email e palavra-passe, para evitar ambiguidades quando um email existe em mais de um tenant. O slug é o identificador definido em `tenants.slug`.

## Testes de segurança (Phase 2)
Execute os testes estáticos de segurança e sintaxe:
```sh
./tests/security-basics.sh
./tests/security-phase2.sh
```
A suite Phase 2 verifica sintaxe PHP, presença de filtros tenant nas consultas, validação de farm pertencente ao tenant, gates de RBAC/CSRF e limites básicos de comandos IoT. Estes são checks estáticos; testes dinâmicos com base de dados e cenários HTTP entre tenants continuam pendentes para ambiente com MySQL/MariaDB.

## Phase 3 — Production Operations

Production cycle, batch, event and daily record APIs and UI are available under `/production/`. Read `docs/PHASE-3-PRODUCTION.md` for schema additions, endpoint contracts, examples, and limitations. Run `tests/production-phase3.sh` for Phase 3 static checks.

## Phase 4 — Enterprise Traceability

Phase 4 introduces batch origin information, location tracking, transactional batch transfers, traceability timelines and CSV export. See `docs/PHASE-4-TRACEABILITY.md` and apply `database/migrations/004-traceability.sql` to an existing Phase 3 database (backup first).

## Phase 5 — IoT Enterprise

The IoT console at `/iot/` includes tenant-scoped device health, latest sensor values, telemetry history charts, and configurable alert rules. The alert evaluator is `cron/iot-alert-evaluator.php` and should be scheduled at one-minute intervals. Apply `database/migrations/005-iot-enterprise.sql` to existing Phase 4 installations; new installations use the updated `database/schema.sql`. See `docs/API-IOT.md` for endpoints, cron setup and safety notes.

## Phase 6 — Inventory & Procurement Enterprise

The inventory module adds tenant-scoped warehouses, suppliers, SKUs/catalogue, stock lots and expiries, FEFO issue/transfer, stock minimum alerts, purchase orders with partial receipts, and production-linked consumption with automatic cost calculation. See `docs/PHASE-6-INVENTORY.md` and migration `database/migrations/006-inventory-enterprise.sql`. Access the module at `/inventory/`.

## Phase 7 — Executive Analytics & Reporting

The `/reports/` workspace provides executive KPIs, production-resource/output charts, finance trends, cycle performance, low-stock signals and IoT/alert health. Filters include date range, farm and cycle; CSV export uses the same filter scope. The tenant-scoped API is `GET /api/analytics/executive.php`. See `docs/PHASE-7-ANALYTICS.md` and run `tests/phase7-analytics.sh`. The analytics is a reporting view over available records; it does not replace bookkeeping, and production event costs, daily expenses and stock-consumption costs are displayed separately to avoid careless double counting.

## Phase 8 — Enterprise Administration

Enterprise identity and access workspace: users/invitations, activation, disable/reactivate, custom roles, per-module permissions, farm scope, MFA/TOTP, sessions and device history, security policy, auth attempts, audit, access reviews, organization settings, and SSO readiness. New invite-activated accounts begin with no farm access until explicitly assigned; legacy accounts retain their prior all-farm scope until reviewed. See `docs/PHASE-8-ADMINISTRATION.md` and apply migration `007-enterprise-admin.sql` after 004–006.


## Phase 9 — Enterprise Integrations & Infrastructure

A Fase 9 acrescenta chaves API com escopos por módulo e herança das permissões do utilizador, webhooks HMAC com fila MySQL e repetição, email SMTP cifrado em fila, SSO OIDC com PKCE/RS256 e ligação persistente por issuer/subject, backups MySQL cifrados por blocos, sessões/rate limits partilhados, manutenção CLI e endpoints de health/readiness/Prometheus. Aplique `database/migrations/008-enterprise-integrations.sql` depois da migração 007. Consulte `docs/PHASE-9-INTEGRATIONS.md` para configuração, cron, contratos e limites reais. Execute `tests/phase9-integrations.sh`.

**Estado de compatibilidade:** o runtime usa MySQL/MariaDB; PostgreSQL ainda não é suportado. Redis é verificado por conectividade, mas a fila de trabalho continua em MySQL. Sessões em base de dados e rate limits partilhados são fundações para múltiplos nós, não uma instalação HA automática. Validação com MySQL, SMTP, OIDC, webhooks, mysqldump e infraestrutura real é obrigatória em staging antes da produção.

## Phase 10 — Enterprise Deployment & Production Readiness

Phase 10 adds deployment templates (`deployment/`), a PHP/runtime/secret preflight (`php scripts/preflight.php`), static readiness checks (`sh tests/phase10-readiness.sh`), and a regression runner (`sh tests/run-all.sh`) covering the available suites from Phases 1–10. See `docs/PHASE-10-READINESS.md` for staging workflow, migration order, deployment rollback and the production gate checklist. This phase does not claim live MySQL integration or production certification; validate on a provisioned staging environment before go-live.

## Fase 10 — validar ambiente e iniciar staging

Para validar deployment em Docker:

1. Instalar Docker Desktop (Windows/macOS) ou Docker Engine + Compose v2 (Linux) e iniciar o daemon.
2. No diretório raiz do projeto, executar `sh scripts/staging-up.sh` (Git Bash/WSL no Windows).
3. O script gera `.env` com segredos fortes e permissões restritas, constrói e inicia staging.
4. Aceder a `http://localhost:8080`, verificar `/api/health.php` e `/api/ready.php`.
5. Executar `sh tests/run-all.sh`; Docker smoke test fica explicitamente SKIP se Docker não estiver disponível.

Consulte `docs/PHASE-10-READINESS.md` para migrações, logs, segurança, reset de staging e checklist de produção.
