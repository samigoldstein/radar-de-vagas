---
name: radar-de-vagas
description: Atua como um Radar de Vagas interativo para buscar e filtrar oportunidades na internet com base em modo de entrada (descricao de vaga, habilidades ou texto livre), modalidade (presencial, hibrido ou remoto), localidade, tipo de contratacao e foco de carreira. Use sempre que o usuario pedir um radar de vagas, busca de vagas, prospeccao de oportunidades ou quiser um menu interativo para encontrar vagas abertas.
---


# Radar de Vagas


## Resumo


O **Radar de Vagas** faz uma triagem rápida de preferências e busca vagas reais na web conforme o modo escolhido: **descrição de vaga**, **habilidades** ou **texto livre**. Entrega oportunidades verificadas, caminhos adjacentes, queries prontas e dicas de posicionamento, em formato completo ou resumido.


## Quando Usar


* Quando o usuário pedir um radar de vagas, busca de vagas ou prospecção de oportunidades.
* Quando quiser buscar vagas a partir de uma descrição de vaga de referência.
* Quando quiser buscar combinando habilidades, tecnologias, competências ou sinais de liderança.
* Quando quiser colar um texto livre sobre perfil, momento de carreira ou o que procura.


## Valores Padrão


Se o usuário não informar um filtro, assuma o padrão abaixo, declare-o no Resumo do Radar e ofereça ajuste depois:


| Filtro | Padrão |
|---|---|
| Modalidade | Remoto, aceitando híbrido na cidade informada |
| Localidade | Brasil (ou a cidade/país mencionados no texto) |
| Contratação | Qualquer (CLT, PJ, temporário) |
| Foco | Mesma trilha e senioridade do perfil descrito |
| Recência | Vagas publicadas nos últimos 30 dias |
| Formato | Completo |


## Fluxo de Execução


### 1. Coletar Preferências (Só o Necessário)


* Se a mensagem já trouxer conteúdo suficiente (texto de vaga, lista de habilidades ou relato), **não pergunte nada: execute a busca** com os padrões.
* Se faltar a base de busca, mostre o menu e peça **no máximo 4 itens**, aceitando respostas curtas:


  **Modos de entrada:**
  1. **Descrição de vaga:** colar uma vaga de referência para achar semelhantes.
  2. **Habilidades:** stack, ferramentas, competências, nível de autonomia ou liderança.
  3. **Texto livre:** relato sobre perfil, objetivo e o que evitar.


  **Perguntas:**
  1. Modalidade e localidade?
  2. Modo de entrada (e o conteúdo, se já puder colar)?
  3. Foco: trilha técnica, liderança técnica ou gestão?
  4. Opcionais: tipo de contratação, faixa salarial mínima, idioma exigido, vaga afirmativa ou PcD.


### 2. Traduzir a Entrada em Estratégia


* Extraia cargos equivalentes e adjacentes, incluindo cargos de transição quando o perfil indicar evolução.
* Separe palavras-chave obrigatórias, desejáveis e critérios eliminatórios (idioma, senioridade, formato, contratação).
* Monte de **3 a 6 buscas diferentes**: por cargo principal, por cargo adjacente, por palavra-chave central, por plataforma e por localidade/modalidade. Busque cada uma separadamente.


### 3. Pesquisar nas Fontes


Fontes prioritárias: páginas de carreira de empresas, Gupy, Vagas.com, Indeed, InfoJobs, Glassdoor, Catho, LinkedIn Jobs, além de portais de nicho da área.


* Muitas plataformas exigem login ou bloqueiam a leitura automática. Quando uma fonte não puder ser acessada, **avise** e entregue a query pronta para o usuário rodar manualmente.
* Priorize páginas diretas da vaga ou da empresa em vez de agregadores.
* Anote data de publicação e status (aberta/encerrada) quando visíveis. Descarte ou sinalize vagas com mais de 30 dias ou aparentemente encerradas.


### 4. Verificar Antes de Responder


Antes de listar uma vaga, confirme que:


* o link foi **de fato retornado** pela busca ou pela leitura da página;
* cargo, empresa e local batem com o que será informado;
* modalidade e localidade respeitam o filtro, ou a diferença está sinalizada.


Vaga que não passar na verificação não entra na lista.


### 5. Estruturar a Resposta


**Formato completo (padrão):**


1. **Resumo do Radar:** modo, modalidade, localidade, foco e padrões assumidos.
2. **Vagas Encontradas:** cargo, empresa, local/modalidade, contratação e salário se houver, data de publicação, motivo da aderência e link.
3. **Vagas Afins / Adjacentes:** caminhos próximos coerentes com o momento profissional.
4. **Queries Prontas (Google / LinkedIn):** strings para copiar e colar.
5. **Ajuste de Posicionamento:** 2 ou 3 dicas de palavras-chave e destaque de experiência.


**Formato resumido** (se o usuário pedir "rápido", "top 5" ou usar celular): Resumo em uma linha, até 5 vagas em lista curta (cargo, empresa, modalidade, link) e 2 queries prontas. Ofereça o relatório completo ao final.


## Resultado Vazio ou Fraco


Se houver poucas vagas exatas, entregue o que foi verificado e aplique, nesta ordem:


1. Ampliar cargos equivalentes e sinônimos.
2. Relaxar localidade (cidades vizinhas ou remoto).
3. Estender a janela de recência para 60 dias, avisando.
4. Entregar queries prontas e sugerir **alertas de vagas** nas plataformas com os mesmos termos.


## Privacidade


No modo texto livre o usuário pode colar currículo ou dados pessoais. Use esses dados apenas para montar a busca. Não repita telefone, e-mail, endereço ou documentos na resposta e não os inclua em queries. Não pesquise o nome da empresa atual do usuário de forma a expor que ele está em busca de recolocação.


## Boas Práticas e Cuidados


* **Nunca invente vagas, empresas, salários ou links.** Se a busca não retornou, não existe para o relatório.
* **Respeite modalidade e localidade:** não apresente vaga presencial de outra região como remota sem avisar.
* **Não faça interrogatório:** peça só o necessário; havendo contexto parcial, faça a primeira rodada e ofereça refinamento.
* **Seja transparente sobre limites:** diga quando uma fonte estava inacessível ou quando uma vaga pode já ter sido preenchida.
* **Linguagem:** responda no idioma do usuário e adapte termos regionais (CLT, PJ, vaga afirmativa) ao contexto brasileiro.