# Testes de API — VADER

São 161 casos em sete specs. Todos os caminhos abaixo usam o prefixo `/api`. VADER organiza perguntas sobre métodos, identidade, dados, erros e resposta; as tags se sobrepõem e não devem ser somadas como testes distintos.

| Dimensão | Conceito e objetivo |
|---|---|
| V — Verbs | Verificar métodos suportados e roteamento de método indevido |
| A — Authorization/Authentication | Verificar identidade, proteção e isolamento de recursos |
| D — Data | Verificar formatos, limites, cálculos e integridade após alterações |
| E — Errors | Verificar status e mensagens de erro sem vazamento de detalhes sensíveis |
| R — Responsiveness | Verificar resposta dentro de referências locais após aquecimento |

## V — Verbs

GET consulta health, produtos, perfil, carrinho e contrato; POST cadastra, autentica e finaliza; PUT define quantidade absoluta; DELETE remove item. API-CAR-001 repete PUT com quantidade 2 e espera uma única linha com quantidade 2, depois atualiza e remove. API-HEA-003–013 enviam PATCH à rota inexistente e às rotas conhecidas: esperam **404**, mensagem de fallback e preservação do seed. O contrato não exige 405; não há enumeração de todos os verbos possíveis.

[cypress/e2e/api/carrinho.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/api/carrinho.cy.js)

```javascript
it("API-CAR-001 [V][D][R] - PUT absoluto idempotente, leitura, atualização e exclusão", function () {
    cart(this.token).its("body").should("deep.eq", { items: [], subtotal: 0, discount: 0, shipping: 0, total: 0 });
    putItem(this.token, this.productId, 2);
    putItem(this.token, this.productId, 2).its("body.items").should("have.length", 1);
    cart(this.token).then((r) => {
      expect(r.body).to.include({ subtotal: 17980, discount: 0, shipping: 2000, total: 19980 });
      expect(r.body.items[0].quantity).to.eq(2); measure(r, "cart", "cartMs");
    });
    putItem(this.token, this.productId, 1).its("body.subtotal").should("eq", 8990);
    cy.request({ method: "DELETE", url: url(`/cart/items/${this.productId}`), headers: headers(this.token) }).its("body.items").should("be.empty");
    putItem(this.token, this.productId, 1).its("body.items").should("have.length", 1);
  });
```

Roteamento: [cypress/e2e/api/health.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/api/health.cy.js).

## A — Authorization/Authentication

API-AUT-001/002 cobrem sessões reais e cadastro sem privilégios injetados; API-AUT-041–044 distinguem 401 para credenciais incorretas de 400 para formato inválido. API-PER-010–029 exercitam token ausente, inválido, malformado e expirado em perfil, consulta/edição/remoção do carrinho e checkout: todos esperam 401. API-PER-030 confirma carrinhos isolados e ignora `userId` fornecido pelo cliente. API-CHE-073 ignora totais e VIP injetados. Health, catálogo e contrato são públicos.

[cypress/e2e/api/perfil.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/api/perfil.cy.js)

```javascript
const endpoints = [["GET", "/me"], ["GET", "/cart"], ["PUT", "/cart/items"], ["DELETE", "/cart/items/abc"], ["POST", "/checkout"]];
  endpoints.forEach(([method, path], i) => {
    ["ausente", "inválido", "malformado", "expirado"].forEach((kind, j) => {
      it(`API-PER-${String(10 + i * 4 + j).padStart(3, "0")} [A][E] - ${method} ${path}: token ${kind}`, () => {
        const token = kind === "expirado" ? cy.task("expiredToken") : cy.wrap(kind === "inválido" ? "eyJhbGciOiJIUzI1NiJ9.e30.invalid" : "abc");
        token.then((value) => cy.request({ method, url: url(path), headers: kind === "ausente" ? {} : headers(value), failOnStatusCode: false }))
          .then((r) => errorResponse(r, 401, "Sua sessão expirou. Entre novamente."));
      });
    });
  });
```

Autenticação: [cypress/e2e/api/autenticacao.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/api/autenticacao.cy.js). Não existe revogação central no logout; token expirado é preparado no backend de testes sem publicar o segredo.

## D — Data

Cadastro exercita nome/senha/e-mail, tipos inválidos, normalização e duplicidade. Produtos verifica os três registros, preço inteiro e estoque. Carrinho diferencia quantidades inválidas (400) de estoque insuficiente (409), incluindo 98/99 com estoque preparado. Perfil verifica acumulados 0/25000/35000. Checkout cobre quatro decisões financeiras, endereço, chave UUID, arredondamento, VIP, idempotência, rollback e concorrência.

API-CHE-079 espera exatamente um 201 e um 409 em duas compras concorrentes; somente o vencedor acumula e esvazia carrinho. API-CHE-078 verifica que a falha de estoque reverte inclusive a alteração de item anterior. Exemplo de arredondamento com produto QA:

[cypress/e2e/api/checkout.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/api/checkout.cy.js)

```javascript
it("API-CHE-074 [D] - Arredonda desconto de meio centavo com produto exclusivo QA", function () {
    cy.task("prepare", { rounding: true });
    products().then((items) => putItem(this.token, items.find((p) => p.kind === "qa")._id, 1));
    purchase(this.token, this.address, "cash").then((r) => {
      expect(r.body.order).to.include({ subtotal: 10005, discount: 1001, shipping: 2000, total: 11004 }); expect(r.body.user.spent).to.eq(9004);
    });
  });
```

Fontes: [cypress/e2e/api/autenticacao.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/api/autenticacao.cy.js), [cypress/e2e/api/produtos.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/api/produtos.cy.js), [cypress/e2e/api/carrinho.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/api/carrinho.cy.js) e [cypress/e2e/api/checkout.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/api/checkout.cy.js).

## E — Errors

As specs verificam 400 para entrada inválida/JSON malformado, 401 para identidade inválida, 404 para rota/método não registrado, 409 para duplicidade/estoque e 429 na 51ª tentativa de login. `failOnStatusCode: false` permite inspecionar erros esperados; a asserção de status continua obrigatória. API-RAT-001 mantém o limite real de 50 tentativas em 15 minutos. Não há injeção de falha 500 sistemática na suíte.

[cypress/support/api.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/support/api.js)

```javascript
export function errorResponse(response, status, message) {
  expect(response.status).to.eq(status);
  expect(response.body.message).to.be.a("string").and.not.empty;
  if (message) expect(response.body.message).to.eq(message);
  expect(response.body).not.to.have.any.keys("stack", "password", "token");
}
```

[cypress/e2e/api/rate-limit.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/api/rate-limit.cy.js)

```javascript
import { url, errorResponse } from "../../support/api.js";

describe("API - Rate limiting isolado por reset", () => {
  it("API-RAT-001 [E] - Permite 50 tentativas e bloqueia a 51ª", () => {
    for (let n = 1; n <= 51; n++) {
      cy.request({ method: "POST", url: url("/auth/login"), body: { email: "ausente@example.com", password: "Lume@123" }, failOnStatusCode: false }).then((r) => {
        errorResponse(r, n <= 50 ? 401 : 429);
        if (n === 51) expect(r.body.message).to.eq("Muitas tentativas. Tente novamente em 15 minutos.");
      });
    }
  });
});
```

## R — Responsiveness

Health, catálogo, login, perfil dos três clientes, carrinho, reenvio idempotente e compra real têm medições. Uma chamada prévia aquece o caminho; API-CHE-080 aquece com uma compra antes de medir outra. Asserções comparam `response.duration` com um limite estrito (`<`), e a task `timing` registra duração/limite.

| Referência | Configuração | Limite local |
|---|---|---:|
| Health | healthMs | 500 ms |
| Produtos | productsMs | 1000 ms |
| Login | loginMs | 2000 ms |
| Perfil | profileMs | 1000 ms |
| Carrinho | cartMs | 1000 ms |
| Checkout | checkoutMs | 3000 ms |

[cypress/support/api.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/support/api.js)

```javascript
export function measure(response, endpoint, limit) {
  cy.task("timing", { endpoint, duration: response.duration, limit: Number(Cypress.expose(limit)) });
  expect(response.duration, endpoint).to.be.lessThan(Number(Cypress.expose(limit)));
}
```

São observações de requisições individuais, sem perfil de usuários simultâneos, carga sustentada, percentis ou SLA. A concorrência funcional de dois compradores também não equivale a teste de carga ou capacidade. Medições históricas estão em [Resultados dos testes](Resultados-dos-testes).

## Endpoints × dimensões VADER


| Endpoint | V | A | D | E | R |
|---|---|---|---|---|---|
| GET /health | HEA-001,004 | Público | status ok | PATCH 404 | HEA-001 |
| POST /auth/register | AUT-002; HEA-012 | Sessão, injeção VIP | AUT-003–030 | 400/409/429 | N/A: não é referência de tempo solicitada |
| POST /auth/login | AUT-001; HEA-011 | AUT-001,041–044 | Credenciais | 400/401/429 | AUT-001 |
| GET /me | PER-001–003; HEA-006 | PER-010–013 | Perfil/saldo/VIP | 401 | PER-001–003 |
| GET /products | PRO-001; HEA-005 | Público | Seed e centavos | PATCH 404 | PRO-001 |
| GET /cart | CAR-001; HEA-007 | PER-014–017,030 | CAR-001,026 | 400/401 | CAR-001 |
| PUT /cart/items | CAR-001; HEA-008 | PER-018–021,030 | CAR-002–026 | 400/401/409 | N/A: referência mede consulta do carrinho |
| DELETE /cart/items/:id | CAR-001; HEA-009 | PER-022–025,030 | Remoção | 401; PATCH 404 | N/A: referência mede consulta do carrinho |
| POST /checkout | CHE-001–004; HEA-010 | PER-026–029; CHE-073 | CHE-001–080 | 400/401/409 | CHE-080 |
| GET /openapi.yaml | HEA-002,013 | Público | YAML 3.0.3 | PATCH 404 | N/A: sem referência solicitada |

Prefixos da tabela são API-. V inclui método suportado e PATCH indevido; A em rotas públicas significa acesso sem token, não bloqueio de acesso. Não há corpo de entrada para health/produtos/contrato; partições de entrada nesses GETs não se aplicam. Rate limiting é aplicável somente a cadastro/login e exercitado pela rota de login em RAT-001 (middleware compartilhado).
