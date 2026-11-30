# Comparativo da análise estática: etapa 3 (baseline) × etapa 7 (final)

- **Antes:** tag `1.0.0` (commit `b2a08c1`).
- **Depois:** `main` no commit `eb16437`, com todos os PRs de refatoração mergeados. O código medido é o da versão `2.0.0`; os commits seguintes só adicionam documentação.
- **Ferramentas:** ESLint com `eslint-plugin-sonarjs` (regras em `.eslintrc.json`) e `jscpd` (`.jscpd.json`, mínimo de 5 linhas e 40 tokens). Mesma configuração e mesmos limiares nas duas medições. Não foi usado SonarQube/SonarCloud.
- **Como reproduzir:** `npm ci && npm run lint:report && npm run dup` na raiz do repositório.
- **Dados brutos:** `baseline-eslint.json`, `baseline-jscpd.json`, `final-eslint.json`, `final-jscpd.json`.

![Comparativo](comparativo.png)

## Resultados

| Métrica | 1.0.0 | Final | Variação |
|---|---|---|---|
| Alertas ESLint (total) | 148 | **2** | −146 |
| Erros ESLint (severidade error) | 74 | **0** | −74 |
| `prefer-const` | 60 | 0 | −60 |
| `no-mixed-spaces-and-tabs` | 59 | 0 | −59 |
| `sonarjs/prefer-immediate-return` | 12 | 0 | −12 |
| `max-params` (mais de 5 parâmetros) | 11 | 0 | −11 |
| `sonarjs/no-duplicate-string` | 3 | 0 | −3 |
| Variável não usada | 1 | 0 | −1 |
| Função muito longa (`max-lines-per-function`) | 1 | 1 | 0 |
| Arquivo muito longo (`max-lines`) | 1 | 1 | 0 |
| Clones de código (jscpd) | 15 | **0** | −15 |
| Linhas duplicadas | 133 de 1571 (**8,47%**) | 0 de 1463 (**0%**) | −8,47 p.p. |
| Duplicação por tokens | 10,13% | 0% | −10,13 p.p. |
| Linhas de `Cadastro.js` | 606 | 468 | −138 |
| Testes automatizados | 0 | **48** (29 back + 19 front) | +48 |
| Cobertura de linhas do back-end | sem testes | **84,6%** | n/d |
| `tsc --noEmit` (back-end) | passa | passa | — |

## Pontos que merecem ressalva

- **Alertas restantes (2):** `Cadastro.js` ainda tem 468 linhas (limite configurado: 300) e o componente `App` tem 203 linhas (limite: 80). Cerca de metade do arquivo são `styled-components`. Dividir o componente em partes menores seria a próxima refatoração.
- **Duplicação 0%:** vale para o limiar do baseline (5 linhas e 40 tokens). Com um limiar mais sensível (3 linhas e 25 tokens) restam 3 clones pequenos (0,89%).
- **Cobertura do front-end:** não foi medida. Os 19 testes do front cobrem renderização, listagem, serviço de API, mapeadores e os fluxos de envio.
- **Erros no baseline (74):** são os 59 `no-mixed-spaces-and-tabs`, os 12 `prefer-immediate-return` e os 3 `no-duplicate-string`. As demais regras são avisos.
- **Comportamento:** a R4 corrigiu defeitos de comportamento (exclusão de telefones sem `await`, mensagem de erro e spinner), então não é refatoração pura. As demais preservam o comportamento. O status 404 de `CannotUpdatingAddress` foi mantido de propósito.
- **Não verificado:** teste manual no navegador contra o back-end real e o `deploy-production` (depende do environment `production` no GitHub).

## Pull Requests

| PR | Etapa | Técnica / conteúdo |
|---|---|---|
| #1 | 2 | Leitura de código (inspeção com checklist) e dívida técnica |
| #2 | 4 | Pipeline CI/CD (Entrega Contínua), testes mínimos e Docker |
| #3 | 5 (R1) | Replace Var with Const, Inline Temp, Extract Constant e indentação |
| #4 e #5 | 5 (R2) | Extract Function / Extract Module (`services/api.js`) |
| #6 | 5 (R3) | Introduce Parameter Object e Extract Method (`Cadastro.js`) |
| #7 | 5 (R5) | Introduce Parameter Object no back-end e remoção de `any` |
| #8 | 5 (R4) | Correção de fluxo assíncrono, tratamento de erro e botão Deletar |
| #9 | 5 (R6) | Extract Method (`upsert`) e Replace Try-Catch with Wrapper |

Cada PR rodou o pipeline completo (lint, testes do back e do front, build e teste de fumaça) antes do merge.
