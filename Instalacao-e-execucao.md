# Instalação e execução

Para execução no GitHub Actions, consulte [Integração contínua](Integracao-continua): gatilhos, jobs de API/UI, ambiente Chrome/Linux e consulta dos artefatos.

## Pré-requisitos

Git, npm e Node.js >=22.12.0 em versão principal suportada pelo Cypress, conforme [README.md](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/README.md). O histórico foi executado com Node 24.16.0. Há acesso à internet necessário para instalar dependências, Cypress e o primeiro download do MongoDB. Não é necessário instalar MongoDB ou Docker. A automação depende de portas locais livres (5173 e 3000 por padrão).

## Instalar

```bash
git clone https://github.com/cintiaomaas/lume-ecommerce.git
cd lume-ecommerce
npm ci
```

Se o postinstall não instalar o binário, use `npx cypress install`, conforme o README. No PowerShell com scripts bloqueados, substitua `npm`/`npx` por `npm.cmd`/`npx.cmd`.

## Abrir a aplicação para exploração manual

```bash
npm run dev
```

UI: http://127.0.0.1:5173. API: http://127.0.0.1:3000. Aguarde a inicialização do MongoDB/API. O proxy do Vite encaminha `/api`. Alternativamente, `npm run build` seguido de `npm start` serve o build na porta 3000. Encerre com Ctrl+C antes de rodar a automação.

## Executar testes

| Objetivo | Comando existente |
|---|---|
| UI headless | `npm run test:ui` |
| API headless | `npm run test:api` |
| Suíte completa headless | `npm run test:all` |
| Interativo | `npm run cy:open` |
| Spec individual | `npm run test:all -- --spec cypress/e2e/api/checkout.cy.js` |
| UI com Chrome instalado | `npm run test:ui -- --browser chrome` |
| Verificar tipos | `npm run check` |

Os scripts estão em [package.json](https://github.com/cintiaomaas/lume-ecommerce/blob/8f9e27f7054b857f3708ca74eb115e295de44685/package.json). `check` é análise estática, não execução Cypress. Os comandos Cypress inicializam API de teste e Vite automaticamente; não mantenha `dev`/`start` em paralelo. No modo interativo, selecione E2E, navegador e spec. Electron é o navegador padrão da execução headless registrada; o README registra sua depreciação e a alternativa Chrome.

## Configuração local

```powershell
$env:CYPRESS_BASE_URL = 'http://127.0.0.1:5174'
$env:CYPRESS_API_URL = 'http://127.0.0.1:3001'
npm.cmd run test:all
```

O proxy acompanha a porta escolhida. Apenas `http://127.0.0.1` é aceito pela suíte. `PORT` e `JWT_SECRET` são opções do backend manual; arquivos `.env` não são carregados automaticamente. Não exponha segredos em `Cypress.expose` nem no controle de versão.

Para referências locais de tempo: `npm run test:api -- --env loginMs=2500,checkoutMs=4000`. Registre a justificativa; aumentar o limite não constitui correção de desempenho. Esses valores não são SLAs.

## Evidências e diagnóstico

| Sintoma/artefato | Orientação |
|---|---|
| Porta ocupada | Encerrar dev/start ou escolher outro par de portas locais |
| API não pronta em 120 s | Verificar download/cache do MongoDB e conectividade |
| Binário Cypress ausente | Executar `npx cypress install` |
| Electron inicia como Node | Remover somente da sessão: `Remove-Item Env:ELECTRON_RUN_AS_NODE -ErrorAction SilentlyContinue` |
| Falha UI-LOG-007 | Regressão de logout conhecida; consultar resultados, sem ocultar a falha |
| latest.json | `cypress/results/latest.json`: resultado bruto da última execução |
| timings.jsonl | `cypress/results/timings.jsonl`: tempos HTTP; reiniciado ao abrir ambiente |
| Screenshots | `cypress/screenshots/`: imagens de falhas; vídeo desativado |
| Histórico preservado | `.cache/all-1.json`, `.cache/all-2.json`, logs e timings correspondentes, locais |

`latest.json` é escrito no evento `after:run`. Preserve uma cópia dos resultados antes de nova execução se precisar comparar histórico. Os artefatos brutos não estão versionados; [Resultados-dos-testes](https://github.com/cintiaomaas/lume-ecommerce/wiki/Resultados-dos-testes) disponibiliza o resumo auditável e identifica suas limitações.
