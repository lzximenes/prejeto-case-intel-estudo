# prejeto-case-intel-estudo
# Análise Crítica: Adoção de Scrum na Intel (PDE Team, 2007-2008)

## Contexto do Case

O case analisado é **"Agile Project Development at Intel: A Scrum Odyssey"**, documentado pela Danube Technologies em 2008. O time analisado é o **Product Development Engineering (PDE)** da divisão Oregon and Pacific (OAP) da Intel — responsável por desenvolver Test Programs para equipamentos de teste automatizado (ATE) usados na classificação de microprocessadores.

Antes da mudança, o time operava em um ambiente típico de fabricação/manufatura: cultura waterfall fortemente enraizada, equipes organizadas em silos funcionais, handoffs formais entre times, alto turnover ao final dos projetos e um histórico recorrente de requisitos instáveis, over-commitment e cronogramas estourados. Sete times, somando cerca de 50 pessoas, se voluntariaram para pilotar uma abordagem mais integrada de desenvolvimento.

## Por que a abordagem ágil foi utilizada e não a tradicional?

A abordagem tradicional (waterfall) já era a cultura dominante na Intel — e era exatamente essa cultura que produzia os problemas: equipes em silos funcionais que só se comunicavam em handoffs formais, dificuldade de resposta a mudanças de requisitos vindas de fabricação/design/manufatura, e concentração de carga e turnover no fim do ciclo, quando os problemas de integração finalmente apareciam.

O ponto central aqui não é que "ágil é superior por natureza" — é que o modelo sequencial escondia problemas de integração até tarde demais no processo, quando já era caro corrigi-los. Um modelo iterativo, com entregas e inspeção contínuas, expõe esses problemas de integração mais cedo, quando ainda são baratos de corrigir. Isso é uma justificativa técnica específica para o contexto do PDE, não uma afirmação genérica de que ágil "funciona melhor".

Vale registrar um ponto crítico que o próprio case não resolve bem: a decisão de adotar ágil partiu de um grupo relativamente pequeno de líderes técnicos, não de uma decisão formal de toda a organização — e isso teve custo (ver seção "o que eu faria diferente").

## Por que o Scrum foi utilizado?

Scrum foi escolhido especificamente — não Kanban, não XP — porque o problema principal não era só técnico (qualidade de código, práticas de engenharia), era de **coordenação entre múltiplos times com dependências cruzadas**. Scrum oferece uma estrutura de coordenação (Sprints, Daily Scrum, Product Owner, ScrumMaster) que se encaixa melhor em cenários com múltiplas equipes precisando sincronizar entregas do que frameworks mais focados em fluxo contínuo de um time só.

Um detalhe que reforça isso: os líderes técnicos e de grupo assumiram o papel de Product Owner em cada um dos sete times, e um único indivíduo assumiu o papel de ScrumMaster para todos os sete times simultaneamente no início — o que quase se mostrou insustentável. Isso não foi um detalhe menor: foi um sinal de que a estrutura de papéis do Scrum precisa ser dimensionada para a escala real da organização, não aplicada de forma genérica.

## O resultado final era inovador? Por quê?

Depende de como se define "inovador":

- **Não foi inovação de método** — Scrum já era um framework maduro em 2007/2008, usado amplamente na indústria de software. A Intel não inventou nada novo em termos de processo.
- **Foi inovador no contexto** — aplicar Scrum "fora do livro" (times de teste de hardware/firmware, ambiente proprietário de ATE sem ferramentas de teste automatizado prontas, cultura de manufatura fortemente hierárquica) é um contexto atípico para Scrum, que nasceu em desenvolvimento de software convencional. A adaptação de um framework de software para um time de engenharia de teste dentro de uma cultura industrial rígida é o que dá relevância ao case.

Os resultados quantitativos reportados — redução de 66% no tempo de ciclo e eliminação de atrasos de cronograma dentro de um ano — são expressivos, mas é importante manter ceticismo saudável: são números de uma fonte que também vendia o processo de coaching (Danube Technologies), o que não invalida os dados, mas pede cautela antes de generalizar esse resultado para qualquer contexto.

## O que eu faria diferente?

Três pontos concretos, direto do próprio relato do case:

1. **Não deixaria líderes seniores de fora do treinamento inicial.** O case relata que três gerentes seniores não participaram do treinamento de Certified ScrumMaster — e isso gerou lacunas de entendimento que causaram impedimentos ao longo de toda a transição. Isso era previsível e evitável: patrocínio executivo informado deveria ser pré-requisito, não opcional.

2. **Não concentraria o papel de ScrumMaster em uma única pessoa para sete times.** O relato descreve que a pessoa responsável quase não sobreviveu a um trimestre inteiro fazendo ScrumMastering de sete times ao mesmo tempo. Eu estruturaria desde o início ScrumMasters dedicados por time (o que a Intel acabou fazendo, mas reativamente, depois do problema já ter acontecido).

3. **Formalizaria a decisão de adoção em nível organizacional antes do piloto**, não apenas no nível de líderes técnicos voluntários. Isso teria evitado o problema do ponto 1 e dado mais legitimidade institucional ao processo desde o início, em vez de depender de "campeões" individuais assumindo risco pessoal para fazer o piloto funcionar.

## Outros pontos interessantes

- O time trabalhava em um ambiente de linguagem proprietária (ATE), sem frameworks de teste unitário prontos e sem capacidade de teste offline — uma limitação técnica real que qualquer adoção de práticas ágeis de engenharia (não só o processo Scrum) precisou lidar sem as ferramentas padrão do mercado de software.
- A decisão de introduzir o Scrum na fase de pré-silício (infraestrutura e preparação), e não na fase de execução sob pressão, foi deliberada — a lógica era validar o processo em um período comparativamente mais calmo antes de enfrentar a fase mais estressante do ciclo, quando o trabalho depende da saúde real do silício e de condições externas de negócio.
- A distinção entre "pigs and chickens" (comprometidos vs. observadores) apareceu como uma tensão real dentro da própria organização, não como um conceito teórico de treinamento — sinal de que a resistência cultural interna foi um fator ativo na transição, não hipotético.

## Fontes

- Elwer, P. et al. "Agile Project Development at Intel: A Scrum Odyssey." Danube Technologies Case Study, 2008.
- Resumos e contextualização: Applied Frameworks, Sustainable Agility, Agile to Agility (listas de case studies de Scrum).
