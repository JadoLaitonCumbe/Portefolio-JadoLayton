# Surdo VIP v0.10.1 — Security & Operational Remediation

**Canal:** pré-produção. **Decisão atual:** NO-GO para dados reais ou lançamento público até fechar todos os gates P0.

Antes de executar, leia `docs/SECURITY_REMEDIATION_V0.10.1.md`, `docs/PRIVACY_DATA_INVENTORY_AND_RETENTION.md` e `docs/PRODUCTION_GO_LIVE_GATES.md`. Configure segredos exclusivamente fora do Git. O arquivo `VERSION` é a fonte da versão de release.

# Surdo VIP v0.10.0 — Accessibility, Privacy & Offline Foundations

**Base de desenvolvimento oficial:** Surdo VIP v0.9.0 — Learning & Academy. A v0.10.0 acrescenta preferências e estrutura de acessibilidade, suporte a legendas/transcrições, privacidade e aprendizagem offline. É uma release de pré-produção, não certificação WCAG 2.2 AA.

## v0.10.0 — Accessibility, Privacy & Offline Foundations

- Link de salto, landmark principal, foco visível, tabs administrativas com teclado e gestão de foco no diálogo SOS.
- Preferências de tamanho de texto, alto contraste, espaçamento, legendas, velocidade de vídeo e alertas visuais.
- Campos de WebVTT e transcrição/descrição textual nos vídeos do dicionário.
- Consentimento/preferência de gravação claramente separado: a versão não ativa câmara nem grava.
- Pacote offline de cursos publicados e inscritos por língua gestual; sincronização idempotente de progresso com resolução de conflitos.
- Exportação e eliminação de progresso; remoção de conteúdo offline local.
- Revisão estática preliminar WCAG documentada, com testes manuais e piloto real pendentes.
- 55 testes backend aprovados.

**Auditoria e piloto:** consultar `docs/V0.10.0_ACCESSIBILITY_PRIVACY_OFFLINE.md` e `docs/DEAF_USER_TEACHER_PILOT_PROTOCOL.md`.

---

# Surdo VIP — histórico de versões

**Base de desenvolvimento oficial:** Surdo VIP v0.8.0 — Sign Language Library & Knowledge Engine. A v0.9.0 acrescenta a Academia sem substituir a biblioteca. Esta entrega é uma fundação de piloto e pré-produção; não é certificação de segurança nem declaração de SaaS comercial final.

## v0.9.0 — Learning & Academy

- Motor de trilhas por nível (iniciante/intermédio/avançado), língua gestual e tenant.
- Cursos temáticos: apresentações, saúde, educação, trabalho, atendimento, vocabulário profissional e geral.
- Lições ordenadas por posição, com conteúdo estruturado, duração estimada e língua gestual correspondente.
- Exercícios de reconhecimento com opções e gabarito mantido no servidor; o gabarito não é exposto no endpoint de lição.
- Exercícios de produção/prática com autoavaliação opcional e feedback de professor; sem classificação automática da produção gestual.
- Inscrição autónoma, atribuição de cursos por professor e acompanhamento apenas dos estudantes atribuídos.
- Progresso por lição, estado de conclusão, tempo de estudo, histórico individual, metas diárias/semanais e dashboard.
- Revisão espaçada com cartões associados a sinais/lições e agendamento adaptativo baseado na qualidade da recordação (0–5).
- Relatórios institucionais agregados por curso e língua, com supressão de taxas/indicadores de coortes pequenas.
- Preferência de língua gestual por utilizador; trilhas/cursos/lições/exercícios têm identidade linguística explícita e não são traduções intercambiáveis.
- Gestão de conteúdo por moderador/admin: criação e publicação de trilhas, cursos, lições e exercícios; auditoria de eventos.
- Migração aditiva das tabelas de aprendizagem e da preferência linguística do utilizador; conteúdo antigo da biblioteca preservado.

## v0.8.0 — Sign Language Library & Knowledge Engine

- Biblioteca de sinais com língua gestual, categoria, região/variante, contexto, exemplos, tags e referências a vídeos/ângulos alternativos.
- Pesquisa por palavra, descrição, categoria, contexto, região, tags e exemplos; filtros por língua/region/contexto.
- Estados editoriais pending/approved/rejected/archived e ferramentas de moderação.
- Favoritos sincronizados e listas pessoais com isolamento de utilizador/organização.
- Organizações consultam entradas globais aprovadas e conteúdo próprio; dados de outros tenants permanecem isolados.
- Vídeos por URL; media storage/upload não está implementado. Sinais seed permanecem exemplos provisórios, sem equivalências inventadas.


## Visão do produto

Surdo VIP pretende apoiar comunicação acessível para pessoas surdas e com dificuldades auditivas, pessoas ouvintes, instituições e eventos. A visão inclui Connect, SOS, dicionário de línguas gestuais, eventos/conferências, legendas e, futuramente, reconhecimento gestual. A tradução gestual automática ainda não está implementada.

## v0.7.2 — Security Hardening & Recovery

- Segredos TOTP ativos e pendentes cifrados com Fernet; chave de cifragem configurável e guard de produção.
- Migração de MFA legacy plaintext após login MFA bem-sucedido.
- 10 códigos de recuperação MFA, apresentados uma vez, armazenados como hashes e single-use.
- QR Code autenticado para configuração MFA; interface mostra QR e chave manual.
- Login MFA e fluxo de login por recovery code.
- Verificação de email e reset de password por token hashed, TTL e single-use; reset revoga sessões.
- SMTP STARTTLS e links com token no fragmento URL; produção exige verificação email.
- Rate limits adicionais, limitação de tokens por conta e métricas de eventos de segurança.
- Feed tenant-scoped de alertas de segurança e revisão de endpoints administrativos.
- Interface para guardar códigos de recuperação, email verificação, reset de palavra-passe e alertas.
- Testes de isolamento tenant reforçados.

## v0.7.1 — Administração institucional e segurança da conta

- Admin UI com áreas de Membros, Segurança, Auditoria e Papéis.
- Alterar papel, ativar/desativar membro, estado de MFA e eliminar conta com confirmação.
- Resumo de segurança da organização: membros ativos/desativados, cobertura MFA e administradores ativos.
- Visualização de eventos de auditoria e verificação da cadeia hash.
- Matriz de papéis/capacidades de referência.
- Área de segurança individual: ativação/desativação TOTP e gestão/revogação das sessões próprias.
- Endpoint autenticado `GET /api/v1/auth/security-status`.
- UI responsiva, estados acessíveis e feedback em português.
- Limitações restantes: permissões granulares com enforcement, revisão de segurança externa e validação em produção.

## v0.6.0 — base histórica incluída nesta versão

- Tenant/organização, onboarding e trial metadata de 30 dias.
- Dados e administração filtrados por organização (users, frases, dicionário e revisão).
- Resumo de tenant, plano, estado, features, limites e utilização.
- Convites de membros one-time, token guardado como hash e expiração 24h.
- Auditoria append-only com hash chain e endpoint de verificação.
- Sessões 12h por defeito.
- Ticket de sala de curta duração, room namespace por tenant; token bearer deixa de ir na URL na PWA.
- Guest rooms desativadas em produção; dicionário público mostra apenas conteúdos validados em modo production.
- Request ID, headers de segurança, latência, métricas Prometheus.
- Backup SQLite cifrado AES-256-GCM e restore com integrity_check.
- Stack piloto Linux: Caddy HTTPS, API, frontend Nginx, backup runner, Prometheus e Grafana.
- Release check, CI e documentação empresarial/comercial.

## Funcionalidades mantidas

- PWA Connect: mensagens, frases, histórico local, TTS/STT dependente do browser.
- SOS visual/voz; não contacta serviços de emergência.
- Dicionário com propostas e validação humana; conteúdo de exemplo provisório.
- Salas WebSocket, mensagens e alertas SOS.
- Flutter starter para preview manual de câmara; não faz reconhecimento.

## Windows: modo local/piloto

1. Instalar Docker Desktop.
2. Extrair ZIP para `C:\SurdoVIP`.
3. Abrir PowerShell nessa pasta.
4. `Set-ExecutionPolicy -Scope Process Bypass` (se o Windows bloquear scripts).
5. Executar `./start_windows.ps1`.
6. Abrir `http://localhost:5173`.

No modo local, a primeira conta da instalação recebe admin conforme `FIRST_USER_ADMIN=1`. **Não expor esta configuração na Internet.**

## Linux: stack piloto com HTTPS

1. Configurar DNS do domínio para o servidor.
2. `cd deploy && cp .env.production.example .env.production`.
3. Editar `.env.production`: DOMAIN, ALLOWED_ORIGINS, password Grafana, SMTP e chave MFA Fernet; substituir todos os valores de exemplo.
4. Gerar chave MFA Fernet: `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`; copiar para `MFA_ENCRYPTION_KEY` e manter backup secreto, estável e separado da base de dados.
5. Gerar chave backup base64 URL-safe de 32 bytes: `python -c "import secrets,base64;print(base64.urlsafe_b64encode(secrets.token_bytes(32)).decode())"`.
6. `chmod 600 .env.production && ./bootstrap_production.sh`.
7. Iniciar: `docker compose --env-file .env.production -f compose.production.yml up -d --build`.
8. Ver logs: `docker compose --env-file .env.production -f compose.production.yml logs -f`.
9. Aplicação em `https://DOMAIN`; Grafana localmente em `http://127.0.0.1:3000` via SSH tunnel.
10. Criar organização/admin usando email verificado. Trial de 30 dias é metadata; cobrança não está integrada.

Esta stack é single-node: uma API, SQLite, rate limiter e WebSocket em memória. Não replicar API nem aumentar workers.

## v0.9.0 API Learning & Academy

- `GET/PATCH /api/v1/learning/preferences` — consultar/definir língua gestual preferida.
- `GET /api/v1/learning/paths` e `GET /api/v1/learning/paths/{path_id}` — trilhas publicadas filtradas por língua e nível.
- `POST /api/v1/admin/learning/paths`, `GET /api/v1/admin/learning/paths`, `PATCH /api/v1/admin/learning/paths/{id}/status` — gestão de trilhas (moderador/admin).
- `POST /api/v1/admin/learning/paths/{path_id}/courses` e `PATCH /api/v1/admin/learning/courses/{id}/status` — gestão de cursos temáticos.
- `GET /api/v1/learning/courses/{id}` — detalhe e lições publicadas; `POST /api/v1/learning/courses/{id}/enroll` — inscrição.
- `POST /api/v1/admin/learning/courses/{id}/lessons`, `GET /api/v1/admin/learning/lessons/{id}`, `PATCH /api/v1/admin/learning/lessons/{id}/status` — criar, consultar e publicar/arquivar lições.
- `POST /api/v1/admin/learning/lessons/{id}/exercises`, `PATCH /api/v1/admin/learning/exercises/{id}/status` — criar e publicar/arquivar exercícios. Publicação respeita a ordem trilha → curso → lição → exercício.
- `GET /api/v1/learning/lessons/{id}` — conteúdo e exercícios sem gabarito.
- `POST /api/v1/learning/lessons/{id}/progress` — guardar progresso/conclusão.
- `POST /api/v1/learning/exercises/{id}/attempt` — submeter resposta; reconhecimento corrigido pelo servidor, prática fica pendente de revisão humana.
- `GET /api/v1/learning/dashboard`, `GET /api/v1/learning/history`, `GET/POST /api/v1/learning/goals` — progresso individual, histórico e metas.
- `GET /api/v1/learning/reviews/due`, `POST /api/v1/learning/reviews/cards`, `POST /api/v1/learning/reviews/{id}/submit` — revisão espaçada.
- `POST /api/v1/teacher/courses/{id}/assign`, `GET /api/v1/teacher/available-students`, `GET /api/v1/teacher/students`, `GET /api/v1/teacher/students/{id}/progress` — seleção de estudantes ativos da organização, atribuição e acompanhamento docente restrito.
- `POST /api/v1/teacher/attempts/{id}/feedback` — feedback humano a exercícios de prática.
- `GET /api/v1/teacher/learning/reports`, `GET /api/v1/admin/learning/reports` — relatórios agregados e com proteção para coortes pequenas.

Papéis: `teacher` é distinto de editor/moderator/admin; pode acompanhar apenas estudantes atribuídos. Conteúdo de aprendizagem é criado por `moderator` ou `admin`. As leituras de conteúdo respeitam `tenant_id`; catálogo da instalação (tenant 1) pode ser partilhado se publicado.

## v0.8.0 API da Biblioteca Gestual

- `GET /api/v1/dictionary` — pesquisa `search`, `category`, `sign_language`, `region`, `context`, `limit` e `offset`.
- `GET /api/v1/dictionary/{entry_id}` — detalhe de entrada.
- `POST /api/v1/dictionary` — proposta autenticada, inicialmente pendente.
- `PATCH /api/v1/dictionary/{entry_id}` — edição editorial por moderator/admin.
- `PATCH /api/v1/dictionary/{entry_id}/status` — estado pending/approved/rejected/archived.
- `POST /api/v1/dictionary/{entry_id}/review` — endpoint de compatibilidade para aprovar/retornar a pendente.
- `GET /api/v1/dictionary/favorites` e `PUT /api/v1/dictionary/{entry_id}/favorite` — favoritos por conta.
- `GET/POST /api/v1/dictionary/lists` — consultar/criar listas pessoais.
- `POST/DELETE /api/v1/dictionary/lists/{list_id}/entries/{entry_id}` — adicionar/remover entrada.
- `DELETE /api/v1/dictionary/lists/{list_id}` — eliminar lista própria.

Os membros de organizações pesquisam biblioteca global aprovada e entradas do seu tenant; favoritos/listas suportam entradas globais aprovadas e conteúdo da organização. Upload/armazenamento de vídeos não existe ainda; os vídeos são referências URL.

## v0.7.2 API de segurança e recuperação

- `GET /api/v1/auth/mfa/qr` — QR PNG autenticado e sem cache para MFA pendente.
- `POST /api/v1/auth/mfa/recovery` — login com password e código MFA recovery de uso único.
- `GET /api/v1/auth/mfa/recovery-status` — quantidade de códigos restantes.
- `POST /api/v1/auth/email-verification/request` / `confirm` — verificação email.
- `POST /api/v1/auth/password-reset/request` / `confirm` — redefinição segura de password.
- `GET /api/v1/admin/security/alerts` — eventos de segurança auditados, por tenant.

## v0.7.0 Security & institutional control APIs

- `POST /api/v1/auth/mfa/setup` — begin TOTP setup; returns secret and authenticator URI to authenticated user.
- `POST /api/v1/auth/mfa/verify` — confirm enrollment; revokes existing sessions.
- `POST /api/v1/auth/mfa/disable` — requires current TOTP; revokes sessions.
- `GET /api/v1/auth/sessions` — list own active sessions, marks current session.
- `DELETE /api/v1/auth/sessions/{session_id}` — revoke one own session.
- `PATCH /api/v1/admin/users/{identifier}/status` — tenant admin activates/deactivates member; last active admin protected.
- `GET /api/v1/admin/roles/permissions` — role-permission reference matrix (fine-grained enforcement is still future work).

For MFA-enabled accounts, login accepts `totp_code` with identifier/password; recovery login accepts one recovery code with identifier/password. Recovery codes are displayed only after MFA activation and must be stored offline/private. MFA secrets are encrypted at rest. Production needs stable key backup and SMTP/email verification.

## Endpoints

- `/health` — estado e versão.
- `/api/v1/tenants/register` — criar organização e admin.
- `/api/v1/tenant/summary` — plano/estado/limites/uso, admin da organização.
- `/api/v1/admin/invitations` — criar convite, admin.
- `/api/v1/auth/accept-invitation` — aceitar convite one-time.
- `/api/v1/admin/audit` e `/api/v1/admin/audit/verify` — auditoria.
- `/api/v1/rooms/ticket` — ticket temporário para WebSocket.
- `/metrics` — métricas Prometheus; não publicar diretamente.
- `/docs` — docs API apenas em development, desativado em production.

## Backup e restore

Backup runner cria backup SQLite consistente e cifrado localmente a cada 24h (retention 30d default). A chave fica no secret file `deploy/backup_key.txt`; guarde cópia segura fora do servidor. Restore manual:

```bash
SURDOVIP_BACKUP_KEY='KEY' python scripts/restore_sqlite.py backup.sqlite.aesgcm --target ./restore-test.sqlite
```

A cópia local não é off-site. Antes de produção comercial, configure armazenamento externo/imutável e restore drills.

## Testes e release

```bash
cd backend
python -m pytest -q
cd ..
python -m compileall -q backend/app scripts
node --check frontend/app.js
node --check frontend/jlc.js
python scripts/release_check.py
```

## Limitações que impedem escala SaaS e comercialização ampla

- SQLite single node; PostgreSQL migrations + RLS ainda não implementados.
- Rate limit em memória; Redis compartilhado pendente.
- WebSocket rooms em memória; Redis pub/sub e multi-instance pendentes.
- Aprendizagem online por API implementada em v0.9; sincronização offline de cursos, lições e tentativas ainda pendente.
- Permissões personalizadas por módulo: matriz de referência existente; enforcement granular ainda pendente.
- Convite devolve token para entrega manual; email/SMS pendente.
- Control plane de licenças, billing, gateway de pagamento, invoices e reconciliação pendentes.
- Object storage privado para media, consentimento e retention avançada pendentes.
- Offsite/immutable backup, tracing, alerting, load test e auditoria de segurança independente pendentes.
- Reconhecimento gestual, legendas AI, Flutter app completo e conferências multi-speaker ainda não implementados.

Leia `docs/PRODUCTION_COMMERCIAL_READINESS.md`, `docs/SIGEST_TO_SURDOVIP_ENTERPRISE_MAPPING.md` e `docs/COMMERCIAL_LAUNCH_CHECKLIST.md` antes de deploy público ou venda.

See `docs/V0.9.0_RELEASE_NOTES.md` and `docs/LEARNING_ACADEMY_GUIDE.md` for the learning engine, authoring, API, validation and limitations. See `docs/V0.8.0_RELEASE_NOTES.md` for the library and `docs/V0.7.2_RELEASE_NOTES.md` for security/recovery details.


### Modelos curriculares iniciais

Consulte `docs/ACADEMY_STARTER_CURRICULUM.md` para estruturas orientadoras de cursos de apresentações, saúde, educação, trabalho, atendimento e vocabulário profissional. São modelos pedagógicos; não contêm traduções gestuais fabricadas.
