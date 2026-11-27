# Massa de dados

A aplicação inicia um replica set MongoDB temporário com três produtos e três usuários. Reiniciar o backend recria a massa. Os IDs são dinâmicos; os testes consultam o catálogo e selecionam `kind`, sem fixar ObjectIds.

| Usuário fictício | E-mail de demonstração | Acumulado inicial | VIP |
|---|---|---:|---|
| Ana Silva | ana@lume.com | 0 centavos | Não |
| Bia Santos | bia@lume.com | 25000 centavos | Não |
| Clara Lima | clara@lume.com | 35000 centavos | Sim |

A senha pública de demonstração está na fixture [cypress/fixtures/usuarios.json](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/fixtures/usuarios.json); não é uma credencial real. Cadastro gera e-mails UUID no domínio example.com. Não use dados pessoais reais. Os saldos de Bia/Clara não representam pedidos históricos.

| Produto | kind | Preço em centavos | Estoque inicial |
|---|---|---:|---:|
| Sérum Ilumina | serum | 8990 | 20 |
| Hidratante Abraço | cream | 5990 | 15 |
| Protetor Solar Aurora | sun | 7990 | 0 |

[cypress/fixtures/endereco.json](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/fixtures/endereco.json) contém destinatário Ana Silva, Rua de Teste, 123, São Paulo/SP e CEP 01001-000: endereço fictício para preencher a pré-condição de compra.

## Pré-condições e restauração

Antes de cada teste, `cy.task("reset")` remove pedidos, usuários e produtos e reinsere snapshots do seed, restaurando hashes fictícios, carrinhos, estoque e acumulados. Também limpa o rate limiter do IP local e gira o segredo JWT. Não há dependência de execução prévia de cadastro ou login. Tokens necessários são obtidos novamente por login real, e sessões salvas do Cypress são limpas.

O controle existe apenas com `NODE_ENV=test` e canal IPC. Não existe rota HTTP de reset. O runner recusa hosts externos e portas já ocupadas. Testes de checkout alteram estoque e acumulado; não execute contra ambientes compartilhados. Execuções simultâneas requerem pares de portas distintos e processos separados.

## Preparação controlada

| Opção da task prepare | Uso implementado | Restauração |
|---|---|---|
| spent | Saldo de Ana = alvo VIP menos 8990; compra real atinge 29999/30000/30001 | Próximo reset |
| stock: 99 | Permitir limites contratuais 98 e 99 sem conflito do estoque original 20 | Próximo reset |
| rounding: true | Produto QA de preço 10005 e estoque 2; valida desconto 1001 | Próximo reset remove produto |

VIP é derivado de `spent >= 30000`, não uma flag independente persistida. O pedido que cruza o limite usa a situação anterior para o frete. O reset evita que a compra de um cenário conceda benefícios ao próximo.

[server/test-control.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/server/test-control.js)

```javascript
if (action === "reset") {
        await Order.deleteMany({});
        await User.deleteMany({});
        await Product.deleteMany({});
        await User.insertMany(users);
        await Product.insertMany(products);
        await authLimiter.resetKey("127.0.0.1");
        rotateSecret();
```

O trecho acima mostra o corpo da ramificação de reset (continua no arquivo de origem). A implementação completa está em [server/test-control.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/server/test-control.js); a orquestração está em [cypress/support/environment.js](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/cypress/support/environment.js).

Evite depender da ordem das specs, copiar tokens entre testes ou fixar IDs. Mantenha as expectativas monetárias explícitas e altere somente a massa necessária para a regra verificada.
