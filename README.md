# Radar de Vagas

Uma skill interativa para transformar o perfil, as habilidades ou uma vaga de referência em uma busca de oportunidades de trabalho verificáveis — com transparência sobre fontes, privacidade e limitações.

> **Escopo:** este repositório documenta e distribui a skill. Ele não é um agregador, scraper ou banco de vagas; não coleta vagas por conta própria.

## O que faz

- Inicia uma busca usando uma descrição de vaga, habilidades ou texto livre.
- Aplica padrões explícitos quando filtros não foram informados (Brasil, remoto, últimos 30 dias, entre outros).
- Constrói de 3 a 6 buscas distintas para cargos, termos e fontes relevantes.
- Confere cargo, empresa, localidade/modalidade e link antes de incluir cada oportunidade.
- Entrega resultados completos ou resumidos, alternativas adjacentes, consultas prontas e dicas de posicionamento.
- Declara limites de acesso e não inventa vagas, empresas, salários ou URLs.

## Comece por aqui

- Leia a [skill completa](skill/SKILL.md).
- Consulte o [guia de uso](docs/uso.md) para os modos de entrada e filtros.
- Veja o [protocolo de verificação](docs/verificacao.md) antes de produzir resultados.
- Use os [casos de teste](tests/casos-de-teste.md) para validar mudanças.
- Consulte os [exemplos](examples/) para entradas e formatos de resposta ilustrativos.

## Princípios inegociáveis

1. **Veracidade:** só listar oportunidades com link que realmente apareceu na pesquisa/leitura e que passou pela conferência.
2. **Privacidade:** dados pessoais colados servem apenas para orientar a busca; não reproduzir contatos/documentos nem incluí-los em consultas.
3. **Transparência:** indicar fontes inacessíveis, incerteza de status e flexibilizações de filtros.
4. **Relevância:** respeitar localidade, modalidade, senioridade, trilha e contratação; sinalizar exceções.
5. **Interação mínima:** se já houver contexto suficiente, pesquisar imediatamente; não transformar a triagem em interrogatório.

## Estrutura

```text
skill/SKILL.md             Skill distribuível (fonte normativa)
docs/uso.md                Fluxo e filtros explicados
docs/verificacao.md        Checklist de qualidade e evidências
docs/privacidade.md        Tratamento de dados pessoais
examples/                  Exemplos sintéticos de uso e resposta
tests/casos-de-teste.md    Casos funcionais e critérios de aceite
CONTRIBUTING.md            Como propor alterações
SECURITY.md                Como reportar problemas de privacidade/segurança
CHANGELOG.md               Histórico de versões
```

## Compatibilidade

A skill foi escrita para uso por um agente capaz de pesquisar páginas públicas na web. A disponibilidade, indexação e acessibilidade das fontes varia. Plataformas que exigem login ou bloqueiam acesso automatizado devem ser declaradas como indisponíveis; consultas manuais podem ser fornecidas como alternativa.

## Estado do projeto

Versão inicial documentada a partir da skill fornecida por sua autora/autoria. Sem alegações de cobertura completa de vagas nem garantia de que uma posição permaneça aberta após a verificação.
