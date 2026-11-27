# Boas práticas

## Padrões presentes

| Prática | Aplicação concreta |
|---|---|
| Nomenclatura | IDs UI/API + funcionalidade + número; tags PE/AVL/TD/CRUD ou V/A/D/E/R; descrição do resultado |
| Organização | Specs por camada e funcionalidade, com variações em arrays |
| Arrange, Act, Assert | Preparar seed/login, executar operação e conferir estado; organização lógica sem exigir comentários AAA |
| Seletores | `data-cy` para controles funcionais; `role=alert` para mensagens |
| Reutilização | Comandos loginApi/visitLogged/fillAddress e funções pequenas em api.js/ui.js |
| Independência | Reset antes de cada teste e login real; e-mail UUID no cadastro |
| Asserções | Status, corpo, ausência de dados sensíveis e efeitos em carrinho/estoque/acumulado |
| Parametrização | Limites de cadastro/endereço, tokens inválidos e quatro decisões financeiras |
| Requisições | `cy.intercept` acompanha respostas reais; `cy.request` prepara e verifica API |
| Estabilidade | Espera por alias e `should`; sem sleeps fixos ou retries adicionais |
| Legibilidade | Valores financeiros explícitos; imports de helpers por operação |

## Arrange, Act e Assert no carrinho

[cypress/e2e/ui/carrinho.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/ui/carrinho.cy.js)

```javascript
it("UI-CAR-007 [AVL][CRUD] - Diminuir abaixo de 1 remove o último item", () => {
    cy.visitLogged(); addProduct(); get("open-cart").click(); get("decrease").click(); get("empty-cart").should("be.visible"); get("open-checkout").should("not.exist");
  });
```

A preparação autentica e adiciona o produto; a ação reduz a quantidade; as asserções conferem carrinho vazio e ausência de checkout. O reset global assegura o estado inicial.

## Sincronização com tráfego real

[cypress/support/ui.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/support/ui.js)

```javascript
export function addProduct(kind = "serum") {
  cy.intercept("PUT", "/api/cart/items").as("addItem");
  get(`product-${kind}`).find('[data-cy="add-product"]').should("be.enabled").click();
  cy.wait("@addItem").its("response.statusCode").should("eq", 200);
  get(`product-${kind}`).find('[data-cy="add-product"]').should("be.enabled");
}
```

O alias é registrado antes do clique; a resposta deve ser 200 e o botão volta a ficar habilitado. A espera depende do evento relevante, sem atraso arbitrário. No cenário de logout, interceptar segura a resposta real de perfil para controlar a ordem dos eventos, sem fabricar corpo/status.

## Adicionar um teste

1. Identifique a regra no README/contrato e confira o código correspondente; esclareça ambiguidades antes de inventar expectativas.
2. Escolha a camada: UI para interação e apresentação; API para entrada, autorização e integridade.
3. Use a spec da funcionalidade ou crie outra apenas quando houver responsabilidade distinta. Escolha um ID único, preservando os existentes e suas lacunas numéricas.
4. Reutilize fixtures e helpers existentes; prepare somente o necessário com as tasks permitidas. Não dependa de outro cenário.
5. Declare o resultado esperado explicitamente. Para erro HTTP esperado, use `failOnStatusCode: false` junto de asserções de status e corpo.
6. Use seletores estáveis e aliases antes da ação. Não adicione cliques forçados, supressão de exceções ou esperas fixas para esconder falhas.
7. Execute a spec e a suíte pertinente pelos scripts documentados. Atualize matriz e resultados somente com evidências obtidas.

As tags são descritivas: não há script de filtragem por tags no package.json. Use `--spec` para seleção. `retries: 0` desativa novas tentativas do teste, mas as consultas/asserções `should` mantêm a retentativa nativa do Cypress. Manter uma regressão falhando é preferível a trocar o oráculo para aceitar um defeito.

Referências: [cypress/support/commands.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/support/commands.js), [cypress/support/api.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/support/api.js), [cypress/support/e2e.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/support/e2e.js) e [Instalacao-e-execucao](https://github.com/cintiaomaas/lume-ecommerce/wiki/Instalacao-e-execucao).
