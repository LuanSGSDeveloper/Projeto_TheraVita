# TheraVita

> Sistema de gestão de pacientes para clínica de fisioterapia

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat&logo=sqlalchemy&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)
![LGPD](https://img.shields.io/badge/LGPD-compliant-green?style=flat)

---

## Sobre o projeto

O **TheraVita** é uma plataforma web voltada à gestão operacional de clínicas de fisioterapia, cobrindo formulação de tratamentos, gerenciamento de pacientes e agendamento de serviços. A interface foi desenvolvida com foco em usabilidade e eficiência para o administrador.

---

## Stack tecnológica

| Camada | Tecnologia |
|---|---|
| Back-end | Python + Flask |
| Banco de dados | PostgreSQL (Neon) |
| ORM | SQLAlchemy |
| Front-end | HTML + JavaScript + CSS |
| API | API-RESTX + Swagger (Flasgger) |
| Infraestrutura | Docker + Docker Compose |

---

## Funcionalidades

- Cadastro e gerenciamento de pacientes
- Agendamento e controle de sessões
- Formulação e acompanhamento de tratamentos
- Documentação interativa via Swagger UI
- Logs de ponta a ponta para monitoramento *(modo desenvolvimento)*

---

## Segurança

O TheraVita adota múltiplas camadas de segurança, em conformidade com a **Lei Geral de Proteção de Dados (LGPD) — Lei nº 13.709/2018**.

- **JWT Token** — autenticação e controle de sessão em todas as rotas protegidas
- **2FA via TOTP** — compatível com Google Authenticator, Authy e Microsoft Authenticator; gera um código de 6 dígitos renovado a cada 30 segundos após leitura de QR-Code
- **Validação de CPF** — verificação por algoritmo de dígitos verificadores, com formato e auto-increment predefinidos
- **Hash de senha** — armazenamento com hash seguro, sem possibilidade de decodificação em texto puro

> ⚠️ A segurança da interface Swagger ainda está em desenvolvimento.

---

## Como executar

### Pré-requisitos

- [Docker](https://www.docker.com/) e [Docker Compose](https://docs.docker.com/compose/) instalados
- Arquivo `.env` configurado com as variáveis de ambiente necessárias

### Subindo o serviço

```bash
docker compose up --build
```

A imagem Docker já está pré-configurada. Após o build, a aplicação estará disponível localmente.

---

## Status do projeto

| Recurso | Status |
|---|---|
| API REST | ✅ Funcional |
| Autenticação JWT | ✅ Funcional |
| 2FA / TOTP | ✅ Funcional |
| Validação de CPF | ✅ Funcional |
| Docker | ✅ Configurado |
| Segurança do Swagger | 🔧 Em desenvolvimento |

---

## Licença

Este projeto segue as diretrizes da LGPD (Lei nº 13.709/2018) no tratamento e proteção de dados pessoais.
