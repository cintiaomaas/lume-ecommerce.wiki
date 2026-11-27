# Roadmap

As propostas abaixo são evoluções futuras, não funcionalidades já entregues. O estado atual possui runner local, matriz, relatório Markdown e resultados JSON/JSONL; não há workflow GitHub Actions em `.github/workflows` na revisão analisada.

| Prioridade | Evolução proposta | Benefício | Critério sugerido de conclusão |
|---|---|---|---|
| P0 | Corrigir resposta tardia após logout | Consistência da sessão visual | UI-LOG-007 aprovado sem ocultar a regressão |
| P1 | GitHub Actions em push/PR | Feedback reprodutível e rastreabilidade por commit | Job instala dependências, roda suíte e preserva falhas/artefatos |
| P1 | Relatórios automatizados publicáveis | Facilitar diagnóstico e histórico | Resumo por camada/ID, sem tokens ou dados sensíveis |
| P1 | Validar execução em Chrome | Reduzir dependência do Electron e ampliar evidência | Suíte executada, diferenças registradas |
| P1 | Sessão expirada durante UI e rate limit de cadastro | Ampliar cenários ainda não exercitados diretamente | Novos IDs e expectativas derivadas de regras |
| P1 | Validação de schemas OpenAPI | Detectar divergência entre resposta e contrato | Verificação automatizada além de publicar YAML |
| P1 | Refinar idempotência concorrente e payload divergente | Esclarecer risco de duplicação e ambiguidade | Contrato definido antes de novos oráculos |
| P2 | Execução agendada | Detectar mudanças do ambiente/dependências | Agenda em CI com retenção e diagnóstico |
| P2 | Acessibilidade | Avaliar navegação e uso assistivo | Verificações automatizadas e roteiro manual com teclado/leitor |
| P2 | Testes de desempenho | Medir capacidade além do tempo local | Perfil de carga, ambiente e limites acordados; percentis e erros |
| P2 | Indicadores de qualidade | Acompanhar tendências | Histórico por execução, camada, falha e duração; separar inventário de execução |
| P2 | Evoluir gestão de massa | Facilitar paralelismo e novos estados | Ambientes isolados por job; catálogo de preparações e limpeza verificável |

Prioridades são propostas de evolução. A concorrência funcional já existe (API-CHE-079), assim como gravação de resultados brutos; o roadmap amplia essas capacidades. A correção da aplicação e novos testes não fazem parte desta publicação documental.

Lacunas detalhadas: [Matriz-de-cobertura](https://github.com/cintiaomaas/lume-ecommerce/wiki/Matriz-de-cobertura). Evidências atuais: [Resultados-dos-testes](https://github.com/cintiaomaas/lume-ecommerce/wiki/Resultados-dos-testes).
