# Lume E-commerce | Quality Assurance

E-commerce demonstrativo de cosméticos e autocuidado, com vitrine pública, cadastro, login, carrinho e compra simulada. O projeto de testes valida a integração entre a interface React, a API REST Express e o MongoDB temporário, com foco em identidade, valores financeiros, estoque e consistência da compra.

**Autora: Cintia Maas Otto.**

Revisão documental: **26/11/2026**. Base: [8f9e27f](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/README.md). Os links de código apontam para essa revisão para preservar a rastreabilidade.

## Estratégia de automação

Cypress executa testes de UI e API contra a aplicação real. A UI verifica a jornada e o retorno visual; a API amplia as partições de entrada e verifica autorização, cálculos, idempotência, rollback e concorrência. Cada teste começa com a massa restaurada por controle IPC, sem endpoint público de manutenção.

| Cobertura | Implementação |
|---|---|
| Identidade | Cadastro, login, logout, tokens inválidos/expirados e isolamento entre clientes |
| Catálogo e carrinho | Preço, disponibilidade, CRUD do carrinho e limites de quantidade/estoque |
| Compra | Dinheiro/cartão × VIP/não VIP, endereço, desconto, frete e confirmação |
| Integridade | Idempotência, estoque concorrente, rollback e acumulado VIP |
| Técnicas | Partição de equivalência, valor limite, tabela de decisão e CRUD |
| API | Heurística VADER e tempos locais após aquecimento |

## Tecnologias e diferenciais

React e TypeScript na interface; Node.js, Express, Mongoose e MongoDB temporário na API; Cypress 16.3.0 em JavaScript na automação. OpenAPI 3.0.3 fornece o contrato de referência. IDs únicos relacionam cenários, código e matriz; seletores `data-cy`, dados fictícios e reset por teste favorecem manutenção e repetibilidade.

São **208 testes implementados: 47 UI e 161 API**, em 13 specs. As duas execuções completas preservadas de 24/11/2026 registram **207 aprovações e 1 falha** cada. A regressão de logout permanece aberta; os números não representam uma nova execução em 26/11. Consulte [Resultados-dos-testes](https://github.com/cintiaomaas/lume-ecommerce/wiki/Resultados-dos-testes).

## Navegação

A automação também possui [integração contínua com GitHub Actions](https://github.com/cintiaomaas/lume-ecommerce/wiki/Integracao-continua): jobs independentes de API e UI em Chrome/Linux, com preservação de evidências. Essa configuração é documentada na revisão `26e49b3`; os resultados históricos acima permanecem referentes às execuções locais.

- [Tecnologias](https://github.com/cintiaomaas/lume-ecommerce/wiki/Tecnologias)
- [Estratégia de testes](https://github.com/cintiaomaas/lume-ecommerce/wiki/Estrategia-de-testes)
- [Arquitetura da automação](https://github.com/cintiaomaas/lume-ecommerce/wiki/Arquitetura-da-automacao)
- [Testes de UI](https://github.com/cintiaomaas/lume-ecommerce/wiki/Testes-de-UI)
- [Testes de API — VADER](https://github.com/cintiaomaas/lume-ecommerce/wiki/Testes-de-API)
- [Matriz de cobertura](https://github.com/cintiaomaas/lume-ecommerce/wiki/Matriz-de-cobertura)
- [Massa de dados](https://github.com/cintiaomaas/lume-ecommerce/wiki/Massa-de-dados)
- [Instalação e execução](https://github.com/cintiaomaas/lume-ecommerce/wiki/Instalacao-e-execucao)
- [Integração contínua](https://github.com/cintiaomaas/lume-ecommerce/wiki/Integracao-continua)
- [Boas práticas](https://github.com/cintiaomaas/lume-ecommerce/wiki/Boas-praticas)
- [Resultados dos testes](https://github.com/cintiaomaas/lume-ecommerce/wiki/Resultados-dos-testes)
- [Roadmap](https://github.com/cintiaomaas/lume-ecommerce/wiki/Roadmap)

Repositório principal: [lume-ecommerce](https://github.com/cintiaomaas/lume-ecommerce). Pagamentos, produtos e usuários são fictícios; não há cobrança nem envio real.
