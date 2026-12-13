# Deploy da Pokédex API

A imagem é publicada pelo pipeline em `ghcr.io/adlermrf/pokedex_api_final`.
O deploy é local, com Docker Compose; atualizar ou voltar versão é trocar a tag.

## Requisitos

- Docker 24+ com o plugin Docker Compose v2 (`docker compose version`)
- Acesso à internet para baixar a imagem do GHCR (o pacote é público)

## Variáveis

| Variável | Padrão | Função |
|---|---|---|
| `POKEDEX_TAG` | `latest` | Versão da imagem (`1.2.0`, `1.3.0`, `latest`) |
| `HOST_PORT` | `8080` | Porta do host que aponta para a 8080 do container |
| `RUST_LOG` | `info` | Nível de log da API |

Sem `.env`, o Compose usa os padrões. Para fixar versões, copie o exemplo:
`Copy-Item .env.example .env` (PowerShell) ou `cp .env.example .env` (Linux/macOS).

## Subir

```bash
docker compose pull
docker compose up -d --no-build --wait
curl http://localhost:8080/api/health
```

Esperado: `{"status":"ok","version":"<versão>"}`.

Para construir localmente em vez de baixar: `docker compose up -d --build --wait`.

## Atualizar

1. Edite `.env`: `POKEDEX_TAG=1.3.0`
2. `docker compose pull`
3. `docker compose up -d --no-build --wait`
4. Confira `curl http://localhost:8080/api/health` (versão nova)

**Da 1.2.0 para a 1.3.0:** faça antes o ajuste de [dono do volume](#volume-criado-pela-imagem-antiga-root). Só é preciso uma vez.

O time salvo fica no volume `pokedex-data` e sobrevive à troca.
Não use `docker compose down -v`: o `-v` apaga o volume.

## Rollback

Mesmo procedimento, com a tag anterior (`POKEDEX_TAG=1.2.0`). Os dados continuam no volume.

## Diagnosticar falha

```bash
docker compose ps              # coluna STATUS deve estar "healthy"
docker compose logs --tail=50 pokedex
curl -i http://localhost:8080/api/health   # 503 = banco inacessível
```

## Volume criado pela imagem antiga (root)

A imagem agora roda como usuário `pokedex` (UID 10001). Um volume criado antes,
como root (caso da 1.2.0), não permite gravação: a 1.3.0 não inicia e o log mostra
`attempt to write a readonly database`. Opções:

- Ajustar o dono: `docker compose run --rm --no-deps -u root --entrypoint chown pokedex -R 10001:10001 /app/data`
- Ou começar do zero: `docker compose down -v` (apaga o time salvo)

## Ensaio de deploy e rollback (evidências)

Feito em 13/12/2026 com as imagens públicas do GHCR e um volume novo. Em cada etapa,
`POKEDEX_TAG` foi trocada e o serviço foi recriado com `docker compose pull` e
`docker compose up -d --no-build --wait`. As respostas abaixo estão resumidas aos campos relevantes.

### 1. Implantação da 1.2.0

```
GET  /api/health  → 200 {"status":"ok","version":"1.2.0"}
POST /api/team    → 201 pikachu
```

### 2. Atualização para a 1.3.0: falha e correção

A primeira tentativa falhou. O volume tinha sido criado pela 1.2.0, que roda como root, e a 1.3.0 roda com o UID 10001:

```
$ docker compose up -d --no-build --wait
container pokedex-ensaio-pokedex-1 is unhealthy

$ docker compose logs --tail 4
não foi possível abrir o banco SQLite: ... "attempt to write a readonly database"
```

Correção, sem perder dados:

```
$ docker compose run --rm --no-deps -u root --entrypoint chown pokedex -R 10001:10001 /app/data
$ docker compose restart
POST /api/team    → 201 bulbasaur (position 2: o pikachu continua no time)
```

### 3. Rollback para a 1.2.0

```
GET  /api/health  → 200 {"status":"ok","version":"1.2.0"}
GET  /api/team    → 200 pikachu, bulbasaur
POST /api/team    → 201 charmander
```

### 4. Nova atualização para a 1.3.0

```
GET  /api/health  → 200 {"status":"ok","version":"1.3.0"}
$ docker compose exec pokedex id -u
10001
GET  /api/team    → 200 pikachu, bulbasaur, charmander
POST /api/team    → 201 squirtle
$ docker compose ps
... Up 6 seconds (healthy)   0.0.0.0:18080->8080/tcp
```

Resultado: o time foi preservado em todas as trocas, e o ajuste do volume só foi necessário na primeira atualização.
