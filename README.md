# RentX Cloud - Mini Marketplace de Aluguel

Sistema Full-Stack utilizando **NestJS**, **Angular/React**, **AWS (EC2,
S3, Lambda, SQS)**, **Docker**, **WebSockets**, **OAuth2**,
**Mensageria**, e **CI/CD**.

------------------------------------------------------------------------

# 📌 Visão Geral

O **RentX Cloud** é um sistema simples de aluguel de itens entre
usuários, porém altamente completo tecnicamente.\
O usuário pode autenticar via Google/Github, cadastrar itens com foto,
solicitar aluguel, aprovar/rejeitar pedidos e acompanhar tudo **em tempo
real**.

O projeto foi projetado para demonstrar habilidades avançadas:

-   Arquitetura distribuída
-   AWS Services (EC2, S3, Lambda, SQS)
-   Mensageria e processamento assíncrono
-   WebSockets
-   Autenticação moderna (OAuth 2.0)
-   Containers e deploy com Docker
-   Pipeline CI/CD
-   Logs, versionamento e boas práticas

------------------------------------------------------------------------
Abaixo será apresentado a proposta do desafio para esse projeto com sugestões pré-definidas, mas que podem ser alteradas no decorrer do desenvolvimento.

------------------------------------------------------------------------

# 🧱 Arquitetura Completa

<img src="./RentXCloud-Arch.png">

# 🎲 Diagrama do Banco

<a href="https://dbdiagram.io/d/RentXCloud-691786a66735e11170e5d202">
<img src="./RentXCloud-db.png">
</a>

# 🧩 Funcionalidades Obrigatórias

### ✔️ Autenticação Social

-   Login com **Google**
-   Login com **Github**

### ✔️ Itens para Aluguel

-   Cadastro de itens com foto (S3 Signed URL)
-   Filtros por categoria / preço / texto

### ✔️ Fluxo de Aluguel

Estados: - `PENDING`
- `APPROVED`
- `REJECTED`
- `IN_USE`
- `FINISHED`

Ações: - Solicitar aluguel
- Aprovar/rejeitar
- Finalizar aluguel

### ✔️ WebSockets

-   Notificações em tempo real
-   Mudança de status do aluguel
-   Atualização automática das telas

### ✔️ Mensageria (SQS ou RabbitMQ)

Eventos publicados:

``` json
{
  "event": "RENT_APPROVED",
  "rentId": "uuid",
  "itemId": "uuid",
  "ownerId": "uuid",
  "renterId": "uuid"
}
```

### ✔️ AWS Lambda

-   Processamento de imagens (thumbnail)
-   Envio de e-mails transacionais
-   Atualização da API via webhook

### ✔️ Upload de Imagens -- S3

-   URLs pré-assinadas
-   Policies seguras
-   Versionamento habilitado

### ✔️ Containerização

Docker Compose com: - API NestJS
- Banco PostgreSQL
- App React/Next.js
- App Angular
- RabbitMQ/SQS local (opcional)

------------------------------------------------------------------------

# 📦 Estrutura de Diretórios

    /api
      src/
      Dockerfile
    /web-app
      (React ou Angular)
    /admin
      (Angular ou React)
    infra/
      docker-compose.yml
      lambda/
      terraform/ (opcional)
    README.md

------------------------------------------------------------------------

# 🌐 Endpoints Principais

## Auth

    GET /auth/google
    GET /auth/github
    POST /auth/refresh

## Itens

    POST /items
    GET /items
    GET /items/:id
    PATCH /items/:id
    DELETE /items/:id

## Aluguel

    POST /rent/:itemId/request
    PATCH /rent/:id/approve
    PATCH /rent/:id/reject
    PATCH /rent/:id/finish

## Uploads

    GET /uploads/signed-url
    POST /uploads/webhook/lambda

------------------------------------------------------------------------

# 📨 Fluxo Assíncrono (SQS + Lambda)

1.  API envia evento → SQS
2.  Lambda consome evento
3.  Lambda envia e-mail
4.  Lambda atualiza API
5.  API envia WebSocket
6.  UI atualiza automaticamente

------------------------------------------------------------------------

# 🖼️ Fluxo de Upload para S3

1.  Front chama `/uploads/signed-url`
2.  API gera URL pré-assinada
3.  Imagem enviada direto para S3
4.  Evento `ObjectCreated` dispara Lambda
5.  Lambda cria thumbnail + metadados

------------------------------------------------------------------------

# 🛠️ Deploy com Docker (EC2)

### `docker-compose.yml` resumido:

``` yaml
services:
  api:
    build: ./api
    ports:
      - "3333:3333"
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: root
      POSTGRES_DB: rentx

  web:
    build: ./web-app
    ports:
      - "3000:80"

  admin:
    build: ./admin
    ports:
      - "4200:80"
```

------------------------------------------------------------------------

# 🚀 Pipeline CI/CD (GitHub Actions)

O pipeline ideal contém:

-   Lint & Tests
-   Build da API
-   Build dos front-ends
-   Build/push das imagens para Docker Hub
-   Deploy automático na EC2
-   Deploy da Lambda via Serverless Framework

------------------------------------------------------------------------

# 📬 Eventos SQS -- Estrutura

``` json
{
  "event": "RENT_REQUESTED",
  "data": {
    "rentId": "uuid",
    "itemId": "uuid",
    "ownerId": "uuid",
    "renterId": "uuid"
  }
}
```

------------------------------------------------------------------------

# 📚 Decisões Técnicas Adotadas

-   NestJS → módulo organizado por domain
-   WebSocket → Gateway + Events + Broadcasters
-   OAuth2 → Passport + Google/Github strategies
-   Upload → Signed URLs (melhor performance e segurança)
-   Lambda → processamento isolado e escalável
-   SQS → garante confiabilidade
-   Deploy via Docker → portável

------------------------------------------------------------------------

# 🧪 Testes Recomendados

### API

-   Unit tests (services)
-   E2E tests (supertest + Jest)
-   Testes de WebSocket

### Front-end

-   Vitest ou Jest
-   E2E com Playwright

------------------------------------------------------------------------

# 📝 Roadmap do Projeto

-   [ ] Criar estrutura base do backend
-   [ ] Criar fluxo OAuth2
-   [ ] Criar módulo de itens
-   [ ] Criar módulo de aluguel
-   [ ] Integrar S3
-   [ ] Implementar WebSocket
-   [ ] Criar fila SQS
-   [ ] Criar Lambda
-   [ ] Criar front React/Angular
-   [ ] Criar pipeline CI/CD
-   [ ] Deploy final na AWS

------------------------------------------------------------------------

# 👍 Conclusão

Este desafio entrega um sistema **simples no domínio**, porém
**extremamente rico tecnicamente** --- perfeito para mostrar
proficiência em:

-   Arquitetura cloud
-   Microserviços e mensagens
-   Full-Stack moderno
-   AWS Serverless
-   Docker e CI/CD
-   Sistemas em tempo real
