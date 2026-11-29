# Huddle

Monorepo do app Huddle com aplicativo Expo/React Native e API REST em Express, Node.js e TypeScript. A API persiste contas, partidas, participantes, quotas e avaliações em SQLite.

## Requisitos

- Node.js 22.13 ou superior (recomendado: Node 22 LTS ou 26).
- npm com suporte a workspaces.

## Instalação

```sh
npm install
```

## Desenvolvimento local

Para iniciar a API em Docker e o Expo com túnel:

```sh
npm run dev
```

O comando aguarda a rota `/api/health` ficar pronta antes de abrir o Expo. `Ctrl+C` encerra o Expo e para o container se ele tiver sido iniciado por esse comando; o volume SQLite permanece salvo.

Se preferir iniciar os processos separados, rode a API:

```sh
npm run api:dev
```

Em outro terminal, inicie o app:

```sh
npm run mobile:start
```

A API escuta em `http://localhost:4000` e inicializa o banco em `apps/api/data/huddle.sqlite`. A rota `GET /api/health` informa se a API está disponível. Para iniciar apenas a API sem watch, use `npm run api:start`.

### API em Docker

Para rodar a API e manter o SQLite persistente em um volume do Docker:

```sh
docker compose up --build -d
docker compose ps
docker compose logs -f api
```

A API fica em `http://localhost:4000`. Como o banco é SQLite, ele roda como arquivo dentro de um volume persistente, sem serviço de banco separado. O volume `huddle_sqlite_data` sobrevive a `docker compose down`.

Por padrão, o app aponta para `https://huddle.rcnald.dev/api`. Para desenvolvimento local, defina `EXPO_PUBLIC_API_URL` em `apps/mobile/.env.local` antes de iniciar o Expo.

### Web em produção

O serviço `web` gera o app Expo para a web e o disponibiliza na VPS em `127.0.0.1:8088`. O perfil `production` mantém esse serviço fora do ambiente de desenvolvimento padrão:

```sh
docker compose --profile production up -d --build web
docker compose ps web
curl -fsS http://127.0.0.1:8088/ | head
```

O proxy do repositório `vps-nginx` encaminha `huddle.rcnald.dev/api` para a API na porta 4000 e os demais caminhos para o web na porta 8088. Ambos são acessados publicamente via HTTPS, sem informar porta. Confirme que a porta 8088 está livre na VPS antes de iniciar o serviço. Após publicar os dois repositórios e aplicar as configurações, verifique também `https://huddle.rcnald.dev/` e `https://huddle.rcnald.dev/api/health`.

### Expo Go em um celular Android

Com `npm run dev`, configure uma URL de API acessível pelo celular em `apps/mobile/.env.local`. O túnel do Expo encaminha o Metro, não a porta da API:

```dotenv
EXPO_PUBLIC_API_URL=http://192.168.1.10:4000/api
```

Mantenha o computador e o celular na mesma rede e deixe a API rodando. O Expo Tunnel encaminha o bundle do app, mas não encaminha automaticamente a API local; nesse caso use um endereço de API acessível ao celular, como `http://192.168.1.10:4000/api`.

No iPhone, configure também `EXPO_PUBLIC_API_URL` em `apps/mobile/.env.local` para um endereço acessível pelo aparelho. O túnel do Expo não encaminha a porta local da API.

## Workspaces

- `apps/mobile`: app Expo, telas, componentes e cliente HTTP.
- `apps/api`: API Express, autenticação por token, regras de partidas, quotas e SQLite.

## Comandos

- `npm run dev` — inicia a API em Docker e o Expo em modo LAN.
- `npm run mobile:start` — inicia Expo Go.
- `npm run mobile:tunnel` — inicia Expo pelo túnel.
- `npm run mobile:web` — abre a versão web.
- `npm run api:dev` — API em watch mode.
- `npm run api:start` — inicia a API.
- `npm run check` — Biome: lint, formato e imports.
- `npm run typecheck` — verifica TypeScript nos dois workspaces.

## Dados

Bancos novos começam vazios. Contas e partidas criadas anteriormente permanecem no banco existente.

O schema evolui por migrations em `apps/api/src/migrations`: `001_init.sql` é a base e as seguintes (`002_...`, `003_...`) rodam uma única vez ao iniciar a API, registradas na tabela `schema_migrations`, sem apagar dados. A migration `003_legal_acceptances.sql` armazena as versões dos termos e da política aceitas no cadastro e a data/hora do aceite.

Os textos legais atuais são transcritos do relatório técnico e ainda têm campos pendentes e cláusulas que precisam de revisão jurídica e alinhamento com as funções do MVP. O cadastro grava o aceite como `relatorio-v1`; atualize a versão quando os documentos forem revisados.

### Dados de demonstração

Para a apresentação, popule um banco **vazio** com contas, partidas, avaliações e torneios:

```sh
npm run api:seed
```

No Docker: `docker compose exec api npm run seed --workspace=@huddle/api`.

Todas as 12 contas usam a senha `huddle123`:

| Conta | Plano | Perfil para demonstração |
| --- | --- | --- |
| `marina@exemplo.com` | Grátis | Conta principal, histórico, partidas próprias e cancelamento |
| `ana@exemplo.com` | Huddle+ | Métricas, torneios, ranking e limite semanal de destaques |
| `nina@exemplo.com` | Huddle+ | Perfil recente sem partidas, para métricas vazias |
| `leo@exemplo.com` | Grátis | Cadastro recente sem esporte, para concluir o perfil |
| `bruno@exemplo.com` | Huddle+ | Participante e avaliador |
| `caio@exemplo.com` | Huddle+ | Vários esportes e torneios |
| `luiza@exemplo.com` | Grátis | Organização e lista de espera |
| `pedro@exemplo.com` | Huddle+ | Basquete, torneio e avaliações |
| `dani@exemplo.com` | Huddle+ | Vôlei, aprovação e torneios |
| `iago@exemplo.com` | Grátis | Habilidades de nível inicial |
| `eva@exemplo.com` | Grátis | Fila de espera e convite de vaga |
| `gio@exemplo.com` | Huddle+ | Handebol, pedidos e habilidades de nível alto |

A seed cobre os cinco esportes, partidas casuais e torneios, acesso livre e por nível, pedidos pendentes, lotação com e sem fila, convites ativos e expirados, cota semanal de destaques esgotada, partidas finalizadas e canceladas. O histórico inclui avaliações completas e parciais, votos Abaixo/Certo/Acima e habilidades de 1 a 5 para alimentar níveis, reputação, métricas e rankings em futebol, vôlei e basquete.

Ela também cria uma partida de demonstração por dia entre 20/11/2026 e 12/12/2026, em bairros diferentes de São Paulo. Datas que já passaram há mais de duas horas são marcadas como finalizadas.

Para acrescentar somente essas partidas e contas de demonstração a um banco existente, execute `npm run seed:calendar --workspace=@huddle/api` (no Docker: `docker compose exec api npm run seed:calendar --workspace=@huddle/api`). A operação é transacional, pode ser repetida e interrompe se encontrar conflitos nos identificadores próprios dessa agenda. As contas usam o prefixo `calendario-` nos e-mails da tabela abaixo e a senha pública `huddle123`; use-as apenas em ambiente de testes.

O comando não altera bancos que já tenham contas. Para repopular, use um banco vazio ou um arquivo SQLite novo em `DATABASE_PATH`.

O banco padrão desta cópia já pode conter dados locais. Para usar uma cópia isolada de demonstração, crie e inicie a API com o mesmo caminho:

```sh
DATABASE_PATH=./data/huddle-demo.sqlite npm run api:seed
DATABASE_PATH=./data/huddle-demo.sqlite npm run api:start
```

### Regras principais

- **Nível recalibrado**: cada habilidade vale `(nota declarada × 3 + soma das notas recebidas) / (3 + nº de notas)`. Esse nível libera as partidas por faixa.
- **Entrada em partidas**: em qualquer modalidade, inclusive nas partidas livres, o participante precisa ter o esporte no perfil e confirmar sua autoavaliação. Partidas livres não impõem faixa mínima; partidas por nível também verificam a faixa recalibrada. Se faltar o esporte, a API responde `SPORT_REQUIRED` e o app abre o fluxo para adicionar, avaliar e voltar à partida.
- **Foto na entrada**: ao entrar numa partida, as habilidades declaradas naquele momento ficam salvas; a avaliação compara o desempenho com elas.
- **Reputação**: vem só dos votos Abaixo/Certo/Acima (`1 + 4 × % de "Certo"`).
- **Torneios (Huddle+)**: só assinantes criam e entram. O ranking não usa placar, só as notas de habilidade recebidas em torneios (média suavizada × 200, faixas Bronze/Prata/Ouro/Diamante).
- **Encerramento automático**: partidas não finalizadas são encerradas na primeira requisição recebida pela API depois de 24 horas do início.
- **Organização sai = partida cancelada**.
- **Plano grátis** cria e entra em partidas sem limite; o Huddle+ (R$ 9,90/mês) libera destaques, métricas de desempenho e torneios.
- **Pagamento simulado**: `POST /api/billing/checkout` só troca o plano; não há provedor de pagamento nem coleta de dados de cartão. Em produção a rota fica desligada, a menos que `ALLOW_SIMULATED_PLUS=true`.

## Rotas principais

- `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`
- `GET/PATCH/DELETE /api/me`, `PUT /api/me/sports`, `GET /api/me/usage`, `GET /api/me/matches`
- `GET /api/me/metrics` (Huddle+), `GET /api/rankings/:sport` (Huddle+), `GET /api/users/:id` (perfil público)
- `GET /api/matches`, `GET /api/matches/:id`, `POST /api/matches`
- `POST/DELETE /api/matches/:id/join`, `POST /api/matches/:id/cancel`
- `POST /api/billing/checkout`, `POST /api/billing/cancel` (simulados)
- Rotas de espera, aprovação, confirmação de presença, destaque e avaliações em `apps/api/src/app.ts`.
