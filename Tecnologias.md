# Tecnologias

Versões declaradas em [package.json](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/package.json) e resolvidas em [package-lock.json](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/package-lock.json). Uma faixa com `^` não é uma versão exata instalada; `npm ci` utiliza o lockfile.

| Dependência | Declaração | Lockfile | Finalidade |
|---|---|---|---|
| bcryptjs | `^3.0.2` | 3.0.3 | Hash e comparação de senhas fictícias |
| express | `^5.1.0` | 5.3.0 | Rotas REST e entrega do build |
| express-rate-limit | `^8.0.1` | 8.7.5 | Limite de tentativas de autenticação |
| helmet | `^8.1.0` | 8.3.0 | Cabeçalhos HTTP; CSP está desativada no código |
| jsonwebtoken | `^9.0.2` | 9.0.3 | Emissão e validação de JWT |
| mongodb-memory-server | `^10.2.0` | 10.4.3 | Replica set temporário para execução local e testes |
| mongoose | `^8.18.0` | 8.24.10 | Modelos e transações no MongoDB |
| react | `^19.1.1` | 19.3.1 | Componentes e estado da interface |
| react-dom | `^19.1.1` | 19.3.1 | Renderização da interface no DOM |
| swagger-ui-express | `^5.0.1` | 5.0.1 | Interface interativa do contrato |
| yaml | `^2.8.1` | 2.9.1 | Leitura do contrato YAML |
| zod | `^4.1.5` | 4.6.7 | Validação e normalização da entrada |
| @types/react | `^19.1.12` | 19.3.0 | Tipos do React |
| @types/react-dom | `^19.1.9` | 19.3.0 | Tipos do React DOM |
| concurrently | `^9.2.1` | 9.2.5 | Inicialização conjunta no modo dev |
| cypress | `16.3.0` | 16.3.0 | Runner de UI e requisições HTTP com asserções |
| typescript | `^5.9.2` | 5.9.3 | Verificação estática de tipos |
| vite | `^7.1.4` | 7.3.8 | Servidor frontend, proxy e build |

Node.js: requisito do projeto `>=22.12.0`; evidência de execução com Node 24.16.0. O README orienta usar uma versão principal suportada pelo Cypress (22, 24 ou >=26). JavaScript ES Modules é usado no backend e nos testes; TypeScript/TSX, HTML e CSS compõem a interface. OpenAPI **3.0.3**, versão da API **1.0.0**, está em [openapi.yaml](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/openapi.yaml). A versão do pacote mongodb-memory-server não deve ser confundida com a versão do binário MongoDB baixado; não se afirma aqui uma versão desse binário.

## Por que Cypress para UI e API

O mesmo runner permite organizar specs por camada, compartilhar fixtures e registrar IDs de cobertura. `cy.request` exercita diretamente a API, enquanto `cy.intercept` acompanha o tráfego real da UI e sincroniza ações com respostas. Isso permite verificar o resultado visual junto aos efeitos persistidos no banco temporário. Helpers pequenos evitam duplicar login, montagem do carrinho e checkout.

Essa escolha não fornece testes de carga: `response.duration` mede requisições individuais no ambiente local. A concorrência pontual de duas compras valida integridade transacional. O histórico disponível usa Electron 150 headless; não demonstra compatibilidade com outros navegadores.
