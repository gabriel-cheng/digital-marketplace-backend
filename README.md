# Advanced FullStack Payments Platform

![status](https://img.shields.io/badge/STATUS-EM%20DESENVOLVIMENTO-%2300C853?style=flat-square)
[![license](https://img.shields.io/badge/LICENSE-MIT-%2300C853?style=flat-square)](./LICENSE)

Este projeto é uma plataforma FullStack construída com **microsserviços
em Python**, banco de dados **PostgreSQL**, mensageria com **RabbitMQ**,
autenticação JWT, integração completa com **Mercado Pago (PIX e Cartão
de crédito)** e frontend em **React + Typescript**.

O objetivo é praticar os requisitos exigidos em vagas de **Desenvolvedor
Python Back-End** e **FullStack**, incluindo:

-   Microsserviços\
-   Integrações com APIs de pagamento\
-   Cloud Computing (AWS)\
-   Docker e Docker Compose\
-   Testes automatizados\
-   CI/CD\
-   Observabilidade

------------------------------------------------------------------------

# 📁 Arquitetura do Projeto

    /project-root
     ├── backend
     │   ├── gateway-api
     │   ├── auth-service
     │   ├── orders-service
     │   ├── payments-service
     │   └── product-service
     ├── frontend
     │   └── react-app
     ├── infra
     │   ├── docker
     │   ├── aws
     │   └── ci-cd
     └── README.md
     
------------------------------------------------------------------------

# 📐 Arquitetura da aplicação

Frontend (React 19 + TypeScript)
             |
             v
       API Gateway
             |
   ---------------------
   |        |          |
Products  Orders    Payments
Service   Service   Service
(FastAPI) (FastAPI) (Flask or FastAPI)

             |
             v
      Notifications Service (FastAPI)
             |
             v
            SQS

------------------------------------------------------------------------

# 🧩 Microsserviços Backend (Python)

  Serviço            Tecnologia   Função
  ------------------ ------------ ----------------------------------------
  gateway-api        FastAPI      API Gateway e validação JWT
  auth-service       FastAPI      Autenticação, usuários e JWT
  orders-service     FastAPI      Gestão de pedidos
  product-service    Flask        CRUD de produtos
  payments-service   FastAPI      Integração Mercado Pago (PIX e Cartão)

------------------------------------------------------------------------

# 🎨 Frontend

-   React 19\
-   Typescript\
-   React Router\
-   React Query\
-   Hooks\
-   Context API\
-   Bootstrap ou Styled Components

------------------------------------------------------------------------

# ☁️ Integração com AWS

-   ECS Fargate\
-   RDS PostgreSQL\
-   S3\
-   CloudWatch\
-   API Gateway

------------------------------------------------------------------------

# 📦 Pré-requisitos

-   Python 3.12\
-   Node.js 22+\
-   Docker e Docker Compose\
-   Git

------------------------------------------------------------------------

# 🚀 Como rodar o projeto

## 1° --- Clone o repositório

    git clone https://github.com/seu-usuario/advanced-fullstack-payments.git
    cd advanced-fullstack-payments

## 2° --- Suba tudo com Docker

    docker compose up --build

## 3° --- Rodar serviços manualmente

### Backend

    cd backend/auth-service
    pip install -r requirements.txt
    uvicorn main:app --reload

### Frontend

    cd frontend/react-app
    npm install
    npm start

------------------------------------------------------------------------

# 🌐 Endpoints Principais

-   API Gateway: http://localhost:8000\
-   Frontend: http://localhost:3000

------------------------------------------------------------------------

# 🛠️ Tecnologias Utilizadas

### Backend

-   Python, FastAPI, Flask\
-   PostgreSQL, SQLAlchemy\
-   Docker, RabbitMQ\
-   Mercado Pago SDK

### Frontend

-   React, Typescript\
-   React Query\
-   Hooks

### DevOps

-   Docker Compose\
-   Pytest, Jest\
-   GitHub Actions\
-   AWS

------------------------------------------------------------------------

# 🧪 Testes

### Backend

    pytest -vv

### Frontend

    npm test

------------------------------------------------------------------------

# 🔍 Observabilidade

-   Prometheus\
-   Grafana\
-   CloudWatch\
-   Loguru

------------------------------------------------------------------------

# ✒️ Autor

**Gabriel Carvalho**\
Desenvolvimento FullStack e arquitetura\
https://gabrielcarvalho.tech
