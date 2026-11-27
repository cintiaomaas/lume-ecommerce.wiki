# Integração contínua — GitHub Actions

O workflow **Testes de API e UI** automatiza a execução das duas camadas em ambientes isolados. A configuração está em [.github/workflows/cypress.yml](https://github.com/cintiaomaas/lume-ecommerce/blob/26e49b3507819a9c96b187ad34e6e82cc755d763/.github/workflows/cypress.yml), na revisão analisada em 26/11/2026.

## Gatilhos e ambiente

| Configuração | Comportamento implementado |
|---|---|
| `push` | Executa ao enviar commits, sem filtro de branch |
| `pull_request` | Executa nos eventos padrão de pull request, sem filtro de branch |
| `workflow_dispatch` | Permite acionamento manual |
| Runner | Ubuntu 24.04 |
| Node.js | Versão principal 24 |
| Navegador | Chrome em modo headless, com Xvfb |
| Matriz | `api` e `ui`, em jobs separados |
| Timeout | 20 minutos por job |
| Permissões | `contents: read`; checkout sem persistir credenciais |
| Concorrência | Nova execução cancela a anterior do mesmo workflow, referência/PR e tipo de evento |

`fail-fast: false` permite que uma camada continue mesmo se a outra falhar. Push e pull request podem gerar execuções distintas para a mesma alteração; o grupo de concorrência inclui o tipo de evento.

## Etapas do pipeline

1. Obter o código com `actions/checkout@v7`.
2. Configurar Node.js 24 e cache npm com `actions/setup-node@v7`.
3. Instalar as dependências do lockfile com `npm ci`.
4. Instalar e verificar o binário com `npx cypress install` e `npx cypress verify`.
5. Inicializar e encerrar um replica set temporário para preparar o binário MongoDB antes do timeout de inicialização do Cypress.
6. Executar a suíte selecionada na matriz.
7. Preservar os resultados e screenshots disponíveis com `actions/upload-artifact@v6`, inclusive quando uma etapa falha.

Comandos resultantes da matriz:

```bash
xvfb-run -a npm run test:api -- --browser chrome
xvfb-run -a npm run test:ui -- --browser chrome
```

Trecho real do workflow:

```yaml
strategy:
  # A falha de uma camada não cancela a coleta de resultados da outra.
  fail-fast: false
  matrix:
    suite: [api, ui]
```

## Inicialização e isolamento

A configuração Cypress inicia a API e o Vite automaticamente. Não se executa `npm run dev` em paralelo. Cada job usa seu próprio runner e banco temporário; os testes restauram a massa antes de cada cenário pelo controle IPC existente.

| Variável | Valor/finalidade |
|---|---|
| `CYPRESS_BASE_URL` | `http://127.0.0.1:5173` |
| `CYPRESS_API_URL` | `http://127.0.0.1:3000` |
| `MONGOMS_DOWNLOAD_DIR` | `.cache/mongodb-binaries` dentro do workspace do job |

O replica set usado na preparação é encerrado antes dos testes. A suíte cria outro ambiente com a massa da aplicação. O diretório de download do MongoDB é reutilizado dentro do job; o workflow não configura cache desse diretório entre execuções. Não há integração com Cypress Cloud nem secrets personalizados necessários ao workflow.

## Consultar execuções e evidências

Abra [Actions → Testes de API e UI](https://github.com/cintiaomaas/lume-ecommerce/actions/workflows/cypress.yml), selecione uma execução e consulte os jobs **Cypress api** e **Cypress ui**. Para executar manualmente, utilize **Run workflow** e escolha a branch; o arquivo precisa estar presente na branch padrão para disponibilizar esse acionamento.

| Evidência | Local no artefato |
|---|---|
| Resultado bruto | `cypress/results/latest.json` |
| Durações HTTP | `cypress/results/timings.jsonl` |
| Screenshots de falhas | `cypress/screenshots/`, quando gerados |

Os artefatos recebem nomes `cypress-api-<run_id>-<run_attempt>` e `cypress-ui-<run_id>-<run_attempt>` e retenção de **14 dias**. O upload usa `if: always()` e avisa se nenhum arquivo existir; uma falha anterior ao início dos testes pode deixar somente os logs do job. Vídeos estão desativados na configuração Cypress.

## Critérios de resultado e limitações

Uma falha de teste mantém o job reprovado: não há `continue-on-error` nem ajuste dos limites de tempo no workflow. O histórico local registra a regressão **UI-LOG-007**, referente à resposta tardia de perfil após logout. Consulte [Resultados dos testes](Resultados-dos-testes) para as evidências anteriores.

A configuração do pipeline não comprova aprovação das suítes em Chrome/Linux. Esta atualização documental não registra uma nova execução remota nem altera os resultados históricos. A aprovação deve ser verificada nos logs e artefatos da execução correspondente ao commit.

Não há execução agendada, deploy, relatório HTML ou proteção de branch definida por este arquivo. Os jobs informam o resultado da automação; torná-los obrigatórios para merge depende das regras do repositório. As durações HTTP continuam sendo referências locais, não testes de carga.

## Diagnóstico de checkout: Wiki como repositório independente

O erro `No url found for submodule path 'lume-ecommerce-wiki' in .gitmodules` indica que uma referência de submódulo foi versionada sem configuração correspondente. Isso é uma falha de Git, não uma reprovação de cenário Cypress.

A Wiki possui repositório próprio e não deve ser adicionada como submódulo da aplicação. A correção remove a referência do índice com `git rm --cached -- lume-ecommerce-wiki`, preserva a pasta local e mantém `/lume-ecommerce-wiki/` no `.gitignore`. É necessário publicar essa remoção em um novo commit; apenas adicionar a regra ao `.gitignore` não remove uma referência já versionada.

Veja também: [Instalação e execução](Instalacao-e-execucao), [Massa de dados](Massa-de-dados) e [Roadmap](Roadmap).
