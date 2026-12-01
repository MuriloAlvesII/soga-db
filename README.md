# SOGA-DB

Repositório responsável pelo gerenciamento dos dados do **SOGA (Sistema de Organização e Gestão de Arquivos)**.

O `soga-db` reúne o **banco de dados SQLite** e a **API desenvolvida com FastAPI**, responsável por disponibilizar os recursos de acesso e gerenciamento dos dados utilizados pelo sistema.

## Objetivo

O SOGA tem como objetivo melhorar a organização, o armazenamento e a recuperação de arquivos, proporcionando maior agilidade e eficiência na busca por documentos específicos.

Este repositório é responsável pela camada de dados do sistema.

## Responsabilidades

- Gerenciamento do banco de dados SQLite;
- Criação e manutenção da estrutura do banco;
- Controle das migrations;
- Inserção de dados iniciais para desenvolvimento e testes;
- Desenvolvimento da API com FastAPI;
- Acesso e gerenciamento dos dados;
- Disponibilização dos recursos necessários para integração com o `soga-back`.

## Tecnologias

- Python
- FastAPI
- SQLite

## Estrutura do projeto

```text
soga-db/
├── README.md
├── .gitignore
│
├── database/
│   ├── migrations/
│   └── seeds/
│
└── src/
    └── api/
        ├── main.py
        ├── database.py
        ├── models/
        └── routes/
```

### Database

A pasta `database/` contém os recursos relacionados à estrutura e aos dados do banco.

```text
database/
├── migrations/
└── seeds/
```

#### Migrations

As migrations são responsáveis pela criação e evolução da estrutura do banco de dados.

Exemplo:

```text
001_create_perfil.sql
002_create_setor.sql
003_create_usuario.sql
004_create_categoria.sql
```

#### Seeds

Os seeds são utilizados para inserir dados iniciais ou dados de teste no banco.

Exemplo:

```text
dados_iniciais.sql
```

### API

A API utiliza o **FastAPI** para disponibilizar os recursos de acesso aos dados do SOGA.

```text
src/api/
├── main.py
├── database.py
├── models/
└── routes/
```

- `main.py` — inicialização da API;
- `database.py` — conexão e acesso ao SQLite;
- `models/` — representação das entidades utilizadas pela API;
- `routes/` — definição das rotas/endpoints da API.

## Arquitetura

O `soga-db` faz parte de uma arquitetura dividida em três repositórios:

```text
SOGA-FRONT
Interface, estética e aparência
        │
        ▼
SOGA-BACK
Integração entre Front e DB
        │
        ▼
SOGA-DB
FastAPI + SQLite
        │
        ▼
Banco de Dados
```

### Repositórios relacionados

- **[soga-front](https://github.com/MuriloAlvesII/soga-frontend.git)** — interface, estética, aparência e experiência de uso do sistema.
- **[soga-back](https://github.com/MuriloAlvesII/soga-backend.git)** — integração entre o frontend e o `soga-db`.
- **[soga-db](https://github.com/MuriloAlvesII/soga-db.git)** — API e banco de dados do sistema.

## Status

Em desenvolvimento.

## Projeto

**[SOGA — Sistema de Organização e Gestão de Arquivos](https://github.com/MuriloAlvesII/Sistema-de-Organizacao-e-Gerenciamento-de-Arquivos.git)**
