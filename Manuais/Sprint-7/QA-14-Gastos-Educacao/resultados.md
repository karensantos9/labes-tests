# Registro de execução — QA-14

> Preencher durante a execução. Não marcar como aprovado com base apenas em mocks, documentação da PR ou captura visual isolada.

## Identificação do ambiente

| Campo | Valor observado |
|---|---|
| Data/hora da execução | PREENCHER |
| Ambiente | PREENCHER (local/homologação/apresentação/produção) |
| URL do painel | https://labes-ui.vercel.app/indicadores/gastos-educacao/consulta-anual |
| Commit/versão do frontend | PREENCHER |
| URL/base da API | PREENCHER |
| Commit/versão implantada da API | PREENCHER |
| Banco/edição da fonte | PREENCHER |
| Navegador e versão | PREENCHER |
| Responsável pela execução | PREENCHER |

## Resultado por caso

| Caso | Status | Resultado observado / divergência | Evidência |
|---|---|---|---|
| QA14-01 | Pendente |  |  |
| QA14-02 | Pendente |  |  |
| QA14-03 | Pendente |  |  |
| QA14-04 | Pendente |  |  |
| QA14-05 | Pendente |  |  |
| QA14-06 | Pendente |  |  |
| QA14-07 | Pendente |  |  |
| QA14-08 | Pendente |  |  |
| QA14-09 | Pendente |  |  |
| QA14-10 | Pendente |  |  |
| QA14-11 | Pendente |  |  |
| QA14-12 | Pendente |  |  |
| QA14-13 | Pendente |  |  |
| QA14-14 | Pendente |  |  |

## Evidência visual preliminar já recebida

A captura de tela recebida mostra a consulta anual com:

- Município: Mocajuba.
- Exercício: 2024.
- Total da Educação: R$ 81.320.923,06.
- Fonte indicada na tela: DCA/Siconfi, Anexo I-E.
- Data de carga exibida: 07/12/2026.
- Ensino Fundamental (12.361): R$ 68.799.916,83 e participação 84,60%.

**Limite da evidência:** a captura demonstra a apresentação visual desses dados, mas não mostra a requisição HTTP nem a resposta da API. Portanto, não conclui a conciliação fonte–API–painel.

## Amostra adicional registrada para futura conferência

Belém/PA, IBGE `1501402`, exercício `2024`:

- Total função 12: R$ 862.847.902,51.
- 12.361: R$ 506.757.144,27 (58,73%).
- 12.362: R$ 1.991.762,94 (0,23%).
- 12.364: sem informação no registro de amostra disponível.

Conferir na fonte e API antes de usar como resultado aprovado.

## Registro de defeitos

Para cada divergência, abrir um registro com: caso de teste, município/código IBGE, exercício, passos para reproduzir, valor esperado, valor observado, ambiente/versões, horário, evidência e severidade.

## Parecer final

**Status geral:** NÃO CONCLUÍDO — execução integrada pendente.

**Pendências para conclusão:**

1. Confirmar que a PR #33 foi mergeada e identificar o commit implantado da API.
2. Confirmar que o painel está consumindo a API implantada, e não dados mockados.
3. Capturar a requisição e a resposta JSON da API para Mocajuba/2024.
4. Confrontar os quatro valores com a consulta oficial DCA/Siconfi e registrar a referência reproduzível.
5. Executar os cenários controlados de zero, ausência, total zero/ausente e falha HTTP.
6. Executar troca de município/exercício e navegação pelo SIE no ambiente de apresentação.
