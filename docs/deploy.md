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
como root, não permite gravação. Opções:

- Ajustar o dono: `docker compose run --rm --no-deps -u root --entrypoint chown pokedex -R 10001:10001 /app/data`
- Ou começar do zero: `docker compose down -v` (apaga o time salvo)

## Ensaio de deploy e rollback (evidências)

> Preencher na Tarefa 10 com os comandos e saídas reais.

### 1.2.0
```
(cole aqui: pull, up, health com "version":"1.2.0")
```

### 1.3.0
```
(cole aqui: health com "version":"1.3.0" e o Pokémon ainda no time)
```

### Volta para 1.2.0
```
(cole aqui: health com "version":"1.2.0" e o Pokémon ainda no time)
```
