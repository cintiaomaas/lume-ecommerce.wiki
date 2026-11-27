# Arquitetura da automação

## Estrutura versionada relacionada aos testes

```text
cypress.config.js
cypress/
├── e2e/
│   ├── api/
│   │   ├── autenticacao.cy.js
│   │   ├── carrinho.cy.js
│   │   ├── checkout.cy.js
│   │   ├── health.cy.js
│   │   ├── perfil.cy.js
│   │   ├── produtos.cy.js
│   │   └── rate-limit.cy.js
│   └── ui/
│       ├── cadastro.cy.js
│       ├── carrinho.cy.js
│       ├── catalogo.cy.js
│       ├── checkout.cy.js
│       ├── cliente-vip.cy.js
│       └── login.cy.js
├── fixtures/
│   ├── endereco.json
│   └── usuarios.json
└── support/
    ├── api.js
    ├── commands.js
    ├── e2e.js
    ├── environment.js
    └── ui.js
server/
├── index.js
└── test-control.js
docs/
├── estrategia-de-testes.md
├── matriz-de-cobertura.md
└── resultados-dos-testes.md
openapi.yaml
```

`cypress/results/` e `cypress/screenshots/` são diretórios de artefatos locais, ignorados pelo Git. Resultados e tempos disponíveis: `latest.json` e `timings.jsonl`. Screenshots são gerados nas falhas; vídeo está desativado. `.cache/` contém cópias históricas locais, não publicadas como código.

```mermaid
flowchart LR
    C[Cypress] --> U[UI React no Vite]
    C --> A[API Express]
    U --> A
    A --> M[MongoDB temporário]
    C --> T[Tasks Node]
    T -->|IPC: reset e prepare| A
```

## Responsabilidades e reutilização

| Arquivo/diretório | Papel |
|---|---|
| e2e/ui | Jornadas e estados visuais por funcionalidade |
| e2e/api | Contrato, autenticação, dados, erros e integridade |
| fixtures | Endereço e usuários fictícios compartilhados |
| support/e2e.js | Importação dos comandos e reset antes de cada teste |
| support/commands.js | `loginApi`, `visitLogged`, `fillAddress` |
| support/api.js | URLs, cabeçalhos, operações, erros e medição |
| support/ui.js | Seletores, formulário, catálogo, checkout e valores visuais |
| support/environment.js | Inicialização, portas, IPC, tasks, resultados e encerramento |
| server/test-control.js | Reset e preparação restritos a processo de teste com IPC |

Não há classes de Page Objects ou camadas adicionais de serviço nos testes. As funções compartilhadas representam operações repetidas; os oráculos monetários ficam explícitos nas specs. A concorrência usa task Node com `Promise.all`, fora da fila de comandos Cypress.

## Configuração real

[cypress.config.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress.config.js)

```javascript
import { defineConfig } from "cypress";
import { startEnvironment } from "./cypress/support/environment.js";

export default defineConfig({
  viewportWidth: 1280,
  viewportHeight: 900,
  video: false,
  screenshotOnRunFailure: true,
  retries: 0,
  env: {
    apiUrl: process.env.CYPRESS_API_URL || "http://127.0.0.1:3000",
    healthMs: 500, productsMs: 1000, loginMs: 2000,
    profileMs: 1000, cartMs: 1000, checkoutMs: 3000,
  },
  e2e: {
    baseUrl: process.env.CYPRESS_BASE_URL || "http://127.0.0.1:5173",
    specPattern: "cypress/e2e/**/*.cy.js",
    async setupNodeEvents(on, config) {
      // Cypress 16: somente configuração pública é exposta ao navegador.
      config.expose = Object.fromEntries(["apiUrl", "healthMs", "productsMs", "loginMs", "profileMs", "cartMs", "checkoutMs"].map((key) => [key, config.env[key]]));
      await startEnvironment(on, config);
      return config;
    },
  },
});
```

Viewport 1280 × 900, retries extras zero e screenshots de falha ativos. `CYPRESS_BASE_URL`/`CYPRESS_API_URL` mudam as portas locais; `Cypress.expose()` disponibiliza somente configuração pública. O ambiente aceita apenas HTTP em 127.0.0.1, verifica portas livres, inicia o backend com `NODE_ENV=test`, aguarda prontidão e health, cria o Vite e encerra os processos ao concluir a execução headless.

## Sessão e isolamento

Não há reutilização por `cy.session`. Cada teste reseta o seed e limpa sessões salvas. `loginApi` obtém um JWT real; `visitLogged` o coloca no `sessionStorage` da aba antes de carregar a interface. O reset gira o segredo JWT e invalida tokens anteriores. O logout é local, sem endpoint de revogação.

[cypress/support/e2e.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/support/e2e.js)

```javascript
import "./commands.js";

beforeEach(() => {
  cy.task("reset");
  Cypress.session.clearAllSavedSessions();
});
```

[cypress/support/commands.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/support/commands.js)

```javascript
Cypress.Commands.add("loginApi", (email = "ana@lume.com") => {
  return cy.fixture("usuarios").then(({ password }) => cy.request("POST", `${Cypress.expose("apiUrl")}/api/auth/login`, { email, password }))
    .then(({ body }) => { expect(body.token).to.be.a("string").and.not.empty; return body.token; });
});

Cypress.Commands.add("visitLogged", (email = "ana@lume.com") => {
  cy.loginApi(email).then((token) => {
    cy.wrap(token).as("token");
    cy.visit("/", { onBeforeLoad(win) { win.sessionStorage.setItem("lume-token", token); } });
  });
  cy.get('[data-cy="user-name"]').should("be.visible");
});

Cypress.Commands.add("fillAddress", () => {
  cy.fixture("endereco").then((address) => {
    Object.entries(address).forEach(([name, value]) => cy.get(`[data-cy="address-${name}"]`).clear().type(value));
  });
});
```

Detalhes de massa em [Massa-de-dados](https://github.com/cintiaomaas/lume-ecommerce/wiki/Massa-de-dados); inicialização em [cypress/support/environment.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/support/environment.js).
