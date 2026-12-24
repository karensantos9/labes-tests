# Casos de teste — QA-14

**Legenda:** Pendente = ainda não há evidência de execução; Bloqueado = depende de ambiente/dado; Aprovado/Reprovado = somente após execução documentada.

| ID | Cenário | Procedimento | Resultado esperado | Status inicial |
|---|---|---|---|---|
| QA14-01 | Conciliação da amostra Mocajuba/2024 | Consultar DCA/Siconfi Anexo I-E, API e painel para IBGE `1504604`, exercício `2024`; comparar total e três subfunções | Todos os valores coincidem até os centavos; fonte e exercício identificados | Pendente |
| QA14-02 | Percentuais da amostra | Calcular cada subfunção ÷ total da função 12 × 100 | Fundamental 84,60%; Médio 1,61%; Superior 0,10%, conforme regra de arredondamento da aplicação | Pendente |
| QA14-03 | Caso controlado de percentual | Usar massa controlada: total R$ 1.000,00; subfunções R$ 400,00, R$ 200,00 e R$ 100,00 | Percentuais 40%, 20% e 10% | Pendente |
| QA14-04 | Zero declarado | Usar registro controlado com total positivo e subfunção explicitamente igual a R$ 0,00 | Exibir R$ 0,00 e participação 0%; não converter em ausência | Pendente |
| QA14-05 | Subfunção ausente | Usar recorte em que a conta/subfunção não foi informada | Exibir estado de ausência conforme contrato; não exibir zero como se fosse valor declarado | Pendente |
| QA14-06 | Total igual a zero | Usar massa controlada com total da função 12 igual a zero | Percentual indisponível/não calculável; não dividir por zero nem exibir 0% como resultado calculado | Pendente |
| QA14-07 | Total ausente | Usar recorte controlado sem total da função 12 | Percentuais indisponíveis; ausência preservada | Pendente |
| QA14-08 | Troca de município | Com a consulta aberta, selecionar outro município e aplicar | Todos os valores, rótulos e metadados passam a pertencer ao novo município; sem mistura com o anterior | Pendente |
| QA14-09 | Troca de exercício | Manter município e selecionar outro exercício disponível | Painel e resposta da API correspondem somente ao novo exercício | Pendente |
| QA14-10 | Recorte sem dados | Selecionar município sem exercícios/dados disponíveis, se suportado pelo ambiente | Estado vazio claro; nenhum dado anterior permanece visível como atual | Pendente |
| QA14-11 | Município/exercício inválido | Enviar identificador ou exercício inválido diretamente à API e, se possível, pela interface | Resposta de erro/validação coerente com o contrato; sem dados de outro recorte | Pendente |
| QA14-12 | Falha HTTP | Simular indisponibilidade/HTTP 503 após carregar um recorte válido | Mensagem de erro; valores antigos são removidos ou claramente identificados como desatualizados | Pendente |
| QA14-13 | Reaplicação/limpeza de filtros | Aplicar filtros, limpar e aplicar novamente | Estado dos filtros e dados consistente; sem duplicação ou resíduo de consulta anterior | Pendente |
| QA14-14 | Navegação pelo SIE | Acessar a consulta a partir da navegação normal do SIE no ambiente de apresentação | Rota acessível e fluxo funcional sem depender de URL digitada diretamente | Pendente |

## Regras de cálculo a conferir

Para cada subfunção com valor numérico e total positivo:

`participação (%) = valor da subfunção / total da função 12 × 100`

O valor monetário deve manter os centavos. A regra de arredondamento deve ser a definida pelo contrato/implementação da aplicação; registrar qualquer diferença observada. Não calcular participação quando o total estiver ausente ou for zero. Não tratar zero declarado como ausência.

## Dados de teste controlados

Estes dados são sintéticos e servem apenas para validar comportamento, não para conciliar a fonte oficial:

- Percentual: total 1.000; subfunções 400, 200 e 100.
- Zero declarado: total positivo e uma subfunção explicitamente 0.
- Total zero: total 0.
- Total ausente: sem observação para o total.
- Subfunção ausente: total presente e conta da subfunção não informada.
- Falha: resposta HTTP 503 após uma consulta válida.
