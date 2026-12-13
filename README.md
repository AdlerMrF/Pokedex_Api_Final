# Pokédex API – Projeto Final de Integração DevOps

API REST para montar e salvar um time de até 6 Pokémon, com frontend próprio e banco SQLite. O foco do projeto é o ciclo de DevOps: versionamento, integração contínua, testes, artefato, implantação, segurança e observabilidade.

## Integrantes

| Nome | GitHub | Frente |
|---|---|---|
| Samuel Maciel Fonseca | [@taik4](https://github.com/taik4) | API, testes e observabilidade |
| Vinicius | [@Vinicius665a](https://github.com/Vinicius665a) | Frontend, Docker e deploy |
| Adler Murga | [@AdlerMrF](https://github.com/AdlerMrF) | CI/CD, segurança e documentação |

## Origem do projeto

A aplicação base (API, frontend, Dockerfile e testes iniciais) foi criada por Samuel Maciel Fonseca em [samuelmfonseca/pokedex](https://github.com/samuelmfonseca/pokedex). Este repositório parte dela e acrescenta o pipeline completo, a imagem publicada, o deploy com Docker Compose, a auditoria de segurança e a observabilidade.

## Tecnologias

| Área | Ferramentas |
|---|---|
| API | Rust, Axum, SQLite |
| Frontend | HTML, CSS e JavaScript, com dados da [PokeAPI](https://pokeapi.co) |
| Artefato | Docker, Docker Compose, GitHub Container Registry (GHCR) |
| CI/CD | GitHub Actions |
| Segurança | cargo-audit, Dependabot |
| Observabilidade | `/api/health` e `tracing` (logs) |

## Como executar

Requisito: Docker com o Compose v2. Não é preciso instalar Rust nem criar `.env`.

```bash
git clone https://github.com/AdlerMrF/Pokedex_Api_Final.git
cd Pokedex_Api_Final
docker compose up -d --no-build --wait   # usa a imagem publicada no GHCR
```

Para construir a partir do código: `docker compose up -d --build --wait`.

Abra http://localhost:8080. Para testar a API:

```bash
curl http://localhost:8080/api/health
curl -X POST http://localhost:8080/api/team -H "Content-Type: application/json" -d '{"pokemon_id":25,"name":"pikachu","types":["electric"]}'
curl http://localhost:8080/api/team
```

Todas as rotas e os códigos de erro estão em [docs/api.md](docs/api.md).

### Configuração

Variáveis do Compose, com exemplo em [.env.example](.env.example):

| Variável | Padrão | Uso |
|---|---|---|
| `POKEDEX_TAG` | `latest` | Versão da imagem |
| `HOST_PORT` | `8080` | Porta no computador |
| `RUST_LOG` | `info` | Nível dos logs |

A API também lê `PORT`, `DB_PATH` e `STATIC_DIR`, já definidas na imagem. Os padrões fora do Docker estão em [docs/api.md](docs/api.md).

## Estratégia de branches (GitFlow)

| Branch | Uso |
|---|---|
| `main` | Versões entregues. Recebe apenas `release/*` e `hotfix/*`, e cada versão ganha uma tag `vX.Y.Z` |
| `develop` | Integração do trabalho da equipe |
| `feature/*` | Uma funcionalidade ou tarefa. Sai da `develop` e volta para ela por Pull Request |
| `release/*` | Preparação de uma versão. Vai para a `main` e volta para a `develop` |
| `hotfix/*` | Correção urgente. Sai da `main` e volta para a `main` e a `develop` |

Exceção na 1.3.0: Docker, Compose e ajustes do frontend entraram direto na `main` ([#18](https://github.com/AdlerMrF/Pokedex_Api_Final/pull/18) a [#24](https://github.com/AdlerMrF/Pokedex_Api_Final/pull/24)) e depois foram integrados à `develop`.

Toda mudança em `main` e `develop` entra por Pull Request, com aprovação de outro integrante.

## Pipeline de CI/CD

Arquivo: [.github/workflows/ci.yml](.github/workflows/ci.yml). Roda em toda Pull Request, em todo push na `main` e na `develop` e em tags `v*`.

| Etapa | Job | O que faz |
|---|---|---|
| Construção e teste | `Testes` | Obtém o código, prepara o Rust, compila e roda os testes |
| Verificação de segurança | `Segurança` | Procura dependências vulneráveis com `cargo audit` |
| Artefato | `Imagem` | Constrói a imagem, sobe um container e consulta `/api/health` |
| Entrega | `Imagem` | Publica no GHCR a mesma imagem que foi testada. Não roda em Pull Request |

`Imagem` só começa se `Testes` e `Segurança` passarem. Qualquer falha interrompe o pipeline, e nada é publicado.

## Testes automatizados

São 10 testes em `src/main.rs`, com SQLite em memória. Cobrem validação de apelido e de Pokémon, limite de 6 por time, repetidos, reordenação, exclusão, o health com o banco funcionando e com falha e o limite do apelido igual no frontend e na API.

```bash
docker run --rm -v "$PWD":/app -w /app rust:1-slim-bookworm cargo test --locked
```

## Artefato

Imagem Docker em `ghcr.io/adlermrf/pokedex_api_final`:

| Tag | Origem |
|---|---|
| `sha-<commit>` | Cada execução que publica; liga a imagem ao commit exato |
| `develop` | Último estado da `develop` |
| `latest` | Último estado da `main` |
| `X.Y.Z` | Tag `vX.Y.Z` criada na `main` |

As versões publicadas estão em [Releases](https://github.com/AdlerMrF/Pokedex_Api_Final/releases).

## Implantação, atualização e rollback

A implantação usa a imagem pronta do GHCR, sem recompilar. O banco fica no volume `pokedex-data`, separado do container.

```bash
cp .env.example .env        # defina POKEDEX_TAG=1.3.0
docker compose pull
docker compose up -d --no-build --wait
curl http://localhost:8080/api/health
```

- **Atualizar:** trocar `POKEDEX_TAG` pela versão nova e repetir os comandos.
- **Rollback:** repetir com a versão anterior. O time salvo continua no volume.
- **Conferir:** `/api/health` informa a versão em execução.
- **Da 1.2.0 para a 1.3.0:** ajustar antes o dono do volume, porque a 1.3.0 não roda como root.

O passo a passo e o ensaio completo, com as saídas reais, estão em [docs/deploy.md](docs/deploy.md).

## Segurança

- **Dependências:** a auditoria roda em todo pipeline. A primeira execução sobre o código base encontrou 4 vulnerabilidades, corrigidas com a atualização da `rusqlite` e das demais dependências. O Dependabot propõe atualizações toda semana.
- **Credenciais:** nenhuma senha no repositório. O pipeline usa o `GITHUB_TOKEN` temporário do GitHub, com permissão de escrita em pacotes só no job que publica.
- **Branches:** `main` e `develop` recusam push direto e exigem aprovação de outro integrante e os jobs `Testes`, `Segurança` e `Imagem` verdes.
- **Imagem:** build em duas etapas; a imagem final leva só o binário, o frontend e o `curl` do healthcheck. Roda com um usuário sem root (UID 10001), e o Compose impede ganho de privilégios.

## Monitoramento e logs

- **Health:** `GET /api/health` consulta o banco e responde 200 com a versão, ou 503 se o banco falhar.
- **Logs:** `docker compose logs pokedex` mostra método, rota, status e duração de cada requisição, além dos erros internos.
- **Healthcheck:** o Docker consulta `/api/health` a cada 30 segundos; `docker compose ps` mostra o estado.
- **Métricas (em preparação):** a pasta [monitoring](monitoring) traz a configuração do Prometheus, dos alertas e do painel do Grafana. A API ainda não expõe `/metrics`, então eles não fazem parte da entrega.

Para identificar uma falha depois da implantação: conferir `/api/health`, ler os logs e, se a versão nova for a causa, fazer o rollback.

## Evidências do pipeline

### Teste quebrado de propósito ([PR #14](https://github.com/AdlerMrF/Pokedex_Api_Final/pull/14))

| Execução | Resultado | Explicação |
|---|---|---|
| [48906677864](https://github.com/AdlerMrF/Pokedex_Api_Final/actions/runs/48906677864) | Falha | O teste `frontend_uses_same_nickname_limit_as_api` mostrou que o frontend aceitava 20 caracteres no apelido, e a API, 12. O job `Imagem` não rodou e o merge ficou bloqueado |
| [48906829707](https://github.com/AdlerMrF/Pokedex_Api_Final/actions/runs/48906829707) | Sucesso | O campo do frontend passou a aceitar 12 caracteres, e os três jobs passaram |

### Erro de construção da imagem ([PR #2](https://github.com/AdlerMrF/Pokedex_Api_Final/pull/2))

| Execução | Resultado | Explicação |
|---|---|---|
| [48901505643](https://github.com/AdlerMrF/Pokedex_Api_Final/actions/runs/48901505643) | Falha | O job `Imagem` parou com `open Dockerfile: no such file or directory`: o pipeline já construía a imagem, mas o `Dockerfile` não estava no repositório |
| [48902802188](https://github.com/AdlerMrF/Pokedex_Api_Final/actions/runs/48902802188) | Sucesso | Com o `Dockerfile` incluído na mesma Pull Request ([#2](https://github.com/AdlerMrF/Pokedex_Api_Final/pull/2)), os três jobs passaram |

### Versões publicadas

| Execução | Resultado | Explicação |
|---|---|---|
| [49159050795](https://github.com/AdlerMrF/Pokedex_Api_Final/actions/runs/49159050795) | Sucesso | A tag `v1.2.0` publicou a imagem `1.2.0` |
| [49159055336](https://github.com/AdlerMrF/Pokedex_Api_Final/actions/runs/49159055336) | Sucesso | A tag `v1.3.0` publicou a imagem `1.3.0` |

O [PDF de evidências](docs/evidencias/evidencias.pdf), as capturas de tela e os [slides](docs/apresentacao.pptx) estão na pasta [docs](docs).

## Limites conhecidos

- Não há login: existe um único time por instalação.
- A API aceita requisições de qualquer origem (CORS aberto).
- O SQLite atende uma única instância. Para rodar várias, seria preciso um banco separado, como o PostgreSQL.
