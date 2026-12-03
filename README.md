# Pet Connect (Pets+) — API Back-end

[![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)]()
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?logo=springboot&logoColor=white)]()
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)]()
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)]()

API REST desenvolvida em equipe durante a formação **+praTI** para a plataforma **Pet Connect (Pets+)** — um sistema voltado à gestão de perfis (Tutores, Clínicas e ONGs), cadastro de pets com imagem e carteira digital de saúde (`PetCard`) com controle de vacinas e condições clínicas.

- **Repositório do Front-end (equipe):** https://github.com/BrunnoCarvalho/pet-connect-fe

## Minha contribuição no projeto

Como integrante do time de back-end, atuei diretamente nas entregas abaixo (organizadas via GitFlow, branches `KAN-*` e Pull Requests revisados na branch `development`):

- **Modelagem polimórfica com herança JPA:** refatoração de `User` (especializado em `Tutor`, `Clinica` e `Ong`) e de `Pet` (especializado em `Dog` e `Cat`), com DTOs e mappers adaptados.
- **Carteira do Pet (`PetCard`):** criação da entidade com relacionamento `OneToOne`, campo `healthConditions`, repository customizado, service, DTO e controller REST (`KAN-5`).
- **Módulo de Pets (`Pet`):** implementação do CRUD completo e upload de imagem via `multipart/form-data` com `FileStorageService` (`KAN-3`).
- **Módulo de Vacinas (`Vaccine`):** criação do cadastro de vacinas vinculadas ao `PetCard`.
- **Manutenção e padronização de `User`:** ajustes no CRUD, validação por grupos (`ValidationGroups`) e padronização de rotas (`KAN-2`).

## Stack tecnológica

- **Java 17** e **Spring Boot 3.5.4**
- **Spring Web** e **Spring Data JPA (Hibernate)**
- **Bean Validation (`jakarta.validation`)** e **Lombok**
- **PostgreSQL 15** (produção/Docker) e **H2** (testes em memória)
- **Spring Dotenv**, **Docker** e **Docker Compose**

## Estrutura do projeto

```text
src/main/java/com/petconnectbe/
├── config/          # Configuracao web e recursos estaticos
├── controllers/     # Endpoints REST (User, Address, Pet, PetCard, Vaccine)
├── dto/             # Objetos de transferencia e validacao de entrada
├── mappers/         # Conversao entre entidades polimorficas e DTOs
├── models/          # Entidades JPA (User/Tutor/Clinica/Ong, Pet/Dog/Cat, PetCard, Vaccine, Address)
├── repositories/    # Interfaces Spring Data JPA
├── services/        # Contratos e implementacoes de regras de negocio e upload de arquivos
└── validation/      # Grupos de validacao para criacao e atualizacao
```

## Principais endpoints

| Recurso | Método | Rota | Descrição |
| --- | --- | --- | --- |
| Usuários | `POST` | `/api/v1/users` | Cadastra novo usuário (`Tutor`, `Clinica` ou `Ong`) |
| Usuários | `GET` | `/api/v1/users` | Lista todos os usuários |
| Usuários | `GET` | `/api/v1/users/{id}` | Busca usuário por UUID |
| Usuários | `PUT` | `/api/v1/users/{id}` | Atualiza dados do usuário |
| Usuários | `DELETE` | `/api/v1/users/{id}` | Remove usuário |
| Endereços | `POST` | `/api/v1/addresses` | Cadastra endereço |
| Endereços | `GET` | `/api/v1/addresses` | Lista endereços |
| Endereços | `GET` | `/api/v1/addresses/{id}` | Busca endereço por UUID |
| Pets | `POST` | `/pets` | Cadastra pet (`multipart/form-data`: `pet` JSON + `image` opcional) |
| Pets | `POST` | `/pets/{id}/image` | Atualiza imagem do pet (`multipart/form-data`) |
| Pets | `GET` | `/pets` | Lista todos os pets |
| Pets | `GET` | `/pets/{id}` | Busca pet por ID |
| Pets | `PUT` | `/pets/{id}` | Atualiza dados do pet |
| Pets | `DELETE` | `/pets/{id}` | Remove pet |
| Carteira do Pet | `POST` | `/pet-cards` | Cria carteira de saúde (`PetCard`) |
| Carteira do Pet | `GET` | `/pet-cards/pet/{petId}` | Busca carteira pelo ID do pet |
| Carteira do Pet | `PUT` | `/pet-cards/{id}` | Atualiza informações e condições de saúde |
| Carteira do Pet | `DELETE` | `/pet-cards/{id}` | Remove carteira |
| Vacinas | `POST` | `/api/vaccines/pet-card/{petCardId}` | Registra vacina vinculada a um `PetCard` |

## Como executar com Docker Compose

1. Clone o repositório e crie o `.env` a partir do modelo:

```bash
git clone https://github.com/mgbmoura/Pet-Connect-be.git
cd Pet-Connect-be
cp .env.example .env
```

2. Suba o banco PostgreSQL e a API:

```bash
docker compose up --build
```

A API ficará disponível em `http://localhost:8080` e o PostgreSQL na porta `5433`.

## Como executar localmente com Maven Wrapper

Com o PostgreSQL ativo e as variáveis configuradas no `.env` (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`):

```bash
./mvnw spring-boot:run
```

Para executar os testes (usando H2 em memória):

```bash
./mvnw test
```

## Fluxo de trabalho adotado pela equipe

O desenvolvimento colaborativo seguiu GitFlow simplificado integrado ao Kanban:
- Branch principal de integração: `development`, consolidada na `main`.
- Branches por tarefa seguindo o padrão `KAN-<numero>-<descricao>` e `feature/KAN-<numero>-<descricao>`.
- Pull Requests obrigatórios para revisão antes do merge.

## Autor (contribuição neste repositório)

Marcelo Giulian - [GitHub](https://github.com/mgbmoura) | [LinkedIn](https://www.linkedin.com/in/marcelo-giulian)
