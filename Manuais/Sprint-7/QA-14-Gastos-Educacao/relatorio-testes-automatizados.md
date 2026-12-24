# Relatório de Testes Automatizados — BE22, DAD16, DAD17 e BE25

**Projeto:** SIE — LABES
**Atividade:** QA-14 — Gastos municipais com Educação
**Data da execução:** 24/12/2026
**Tipo de teste:** Testes automatizados de backend

## 1. Objetivo

Registrar os resultados das verificações automatizadas realizadas nas implementações BE22, DAD16, DAD17 e BE25, incluindo regras de negócio, validações, cálculos, contratos da API e tratamento de indisponibilidade.

Este relatório complementa a documentação QA-14. Não substitui a validação integrada entre fonte oficial, API, banco de dados e interface.

## 2. Versões avaliadas

| Frente | Branch / referência | Commit |
|---|---|---|
| BE22 | feature/BE22-comparacao-despesas-municipais | 3f21731 |
| DAD16 | feature/DAD16-estagios-subfuncoes | b650f2b |
| DAD17 / BE25 | feature/DAD17-gastos-por-habitante | cd95d90 |

As verificações foram executadas em worktrees independentes, sem alteração das branches originais da equipe.

## 3. Resultados

| Frente | Escopo da execução | Resultado |
|---|---|---:|
| BE22 | Suíte completa | 461 aprovados, 4 ignorados |
| BE22 | Testes específicos de comparação e repositório | 19 aprovados |
| DAD16 | Testes específicos de estágios e subfunções | 35 aprovados |
| DAD15 | Testes específicos de média regional | 27 aprovados |
| DAD17 / BE25 | Suíte completa | 413 aprovados, 11 ignorados |
| DAD17 / BE25 | Testes específicos de gastos por habitante e contratos | 29 aprovados |

**Observação:** os resultados acima representam execuções distintas. Os testes específicos estão incluídos ou relacionados às suítes correspondentes e não devem ser somados como quantidade de testes únicos.

## 4. Cobertura funcional verificada

### 4.1 BE22 — Comparação de despesas municipais

Foram executadas verificações relacionadas a:
- Comparação de despesas entre municípios.
- Cálculo de médias e tratamento de municípios sem informação válida.
- Consistência de exercício, recorte e estágio.
- Participação das subfunções sobre o total oficial da Educação.
- Validação da disponibilidade da subfunção e do total oficial.
- Tratamento de registros ausentes e valores declarados.

### 4.2 DAD16 — Estágios e subfunções

Foram executadas verificações relacionadas a:
- Estágios empenhado, liquidado e pago.
- Ampliação das subfunções educacionais.
- Preservação da distinção entre zero declarado, ausência de linha e indisponibilidade.
- Integridade e consistência dos registros financeiros.
- Regras de conciliação e disponibilidade.

### 4.3 DAD17 / BE25 — Gastos por habitante

Foram executadas verificações relacionadas a:
- Cruzamento de despesas e população por município e exercício.
- Validação do denominador populacional.
- População ausente, nula, zero ou incompatível.
- Compatibilidade entre município e exercício.
- Preservação de despesa zero declarada.
- Cálculo e arredondamento de valores por habitante.
- Contratos HTTP, filtros inválidos e tratamento de erros.
- Fontes populacionais e integridade dos arquivos de referência.

### 4.4 DAD15 — Média regional

Foram executados 27 testes específicos relacionados à média regional e suas regras de cálculo.

## 5. Verificações complementares

Foi investigado o comportamento de despesas negativas:

- A extração Siconfi aceita o valor negativo e o classifica como declarado.
- O cálculo por habitante preserva o sinal negativo.
- Não foram encontrados valores negativos na matriz financeira consultada.
- A regra de negócio para aceitar ou rejeitar despesas negativas ainda precisa de confirmação metodológica.

Essa observação não foi classificada como defeito confirmado.

## 6. Limitações e testes pendentes

Os testes de integração com PostgreSQL não foram executados, pois não havia serviço PostgreSQL local nem Docker Engine disponível no ambiente utilizado.

Foram ignorados testes que dependem de configurações locais específicas, incluindo:
- DAD16_ENV_FILE.
- DAD17_ENV_FILE.
- DAD03B_PACKAGE_DIR.

Também permanecem pendentes:
- Validação integrada com banco PostgreSQL.
- Conciliação com os dados oficiais da fonte DCA/Siconfi.
- Confirmação da versão efetivamente implantada da API.
- Verificação de integração entre API e frontend.
- Validação visual dos indicadores BE22, DAD16, DAD17 e BE25.

## 7. Parecer de QA

**Resultado das suítes automatizadas: aprovado nas execuções realizadas**, sem falhas nos testes executados.

**Status geral da validação funcional integrada: pendente.**

Os resultados demonstram que as suítes automatizadas avaliadas passaram, mas não comprovam, isoladamente, a integração em ambiente publicado, a consistência dos dados reais ou o comportamento visual da aplicação.

A conclusão definitiva depende da execução das verificações de integração e da validação dos dados apresentados pela API e pelo frontend.

---
Relatório elaborado com base nas execuções automatizadas registradas em 24/12/2026.
