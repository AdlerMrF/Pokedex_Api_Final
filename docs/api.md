# API da Pokédex

API REST que gerencia um time de até 6 Pokémon persistido em SQLite. O mesmo
servidor também entrega o frontend estático.

- **Base (desenvolvimento):** `http://localhost:3000`
- **Base (container):** `http://localhost:8080`
- **Formato:** JSON em todas as rotas sob `/api`.

## Variáveis de ambiente

| Variável | Padrão | Função |
|---|---|---|
| `PORT` | `3000` | Porta HTTP do servidor |
| `DB_PATH` | `data/pokedex.db` | Arquivo do banco SQLite |
| `STATIC_DIR` | `.` | Pasta com `index.html`, `style.css` e `script.js` |
| `RUST_LOG` | `info` | Nível dos logs (`error`, `warn`, `info`, `debug`, `trace`) |

## Modelo `TeamMember`

```json
{
  "id": 1,
  "pokemon_id": 25,
  "name": "pikachu",
  "nickname": "Faísca",
  "types": ["electric"],
  "sprite": "https://.../25.png",
  "position": 1,
  "created_at": "2026-12-11 12:00:00"
}
```

`nickname` e `sprite` podem ser `null`. `nickname` é opcional e tem no máximo
12 caracteres (contados por caractere, não por byte).

## Rotas

### `GET /api/health`

Verifica o banco e informa a versão. Não recebe corpo.

- **200** — banco acessível: `{"status":"ok","version":"<versão do Cargo.toml>"}`
- **503** — banco inacessível: `{"status":"error"}` (a causa vai só para o log)

```bash
curl -i http://localhost:3000/api/health
```

### `GET /api/team`

Lista o time, ordenado por `position` e depois `id`.

- **200** — array de `TeamMember` (pode ser vazio)

```bash
curl http://localhost:3000/api/team
```

### `POST /api/team`

Adiciona um Pokémon ao time.

- **201** — `TeamMember` criado
- **400** — `pokemon_id <= 0`, `name` vazio ou apelido com mais de 12 caracteres
- **409** — Pokémon já está no time, ou time já tem 6

```bash
curl -i -X POST http://localhost:3000/api/team \
  -H 'content-type: application/json' \
  -d '{"pokemon_id":25,"name":"pikachu","types":["electric"],"nickname":"Faísca"}'
```

### `PUT /api/team/order`

Salva a nova ordem do time. O corpo deve conter exatamente os `id` do time.

- **200** — array de `TeamMember` na nova ordem
- **400** — a lista de `ids` não bate com o time atual

```bash
curl -i -X PUT http://localhost:3000/api/team/order \
  -H 'content-type: application/json' \
  -d '{"ids":[2,1]}'
```

### `PATCH /api/team/{id}`

Altera o apelido de um membro.

- **200** — `TeamMember` atualizado
- **400** — apelido com mais de 12 caracteres
- **404** — `id` não está no time

```bash
curl -i -X PATCH http://localhost:3000/api/team/1 \
  -H 'content-type: application/json' \
  -d '{"nickname":"Trovão"}'
```

### `DELETE /api/team/{id}`

Remove um membro do time.

- **204** — removido
- **404** — `id` não está no time

```bash
curl -i -X DELETE http://localhost:3000/api/team/1
```

## Códigos de erro

Exceto em `/api/health` e no `DELETE` (204), o corpo de erro é
`{"error":"<mensagem>"}`.

| Código | Quando |
|---|---|
| 400 Bad Request | Entrada inválida (id, nome ou apelido) |
| 404 Not Found | Membro inexistente |
| 409 Conflict | Pokémon duplicado ou time cheio |
| 500 Internal Server Error | Falha inesperada (detalhe só no log) |
| 503 Service Unavailable | Banco inacessível no `/api/health` |

## Testes

`cargo test --locked` — **10 testes**.

| Teste | Verifica |
|---|---|
| `clean_nickname_trims_and_treats_blank_as_none` | Apelido é aparado; em branco vira `None` |
| `clean_nickname_rejects_more_than_12_chars` | Rejeita mais de 12 caracteres; conta caracteres, não bytes |
| `validate_new_member_rejects_invalid_id_or_blank_name` | Exige `pokemon_id > 0` e `name` não vazio |
| `same_ids_ignores_order_but_not_content` | Comparação de ids ignora ordem, não conteúdo |
| `api_health_returns_ok_and_version` | `/api/health` responde 200 com `status` e `version` |
| `api_health_returns_503_when_database_fails` | `/api/health` responde 503 quando o banco falha |
| `api_add_list_and_delete_member` | Ciclo criar, listar, remover e 404 ao remover de novo |
| `api_rejects_duplicate_and_seventh_member` | Rejeita duplicado e o sétimo membro |
| `api_reorder_requires_exact_ids` | Reordena com os ids exatos; rejeita listas erradas |
| `frontend_uses_same_nickname_limit_as_api` | O campo de apelido do frontend usa o mesmo limite de 12 caracteres da API |
