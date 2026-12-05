# argos: visão

`argos` existe para rodar o Argos (plataforma open source de teste visual, upstream `argos-ci/argos`, MIT) dentro da infra da Prolog, sem depender do SaaS `argos-ci.com`.
Serve a quem roda teste visual nos repos da Prolog (hoje `npm run visual:test` do `PrologWebReact`) e a quem opera a stack `hml-argos` no Portainer.
É dono de uma coisa só: o delta mínimo sobre o upstream que torna a imagem `ghcr.io/prologapp/argos` executável e configurável por env atrás de um proxy que termina TLS.
O produto em si (backend, frontend, diff de screenshots) é do upstream; o fork só o empacota e ajusta (`infraestrutura-prolog/docker/argos/README.md`, seção 2).

## O que entra

- Mudança de empacotamento na branch `feat/self-host-runtime`: stage `runtime` do `Dockerfile`, `scripts/release.sh`, `pnpm fetch` com timeout maior, `TURBO_TOKEN` opcional (commits cdec84d3 a 03fd3543).
- Exposição por env de valor que o upstream fixa em código e que o self-host precisa trocar: `DYNAMODB_STAGE`, `SERVER_SECURE`, `SERVER_HTTPS_REDIRECT` em `apps/backend/src/config/index.ts`.
- Tornar opcional uma dependência SaaS que bloqueia o boot sem ser essencial ao self-host (PR #1 do fork: Resend opcional).
- Sincronizar com `upstream/main` (merge do upstream, sem reescrever o histórico dele).
- Cada mudança do fork registrada na tabela "O que vive no fork (e por quê)" do runbook em `infraestrutura-prolog`.

## O que é recusado

- Feature de produto própria da Prolog dentro do Argos (tela, API, regra de review). Isso vai como PR ao upstream ou não entra (inferido: o fork tem só 5 commits próprios, todos de self-host).
- Mudança em código do upstream que não seja necessária para subir ou configurar a instância; refatoração, estilo ou "já que estamos aqui" no código do Greg Bergé.
- Compose, Traefik, ALB, DNS, segredos e GitHub App: vivem em `infraestrutura-prolog/docker/argos/` (`argos.hml.yaml` e README), não aqui.
- Infra AWS do upstream (`infra/` em CDK, `aws/tasks/*.json` do ECS): é do deploy do SaaS deles; o fork não a usa nem a mantém (inferido do runbook, que sobe por Portainer).
- Tag de imagem mutável (`hml`) ou ref `dev` como alvo de produção: o runbook exige digest ou tag por commit na migração.
- Regras do `AGENTS.md` do upstream valem para o código deles (`invariant`, sem `!`, sem `as`); o fork não as afrouxa.

## Sinais para o revisor

Alinha quando:
- o diff toca só `Dockerfile`, `scripts/`, `apps/backend/src/config/` ou um ponto de boot, e cita o sintoma do self-host que resolve;
- a mudança é aditiva e com default igual ao do upstream (env nova que, ausente, mantém o comportamento original);
- vem junto a linha nova na tabela do runbook em `infraestrutura-prolog`;
- dá para propor ao upstream do jeito que está (sem nome ou domínio da Prolog no código).

Resistir quando:
- muda comportamento do produto (UI, regra de diff, aprovação) só para a Prolog;
- copia para o fork configuração de ambiente (host, bucket, chave) em vez de lê-la por env;
- aumenta a distância do upstream em arquivo que o upstream mexe com frequência (`apps/frontend/`, GraphQL), tornando o próximo merge caro;
- abre PR contra `argos-ci/argos` por engano: `gh` neste repo resolve para o upstream por padrão, use `-R prologapp/argos`.

## Perguntas em aberto para o Gabriel

1. A branch de trabalho é `feat/self-host-runtime`, mas a `main` do fork só tem o PR #1. A `main` deve receber o runtime e virar a base da imagem, ou o fork vive numa branch longa? (inferido: deveria ir para a `main` antes da migração a produção).
2. Mudanças como Resend opcional e `SERVER_SECURE` por env devem ser propostas ao upstream para encolher o fork? (inferido: sim, o runbook já as trata como lacuna do upstream).
3. O Argos self-hosted sai do sandbox de HML para produção, ou fica como ferramenta de HML? O runbook fala em "migração pra infra de produção" sem data.

Evidência: `README.md` e `AGENTS.md` do upstream, `docs/engineering.md`, `git log` (commits próprios cdec84d3..03fd3543, jul/2026), `gh pr list -R prologapp/argos` (só PR #1), `infraestrutura-prolog/docker/argos/README.md`, `PrologWebReact/README.md`.
