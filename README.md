# Oi, eu sou o Igor 👋

Desenvolvedor backend. Crio APIs em TypeScript, com atenção a testes, segurança e código organizado em módulos. Programo em par com agentes de IA.

[![Tempo total no WakaTime](https://wakatime.com/badge/user/56f4b49c-a8a8-4065-948e-09b3ec5f75c5.svg)](https://wakatime.com/@56f4b49c-a8a8-4065-948e-09b3ec5f75c5)

## Projeto em destaque

### [TicketTracker](https://github.com/igorpardinho/TicketTracker)

Sistema de chamados (help desk) completo, da API às telas. Feito com Bun, Elysia, PostgreSQL, Drizzle e Svelte.

[![Fila de chamados do TicketTracker, vista pelo atendente](https://raw.githubusercontent.com/igorpardinho/TicketTracker/HEAD/docs/capturas/fila.png)](https://tickettracker-nine.vercel.app)

**[Abrir a demonstração](https://tickettracker-nine.vercel.app)**: entre com um clique como solicitante, atendente ou admin.

- **Segurança:** sessão em cookie `HttpOnly`, bloqueio após 5 senhas erradas e limite de tentativas.
- **Confiabilidade:** `Idempotency-Key`, para um reenvio não duplicar o chamado.
- **Qualidade:** testes de API, de tela e de arquitetura.
- **Entrega:** CI/CD com GitHub Actions até a demonstração.

## Como trabalho com IA

Uso agentes de IA, principalmente o Claude Code, como par de programação. Eu defino o que construir, aprovo o design e decido o que entra. O TicketTracker foi feito assim:

- **Design antes do código:** cada parte começa com [especificação e plano escritos](https://github.com/igorpardinho/TicketTracker/tree/HEAD/docs/superpowers).
- **Contexto para o agente:** arquitetura, comandos e regras ficam em [`CLAUDE.md`](https://github.com/igorpardinho/TicketTracker/blob/HEAD/CLAUDE.md) e [`AGENTS.md`](https://github.com/igorpardinho/TicketTracker/blob/HEAD/AGENTS.md).
- **TDD obrigatório:** nenhum comportamento novo entra sem um teste que falhou antes.
- **Conferência automática:** testes de arquitetura e CI checam o código, seja meu ou da IA.
- **Ambiente pronto:** meus [dotfiles](https://github.com/igorpardinho/dotfiles) levam o Claude Code e minhas regras para cada Codespace.

## Outros projetos

- **[foundPet](https://github.com/igorpardinho/foundPet)**: API de cadastro de pets, com Bun, Elysia, Drizzle e SQLite.
- **[codeleap](https://github.com/igorpardinho/codeleap)**: desafio técnico com paginação, filtros e validação, em Fastify, PostgreSQL e Docker.
- **[MovieFlix](https://github.com/igorpardinho/MovieFlix)**: catálogo de filmes em Java e Spring, com JWT e cache em Redis.

## Tecnologias

**Uso mais**

![Claude Code](https://img.shields.io/badge/Claude_Code-B4532F?logo=claude&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-417E38?logo=nodedotjs&logoColor=white) ![Bun](https://img.shields.io/badge/Bun-14151A?logo=bun&logoColor=white) ![Elysia](https://img.shields.io/badge/Elysia-7C3AED) ![NestJS](https://img.shields.io/badge/NestJS-C2185B?logo=nestjs&logoColor=white) ![Fastify](https://img.shields.io/badge/Fastify-303030?logo=fastify&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Drizzle](https://img.shields.io/badge/Drizzle-4D7C0F?logo=drizzle&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-1D63ED?logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1F6FEB?logo=githubactions&logoColor=white)

**Também já usei**

![Java](https://img.shields.io/badge/Java-B45309) ![Spring](https://img.shields.io/badge/Spring-4B8B2B?logo=spring&logoColor=white) ![C#](https://img.shields.io/badge/C%23-68217A) ![React](https://img.shields.io/badge/React-0E7490?logo=react&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-303030?logo=nextdotjs&logoColor=white) ![Svelte](https://img.shields.io/badge/Svelte-D93A00?logo=svelte&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white) ![TypeORM](https://img.shields.io/badge/TypeORM-C2410C) ![SQLite](https://img.shields.io/badge/SQLite-0F5C8A?logo=sqlite&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-C6302B?logo=redis&logoColor=white)

<details>
<summary>Meu tempo de código nos últimos 7 dias</summary>

<!--START_SECTION:waka-->

```rust
From: 25 December 2026 - To: 01 January 2027

Total Time: 2 hrs 20 mins

Other        1 hr 41 mins          ██████████████████░░░░░░░   71.98 %
PowerShell   39 mins               ███████░░░░░░░░░░░░░░░░░░   28.02 %
```

<!--END_SECTION:waka-->

</details>
