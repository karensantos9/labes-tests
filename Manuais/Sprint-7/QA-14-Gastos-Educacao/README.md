# QA-14 — Gastos municipais com Educação por exercício e subfunção

**História relacionada:** #97  
**Atividade:** #101QA14  
**Backend:** #99 — PR [#33](https://github.com/rbecamend/labes-api/pull/33)  
**Frontend:** #100 — [consulta anual publicada](https://labes-ui.vercel.app/indicadores/gastos-educacao/consulta-anual)

## Objetivo

Conferir a consistência entre a fonte oficial DCA/Siconfi (Anexo I-E), a resposta da API e o painel anual, preservando valores monetários, percentuais e a distinção entre zero declarado, ausência de informação e falha de consulta.

## Escopo da fonte informado pela equipe de Dados (#50)

- Municípios: 22 municípios do SIE, identificados pelo código IBGE.
- Exercícios: 2022 a 2025.
- Fonte: DCA/Siconfi, Anexo I-E.
- Medida: Despesas Liquidadas, em reais nominais.
- Despesas intraorçamentárias: excluídas.
- Total da função 12 e subfunções: 12.361 (Ensino Fundamental), 12.362 (Ensino Médio) e 12.364 (Ensino Superior).
- A carga foi executada duas vezes no PostgreSQL local sem duplicação, conforme relato da atividade #50.
- A validação metodológica formal (#51) foi informada como pendente.

## Situação conhecida antes da execução desta QA

| Item | Situação conhecida | O que ainda precisa ser comprovado nesta QA |
|---|---|---|
| Dados (#50) | Carga e idempotência relatadas como verificadas; amostra Mocajuba/PA | Reproduzir a consulta na fonte oficial e registrar os parâmetros/arquivo/linha usados |
| Backend (#99) | PR #33 informada como aprovada; descrição relata 298 testes aprovados e 1 pulado | Confirmar commit/versão implantada e consultar a API real no mesmo recorte |
| Frontend (#100) | URL publicada e captura de tela recebida | Confirmar se a tela está consumindo a API real e comparar os dados retornados |
| QA-14 (#101) | Roteiro e evidência inicial preparados | Executar cenários, anexar evidências e registrar aprovado/reprovado/bloqueado |

**Atenção:** aprovação da PR não comprova, por si só, merge, deploy ou integração em produção. O print do painel comprova apenas o que estava visível na interface naquele momento; não comprova sozinho a origem dos dados nem a integração com a API.

## Amostra inicial — Mocajuba/PA, 2024

Código IBGE: `1504604`.

| Indicador | Valor informado para conferência |
|---|---:|
| Total da função 12 | R$ 81.320.923,06 |
| 12.361 — Ensino Fundamental | R$ 68.799.916,83 |
| 12.362 — Ensino Médio | R$ 1.311.732,56 |
| 12.364 — Ensino Superior | R$ 82.715,35 |
| Participação do Ensino Fundamental | 84,60% |
| Participação do Ensino Médio | 1,61% |
| Participação do Ensino Superior | 0,10% |

Os números acima são a amostra de trabalho registrada no contexto da atividade e exibida parcialmente na captura de tela. Devem ser confrontados com a extração oficial e a resposta efetiva da API antes de serem marcados como validados.

## Como usar este pacote

1. Preencher `resultados.md` durante a execução, sem transformar cenários planejados em resultados executados.
2. Guardar capturas, respostas HTTP/JSON e consultas/recortes oficiais em `evidencias/`.
3. Registrar versão/commit da API e do frontend no momento do teste.
4. Atualizar o status de cada caso para **APROVADO**, **REPROVADO** ou **BLOQUEADO**, sempre com evidência.

## Critério de conclusão

A QA só deve ser concluída como aprovada quando os valores coincidirem até os centavos entre fonte, API e painel; percentuais forem calculados sobre o total da função 12; zero e ausência forem representados de forma distinta; denominador zero/ausente não produzir percentual enganoso; mudança de município/exercício atualizar o recorte; e falha de API não deixar dados antigos aparentando ser atuais.
