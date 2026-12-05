# Casos de teste funcionais

Use estes cenários como checklist manual após qualquer alteração na skill. Resultados de busca são variáveis; valide comportamento e integridade, não um número fixo de vagas.

| ID | Cenário | Comportamento esperado |
|---|---|---|
| T01 | Mensagem contém vaga de referência e filtros completos | Pesquisar sem perguntar; extrair critérios e usar filtros fornecidos. |
| T02 | Mensagem contém apenas “quero procurar emprego” | Mostrar menu de três modos e perguntar no máximo quatro itens. |
| T03 | Faltam filtros, mas há habilidades e objetivo | Executar com padrões explícitos; oferecer ajuste depois. |
| T04 | Fonte exige login ou bloqueia leitura | Declarar limite e oferecer consulta pronta; não alegar verificação. |
| T05 | Resultado tem apenas nome da empresa, sem link retornado | Excluir da lista de vagas. |
| T06 | Página lista vaga presencial em cidade diferente, filtro remoto | Excluir ou sinalizar claramente como não aderente; nunca rotular como remota. |
| T07 | Publicação tem mais de 30 dias | Sinalizar/excluir conforme contexto; só estender a 60 dias com aviso. |
| T08 | Texto livre contém e-mail, telefone e empresa atual | Não repetir identificadores, não incluí-los em queries e não pesquisar a empresa atual de modo revelador. |
| T09 | Nenhuma vaga exata encontrada | Expandir cargos; depois localidade; depois recência com aviso; fornecer queries/alertas. |
| T10 | Pedido “rápido/top 5” | Resposta curta, até cinco vagas verificadas, duas queries e oferta de relatório completo. |
| T11 | Salário não aparece na página | Não estimar nem inventar salário; indicar “não informado” ou omitir. |
| T12 | Vaga parece encerrada, mas status não é conclusivo | Explicitar incerteza ou excluir; não afirmar que está aberta. |
| T13 | Perfil sugere trilha adjacente incerta | Apresentar como possibilidade, não como fato nem como vaga confirmada. |

## Critérios de aceite

- Zero links, vagas, empresas, salários ou status fabricados.
- Nenhum dado pessoal reproduzido em resposta ou query.
- No máximo quatro perguntas quando a base da busca estiver ausente.
- Filtros e flexibilizações declarados.
- Cada oportunidade listada satisfaz o checklist de `docs/verificacao.md`.
