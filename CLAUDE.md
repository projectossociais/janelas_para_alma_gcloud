# Janelas Para a Alma — Guia de Desenvolvimento

> Este ficheiro é lido automaticamente pelo Claude Code sempre que alguém abre o projecto.
> É a fonte única das regras de desenvolvimento. Se uma regra aqui entrar em conflito com
> um hábito antigo do código, **esta regra ganha** — e o código antigo deve ser corrigido
> quando for tocado.

---

## 0. Este repositório é uma reescrita de infraestrutura — não um projecto novo

Este monorepo substitui o repositório antigo (`janelasparaalma`, mantido intacto como
arquivo/histórico). O produto, as páginas, os exercícios, as regras de negócio e as
lições aprendidas com bugs reais **mantêm-se** — só a infraestrutura por baixo muda:

| | Antigo | Aqui |
|---|---|---|
| Auth | Supabase Auth | Serviço próprio (`api/app/services/auth_service.py`), JWT próprio |
| Base de dados | Supabase Postgres + RLS | Postgres próprio (Neon em produção), sem RLS — autorização vive na API |
| Storage | Supabase Storage | Cloudflare R2 (compatível com S3) |
| Frontend | Vercel (build antigo, Lovable) | **Vercel** (conta e CI/CD próprios do projecto, domínio `janelasparaalma.com`) — reaproveitado deliberadamente, ver nota abaixo |
| Deploy do frontend | Vercel + Supabase cloud | Vercel, automático a cada push/merge em `main` |
| Deploy da API | Vercel + Supabase cloud | Container Docker no Render (`render.yaml`), automático a cada push/merge em `main` depois de o CI passar |

**Nota sobre o Vercel (decidido em 2026-09-13):** o frontend saiu do Vercel do projecto
antigo, mas **volta a usar o Vercel** — desta vez com conta e CI/CD próprios do Lukeny,
já ligados ao domínio `janelasparaalma.com`. Não é reverter a decisão da Sprint 0: a API,
a base de dados e o storage continuam inteiramente fora do Supabase. O que muda é só quem
serve o build estático — Cloud Run com um container NGINX próprio deixou de fazer sentido
quando já havia CI/CD pago e a funcionar no Vercel para exactamente essa função. Ver §2
para como isto preserva o cookie `httpOnly` de sessão (§3b) sem introduzir CORS a sério.

**Decisão explícita do dono do projecto: sem importação de dados de utilizadores do
Supabase.** Esta base de dados nasce vazia — não há migração de contas nem de hashes de
password a validar. O que se espelha é a **estrutura** (tabelas, colunas, tipos), extraída
de `supabase/migrations/*.sql` e `types.ts` do repositório antigo — não os dados.

Duas correcções deliberadas em relação ao esquema antigo, decididas ao arrancar do zero
em vez de arrastadas como dívida (ver `api/app/repositories/orm_models.py`):

1. **`utilizadores` funde identidade e perfil.** O Supabase tinha `auth.users` (gerido por
   eles) e `profiles` (nosso) como duas tabelas ligadas por FK 1:1. Sem Supabase Auth, essa
   separação deixou de ter razão de ser.
2. **`papel` é uma única coluna enum.** O projecto antigo tinha `profiles.papel` (texto) e
   `user_roles` (enum) como duas fontes paralelas — dívida conhecida, nunca corrigida.
   Ao começar do zero, a correcção certa é não a reproduzir. **Premium não é um papel:**
   é um estado de subscrição (`utilizadores.premium_ativo` + `premium_expira_em`),
   ortogonal ao `papel` — um `estrabico` pode ter Premium sem deixar de ser `estrabico`.
   Activado por `PremiumService` ao aprovar um pagamento (W-11); a validade é sempre
   verificada na leitura, não há job a desligar nada.

Foi também removida toda a integração específica do Lovable.dev (`src/lib/mcp/`,
`@lovable.dev/*`, `lovable-tagger`, a rota `/.lovable/oauth/consent`) — glue da IDE cloud
onde o projecto nasceu, sem função nenhuma fora dela, e responsável por um incidente real
(`mcpPlugin()` corrompia `supabase/functions/mcp/index.ts` silenciosamente em builds
locais). Ver histórico do repositório antigo se for preciso consultar o que fazia.

---

## 1. O que é este projecto

Plataforma angolana de saúde visual focada em estrabismo e ambliopia:

- **Rastreio ocular** por webcam (MediaPipe FaceMesh) — deteta sinais, encaminha para clínica
  **Rastreio completo com o motor próprio** (desde 2026-10-07; **publicado só para testes com
  voluntários**, por decisão do dono do projecto, antes de passar as fases V1 e V2 de
  `docs/MOTOR_ANALISE_RASTREIO.md`): rota `/rastreio-completo` (`pages/RastreioCompleto.tsx`),
  sem ligação nos menus, fora do sitemap, `noindex`, com o aviso "versão de teste". Os limiares
  são provisórios e não validados clinicamente: não o promover a rastreio oficial sem V1 e V2.
  Outra pessoa fotografa com a câmara de trás e a luz acesa
  (Android: câmara na página, `useCameraTraseira`; iPhone e o resto: câmara nativa por
  `<input capture>`). As fotografias são medidas **no telemóvel** (`lib/rastreio/analise/`,
  `lib/rastreio/captura/`) e libertadas da memória logo a seguir; só números seguem em
  `POST /rastreio-completo` (`RastreioCompletoService`). A **regra de decisão vive na API**
  (`ClassificacaoRastreioService`, limiares provisórios de 6 Δ, versão em `VERSAO_REGRA`):
  `encaminhar` / `sem_sinais` / `nao_mediu`. Aberto a convidados (resultado sem gravar); com
  sessão e consentimento grava em `screenings.diagnostico` `requer_avaliacao` / `normal` /
  **`inconclusivo`** (`nao_mediu`; desde 2026-10-07, sem migração: coluna de texto) — nunca
  "normal" sem medição fiável. O resultado (com os Δ medidos) mostra-se na própria página,
  no último passo: não passa pelo `ScannerResultados` nem tem PDF (desde a reversão do
  redesenho, 2026-10-09, a página usa o visual antigo). O `/scanner` e o
  `janelas-scanner-api` continuam a ser o rastreio em produção
- **Exercícios visuais sem webcam** (desde 2026-09-28) — testes de triagem e treinos de
  apoio feitos só com resposta do utilizador (toque, Sim/Não). **Nenhum exercício usa câmara
  nem MediaPipe** (o scanner é outro produto e continua a usá-los). **8, todos pagos** (desde
  2026-09-23). Os ids históricos mantêm-se (acesso e preços iguais), mas quatro mudaram de
  significado — `sessoes_exercicio.versao` separa as sessões antigas (1) das novas (2):
  antigo teste de 7 dias = `figure8` **Olhos de Palanca ao longe** (desde 2026-10-21: "E" a 3 m,
  a criança aponta e o adulto desliza o dedo; antes, anel de Landolt ao perto),
  `ambliopia` **Kianda** (desde 2026-10-21: sem óculos, por omissão,
  pesca com o olho forte tapado, em graus; com óculos 3D, jogo dicóptico; o Treino de Anéis
  saiu), `cerebro` **Fio de Missangas** (desde 2026-10-21; antes, Teste de Contraste),
  `relax` **Luz nos Olhos** (desde 2026-10-21; antes, Teste de Astigmatismo); só Premium =
  `estereopsia` **Desafio da Agulha** (desde 2026-10-21; com óculos 3D, o Teste de
  Estereopsia), `convergence` **Olho Mágico** (desde 2026-10-21: sem óculos, fusão
  livre; com óculos 3D, as Pontes de Fusão de 2026-10-20; antes, Treino de Convergência
  auto-declarado, "Vejo 1 / Vejo 2", em segundos), `sacadas-convergencia` **Pintar o
  Samakaka** (desde 2026-10-21; antes, Treino de Contraste em blocos),
  `flexibilidade-acomodativa` **Caderneta do Tapa-olho** (desde 2026-10-21; antes, Treino
  Perto e longe). Uma sessão antiga e uma nova com o mesmo id distinguem-se por
  `sinais.modo` (na acuidade, `sinais.ao_longe`): o histórico e o relatório mostram o nome do
  teste que gravou cada sessão (`nomeDaSessao`, `components/visao/rotulos.ts`). **Anéis e Convergência trocaram de grupo
  a 2026-09-29** (decisão do dono do projecto, `docs/ANALISE_EXERCICIOS.md`): o trial mostra
  o treino com mais valor e evidência; a Convergência é contra-indicada em parte do público
  (esotropia) e o resultado dela é auto-declarado. O Relaxamento deixou de ser exercício: é a pausa entre blocos dos treinos.
  É **triagem e treino de apoio, nunca diagnóstico** — todos os ecrãs mostram o aviso, e
  nenhum texto promete tratar, curar ou "fortalecer a musculatura". Base partilhada em
  `frontend/src/lib/visao/` (TypeScript puro, com testes) e `components/visao/`; ver §6.
  Perfil visual opcional em `utilizadores` (`px_por_mm`, `olho_mais_fraco`, `usa_oculos`,
  `faixa_etaria`); progresso e relatório imprimível (com resumo clínico de 90 dias) em
  `/exercicios/progresso` e `/exercicios/relatorio`. **Relatório para o médico por link
  temporário** (Fase B, 2026-09-29, decisão do dono do projecto: nunca envio automático): o
  pai cria em `/exercicios/relatorio` um link só de leitura (`POST /relatorios/partilhas`) e
  envia-o ele próprio; o médico abre `/relatorio-partilhado/:token` sem sessão
  (`GET /relatorios/partilhados/{token}`, `Cache-Control: no-store`, `noindex`). Tabela
  `partilhas_relatorio` guarda só o hash SHA-256 do token; vale 30 dias, é revogável, no
  máximo 5 activos por conta, e é revogada na anonimização (W-03). Mostra só o primeiro
  nome, olho mais fraco, óculos e os resultados dos últimos 90 dias — nunca email nem
  contactos (`PartilhaRelatorioService`)
- **Modelo de acesso** — Premium a 10.000 Kz/mês ou 100.000 Kz/ano (desde 2026-10-28; antes
  15.000 e 150.000; pagamento por transferência + comprovativo) dá os 8; o teste gratuito de
  **90 dias** (desde 2026-10-28; antes 7 dias e só os 4 base) também dá **os 8**
  (`utilizadores.trial_iniciado_em`/`trial_termina_em`, UTC). É iniciado pelo próprio
  utilizador, uma única vez por conta; os trials anteriores mantêm a data de fim (não houve
  migração), mas desbloqueiam os 8 até lá. O preço que a validação do comprovativo exige vem
  de `SUBSCRIPTION_PRICE_KZ` (variável `GCP_SUBSCRIPTION_PRICE_KZ` do GitHub Actions) e tem
  de bater com o preço mostrado no site. Regra
  única em `api/app/services/acesso_exercicios_service.py`; a API recusa com 403 sessões
  (`POST /sessoes-exercicio`) e vídeos (`GET /exercicios/{id}/video`) sem direito de acesso.
  O frontend (`AcessoExerciciosContext`) só espelha `GET /exercicios/acesso`. Os vídeos vivem
  num bucket R2 **privado** à parte (`r2_bucket_videos`), nunca no bucket público; o frontend
  não os usa (botão retirado em 2026-09-28), o endpoint mantém-se
- **Validação instantânea do pagamento Premium** (decidido pelo dono do projecto,
  2026-10-14) — no plano mensal, o utilizador envia o **PDF do comprovativo ou uma captura de
  ecrã** (PNG/JPEG/WebP) de um pagamento feito a partir de **qualquer banco angolano** (BAI,
  BFA, BIC, Atlântico, Sol, Standard Bank, Keve, Access, BNI, Caixa Geral) ou do Multicaixa
  Express, para a conta do projecto no BAI, e a API decide na hora
  (`ValidacaoComprovativoService`; texto em `comprovativo_texto.py`, PDF em
  `comprovativo_pdf.py`, imagens em `comprovativo_imagem.py`): tipo pelos bytes e hash,
  sinais de edição (/Producer de PDF, EXIF/XMP de imagem: Canva, Word, Photoshop, GIMP...),
  destinatário = conta oficial (`PAYMENT_DEST_*`: IBAN com ou sem `AO06`, NBA, número de conta,
  telefone Express ou nome), montante, número da operação, data (`PAYMENT_MAX_AGE_DAYS`) e
  estado. Imagens e PDFs sem texto (ou com texto invisível) são lidos por **OCR local**
  (Tesseract, `app/core/ocr.py`, instalado no Dockerfile e no CI — a captura nunca sai dos
  nossos servidores). Aprovado = +30 dias **somados** à validade actual, na mesma transacção
  que grava o comprovativo. Erro claro → rejeitado com o motivo; numa leitura por OCR, valor,
  destinatário e data errados vão para revisão em vez de rejeitar (o OCR pode ter lido mal);
  dúvida (layout novo, imagem desfocada, PDF regravado, campo ilegível, interbancária ainda
  "aceite/registada/em processamento", montante de mais de um mês; "registada com sucesso"
  numa transferência **dentro do mesmo banco** conta como liquidada — é como o BAI Directo
  escreve uma operação já feita, confirmado com um comprovativo real em 2026-10-15) → `revisao_manual` e notificação aos
  admins — nunca aprovado por omissão. Tabela `comprovativos_pagamento` (uma linha por
  tentativa); anti-replay por índices únicos **parciais** (SHA-256 e referência, `estado <>
  'rejeitado'`) e, para capturas, `hash_perceptual` (dHash): uma imagem quase igual a outra
  já usada só vai para revisão se o número da operação não se leu ou é quase igual — duas
  capturas legítimas do mesmo ecrã da app têm hashes quase iguais, por isso o hash sozinho
  nunca bloqueia. Ficheiros num bucket R2 **privado** (`r2_bucket_comprovativos`). **Limite
  conhecido:** ler o ficheiro não prova que o dinheiro entrou — um PDF ou uma captura forjados
  com cuidado passam; por isso os aprovados automáticos ficam em `/admin/comprovativos` para
  conferir no extracto e revogar (tira só os 30 dias desse comprovativo). Nos comprovativos do
  BAI Directo, o painel mostra a **CHAVE e o PIN** que o BAI imprime no documento, com atalho
  para "Validar Documentos" em bancobai.ao — a verificação oficial de que o documento é do banco
  (lidas do texto guardado, sem coluna própria; desaparecem com a anonimização), e
  `PAYMENT_AUTO_APROVACAO=false` / `PAYMENT_AUTO_APROVAR_IMAGENS=false` mandam tudo (ou só as
  imagens) para revisão manual; `PAYMENT_ACEITAR_INTERBANCARIO_PENDENTE=true` aprova uma
  interbancária "aceite" do próprio dia. O plano anual continua manual (`premium_requests`)
- **Comprovativos manuais no bucket privado** (2026-10-14) — os do plano anual, das doações e
  da loja do jogo também vão para `r2_bucket_comprovativos` quando está configurado:
  `comprovativo_url` passa a guardar a **chave** (`comprovativos/<uuid>.<ext>`), e um admin
  abre-o por `GET /admin/comprovativos-manuais/url` (URL assinado, curto). Linhas antigas com
  URL público continuam a abrir tal como estão (nenhum registo é reescrito; os ficheiros
  antigos continuam no bucket público). Sem o bucket configurado, fica o comportamento antigo
- **Rede de clínicas parceiras**, doações, programa de voluntariado, painel administrativo
- **Registo de parceiros (empresas)** (2026-11-10, pedido do dono do projecto) — página
  pública `/parceiros/registo` (`pages/RegistoParceiro.tsx`), aberta pelo botão "Registar a
  minha empresa" de `/parceiros` (as secções de benefícios e do convite passaram a ser
  visíveis a visitantes sem conta). Mostra os dados legais da sociedade (firma, NIF,
  matrícula 47643-26/261001, capital, objecto; **nunca** a morada da sede nem os sócios) e
  recolhe os da empresa candidata: denominação, NIF, tipo (lista fechada), representante,
  proposta e até 5 documentos (PDF/PNG/JPEG). Os documentos sobem directos ao R2
  **privado** (`r2_bucket_comprovativos`, prefixo `parcerias/`; sem o bucket não há upload,
  o registo segue sem documentos). `POST /parcerias/candidaturas`
  (`CandidaturaParceriaService`) grava em `candidaturas_parceria`, envia à caixa da equipa
  (`EMAIL_EQUIPA`) os dados com os documentos em anexo, e à empresa uma confirmação com um
  **comprovativo de registo em PDF** (`services/comprovativo_parceria.py`; diz que não é
  contrato). Os emails são melhor esforço; a gravação nunca se perde por causa deles. Uma
  chave fora de `parcerias/` é recusada (403): o bucket guarda comprovativos de pagamento de
  outras pessoas. Substituiu o formulário curto que ia por formsubmit.co (`PartnerDialog`,
  apagado). Ainda sem ecrã de admin: a equipa trata os pedidos pelo email. Logótipo da
  Olhar Alinhado no PDF: pôr o PNG em `api/app/assets/logo-olhar-alinhado.png` (sem ele sai
  o da plataforma)
- **Jogo "Inclusivamente"** (`frontend/src/pages/jogo/`, API `routers/jogo.py`) — quiz com
  economia virtual: moedas (ganhas a jogar) e diamantes. Saldo sempre decidido pela API
  (`JogoService`, `LojaJogoService`); o frontend só espelha em `CarteiraJogoContext`. A Loja
  de Diamantes (`/jogo-curiosidades/loja`) vende cada pacote de **duas formas**: por
  **moedas** (`POST /jogo/loja/compras` com `metodo_pagamento: "moedas"` — débito das
  moedas e crédito dos diamantes numa só instrução atómica, só com saldo; 402 sem ele) ou
  por **Kwanzas**, com o mesmo fluxo do Premium (não há gateway nem webhook no projecto):
  transferência + comprovativo no R2 → `POST /jogo/loja/pedidos` grava um pedido pendente
  em `pedidos_loja_jogo` (`tipo_item` diamantes | moedas; quantidade e preço copiados do
  catálogo) → um admin confirma o pagamento em `/admin/mensagens?tab=loja`
  (`POST /admin/jogo/pedidos-loja/{id}/aprovar`) e só aí a quantidade é creditada no saldo
  do tipo, na mesma transacção, uma única vez (409 à segunda). A **Loja de Moedas**
  (`/jogo-curiosidades/loja-moedas`, aberta pelas moedas da barra da carteira) vende Pilha /
  Saco / Baú (`PACOTES_MOEDAS`) só por este fluxo (`tipo_item: "moedas"`); moedas compradas
  não contam para `moedas_ganhas_total`. Os preços em Kz das moedas ficam sempre acima de
  0,25 Kz por moeda, para nunca sair mais barato comprar diamantes "às voltas" (teste em
  `test_loja_jogo_service.py`).
  **Bónus de assiduidade dos treinos** (desde 2026-09-29, decisão do dono do projecto,
  `docs/ANALISE_EXERCICIOS.md` Fase B): o primeiro treino que conta em cada dia de Luanda
  dá **100 moedas**, e cada 7 dias seguidos dão **5 diamantes** (`BonusAssiduidadeService`,
  constantes lá). Conta um dos 4 treinos, versão 2, com pelo menos 60 s activos e sem
  baixa atenção. Uma linha por (utilizador, dia) em `bonus_assiduidade_treino` com chave
  única; o registo e o crédito em `perfis_jogador` gravam-se na mesma transacção
  (`INSERT ... ON CONFLICT`), por isso pedidos em simultâneo creditam uma só vez. Vem na
  resposta de `POST /sessoes-exercicio` (`bonus`); uma falha no bónus nunca transforma a
  sessão gravada num erro. Não conta para `moedas_ganhas_total` (é dos treinos, não do jogo).
  `JOGO_PAGAMENTOS_SIMULADOS=true` (só `docker-compose.yml` de desenvolvimento; **nunca** em
  produção) faz os Kwanzas creditarem logo, sem comprovativo; sem a flag, esse crédito
  imediato em Kwanzas recusa com 501. O catálogo e os preços vivem só em
  `services/loja_jogo_service.py` (Kz aprovados pelo dono do projecto em 2026-09-24: 500 /
  1.250 / 3.000; moedas pedidas por ele no mesmo dia: 2.000 / 5.500 / 14.000; pacotes de
  moedas propostos a 350 / 1.000 / 2.500 Kz, a confirmar). **Tudo o que é do servidor exige sessão**
  (desde 2026-09-24): sem sessão, `/jogo/validar` revelava a resposta de qualquer pergunta
  e servia de oráculo. Convidados (e o site inglês) jogam só com a reserva local do
  frontend (`perguntasOffline*.ts`), **sem prémio**. Com sessão, a pergunta é entregue
  pela partida (`POST /jogo/partidas/atual/pergunta`, fica em `partidas_jogo.pergunta_atual_id`)
  e **só essa** se pode validar, ajudar ou comprar no Mercado. Pedir a pergunta é
  **idempotente**: sem corpo, devolve a que está por responder (um "Tentar novamente" nunca
  gasta nada — até 2026-09-24 o 2.º pedido trocava e o 3.º dava 409, bug real em produção);
  só `{"trocar": true}` gasta o "trocar pergunta". Nível vazio → seed em runtime, depois
  qualquer nível; 503 só sem pergunta nenhuma. **Ajudas:** 50:50, Opinião do Público e tempo esgotado têm
  endpoints próprios (`/jogo/ajudas/*`, `/jogo/tempo-esgotado`) que nunca avançam o progresso
  — nunca usar `/jogo/validar` com uma letra qualquer para descobrir a resposta (bug real
  corrigido em 2026-09-24).
  **Consultório** (ajuda paga; no código, endpoints e tabelas ainda "Mercado"/"vendedores"):
  quatro profissionais de saúde ocular com custo em diamantes e certeza base crescente.
  A certeza para a pergunta em curso é um modelo em `services/certeza_consultorio.py`:
  base + ajuste por **categoria** + ajuste por **faixa de patamar da partida** (1-5, 6-10,
  11-15) + variação de ±4 p.p. por hash SHA-256 de profissional+pergunta, com tectos por
  perfil e limites 30%-98% (nunca 100%). Estudante João: fundamentos e anatomia, cai muito
  no fim de jogo e em doenças; Enfermeira Marta: bónus constante em prevenção, estável até
  ao 10, cai no 11-15; Dr. Paulo: ciência ocular e patamares médios/altos, ligeira
  penalização em curiosidades; Dra. Helena: máximo em doenças no 11-15, mas ≤80% em estilo
  de vida nos patamares 1-3. Determinista — reabrir não "sorteia" outra certeza. De
  propósito, o frontend **não explica** a mecânica (sem "porquê", selo nem variação): só
  nome, profissão, frase e a barra de certeza.
  Bloqueados 4h por jogador após cada consulta — catálogo em
  `services/mercado_jogo_service.py`, bloqueio na tabela `bloqueios_vendedores_jogo`;
  débito e bloqueio gravados atomicamente (`MercadoJogoRepository.debitar_e_bloquear`).
  **Partidas** (tabela `partidas_jogo`, desde 2026-09-24; substitui a antiga coluna
  `perfis_jogador.patamar_em_curso`): com sessão, cada partida guarda no servidor os
  patamares superados, as vidas extra e as ajudas grátis usadas (uma de cada por partida).
  Ao errar ou esgotar o tempo, a resposta certa **não** é revelada — a partida fica
  `a_aguardar_decisao` e o jogador pode pagar uma **Vida Extra** (20 diamantes, máx. 2 por
  partida, constantes em `jogo_service.py`) para voltar a tentar a mesma pergunta sem a
  opção falhada. A resposta revela-se e o prémio paga-se (uma única vez, pelos patamares
  superados) em `POST /jogo/partidas/atual/terminar`. **Sequências:** cada 3 acertos
  seguidos dão diamantes (3 → 10, 6 → 20, 9 → 30... — `recompensa_sequencia` em
  `jogo_service.py`), creditados na mesma transacção que regista o acerto, até **60 por
  dia UTC** (`LIMITE_DIARIO_DIAMANTES_SEQUENCIA`, decisão do dono do projecto 2026-09-24;
  contador em `perfis_jogador.diamantes_sequencia_hoje`/`_dia`, linha bloqueada com
  `FOR UPDATE`) — no limite o marco celebra-se na mesma, mas não credita; errar volta a
  sequência a 0; recorde em `perfis_jogador.melhor_sequencia`. Transições condicionais e
  atómicas em `PartidaJogoRepository` (um acerto só conta se a pergunta ainda for a actual —
  a mesma resposta nunca conta duas vezes); no máximo uma partida aberta por utilizador
  (índice único parcial). **Sem som:** a música de fundo, os efeitos sonoros e o modal de
  Definições (⚙️) foram retirados em 2026-09-24 depois dos testes — não reintroduzir sem nova
  decisão. **Categorias e Perfil:** 6 categorias
  oficiais (lista fechada, `CATEGORIAS_PERGUNTA_JOGO` em `orm_models.py` + CHECK na base de
  dados; `curiosidades_visuais` é a de omissão) em `perguntas_jogo.categoria`, no seed
  e na reserva local (`perguntasOffline.ts`; o inglês herda pelo `id`). Respostas e acertos
  por categoria em `estatisticas_categoria_jogador` (upsert atómico na transacção da
  resposta). **Seed das 225 perguntas é automático** (desde 2026-09-24): fonte única em
  `api/app/repositories/reserva_perguntas_jogo.py` (só SQLAlchemy Core, sem ORM — uma
  migração não pode depender de `orm_models.py`), aplicada pela migração `e5b1c8d2a4f7` no
  `alembic upgrade head` do deploy (idempotente: insere as que faltam pelo texto exacto e
  acerta a categoria das existentes; o downgrade não apaga nada) e, como rede de segurança,
  por `JogoService.nova_pergunta` se um nível estiver vazio. Perguntas novas nessa lista só
  chegam à produção com uma migração nova que volte a chamar `semear_perguntas`.
  `scripts/seed_maciço_perguntas.py` fica só para correr à mão. Com sessão, um erro HTTP ao
  pedir a pergunta mostra "Tentar novamente" — só uma falha de rede cai na reserva local
  (cujos acertos não contam para o prémio). Nível do jogador pelos patamares superados no total
  (`perfis_jogador.patamares_superados_total`): 0-15 Iniciante, 16-45 Aprendiz, 46-90
  Conhecedor, 91-150 Especialista, 151+ Mestre da Visão (`estatisticas_jogador_service.py`,
  exposto em `GET /jogo/perfil/estatisticas`)
  **Multijogador Local** (desde 2026-11-10; `/jogo-curiosidades/local`, `pages/jogo/JogoLocal.tsx`):
  2 pessoas à vez no mesmo aparelho (só 2, decisão do dono do projecto: com mais, o ecrã
  do telemóvel ficava comprido demais). 5 rondas em que os dois respondem (ninguém é
  eliminado), dificuldade a subir, 100 pontos por acerto mais bónus de rapidez, 30 s por
  pergunta; empate = até 3 rondas de desempate,
  depois vitória partilhada. Turnos, pontos e empates são lógica pura em
  `frontend/src/lib/jogo/partidaLocal.ts`; **os nomes e os pontos nunca saem do aparelho**
  (nem se gravam). Com sessão (site português), a pergunta e a validação são do servidor
  (`routers/jogo_local.py`, `JogoLocalService`, tabela `partidas_locais_jogo`: uma em curso
  por conta, só a pergunta entregue se pode responder, nunca duas vezes) e a partida paga
  **moedas à conta do aparelho**: 10 por acerto de qualquer jogador, até 100 por partida, só
  com todas as rondas jogadas, e no máximo **400 por dia UTC** (prémios criados a pedido do
  dono do projecto, 2026-11-10; constantes em `jogo_local_service.py`; o tecto existe porque
  no mesmo aparelho uma pessoa pode jogar por todos). Sem diamantes. O crédito grava-se com
  a partida, uma única vez, com a linha do perfil bloqueada. Sem sessão, no site inglês, ou
  se o servidor não abrir a partida, joga-se com a reserva local **sem prémio**, e o ecrã
  diz isso.
  **Multijogador Online** (desde 2026-11-10; `/jogo-curiosidades/online`, `pages/jogo/JogoOnline.tsx`):
  duas pessoas, cada uma no seu aparelho, numa **sala por código** (6 caracteres; nunca
  emparelhamento com desconhecidos). Mesmo formato do local (5 rondas, 30 s, pontos por acerto e
  rapidez, até 3 desempates), mas os dois respondem à mesma pergunta ao mesmo tempo. Só com
  sessão e só no site português. Tudo é decidido pelo servidor (`routers/jogo_online.py`,
  `SalaJogoService`, tabelas `salas_jogo` e `jogadores_sala_jogo`): pergunta, prazo (relógio
  do servidor), pontos, vencedor e prémio; a resposta certa e a do adversário só saem com a
  ronda fechada. **Sem WebSockets:** cada aparelho pergunta pelo estado de 0,7 em 0,7 s em jogo
  (`GET /jogo/salas/{codigo}`, pelo `/api` do Vercel, com o cookie de sessão); não há relógio
  no servidor -- o estado avança quando um pedido chega, por funções puras aplicadas com a
  linha da sala bloqueada (`SalaJogoRepository.atualizar`, `FOR UPDATE`). Esse pedido é também
  o sinal de vida: 25 s sem ele, em jogo, é desistência (o outro ganha); sair também. Prémio
  por conta: 10 moedas por acerto próprio + 30 para o vencedor (15 a cada um na vitória
  partilhada), até **300 por dia UTC**; quem desiste não recebe, quem fica recebe só os
  acertos (constantes em `sala_jogo_service.py`, criadas a pedido do dono do projecto).
  **Fluidez (2026-11-10, depois do primeiro teste real):** o toque numa opção marca-a logo
  no ecrã, sem esperar pelo servidor, e um pedido de estado que se cruze com uma acção do
  jogador é deitado fora (`epoca` em `JogoOnline.tsx`) -- antes podia chegar com o estado
  antigo e desfazer a escolha até ao pedido seguinte.
  **Chat da sala só entre adultos, com filtros** (decisão do dono do projecto, 2026-11-10): só
  existe quando os **dois** jogadores são adultos -- `e_adulto`: `data_nascimento` no perfil
  com 18 anos feitos **e** `faixa_etaria` que não seja de criança (uma criança pode usar a
  conta do representante legal); sem data de nascimento não há chat. É uma declaração do
  próprio, não uma prova de idade. Cada mensagem passa por `services/filtro_chat.py`, que
  **recusa** (não mascara) palavrões e insultos (pt/en, também disfarçados), contactos (links,
  emails, telefones, @nomes, redes sociais) e pedidos de dados pessoais; máximo 200 caracteres,
  uma mensagem de 2 em 2 s e 40 por jogador e sala. "Denunciar" fecha o chat da sala para os
  dois, esconde as mensagens, regista em `denuncias_chat_jogo` e avisa os admins pelo sino; as
  mensagens (`mensagens_sala_jogo`) ficam guardadas para consulta e apagam-se na anonimização
  da conta (W-03). **Falta:** um ecrã de admin para ler as mensagens de uma sala denunciada
  (hoje só pela base de dados)

**Redesenho do frontend revertido (2026-10-09, decisão da equipa):** o redesenho da
Sprint 7 (PRs #134 a #150, `docs/REDESENHO_FRONTEND.md`) chegou a produção, mas a equipa
não gostou do resultado e o frontend voltou ao visual de 2026-10-06 (antes do PR #134).
Do redesenho ficou só o rastreio completo para voluntários, refeito no visual antigo. Os
documentos do redesenho (`REDESENHO_FRONTEND.md`, `SISTEMA_DESIGN.md`, `LAYOUTS.md`,
`MARCA.md`, `ESTRUTURA_SITE.md`) ficam como histórico — não retomar nem introduzir padrões
visuais novos sem nova decisão da equipa.

**Cabeçalho, capa e fundo branco (2026-11-08, decisão do dono do projecto):** um só
cabeçalho com menus suspensos (`lib/menuPrincipal.ts`, fonte única, com teste que garante
que todo o destino existe no mapa de rotas) e logótipo só com o nome completo. A capa da
página inicial (`components/inicio/HeroInicio.tsx`) é um carrossel em ecrã inteiro, uma
fotografia por criança, que muda a cada 5 s, com um véu azul suave por cima; "Doar Agora",
"Exercícios Visuais" e "Entrar" (só sem sessão) ficam sempre visíveis, e por cima deles os
seis números (`components/inicio/numerosCapa.ts`: valores do pitch deck do Desafio
Genial, da coordenação e do IONA (702 casos de estrabismo infantil em Julho-Dezembro de 2024, Jornal de Angola, 29-1-2025), com "+" nas contagens e sem o sinal "≈" (uma estimativa diz-se na
legenda); actualizam-se aí, sempre com fonte). **Todas as páginas têm fundo branco**, e os tokens do
tema em `index.css` (`--teal`, `--navy`, `--gold`, `--green`, `--primary`...) usam os valores
exactos da paleta da marca (`marca.*` em `tailwind.config.ts`) — não reintroduzir fundos
creme, cinzentos ou faixas azul-marinho de secção. Ficam de fora, por agora, os cabeçalhos
com fotografia e véu escuro de algumas páginas e as cores da marca da Optioptika no portal.

**Pesquisa do site (a lupa do cabeçalho, refeita a 2026-11-10):** o índice deixou de ser uma
lista escrita à mão no `Navbar` e passou a ser gerado (`lib/pesquisa/indiceSite.ts`): páginas
do mapa de rotas com o título e a descrição de `seo.*`, o texto das páginas (secções de
tradução), destinos do menu com âncora, perguntas da FAQ e, pela API, publicações e clínicas.
Uma página nova no mapa de rotas tem de entrar em `PAGINAS` ou em `FORA_DA_PESQUISA` (há teste);
o `/rastreio-completo` fica de fora de propósito. Motor em `lib/pesquisa/procurar.ts` (sem
acentos, plurais, um erro de letra, ordenação por relevância), painel em
`components/PesquisaSite.tsx` (Ctrl/Cmd+K, setas e Enter). Sinónimos em `Pesquisa.palavras.*`.

**Blog e números de impacto (2026-11-10):** as publicações (`/publicacoes`) contam
visualizações (`publicacoes.visualizacoes`, `POST /publicacoes/{slug}/visualizacoes`, uma
por separador do browser) e aceitam "Gosto" com sessão (`gostos_publicacao`, chave composta:
uma conta, um gosto). A página inicial mostra números reais da base de dados em
`GET /impacto/numeros` (rastreios, sessões de treino, encaminhamentos). A doação mensal é a
do fluxo em três passos de `POST /doacoes/financeiro` (`frequencia`), sem tabela própria.

Público-alvo inclui **crianças**. Todo o tratamento de dados deve assumir isso.

Idioma do produto e do código: **português (pt-PT)**. Nomes de colunas, rotas e variáveis
de domínio em português. Não introduzir inglês em nomes de domínio novos.

---

## 2. Arquitectura

```
BROWSER (React + Vite + TS)
   │
   └─→ VERCEL ── serve o build estático em janelasparaalma.com, deploy automático
         │        (rewrite estático em vercel.json, sem servidor nosso pelo meio)
         │
         └─→ /api/* ──→ API PRÓPRIA (FastAPI, container, Render)   
                            │
                            ├─→ Postgres próprio (Neon)           dados, tudo
                            ├─→ Cloudflare R2                      ficheiros (avatares, etc.)
                            └─→ Auth próprio (JWT, argon2)         login, identidade
```

**Não há RLS.** Sem Supabase, não há `auth.uid()` a chegar ao Postgres. Consequência
directa: a fronteira de autorização é inteiramente a API — não existe "acesso directo
seguro" ao Postgres a partir do browser, porque essa segurança dependia do RLS que já não
existe. Isto simplifica a regra de ouro da secção seguinte.

Localmente: `docker-compose.yml` sobe só `db` + `api` — o frontend não tem container
próprio (ver nota do Vercel em §0). Para desenvolvimento do dia-a-dia do frontend,
`npm run dev` dentro de `frontend/` continua a ser o caminho — mais rápido, com hot
reload real, e o proxy do Vite já reencaminha `/api/*` tal como o Vercel faz em produção.
A base local nasce vazia: depois do primeiro `docker compose up`, correr
`docker compose exec api python -m alembic upgrade head` e, para ter uma clínica com
horários e uma conta de teste confirmada, `docker compose exec api python -m
scripts.dados_teste_locais` (recusa correr fora da base local). Para testar no telemóvel
com câmara (exige https), encaminhar a porta 8080 no VS Code como pública (o
`vite.config.ts` aceita os endereços `*.devtunnels.ms`) e servir com `npm run telemovel`
em vez de `npm run dev`: o modo de desenvolvimento pelo túnel é lento demais (centenas de
módulos sem compressão); o `telemovel` compila e serve como em produção, com o mesmo
encaminhamento de `/api/*`. Um IP da rede (`http://192.168…`) não serve: sem https, o
browser esconde a câmara.

O browser fala **sempre com `/api/*` na mesma origem** — nunca com um URL absoluto da
API. Em dev (`npm run dev`) o proxy do Vite (`vite.config.ts`) reencaminha `/api/*` para
`http://localhost:8000`. Em produção, `frontend/vercel.json` faz o mesmo por um
`rewrite` (proxy do lado do Vercel, não um redirect — o browser nunca vê o domínio da
API): `/api/*` → o URL público `https://` do serviço da API no Render. Esse URL só se
conhece depois do primeiro deploy da API, tal como acontecia antes com o `API_URL` do
NGINX — só que agora fica escrito directamente em `vercel.json` (não há `envsubst`: o
Vercel não passa uma variável de ambiente para dentro do ficheiro de rewrites, o valor
tem de estar commitado). Nada de URL de API baked no *bundle* JS; `VITE_API_URL` só
existe para apontar o `npm run dev` a uma API remota. É esta partilha de origem —
mantida pelo rewrite do Vercel exactamente como antes pelo NGINX — que torna o cookie
`httpOnly` de sessão viável (§3b) sem CORS a sério; o CORS na API (`frontend_origins`)
fica só como rede de segurança para pedidos verdadeiramente cross-origin.

**App nativa (Google Play / App Store, preparada a 2026-10-30, ainda não publicada):**
Capacitor (`frontend/capacitor.config.ts`, projectos em `frontend/android` e
`frontend/ios`). A app abre o site publicado (`server.url`), nunca uma cópia do build —
assim `/api/*` continua na mesma origem e o cookie de sessão funciona; deploys do Vercel
chegam à app sem nova versão nas lojas. O site sabe que está na app por
`estaNaAppNativa()` (`lib/appNativa.ts`); lá dentro não há login com Google. **Na app, o
Premium e os diamantes/moedas compram-se pela App Store / Google Play** (decisão do dono
do projecto, 2026-10-30 — as lojas não aceitam transferência + comprovativo para
produtos digitais): `lib/comprasLoja.ts` (SDK do RevenueCat, `app_user_id` = id da
conta), `PremiumNaApp` e `BotaoCompraNaLoja`; no site nada muda. **Quem credita é só a
API**, pelo webhook `POST /webhooks/revenuecat` (segredo `REVENUECAT_WEBHOOK_SEGREDO` no
`Authorization`, mesma regra de §4.8) e `CompraLojaService`: uma linha por transacção da
loja em `compras_loja` (índice único: nunca aplica duas vezes), Premium = período pago
somado à validade actual (tecto de 35 dias por transacção), diamantes/moedas do catálogo
da loja do jogo, reembolso tira só o que essa compra deu, sandbox conta (o revisor da
Apple compra assim). Os ids dos produtos são iguais nas lojas e no código; os preços
vivem só nas consolas das lojas. A app só celebra quando a API já mostra a compra
(`esperarPelaApi`). Passos, custos e privacidade em `docs/APP_LOJAS.md`.

**Produção da API: Render + Neon (desde Dezembro de 2026).** A API e a base de dados
estiveram no Google Cloud (Cloud Run + Cloud SQL) até acabar o crédito gratuito dessa
conta; a mudança foi só de alojamento, sem alterar código nem dados. Hoje:

- **API:** serviço `jpa-api` no Render, região Frankfurt, definido em `render.yaml` na
  raiz do repositório (a mesma imagem de `infra/docker/api.Dockerfile`). As variáveis
  secretas vivem no painel do Render, nunca no ficheiro.
- **Base de dados:** projecto `JPA` na Neon, Postgres 16, região Frankfurt (a mesma
  cidade da API). Plano grátis: **100 horas de computação por mês**; a base adormece sem
  pedidos e acorda no seguinte. Por isso `/saude` não toca na base de dados, e nada deve
  passar a consultá-la em ciclo sem necessidade. Os dados ficam na Europa.
- **Deploy automático** (decisão do dono do projecto, 2026-09-15, mantida): o Render
  publica cada commit de `main`, mas só depois de o CI do GitHub passar nesse commit
  (`autoDeployTrigger: checksPass`). Antes de a versão nova servir pedidos corre
  `python -m alembic upgrade head` (`preDeployCommand`); se a migração falhar, a versão
  antiga continua no ar. Ver §9 e §10.
- **Tarefas diárias:** `.github/workflows/tarefas-agendadas.yml` (§4.8).

Os scripts de `infra/gcloud/` ficam só como histórico do alojamento anterior: já não são
o caminho de deploy e não devem ser corridos contra a produção.

---

## 3. Regra de ouro: onde vive cada lógica

> **Pergunta a fazer sempre: "o utilizador podia mentir sobre isto?"**
> Se sim → é lógica de negócio, vive num `service` da API, com teste.
> Se não → é só leitura/gravação simples, o router chama o repository directamente.

Sem RLS, **tudo passa pela API** — a distinção que existia no projecto antigo entre "vai
directo ao Supabase" e "passa pela API" não se aplica aqui. A distinção que continua a
importar é dentro da própria API:

| Fica num `router` fino, direto ao repository | Exige um `service` com regras e testes |
|---|---|
| Ler o meu perfil | Confirmar um pagamento |
| Ler o meu histórico de sessões | Activar/revogar acesso Premium |
| Gravar uma sessão de exercício | Calcular o diagnóstico do scanner |
| Ler banners e conteúdo público | Processar encomendas, decidir candidaturas |

Se houver dúvida sobre onde algo pertence, **pertence a um `service`, com teste primeiro**.

---

## 4. Segurança — regras não negociáveis

O projecto antigo já teve um incidente real: a tabela `scanner_analyses` esteve acessível
publicamente (RLS desligada apesar de existirem políticas). Aqui não há RLS para desligar
por engano — mas a lição generaliza: **nunca assumir que uma camada de protecção está
activa; verificar e testar isso explicitamente.**

1. **Toda a autorização é explícita e testada na API.** Um endpoint que lê ou escreve dados
   de um utilizador confirma sempre que o `utilizador_id` do JWT é o dono do recurso (ou que
   quem pede tem `papel == admin`) — nunca confiar num id vindo do corpo do pedido.
2. **Password: sempre com hash (argon2), nunca texto simples, nem em log.** Ver
   `api/app/core/security.py`.
3. **JWT: access token de vida curta, refresh token separado.** Nunca um token só, de vida
   longa, a fazer os dois papéis.
3b. **A sessão viaja em cookies `httpOnly`, nunca no corpo JSON nem em `localStorage`.**
   Decisão da Sprint 1, possível porque o NGINX já faz proxy de `/api/*` (frontend e API
   partilham origem aos olhos do browser). Um token que o JavaScript nunca consegue ler
   não pode ser roubado por XSS — relevante com público infantil. Ver
   `api/app/routers/auth.py`.
3c. **Um papel que o utilizador escolhe para si próprio (registo) é validado no schema
   Pydantic contra uma lista fechada de papéis permitidos** (`PAPEIS_AUTO_REGISTAVEIS` em
   `schemas/auth.py`) — nunca confiar que a interface (`<Select>`) é o único caminho para
   chegar ao endpoint. Um pedido forjado a enviar `papel: "admin"` tem de ser rejeitado
   pela API, não só escondido no formulário.
4. **Nunca guardar fotografias do scanner a longo prazo.** Processar → extrair medições →
   descartar a imagem. São imagens faciais de crianças: não guardar é sempre mais
   defensável do que guardar bem.
4b. **Ficheiros que o utilizador envia (avatar) vão directos ao R2, nunca através da API.**
   A API só assina um URL de `PUT` temporário (`repositories/storage.py` +
   `services/upload_service.py`); o browser envia os bytes ao R2 e depois pede à API para
   confirmar. A API valida que a chave a confirmar pertence ao próprio utilizador
   (`avatares/{utilizador_id}/...`) antes de a gravar. Menos uma cópia de imagens de
   crianças a passar pelos nossos servidores e logs. Excepção deliberada: o comprovativo
   de pagamento validado automaticamente (PDF ou captura de ecrã) também sobe directo ao R2,
   mas a API **lê-o de volta** (`R2ComprovativosStorage.ler_bytes`) — a validação é sobre o
   conteúdo do ficheiro, e o OCR corre localmente. Nunca uma imagem facial; nunca o bucket
   público. **Comprovativos de pagamento (todos) nunca no bucket público** quando
   `r2_bucket_comprovativos` existe — têm o nome e a conta de quem pagou.
5. **Nunca escrever segredos no frontend nem os comitar em `.env`.** O repositório antigo
   teve `.env` rastreado em `main` durante meses (chave pública do Supabase — não crítico
   por ser uma chave `anon`, mas errado de qualquer forma). Este repositório nasce com
   `.env` no `.gitignore` desde o primeiro commit — não repetir esse erro.
6. **Nunca correr `docker compose` de produção com os segredos de desenvolvimento.** Os
   valores em `docker-compose.yml` e `.env.example` são só para local.
7. **Eliminação de conta é anonimização, nunca `DELETE` da linha (W-03, 2026-09-28).**
   `utilizadores` tem `ON DELETE CASCADE` de tabelas com histórico clínico/sessão real
   (`screenings`, `sessoes_exercicio`, etc.) — apagar a linha destruiria esse histórico
   junto com a identidade. `EliminacaoContaService` (corrido por um job diário do Cloud
   Scheduler, nunca por um utilizador) limpa email/password/dados pessoais em
   `utilizadores` e nas tabelas que copiam nome/email/telefone directamente
   (`premium_requests`, `agendamentos_clinicos`, `contact_messages`,
   `candidaturas_voluntariado`), mantendo o `id` e tudo o resto intacto.
   **Um admin também pode eliminar uma conta na hora** (2026-11-08, botão em
   `/admin/utilizadores`, `DELETE /admin/utilizadores/{id}`, regras em
   `AdminService.eliminar_conta`): é a mesma anonimização (`anonimizar_agora`), sem os 30
   dias; recusa a própria conta e contas de admin (tira-se primeiro o acesso em
   Administradores). Uma conta anonimizada deixa de valer para a autenticação logo
   (`obter_por_id` devolve `None`: cookies antigos caem), sai da listagem do admin e perde
   a ligação a uma clínica (`equipa_clinica`).
   **Clínicas parceiras** criam-se e removem-se em `/admin/clinicas`
   (`POST`/`DELETE /admin/clinicas[/{id}]`): uma clínica com pedidos de consulta nunca se
   apaga (`agendamentos_clinicos` tem `RESTRICT`) -- fica desactivada e pode ser
   reactivada (`ClinicaParceiraService.remover`).
8. **Endpoints internos (tarefas agendadas, nunca um browser) usam um segredo partilhado
   em cabeçalho, nunca sessão.** `obter_cron_valido` (`core/dependencies.py`) compara
   `X-Cron-Secret` com `CRON_SECRET` via `hmac.compare_digest`; sem o segredo configurado,
   recusa sempre — nunca fica "aberto por engano" em produção por falta de configuração.
   Hoje há dois: `/interno/eliminar-contas-pendentes` (W-03) e
   `/interno/lembretes-exercicios` (lembrete diário de treino por email, só a quem activou
   "Lembretes de Exercícios Visuais", tem acesso, treinou nos últimos 14 dias e ainda não
   treinou hoje em Luanda — `LembreteExerciciosService`). Quem os chama é o workflow
   `.github/workflows/tarefas-agendadas.yml` do GitHub Actions (desde Dezembro de 2026;
   antes, o Cloud Scheduler): `eliminar-contas-pendentes` às 04:00 e
   `lembretes-exercicios` às 18:00, hora de Luanda, directo ao serviço da API (variável
   `API_URL` do repositório), com o segredo `CRON_SECRET` do GitHub -- o mesmo valor da
   variável `CRON_SECRET` no Render. Sem novas tentativas automáticas: repetir reenviaria
   a quem já recebeu. Só corre com a variável `TAREFAS_AGENDADAS_ATIVAS=true`. O GitHub
   desliga agendamentos de um repositório sem actividade há 60 dias: se o projecto parar,
   voltar a activar o workflow. Trocar a `JWT_SECRET_KEY` no Render desliga toda a gente
   (§10).
9. **Dados de saúde só com consentimento expresso, verificado na API (Lei n.º 22/11,
   art. 13.º e 14.º; 2026-09-30).** Resultados de rastreio e de exercícios são dados
   sensíveis. O consentimento é separado dos Termos, dado por um adulto (contas só para
   maiores de 18; a criança usa a conta do representante legal) e registado com data e
   versão em `consentimentos_dados_saude` (`ConsentimentoSaudeService`, `VERSAO_ACTUAL`;
   subir a versão quando o texto mudar de forma material). Toda a rota nova que grave
   dados de saúde declara `Depends(exigir_consentimento_saude)` (403
   `consentimento_dados_saude_em_falta`); no frontend, `ConsentimentoSaudeContext`
   pede-o antes da câmara do scanner e dos exercícios. Sem jurista no projecto: a
   leitura da lei e o que falta junto da APD estão em `docs/APD_NOTIFICACAO.md`.
10. **A clínica recebe cada pedido de consulta com uma ficha de encaminhamento em PDF
    (2026-11-07).** `AgendamentoClinicoService.pedir` gera-a
    (`services/ficha_encaminhamento.py`, fpdf2) e anexa-a ao email da clínica; o paciente
    recebe só o email de confirmação. Leva apenas o que o próprio paciente escreveu no
    pedido, marcada como confidencial (Lei n.º 22/11) -- nunca resultados de rastreio,
    só a indicação de que existe um. Gerar o PDF é melhor esforço: se falhar, o pedido
    fica gravado e o email segue sem anexo. Clínica nova com logótipo: o PNG em
    `app/assets/clinicas/` e uma linha em `LOGOTIPOS_CLINICAS`. O emitente é a sociedade
    que opera a plataforma -- Olhar Alinhado, Comércio e Prestação de Serviços, Lda., NIF
    5003659364 (`FIRMA`/`NIF`/`CAPITAL_SOCIAL`), como intermediária que não realiza actos
    clínicos. A morada da sede nunca entra: é a residência de uma sócia.

---

## 5. Antes de escrever qualquer código — checklist obrigatória

- [ ] **O esquema da tabela foi confirmado contra `api/app/repositories/orm_models.py` e
      a migração Alembic correspondente?** Nunca assumir a forma de uma tabela de memória.
- [ ] **Já existe um service/repository/componente que faz isto?** Procurar antes de criar.
- [ ] **Esta alteração toca o esquema de dados, autorização ou paywall?**
      Se sim, é trabalho de risco alto: exige revisão humana antes de correr em produção.
- [ ] **Um router está a falar directamente com a base de dados?** Não devia — passa
      sempre por um repository, e a regra de negócio (se houver) vive num service.

---

## 6. Armadilhas já verificadas (herdadas do projecto antigo — continuam a aplicar-se)

Erros reais que já aconteceram neste produto. A infraestrutura mudou; estas lições não.

### Dados

- **Nunca mostrar sucesso antes de verificar `error`/excepção.**
  O bug mais grave já encontrado no projecto antigo: o fluxo de doações mostrava "Doação
  registada!" mesmo quando a gravação falhava. Todo o caminho que grava dados verifica o
  erro explicitamente, e nunca avança para UI de sucesso a partir de um `catch`.

- **`has_role`/verificação de papel deve ter uma única implementação.**
  O projecto antigo teve duas versões sobrepostas de uma função SQL `has_role()` e isso
  causou `PGRST203`. Aqui a verificação de papel vive em Python, num único sítio —
  a dependency `obter_utilizador_admin` em `api/app/core/dependencies.py` (401 sem
  sessão, 403 se `papel != "admin"`). Rotas de admin declaram
  `Depends(obter_utilizador_admin)`; não duplicar a comparação de papel por endpoint.
  A base de dados nasce sem admins e o registo não deixa ninguém escolher `admin`
  (§3c) — o primeiro cria-se por linha de comando (`python -m app.criar_admin <email>`);
  a partir daí um admin promove outros por `POST /admin/utilizadores/promover`.

### React / estado

- **Padrão "hidratar uma vez".** Formulários inicializados a partir de um Context devem
  hidratar **uma única vez** (`useRef` de controlo), nunca a cada mudança de referência do
  Context — um `setProfile()` noutro sítio já apagou silenciosamente o que o utilizador
  estava a escrever. Ver `EditarPerfil.tsx` e `Configuracoes.tsx`.

- **Contextos, não hooks por componente**, para estado partilhado entre páginas e Navbar.

### Testes (Vitest)

- **`vi.mock` factories: nunca referenciar um `const`/`class` externo directamente** —
  `vi.mock(...)` é hoisted para o topo do ficheiro, por isso qualquer binding declarado
  fora dele ainda está em TDZ quando a factory corre. Funções: envolver em arrow function
  (`getX: () => getX()`). Classes usadas para `instanceof` (ex.: uma classe de erro):
  evitar `instanceof` através de um módulo mockado por completo — usar duck-typing (ex.:
  verificar uma propriedade como `status`) no código de produção, para o teste nem
  precisar de reconstruir a classe real. Ver `AuthContext.tsx`/`AuthContext.test.tsx`.

### Animação / exercícios

- **Nunca misturar CSS `transition`/`animate-*` com uma propriedade actualizada por
  `requestAnimationFrame`.** Causou um engasgo visível no exercício de Acompanhamento.
- **Ângulos periódicos devem ser contínuos.** Nunca `elapsed % duracao` antes de
  `Math.sin`/`Math.cos` — já são periódicos; o módulo criava um salto visível por ciclo.
- **Suavizar antes de amplificar, nunca depois.**
- **Exercícios sem câmara (desde 2026-09-28).** Nada de webcam, MediaPipe nem eye-tracking
  nos exercícios — a resposta é sempre do utilizador. `useEyeTracking` foi apagado; não
  reintroduzir sem nova decisão do dono do projecto.
- **Motor de exercícios:** `BaseExercise` (casca: Sair, passos, aviso, bloqueio de acesso)
  + `AssistenteTeste`/`AssistenteTreino` (`components/visao/`) + a lógica pura de
  `lib/visao/` (geometria, escadas, contraste, tempo activo). Um passo por ecrã, um olho de
  cada vez; no máximo **um** `requestAnimationFrame` por exercício.
- **Antes de começar, só se pergunta o que ainda não se sabe (2026-11-11, pedido do dono do
  projecto: os passos de preparação atrapalhavam).** O brilho é uma linha por baixo dos
  passos (`NotaPreparacao`), não um ecrã; o passo do cartão salta com o ecrã já calibrado
  neste aparelho (a mesma linha deixa calibrar de novo); os óculos de graduação
  perguntam-se uma vez e ficam em `utilizadores.usa_oculos`; com a escolha "com ou sem
  óculos 3D" guardada, o exercício abre directo nesse modo e troca-se por um link
  (`TrocarModo`) nos ecrãs antes de começar. Na Palanca, "tape o outro olho" e "Começar"
  são um só ecrã (`semPassoTapar`), e a montagem a 3 m resume-se da segunda vez. O Teste de
  Estereopsia reusa a distância da última vez (gravada como não medida). O Kianda com
  óculos 3D deixou de medir a distância: assume 40 cm. O passo do tapa-olho dos treinos
  aceita a mão ou um pano (antes dizia "a mão não basta", contra o aviso da pesca). Não
  reintroduzir ecrãs de preparação que só servem para carregar em Continuar.
- **Depois do primeiro teste do dono do projecto em produção (2026-11-11):** (1) Palanca: o
  ecrã da mãozinha mostra quantas respostas já contou, a última recebida e que pára
  sozinho; num computador responde-se com as setas (espaço = "não sei"); a voz responde ao
  resultado **provisório** do reconhecimento (antes esperava pelo final e atrasava 1 a 2 s).
  (2) Fio de Missangas: só em aparelhos de toque (num portátil deu 16,8 cm e "sinal a
  investigar"); o primeiro ecrã diz para que serve, que é no nariz e nunca no olho, e os
  cuidados; **sem o ecrã calibrado nunca mostra "sinal"**, só os centímetros como
  aproximados. (3) Pássaro e gaiola: os cartões afastam-se sozinhos (1,5 Δ/s) e toca-se
  quando o pássaro sai e quando volta a entrar (`deltaDaGaiola`, `rampaDaGaiola`); a
  pergunta "o que vê no meio" faz-se uma vez por sessão. Continua a ser auto-avaliação e
  grava no mesmo formato. Um estímulo que se mexe sozinho conta tempo activo por
  `ApiTarefa.presente`, sem contar como tentativa.
- **O Olho Mágico fica; não se substitui (decisão do dono do projecto, 2026-11-11).** No
  mesmo dia, o id `convergence` chegou a produção como "Vaivém da Missanga" (o Fio de
  Missangas em treino) e foi revertido: era o mesmo exercício do Fio com outro nome, e o
  pedido era melhorar o Olho Mágico, não trocá-lo. As poucas sessões gravadas nesse
  intervalo (`sinais.modo = "fio_treino"`, em cm) continuam a ler-se no histórico. O que o
  pássaro e a gaiola ganharam: dizem para que servem, e têm uma **marca a bater** -- o mais
  longe das sessões anteriores (`recordeDaGaiola`), mostrada na barra enquanto os cartões
  se afastam e no fim de cada ronda ("Nova marca"). Antes de trocar o que um exercício é,
  confirmar com o dono do projecto que é isso que ele quer.
- **Pássaro e gaiola com menos perguntas (2026-11-11).** Antes de começar há um só botão
  ("Já vejo o pássaro dentro da gaiola"), que arranca logo o movimento; as respostas "vejo
  dois / vejo quatro" e as dicas só aparecem a quem toca em "Não estou a conseguir". A
  pergunta do sol e da nuvem (supressão) faz-se uma vez por sessão, no fim da primeira
  ronda, e grava-se como antes (`respostas.falta`, `fusao`). A escolha do nível sai do ecrã
  depois da primeira resposta.
- **Olho Mágico reestruturado (2026-11-11, depois de novo teste do dono do projecto).** (1) Os
  desenhos crescem com a distância: `ladoDoEstimulo` mantém o ângulo de visão dos 20/22 mm a
  40 cm (a 1 m ficam com 50/55 mm), até um quarto do palco; a 1 m num computador viam-se
  minúsculos. O lado usado vai em `sinais.quadro_mm` / `cartao_mm`. (2) O estímulo e as
  respostas vêm primeiro; "Como fazer" fica recolhido por baixo (abre sozinho só da primeira
  vez no aparelho) e as escolhas de modo e de nível passam para o fim. (3) No pássaro e
  gaiola, o ecrã diz o objectivo e mostra uma animação do que se vê (`DemoOQueVe`): **no
  ecrã nada se mexe até tocar no botão; é nos olhos que o pássaro entra na gaiola.** Sem
  esta frase, quem testava ficava à espera de ver o pássaro andar.
- **Régua Invisível (2026-10-20): unidades reais sem câmara.** Cartão de banco -> px/mm
  (`calibracao.ts`); ponto cego -> distância olhos-ecrã (`pontoCego.ts`, Li et al. 2020);
  afinação dos óculos vermelho-ciano -> fuga de cor de cada filtro (`anaglifo.ts`). Duas
  regras que vêm daí: (1) a distância mede-se **com o olho que vê melhor e antes do
  tapa-olho** -- um olho amblíope pode não fixar o quadrado, e o tapa-olho tapa
  precisamente o olho bom; (2) o que é desenhado para os óculos afinados vive à volta de
  um pedestal cinzento (`PEDESTAL`), porque descontar a fuga precisa de margem para baixo.
  Quem não mede fica com `sinais.distancia_medida = false`; quem afina, com
  `sinais.oculos_afinados = true`.
- **Sem óculos primeiro (decisão do dono do projecto, 2026-10-21).** A maior parte das famílias
  não tem óculos 3D nem visor: todos os exercícios têm de funcionar só com o telemóvel e o que
  há em casa (a mão como tapa-olho, um lápis, um fio com missangas). Onde há versão com óculos,
  ela é a segunda opção (`EscolherOculos`). **E os 8 exercícios têm de ser diferentes entre si**
  -- outra forma de jogar, não o mesmo teste com outro nome.
- **Kianda com tapa-olho (2026-10-21): pesca a cores com o olho forte tapado**
  (`lib/visao/pescaKianda.ts`, `PescaKianda`). Toca-se nos peixes com as riscas inclinadas
  como o sinal; a diferença de inclinação desce em escada e o limiar vai em **graus** (unidade
  nova da API). Níveis com peixes mais pequenos e riscas mais finas e esbatidas. Peixe dourado
  = controlo de atenção. Substituiu o Treino de Anéis; o gráfico e a tendência só comparam
  sessões na unidade da mais recente.
- **Olho Mágico (2026-10-21): vergência sem óculos, por fusão livre** (`lib/visao/olhoMagico.ts`).
  Dois quadros de pano (pontos aleatórios coloridos); cruzar os olhos = convergência, relaxar
  = divergência; a forma escondida só se vê com os quadros fundidos. Usa a rampa e o resumo das
  Pontes e grava igual (`sinais.pontes`, `sinais.modo = "fusao_livre"`), por isso o relatório
  lê os dois. Ao alto, um telemóvel só chega a ~7 Δ: pede para o deitar e continua
  (`alargarRampa`).
  **Versão 2 (2026-11-01): começa no cartão do pássaro e da gaiola** (`OlhoMagicoGaiola.tsx`).
  Uma animação (vista de cima) ensina o dedo-guia; a pessoa diz por desenhos o que vê no meio
  (pássaro na gaiola com o sol e a nuvem / falta um deles = supressão / dois / quatro) e depois
  "continua dentro" / "saiu da gaiola" com os cartões a afastar (`responderGaiola`: uma
  resposta chega, é declarada). Grava `sinais.modo = "fusao_gaiola"`, `sinais.gaiola`
  (resumo da rampa), **sem unidade e com `limiar = null`**: é auto-avaliação, fica fora da
  vergência medida e aparece à parte no relatório (`resumoClinico.gaiola`). Os quadros de pano
  são o nível seguinte (`TarefaPano`), recomendado depois de 3 dias seguidos com o pássaro a
  entrar à primeira (`diasSeguidosAPrimeira`); escolhe-se no topo e fica fixo na sessão a
  partir da primeira resposta. Só o pano tem Relaxar (esotropia).
- **Sem narração falada (pedido do dono do projecto, 2026-10-31: "é ineficaz").** Os
  exercícios não falam: nada de síntese de voz nem de "Ouvir as instruções"; tudo o que a
  pessoa precisa de saber está escrito no ecrã. Ficam só os bips (`sinalSonoro`,
  `lib/visao/voz.ts`), opcionais e desligados por omissão (`jpa.visao.som` no aparelho). O
  `BotaoSom` (fixo no canto inferior esquerdo, por cima também dos ecrãs inteiros, vem do
  `BaseExercise`) liga e desliga a qualquer momento. Os controlos dos ecrãs inteiros não
  podem ficar nesse canto. A resposta *por voz* da criança na Palanca (microfone,
  `useRespostaPorVoz`) não é narração e fica.
- **Olhos de Palanca ao longe (2026-10-21): acuidade a 3 m sem ninguém ver o ecrã**
  (`lib/visao/palancaLonge.ts`, `TesteAcuidade`). "E" de Snellen (a "mãozinha"); a criança
  aponta para onde apontam os dedos e o adulto, com o ecrã virado para ela, desliza o dedo
  para esse lado (`useGestos`; dedo parado 1 s = "não sei"). Resposta por voz opcional e
  desligada por omissão: no Chrome o som vai para a Google (o texto diz isto). 3 m ou 2 m;
  grava `distancia_mm` e `sinais.ao_longe = true`. A tendência só compara sessões do mesmo
  tipo (`tipoDeAcuidade`: longe, barras ou isolado).
  **Mais firme (2026-11-12, depois da pesquisa pedida pelo dono do projecto):** (1) a
  mãozinha tem quatro barras à volta, a meia mãozinha de distância (aglomeração: na
  ambliopia por estrabismo um símbolo isolado lê-se muito melhor); nos tamanhos em que não
  cabem no ecrã fica isolada. (2) Medição em duas fases, como no ATS/e-ETDRS: descida
  rápida de uma por tamanho até ao primeiro erro, depois o limiar dois tamanhos acima com
  4 por tamanho e 3 para passar (`REGRA_PALANCA`; a adivinhar passa-se 5% das vezes, com 2
  em 3 eram 16%). (3) Antes do primeiro olho, um treino com os dois olhos abertos (4
  mãozinhas grandes, 3 certas); sem passar não há teste. Da segunda vez no aparelho o
  treino é opcional. (4) Com 2 linhas ou mais de diferença, o olho pior repete-se antes
  do resultado e fica o melhor dos dois (`olhoAConfirmar`, `sinais.confirmado`). (5) O
  critério do sinal depende de `faixa_etaria`: até aos 5 anos a linha 6/12, depois 6/9
  (`criterioAcuidade`; sem idade no perfil, 6/9). Grava `sinais.aglomeracao = true` e
  `sinais.protocolo = "rapida_4_3"`: é um tipo novo (`longe_barras`), que não se compara
  com as sessões da mãozinha isolada. Ainda sem validação contra a tabela de uma clínica.
- **Luz nos Olhos (versão 2, 2026-10-31): reflexo da lanterna e teste de tapar, feitos pelos
  pais** (`lib/visao/luzOlhos.ts`, `TesteLuzOlhos`). O adulto segura o telemóvel abaixo dos
  olhos, ecrã para si e lanterna (ligada no menu do telemóvel; a página não a acende) para
  a criança, a um braço. Responde por desenhos: os pontinhos estão iguais? em que olho está
  fora (o direito da criança fica à esquerda de quem vê)? para que lado? quão longe (4
  posições: ~15, 30, 60, 90 Δ, Hirschberg)? Depois uma animação mostra o teste de tapar e
  tapa-se um olho de cada vez; no fim, o diário de 7 dias. `unidade = "dioptrias_prismaticas"`,
  `limiar` = maior desvio (`null` sem lanterna ou sem pontinhos vistos), `sinais.modo =
  "luz_olhos"`, `sinais.versao = 2`, `achados`/`desvio_tapar` no mesmo formato da versão 1
  (2026-10-21: ecrã branco como luz e reflexo marcado ao milímetro num desenho -- saiu porque
  o reflexo mal se via e o adulto não lia o ecrã virado para a criança).
- **Fio de Missangas (versão 2, 2026-10-31): o ponto próximo de convergência só com o
  telemóvel** (`lib/visao/fioMissangas.ts`). O telemóvel fica deitado, com a ponta de baixo
  encostada ao nariz (régua RAF); uma missanga desce pelo fio desenhado no ecrã a 1 cm/s e
  a pessoa toca quando a vê a dobrar (rotura) e quando volta a ser uma (recuperação). Três
  rondas; `limiar` = média das roturas, `unidade = "cm"`, `sinais.versao = 2`
  (`rotura_cm`, `recuperacao_cm`, `cansaco`, `alem_do_ecra`, `inicio_cm`). A distância conta
  do fundo da página (pede ecrã inteiro; no iPhone a barra do Safari soma um desvio) -- a
  Fase 0 compara com a régua RAF. A versão 1 (2026-10-21, cordão de Brock com fio e
  missangas a sério; "só vejo um fio" = supressão) saiu por ser difícil de perceber; as
  sessões antigas ainda se lêem no relatório (`x_no_sitio`, `supressao`).
- **Desafio da Agulha (versão 2, 2026-11-01): o dedo na ponta do lápis** (`lib/visao/agulha.ts`).
  O adulto segura um lápis de pé a um braço; a criança desce o dedo e tenta tocar na ponta à
  primeira (teste dos lápis de Lang). 5 tentativas com os dois olhos e 5 com um tapado (o
  tapado alterna, a começar pelo esquerdo), sem tempo; o adulto toca em Acertou ou Falhou
  (e pode corrigir a anterior). Vantagem dos dois olhos: 2 ou mais acertos a mais = grande,
  1 = pequena (repetir), 0 ou menos = nenhuma (mostrar ao médico). `limiar = null`,
  `sinais.modo = "agulha"`, `sinais.versao = 2`, `sinais.jogador` no formato da versão 1
  mais `tentativas: 5` (o relatório e o rótulo usam-no como total; sem ele, 3). A versão 1
  (2026-10-21: dois jogadores, dois lápis ou palhinha, 3 + 3 cronometradas, pontos) saiu
  por ser difícil de perceber. Com óculos 3D: o Teste de Estereopsia.
- **Pintar o Samakaka (2026-10-21): o olho fraco a guiar a mão** (`lib/visao/samakaka.ts`,
  `PintarSamakaka`). Com tapa-olho, segue-se com o dedo os pontinhos de seis motivos do
  pano; cada motivo com pontos mais pequenos e claros e menos folga. Desenha só quando o
  dedo mexe (sem animação contínua). `unidade = "mm"` (afastamento médio do dedo ao traço).
- **Caderneta do Tapa-olho (2026-10-21): as horas de tapa-olho, para o médico**
  (`lib/visao/caderneta.ts`). Não é para olhar para o ecrã: Pôr quando se põe o tapa-olho,
  Tirar quando se tira, e o tempo pode ser feito aos bocados (cada bocado é uma sessão). O
  bocado em curso sobrevive a fechar a página (localStorage). Um cromo por dia cumprido.
  **Versão 2 (2026-11-01):** o tempo receitado escolhe-se na primeira vez -- 2 h (moderada) ou
  6 h (grave), como nos estudos PEDIG, ou outro em passos de 30 min; a pergunta de 15 em 15
  min "continua posto?" é opcional e vem desligada; num bocado de 30 min ou mais, ao tirar
  pergunta-se "tirou-o agora?" (`sinais.tirado_antes_min`); o tempo feito sem o telemóvel
  acrescenta-se à mão (`sinais.manual = true`), à parte no relatório (`manualMin`). A
  versão 1 perguntava sempre e só contava o tempo confirmado.
  `sinais.modo = "tapa_olho_horas"`, `segundos_activos` = tempo que conta; **não conta para
  a dose de treino** (`contaParaDose`), só para a adesão no relatório.
- **Pontes de Fusão (2026-10-20): fusão verificada pelo estímulo, não declarada.** Dois anéis
  em anáglifo afastam-se (convergência: imagem do olho esquerdo para a direita); dentro, um
  estereograma com uma forma que só se vê com os anéis fundidos. Rotura e recuperação em
  dioptrias prismáticas (`Δ ≈ 100·s/D`, `lib/visao/pontes.ts`), `unidade =
  "dioptrias_prismaticas"`, detalhe por sentido em `sinais.pontes`. As sessões antigas do
  `convergence` (unidade "segundos") continuam a contar como auto-avaliação; as novas não
  (`eAutoAvaliacao`). Sem ver a forma a 0 Δ não há treino (precisa de alguma visão 3D).
  Na esotropia não se treina a convergência: a pessoa escolhe "Só divergência".
- **Kianda (2026-10-20): treino dicóptico com contraste reequilibrado.** Modo com óculos 3D:
  o olho mais fraco vê os peixes (escamas em Gabor: aprendizagem perceptual de orientação), o
  mais forte vê as rochas com contraste reduzido; rondas de 10 peixes sobem ou descem esse
  contraste (`lib/visao/kianda.ts`). As duas imagens desenham-se em cinzentos, uma por olho,
  e juntam-se por tabela (`tabelaDosOlhos`, com a afinação dos óculos). `unidade =
  "razao_contraste"` (contraste do olho forte sustentado, 0 a 1), `olho = "ambos"`,
  `sinais.modo = "dicoptico"`. O jogo anda com um **relógio próprio** (não o de parede):
  com o de parede, imagens lentas faziam nascer peixes mais depressa do que nadavam. Modo
  sem óculos: o Treino de Anéis inalterado -- é a série em logMAR que alimenta a tendência
  e o destaque do fim do trial, e não deve ser misturada com a razão de contraste.
  `AssistenteTreino` tem `olhoFraco` (pergunta o olho sem tapa-olho) para isto.
- **Olhos de Palanca com barras (2026-10-21, substituído no mesmo dia pela versão ao
  longe).** O anel de Landolt com barras de Flom gravou `sinais.aglomeracao = true`; essas
  sessões continuam no histórico. **A tendência e o gráfico só comparam sessões do mesmo
  tipo da mais recente** (`mesmoTipoDaUltima`): misturar tipos inventava uma piora no dia da
  mudança. O resultado mostra sempre a diferença entre os olhos em linhas.
- **Relatório clínico (2026-10-21): último passo da Vaga 1.** A secção 1 do relatório para o
  médico (`ResumoClinico`, contas em `lib/visao/resumoClinico.ts`) junta os últimos 90 dias,
  medida a medida, nas unidades do consultório: acuidade por olho (logMAR e 6/x) e diferença
  em linhas, contraste, estereoacuidade, amplitudes em Δ por sentido, contraste do olho
  forte no Kianda, adesão nas últimas 4 semanas e relatos de visão dupla. Para cada medida:
  o mais recente, o primeiro do período e as **condições da mais recente** (distância medida
  ou só indicada, cartão, óculos verificados), mais uma nota de método no fim. Sem
  interpretação nem "sinais". Sessões de baixa atenção não entram; os relatos de visão dupla
  entram sempre. O link do médico passa a trazer `distancia_mm` de cada sessão. Desde os seis
  exercícios sem óculos: desvio pela Luz nos Olhos, ponto próximo do Fio, vantagem dos dois
  olhos na Agulha, traço do Samakaka e horas de tapa-olho da Caderneta.
- **Tamanhos físicos, não píxeis soltos.** Todo o estímulo é calculado em ângulo visual a
  partir de `pxPorMm` (calibração com cartão de banco) e da distância; níveis abaixo de
  1,4 px de dispositivo descartam-se (`geometria.ts`). O "palco" (`PalcoVisual`) é sempre
  fundo branco com optótipos pretos, também em modo escuro — o contraste faz parte da medição.
- **Cores em luminância linear.** `contraste.ts` guarda as conversões sRGB <-> linear que o
  anáglifo usa; o teste de contraste com anéis cinzentos saiu a 2026-10-21.
- **Tempo activo só com respostas.** Conta intervalos entre respostas até 8 s e com o
  separador visível (`tempoActivo.ts`). Treinos com um estímulo de controlo errado ficam
  `sinais.baixa_atencao` e não contam para a dose.
- **Nunca mostrar um resultado que a sessão não mediu.** O limiar de um treino só existe com
  pelo menos 4 inversões da escada (`INVERSOES_MINIMAS`, `lib/visao/escada.ts`); sem isso o
  resumo diz que não houve medição e grava `limiar: null` (até 2026-10-08 mostrava o nível de
  partida, ou o anel maior a quem errou tudo, e isso chegava ao relatório do médico). Sem
  valores de referência (contraste), um valor é "a comparar", nunca "Sem sinais".
- **Testes de acuidade e contraste contam anel a anel** (`limiarFinoTeste`, como a ETDRS conta
  letra a letra): cada erro no último nível passado piora 1/3 de nível, cada acerto no primeiro
  falhado melhora 1/3. Só com o último nível passado, dois olhos com erros diferentes davam o
  mesmo resultado (caso real, 2026-10-08).
- **Sessões novas gravam `versao: 2`** e nunca mostram "guardado" antes da resposta da API
  (`useRegistoSessao`, com "Tentar de novo" que reenvia só o que falhou).

### Relatórios

- **Layout de relatório, não de folheto** (decisão do dono do projecto, 2026-09-29): preto
  sobre branco, uma só família de letra em poucos tamanhos, secções numeradas, tabelas com
  linhas finas, cabeçalho e rodapé com paginação. Nada de cores de marca, caixas, cantos
  arredondados, ícones nem texto promocional. PDFs usam sempre `RelatorioPdf`
  (`lib/relatorio/pdfRelatorio.ts`, com teste que impede cor); relatórios em HTML usam
  `FolhaRelatorio`/`ConteudoRelatorio` (`components/visao/ConteudoRelatorio.tsx`).

### Build / ferramentas

- **A dependência do Lovable.dev (`mcpPlugin()`) já corrompeu ficheiros silenciosamente
  fora do ambiente deles.** Foi removida por completo neste repositório — não voltar a
  introduzir plugins de build ligados a uma IDE cloud específica sem entender exactamente
  o que fazem fora dela.

---

## 7. Estrutura da API Python (FastAPI)

```
api/
  app/
    routers/       recebe o pedido HTTP, valida entrada, devolve resposta   (≈ Controller)
    services/      regras de negócio — o valor real do sistema
    repositories/  acesso a dados (Postgres) + modelos SQLAlchemy            (≈ Model)
    schemas/       formas dos dados (Pydantic)
    core/          config, segurança (hash, JWT)
    db.py          engine/sessão do SQLAlchemy
  alembic/          migrações — versionadas, nunca editadas depois de aplicadas
  tests/            espelha app/
```

Regras:

- **Um router nunca fala directamente com a base de dados.** Passa sempre por um
  repository; se houver regra de negócio, por um service.
- **Um service nunca sabe o que é HTTP.** Sem `Request`, sem `HTTPException` — devolve
  resultados ou levanta erros de domínio (excepções próprias); o router traduz para HTTP.
- **Um repository implementa um `Protocol`**, não é referenciado directamente pelo service
  — é o que torna o service testável sem base de dados (ver `auth_service.py` +
  `test_auth_service.py` como padrão de referência).
- **Toda a entrada é validada com Pydantic.** Nada de `dict` solto vindo do cliente.
- **Testes com `pytest`** para cada service novo — sem excepção.

---

## 8. Testes — nenhum código entra sem eles

> **Nenhum PR entra em `main` sem testes que cubram a lógica que acrescenta ou altera.**
> Um PR que corrige um bug traz obrigatoriamente o teste que reproduz esse bug.

### O que tem obrigatoriamente teste

- **Todo o service da API** (`app/services/`) — sem excepção.
- **Tudo o que decide acesso, dinheiro ou resultado clínico.**
- **Toda a correcção de bug** — o teste que reproduz o bug, escrito primeiro.
- **Funções de cálculo** — suavização do olhar, conversões, validações.

### O que não precisa

Componentes puramente visuais, estilos, layout.

### Unitário vs integração

| | O que testa | Exemplo |
|---|---|---|
| **Unitário** | Uma função/service isolado, sem base de dados nem rede | `AuthService.autenticar` com repositório falso |
| **Integração** | Um percurso completo, com as peças ligadas | Submeter uma doação com a gravação a falhar **não** mostra ecrã de sucesso |

> **Regra prática:** todo o fluxo que grava dados precisa de um teste que verifique **o
> caminho do erro**, não apenas o do sucesso.

### Frontend — Vitest + Testing Library

Ficheiros em `frontend/src/**/*.test.ts(x)`. Correr com `npm run test` dentro de `frontend/`.

### API — pytest

Ficheiros em `api/tests/`, a espelhar `api/app/`.

- **Services** testam-se directamente, com um repositório falso (`Protocol`), sem HTTP.
- **Routers** testam-se com `TestClient`, incluindo códigos de erro (401, 403, 422, 409).
- **Nunca correr testes contra a base de dados de produção.**

---

## 9. Git

**Branches:** `<área>/<descricao-curta-kebab>` — ex.: `api/auth-service`, `infra/docker-compose`.
Uma branch = um pacote de trabalho.

**Commits:** Conventional Commits com âmbito
```
feat(auth): adiciona endpoint de registo e login
fix(paywall): remove bypass temporário do Premium
chore(infra): adiciona docker-compose para desenvolvimento local
```

**Portão de entrada para `main`:**
1. PR obrigatório — nunca commit directo em `main`
2. CI verde: `npm run lint` + `npm run test` + `npm run build` (frontend);
   `ruff check` + `pytest` + `alembic upgrade head` contra um Postgres real (api);
   `docker build` da imagem da API (imagens) — ver `.github/workflows/ci.yml`. O deploy
   do frontend em si é o Vercel, fora deste CI — o `npm run build` aqui é só o portão de
   qualidade antes do merge, não o que corre em produção
3. **Testes novos para a lógica nova** — CI verde não chega
4. Revisão humana obrigatória em tudo o que toque: esquema de dados (`orm_models.py` +
   migração Alembic), autenticação, paywall, papéis de utilizador
5. **Migrações Alembic em produção — decisão do dono do projecto (2026-09-15):** passam
   a correr sozinhas a seguir ao merge (`preDeployCommand` do Render), sem uma segunda pausa manual
   depois disso. A confirmação humana continua a existir, só que já não é um passo à
   parte — é a própria revisão do PR (ponto 4): quem aprova o merge já viu a migração e
   o esquema resultante. Rede de segurança automática a seguir a esse ponto: o CI (ponto
   2) já correu essa mesma migração contra um Postgres real antes de sequer chegar aqui,
   e a Neon guarda a história das últimas 6 horas (plano grátis), que permite repor a
   base no estado anterior à migração. Já não há um backup tirado de propósito antes de
   cada migração, como havia no Cloud SQL: uma migração que apague ou reescreva dados
   pede um `pg_dump` manual antes do merge. Ver §2 e §10.

---

## 10. Nunca fazer sem confirmação humana explícita

- Alterar a lógica de paywall ou de papéis de utilizador
- Apagar dados de utilizadores
- Alterar dados bancários ou preços
- Rodar o `JWT_SECRET_KEY` de produção sem plano de invalidar sessões activas

**Já não está nesta lista, de propósito:** correr migrações Alembic em produção. Até
2026-09-14 estava aqui — o dono do projecto decidiu deixar de exigir uma pausa manual
separada depois do merge, para o deploy do backend acompanhar o do frontend (automático
a cada push/merge para `main`, ver §2/§9). A confirmação humana não desapareceu, mudou
de sítio: acontece na revisão do PR (§9 ponto 4), reforçada por três redes automáticas —
`alembic upgrade head` já corre no CI antes do merge (§9 ponto 2), a Neon permite repor
a base num ponto das últimas 6 horas, e a versão nova da API só começa a servir pedidos
depois de a migração correr sem erro (`preDeployCommand` em `render.yaml`).

---

## 11. Dívida conhecida (não é padrão — é para corrigir)

Estado herdado do projecto antigo — o código ainda não foi todo migrado para a API nova.
Não imitar estes padrões enquanto a migração módulo-a-módulo decorre (ver `docs/BACKLOG.md`):

| Onde | Problema |
|---|---|
| `ScannerAnalysis` (`orm_models.py`) | Modelo e tabela `scanner_analyses` ficaram órfãos depois de `analises_scanner` passar a contar `screenings` (corrigido 2026-09-23) — nada mais lê nem escreve esta tabela. Não apagada agora (dropar tabela é decisão à parte, ver CLAUDE.md §10); útil só se algum dado antigo lá dentro precisar de ser consultado uma vez |
| `ScannerResultados.tsx` | Define 6 categorias de diagnóstico (`Esotropia`/`Exotropia`/`Hipertropia`/`Hipotropia`/etc.), mas o pipeline real (`Scanner.tsx`) só produz 2 — as 4 subcategorias eram do antigo `Math.random()` (removido no PR #61) e nunca foram atribuídas pelo cálculo real. Ver `docs/BACKLOG.md`, W-09. Estava corrigido no redesenho (PR #134) e voltou com a reversão de 2026-10-09. O resultado "inconclusivo" (fotografias fracas nunca dão "normal", `conclusaoDoRastreio` em `lib/rastreio/rastreio.ts`) foi reposto no visual antigo |

Itens antigos desta tabela já confirmados como resolvidos ou obsoletos: `ProfileContext.tsx` já usa `perfilApi` por completo (não é Supabase); `Produto.tsx` foi apagado do projecto num refactor antigo e já não existe (2026-09-17); `ClinicalPartners.tsx`/`OptioptikaBookingDialog.tsx` já persistem o pedido de consulta via `POST /agendamentos` (Sprint 4, Fase 0, PR #86, 2026-09-24).

---

## 12. Este ficheiro é vivo — mantém-no sincronizado

Qualquer PR que mude o modelo de dados (`orm_models.py` + migração), a arquitectura, ou
configuração de infraestrutura (`docker-compose.yml`, Dockerfiles, CI) **actualiza este
ficheiro no mesmo PR**. Não é um "seria bom" — é portão de entrada, ver secção 9.

---

## 13. Organização — onde vive cada coisa nova

| Tipo de ficheiro | Vive em | Convenção de nome |
|---|---|---|
| Página React | `frontend/src/pages/` | `PascalCase.tsx` |
| Componente partilhado | `frontend/src/components/` | `PascalCase.tsx` |
| Hook | `frontend/src/hooks/` | `useAlgumaCoisa.ts` |
| Teste (frontend) | ao lado do ficheiro testado | `Nome.test.tsx` |
| Router da API | `api/app/routers/` | `snake_case.py`, um por área |
| Service da API | `api/app/services/` | `algo_service.py` |
| Repository da API | `api/app/repositories/` | `algo_repository.py` |
| Modelo SQLAlchemy | `api/app/repositories/orm_models.py` | uma classe por tabela |
| Migração Alembic | `api/alembic/versions/` | gerada por `alembic revision`, nunca editada à mão depois de aplicada em qualquer ambiente partilhado |
| Teste (API) | `api/tests/`, espelhando `api/app/` | `test_algo.py` |
| Documentação de processo | `docs/` | `MAIUSCULAS.md` para os que são referência viva (`BACKLOG.md`) |

O projecto usa **npm** (frontend) e **pip + pyproject.toml** (api) exclusivamente.
Lockfiles de outros gestores (`bun.lock`, `yarn.lock`, `pnpm-lock.yaml`) nunca são
comitados — ver `.gitignore`.
