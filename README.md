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

## Estratégia de branches (GitFlow)

| Branch | Uso |
|---|---|
| `main` | Versões entregues. Recebe apenas `release/*` e `hotfix/*`, e cada versão ganha uma tag `vX.Y.Z` |
| `develop` | Integração do trabalho da equipe |
| `feature/*` | Uma funcionalidade ou tarefa. Sai da `develop` e volta para ela por Pull Request |
| `release/*` | Preparação de uma versão. Vai para a `main` e volta para a `develop` |
| `hotfix/*` | Correção urgente. Sai da `main` e volta para a `main` e a `develop` |

Toda mudança em `main` e `develop` entra por Pull Request, com aprovação de outro integrante.
