# Testes de UI

São 47 cenários em seis specs. As funções críticas cobertas são identidade, disponibilidade, composição do carrinho, compra e transição VIP. Os testes interagem com React e acompanham requisições reais; preparação por API concentra o esforço da UI na jornada relevante.

## Partição de equivalência — PE

Agrupa entradas/estados com comportamento esperado equivalente, reduzindo repetições sem perder classes relevantes. É aplicada a cadastro/login, disponibilidade do catálogo e pré-condições da compra para distinguir sucesso, validação e conflito.

| Funcionalidade | Classes válidas | Classes inválidas/restritas | Casos |
|---|---|---|---|
| Cadastro | Dados válidos e e-mail novo | Vazios, formato inválido, e-mail existente | UI-CAD-001–004 |
| Login | Credenciais do seed | Usuário ausente, senha incorreta, formato e campos vazios | UI-LOG-001–005 |
| Catálogo | Sérum/hidratante disponíveis | Protetor sem estoque, botão desabilitado | UI-CAT-001–003 |
| Checkout | Endereço e sessão válidos | Incompleto, CEP inválido, vazio, sem sessão, estoque perdido | UI-CHE-001–009 |
| VIP | Bia cruza limite pagando em dinheiro | Frete não integra o acumulado | UI-VIP-004 |

UI-LOG-006 verifica solicitação de login ao adicionar sem sessão; UI-LOG-007 mantém a regressão de resposta tardia após logout. Exemplo de classe inválida:

[cypress/e2e/ui/cadastro.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/ui/cadastro.cy.js)

```javascript
it("UI-CAD-003 [PE] - Formato de e-mail inválido", () => {
    openRegister(); fillRegister({ email: "invalido" }); get("auth-submit").click();
    get("register-email").then(($input) => expect($input[0].validity.typeMismatch).to.eq(true));
  });
```

Fontes: [cypress/e2e/ui/login.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/ui/login.cy.js), [cypress/e2e/ui/catalogo.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/ui/catalogo.cy.js) e [cypress/e2e/ui/checkout.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/ui/checkout.cy.js).

## Análise de valor limite — AVL

Exercita a fronteira e sua vizinhança, onde erros de comparação são prováveis. Cadastro, estoque e VIP possuem limites explícitos que alteram aceitação ou benefícios.

| Regra | Valores exercitados | Resultado |
|---|---|---|
| Nome 2–80 | 1, 2, 3, 79, 80, 81 caracteres | Abaixo: 400; faixa: cadastro; 81 é truncado pelo maxlength para 80 |
| Senha 8–72 | 7, 8, 9, 71, 72, 73 | Abaixo: 400; faixa: cadastro; 73 é truncado para 72 |
| Estoque do sérum 20 | 1, 2, 19, 20; tentativa 21 | Aumento até estoque; bloqueio no limite; erro ao adicionar 21ª |
| Remoção | Diminuir quantidade 1 | Item removido e checkout indisponível |
| VIP 30000 centavos | 29999, 30000, 30001 | Benefício somente a partir de 30000, na próxima compra |

Cadastro: UI-CAD-005–016; carrinho: UI-CAR-003–008; VIP: UI-VIP-001–003. A digitação sintética não demonstrou validação nativa `tooShort`; a suíte verifica `minlength`, rejeição real da API e mensagem. A API complementa os valores acima do maxlength.

[cypress/e2e/ui/cliente-vip.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/ui/cliente-vip.cy.js)

```javascript
[29999, 30000, 30001].forEach((spent, i) => {
    it(`UI-VIP-00${i + 1} [AVL] - Compra atinge ${spent} centavos; benefício começa na próxima`, () => {
      cy.task("prepare", { spent: spent - 8990 }); openCheckout(); cy.fillAddress(); money("cart-shipping", "20,00"); confirmOrder();
      cy.get("@token").then((token) => profile(token).its("body").should("include", { spent, vip: spent >= 30000 }));
      get("close-modal").click();
      if (spent >= 30000) get("user-name").should("contain", "VIP"); else get("user-name").should("not.contain", "VIP");
      addProduct(); get("open-cart").click(); money("cart-shipping", spent >= 30000 ? "Grátis" : "20,00");
    });
  });
```

Fontes adicionais: [cypress/e2e/ui/cadastro.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/ui/cadastro.cy.js) e [cypress/e2e/ui/carrinho.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/ui/carrinho.cy.js).

## Tabela de decisão — TD

Combina condições independentes para verificar todas as regras financeiras. VIP determina frete; pagamento em dinheiro determina desconto. As quatro combinações evitam validar cada condição apenas isoladamente. Valores abaixo em centavos; uma unidade de sérum.

| Regra | VIP antes da compra | Pagamento | Subtotal | Desconto | Frete | Total | Casos |
|---|---|---|---:|---:|---:|---:|---|
| R01 | Não | card | 8990 | 0 | 2000 | 10990 | UI-CHE-001 / API-CHE-001 |
| R02 | Não | cash | 8990 | 899 | 2000 | 10091 | UI-CHE-002 / API-CHE-002 |
| R03 | Sim | card | 8990 | 0 | 0 | 8990 | UI-CHE-003 / API-CHE-003 |
| R04 | Sim | cash | 8990 | 899 | 0 | 8091 | UI-CHE-004 / API-CHE-004 |

Os cenários UI-CHE-001–004 também verificam confirmação, carrinho vazio e estoque 19. Trecho parametrizado real:

[cypress/e2e/ui/checkout.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/ui/checkout.cy.js)

```javascript
[["ana", "card", "0,00", "R$ 20,00", "109,90"], ["ana", "cash", "8,99", "R$ 20,00", "100,91"], ["clara", "card", "0,00", "Grátis", "89,90"], ["clara", "cash", "8,99", "Grátis", "80,91"]].forEach(([name, payment, discount, shipping, total], i) => {
    it(`UI-CHE-00${i + 1} [TD][PE] - R0${i + 1}: ${name} paga com ${payment}`, () => {
      openCheckout(`${name}@lume.com`); cy.fillAddress(); get(`payment-${payment}`).click();
      money("cart-subtotal", "89,90"); money("cart-shipping", shipping); money("cart-total", total);
      if (payment === "cash") money("cart-discount", discount); else get("cart-discount").should("not.exist");
      confirmOrder(); cy.get("@checkout").then(({ response }) => expect(response.body.order.discount).to.eq(payment === "cash" ? 899 : 0));
      get("success").should("contain", total); get("close-modal").click();
      get("product-serum").should("contain", "19 disponíveis"); get("open-cart").click(); get("empty-cart").should("be.visible");
      cy.get("@token").then((token) => cart(token).its("body.items").should("be.empty"));
    });
  });
```

## CRUD do carrinho

CRUD verifica criação, leitura, atualização e exclusão de um recurso. No projeto aplica-se ao carrinho: adicionar item, consultar, aumentar/diminuir e remover; não significa CRUD de conta ou produto. UI-CAR-001 cobre o ciclo, UI-CAR-002 verifica persistência após recarregar a aba e remoção de apenas um entre dois produtos; UI-CAR-007 combina remoção e fronteira inferior.

[cypress/e2e/ui/carrinho.cy.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/e2e/ui/carrinho.cy.js)

```javascript
it("UI-CAR-001 [CRUD] - Adiciona, consulta, aumenta, diminui, remove e adiciona novamente", () => {
    cy.visitLogged(); addProduct(); get("open-cart").click(); get("cart-serum").should("contain", "Sérum Ilumina");
    get("quantity").should("have.text", "1"); get("increase").click(); get("quantity").should("have.text", "2");
    get("decrease").should("be.enabled").click(); get("quantity").should("have.text", "1");
    get("remove").should("be.enabled").click(); get("empty-cart").should("be.visible");
    get("close-modal").click(); addProduct(); get("open-cart").click(); get("quantity").should("have.text", "1");
  });
```

Rastreabilidade completa: [Matriz-de-cobertura](https://github.com/cintiaomaas/lume-ecommerce/wiki/Matriz-de-cobertura). Resultados e falha conhecida: [Resultados-dos-testes](https://github.com/cintiaomaas/lume-ecommerce/wiki/Resultados-dos-testes).
