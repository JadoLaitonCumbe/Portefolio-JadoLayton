# SiGest-JLC 10.0.0-ENTERPRISE — Enterprise SaaS Release

Plataforma de gestão escolar multi-escola, com backend PostgreSQL, portal web, cliente Windows offline-first, sincronização bidirecional, RBAC/ABAC, RLS, módulo financeiro e motor contabilístico. Esta versão é a referência única de release para o produto.


## Enterprise SaaS 10.0

- Super-Admin multi-tenant e control plane JLC-tech.
- Marketplace de módulos com ativação por escola.
- Billing automático mensal e histórico de faturas SaaS.
- API pública versionada com API keys por tenant.
- Webhooks por evento com segredo rotativo/armazenado por hash.
- Auditoria avançada com cadeia criptográfica de eventos.
- Camada de fatos para Data Warehouse/BI.
- Alertas inteligentes de operação e cobrança.
- Gestão de filiais.
- White-label por escola, incluindo domínio personalizado.

## Estado desta release

- **Versão canónica:** `10.0.0-ENTERPRISE` (ver `VERSION`).
- **Autenticação:** sem credenciais administrativas fixas no código; o seed de demonstração gera credenciais aleatórias apenas em desenvolvimento.
- **Autorização:** RBAC/ABAC centralizado em `server/authz.py` + `server/authz_service.py`; rotas legadas foram migradas para a ponte central `authorize_roles` e novas rotas devem usar permissões funcionais.
- **Multi-tenant:** PostgreSQL RLS com utilizador de aplicação sem `BYPASSRLS`.
- **Financeiro:** ledger de partidas dobradas, imutabilidade, cadeia de hashes e verificação de pagamentos.
- **Release:** caches Python, bytecode e componentes de referência/legado não fazem parte do pacote final.

## Validação desta entrega

- Suíte disponível no ambiente: **199 testes aprovados, 40 ignorados**.
- Os testes ignorados são os que exigem dependências/serviços externos, incluindo PostgreSQL real.
- A validação PostgreSQL foi preparada para execução automática em CI com serviço PostgreSQL; este ambiente de execução não possui servidor/cliente PostgreSQL instalado, portanto não é correto declarar os testes RLS/ledger como executados aqui.
- Antes de produção: executar `pytest -q tests/test_ledger_postgres.py tests/test_rls_postgres.py` com `TEST_PG_DSN` e validar migrações Alembic numa BD descartável.

## Estrutura de release

- `server/` — API, domínio, RBAC/ABAC, RLS e financeiro.
- `web/` — portal.
- `desktop/` — cliente Windows e sincronização.
- `deploy/` — composição e configuração de produção.
- `installer/` — instalador Windows.
- `scripts/` — backup, restore, entitlement e verificações de release.
- `docs/merged_reference/` — documentação de referência histórica consolidada; não é carregada pelo runtime.

## O que foi consolidado

### Núcleo escolar
- escolas e perfis de acesso;
- alunos, encarregados, professores, disciplinas e turmas;
- notas, boletins e assiduidade;
- mensalidades, dívidas, movimentos e recibos;
- relatórios e auditoria;
- portal e cliente Windows;
- armazenamento privado S3/MinIO.

### SaaS multi-escola
- Administrador Geral;
- registo autónomo de escolas;
- aprovação/bloqueio de escolas;
- planos/preço por aluno;
- faturação da assinatura SiGest;
- isolamento por `school_id`;
- UUIDs preservados do v6.

### Operações avançadas
- transferência entre escolas SiGest;
- histórico académico no destino;
- arquivo/conclusão de alunos;
- documentos PDF com código de validação;
- fotografia anual do aluno;
- repositório do professor;
- plano analítico;
- preparação para testes/defesas/exames;
- resultado automático de estudo sem alterar notas oficiais.

### Pagamentos
- intenção de pagamento do encarregado;
- validação do número registado na matrícula;
- endpoint de webhook assinado por HMAC;
- aplicação do pagamento à dívida/mensalidades;
- nenhum `confirm-test` é usado como fluxo de produção.

### Offline-first
- fila local no cliente Windows;
- push idempotente;
- sequência global atribuída pelo servidor por escola;
- pull incremental;
- operações CREATE/UPSERT/UPDATE para entidades suportadas.

## Segurança

A versão unificada inclui:

- JWT;
- controlo por função;
- rate limiting básico de login;
- bloqueio de escola por subscrição;
- validação de pertença da entidade à escola;
- auditoria;
- uploads com limite e extensão permitida;
- object storage privado com URLs temporárias;
- webhook de pagamento com HMAC;
- alteração obrigatória de senha para contas criadas pela Direção;
- migração sem troca dos UUIDs existentes.

**Importante:** antes de exposição pública deve ser feita revisão de segurança independente, testes de carga, testes de isolamento entre tenants e configuração real de M-Pesa/e-Mola/SMTP.

## Estrutura

```text
SiGest-JLC/
├── server/                 # FastAPI + SQLAlchemy
├── desktop/                # Cliente Windows + sincronização
├── web/                    # Portal web: portal.html + assets/ (app.js, app.css, logótipos)
├── deploy/                 # Docker Compose + Caddy + backups + Alembic
├── installer/              # Instalador Windows
├── licenciamento/          # Ferramentas de licenciamento
├── tests/                  # Validações automatizáveis
└── docs/                   # Documentação funcional e comercial
```

## Desenvolvimento local

1. Criar ambiente Python 3.13 e instalar `pip install -r server/requirements-dev.txt`.
2. `cp .env.example .env` (já vem com `ENVIRONMENT=development`, SQLite e `AUTO_CREATE_TABLES=true`).
3. Iniciar a partir da raiz do projeto:

```bash
uvicorn server.main:app --reload --env-file .env --host 127.0.0.1 --port 8000
```

4. Abrir http://127.0.0.1:8000 (interface) e http://127.0.0.1:8000/docs (API, só em desenvolvimento).
5. Testes: `python -m pytest tests` (os de integração usam SQLite temporário; MinIO não é necessário).

> Sem `ENVIRONMENT=development` a aplicação assume **produção** e recusa arrancar com `SECRET_KEY`
> ausente/fraca (< 32 caracteres). `AUTO_CREATE_TABLES` está desligado por defeito; em produção
> o esquema é gerido pelo Alembic.

## Produção

A produção usa:

`Internet → Caddy/HTTPS → FastAPI (API + interface web em / e /assets) → PostgreSQL + MinIO`

Procedimento:

```bash
cd deploy
cp .env.production.example .env      # preencher TODOS os segredos (SECRET_KEY: python -c "import secrets;print(secrets.token_urlsafe(64))")
./scripts/deploy.sh                  # build + migrações Alembic + arranque + estado
curl -fsS https://O-SEU-DOMINIO/health
```

O PostgreSQL e o MinIO não são expostos à Internet. A documentação interativa da API (`/docs`) fica desligada em produção.

## Login e código da escola

O nome de utilizador (por exemplo o código do aluno) só é único **dentro de cada escola**. No ecrã de
entrada basta o utilizador e a senha; se existirem contas iguais em escolas diferentes, o sistema pede
o **código da escola** (`ESC-…`, mostrado no registo e em *Definições*). O Administrador Geral entra sem código.

Contas criadas pela Direção/Secretaria têm senha temporária (mostrada uma única vez) e **têm de a alterar
no primeiro acesso**; o servidor bloqueia o resto da API até isso acontecer. Alterar a senha invalida as
sessões anteriores.

## Conta inicial do Administrador Geral

Configure no `.env`:

```text
PLATFORM_ADMIN_USER=admin
PLATFORM_ADMIN_PASSWORD=uma-senha-forte-e-unica
```

A aplicação cria a conta apenas se ela ainda não existir. Nunca coloque esta senha no código.

## Pagamentos

O endpoint de pagamento depende de um gateway real. Configure:

```text
PAYMENT_WEBHOOK_SECRET=segredo-longo
```

O SiGest fornece a camada de domínio e webhook assinado; a integração específica com M-Pesa/e-Mola deve usar as credenciais e documentação oficiais do fornecedor escolhido.

## Estado do projeto

Esta versão é a **base unificada de desenvolvimento/produção**, mas “pronto” não significa que credenciais de terceiros, domínio, VPS, conta M-Pesa, SMTP e certificados possam ser inventados dentro do ZIP. Esses componentes precisam ser configurados no ambiente real.

Antes da comercialização em escala, executar obrigatoriamente:

- testes de isolamento multi-tenant;
- testes de recuperação de backup;
- testes de carga;
- testes de sincronização com dois ou mais dispositivos offline;
- integração oficial de pagamentos;
- configuração SMTP;
- revisão de segurança;
- assinatura do instalador Windows;
- monitorização e alertas.

## Auditoria integral v8.3.1

Consultar `RELATORIO_AUDITORIA_CORRECAO_INTEGRAL_V8_3_1.md` para as correções, resultados e limitações. Nesta revisão, a suite disponível registou 27 testes aprovados e 2 ignorados; os testes de integração da API precisam de ser executados com as dependências instaladas. Esta cópia ainda requer validação com PostgreSQL e S3/MinIO antes de produção.


## Revisão R2 — plano de melhorias

Consultar `RELATORIO_AUDITORIA_CORRECOES_R2.md` e `docs/IMPLEMENTACAO_MODULOS_R2.md` para as alterações, variáveis de ambiente, migração e limitações. Esta revisão é candidata a testes de integração; não está certificada para produção nacional. Antes de arrancar, instalar as dependências e aplicar a migração Alembic `0003_school_modules_idempotency` em ambiente de teste.


## Revisão SiGest-JLC

Esta cópia mantém a base funcional v8.3.1 e adota **SiGest-JLC** como nome do produto na interface, API, cliente desktop, licenciamento e instalador. Foram removidos comentários de organização e comentários redundantes; mantiveram-se apenas notas curtas necessárias para explicar invariantes de segurança, transações, sincronização e operação.

Validação executada nesta revisão: **89 testes aprovados e 5 ignorados**; compilação de sintaxe de 43 ficheiros Python, verificação de sintaxe JavaScript e verificação `bash -n` dos scripts de shell aprovadas. Os testes ignorados dependem de `python-jose` e `passlib`, ausentes no ambiente desta execução. Instale `server/requirements-dev.txt` num ambiente com acesso ao índice de pacotes e repita `python -m pytest -q` para executar também os testes de integração HTTP.

Esta validação não substitui os testes de PostgreSQL/Alembic, Redis, MinIO/S3, gateway de pagamentos, recuperação real de backups, browser real e carga. O projeto **não está certificado para produção nem para escala nacional** até essas validações serem concluídas.


## Subscrição e controlo de acesso

O backend online usa autorização central do Administrador Geral, 30 dias de experiência, faturação por aluno ativo e até 24 horas de tolerância após o vencimento. Consulte `docs/LICENCIAMENTO_SUBSCRICAO.md` para regras, endpoints e limitações conhecidas. A confirmação automática M-Pesa/e-Mola e a integração do cliente desktop offline com autorização assinada ainda exigem implementação e testes antes de produção.


## Subscrição central do cliente desktop

O cliente desktop requer autorização central do SiGest-JLC antes do login local. A integração utiliza autorizações Ed25519 assinadas pelo servidor e cache offline limitado a 24 horas. Consulte `docs/LICENCIAMENTO_SUBSCRICAO.md` e `RELATORIO_INTEGRACAO_DESKTOP_SUBSCRICAO.md` para configurar o servidor e compilar o instalador. A chave privada de assinatura nunca deve ser distribuída com o cliente.


## Desktop 8.4.0 e sincronização híbrida

A versão 8.4.0 acrescenta download oficial protegido para Diretores de escolas autorizadas e a primeira camada de sincronização bidirecional entre Desktop e servidor. Consulte `RELATORIO_SINCRONIZACAO_BIDIRECIONAL_R1.md` para conhecer as entidades cobertas, os limites e as tarefas pendentes antes de produção.

## SiGest-JLC 10.1.0-OPERATIONAL
A camada Enterprise adiciona BI/Analytics, dashboards por perfil, centro de tarefas, gestão documental privada com S3/MinIO, campanhas de notificações multicanal via Celery, jobs, Prometheus/OpenTelemetry-ready observability e API versionada `/api/v1`. Aplicar a migration `0011_enterprise_platform` antes do uso em produção.


## SiGest-JLC 10.1 Operational
Fecha o ciclo operacional com pagamentos reais, cobrança recorrente, webhooks retry/DLQ, scheduler Celery Beat, provisioning SaaS, white-label/domínios, marketplace lifecycle, PostgreSQL Warehouse separado e observabilidade Prometheus/Grafana/OpenTelemetry.
