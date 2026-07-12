# miniguia-estudos-notebooklm

Após aprender sobre IA (LLMs, tokens, databases, etc) e engenharia de prompts, estava na hora de desenvolver um projeto e colocar as habilidades adquiridas em prática. 

Para isso, foi utilizada a plataforma NotebookLM com o objetivo de estudar e aprender sobre cubos mágicos. Este caderno temático terá como foco principal ensinar as fórmulas básicas de como resolver um cubo mágico, mas também tem suporte para ensinar fórmulas mais avançadas e como resolver outros modelos, como o Pyraminx e o 4x4.

# Fontes:

## Cubo mágico tradicional:

- Cubo velocidade: (site por Renan Cerpe)

https://cubovelocidade.com.br/curiosidade/historia-do-cubo-magico-erno-rubik/ (Origem do cubo mágico)

https://cubovelocidade.com.br/tutorial/formulas-metodo-basico-resolver-montar-cubo-magico-3x3x3/ (Principais passos para montar um cubo mágico 3x3)

https://cubovelocidade.com.br/tutorial/cubo-magico-3x3x3-movimentos-basicos/ (Como ler os movimentos em uma fórmula)

https://cubovelocidade.com.br/tutorial/cubo-magico-3x3x3-pecas/ (Nomeclatura das peças em um 3x3)

https://cubovelocidade.com.br/tutorial/cubo-magico-3x3x3-casos-impossiveis/ (Casos impossíveis de serem resolvidos e o que fazer)

https://cubovelocidade.com.br/tutorial/cubo-magico-3x3x3-movimentos-avancados/ (Movimentos avançados, para quem já domina a base)

https://cubovelocidade.com.br/tutorial/cubo-magico-3x3x3-metodo-avancado-fridrich-cfop/ (Introdução aos métodos avançados)

https://cubovelocidade.com.br/tutorial/cubo-magico-3x3x3-metodo-avancado-fridrich-f2l/ (Método f2l (first two layers))

https://cubovelocidade.com.br/tutorial/cubo-magico-3x3x3-metodo-avancado-fridrich-oll/ (Método oll (orientation last layer))

https://cubovelocidade.com.br/tutorial/cubo-magico-3x3x3-metodo-avancado-fridrich-pll/ (Método pll (permutation last layer))


- Vídeos:
  
https://www.youtube.com/watch?v=o5GEeqNI9Gg (Vídeo feito pelo Renan Cerpe, ensinando como montar um cubo em apenas 10 minutos)

https://www.youtube.com/watch?v=jQc4TFkPSqU (Também feito pelo Renan Cerpe, ensinando algumas fórmulas extras para iniciantes)

https://www.youtube.com/watch?v=RG-9vJqEbsE (Método Cross ou Cruz)

https://www.youtube.com/watch?v=WcRDBlQ-UnA (Método Cross ou Cruz)

https://www.youtube.com/watch?v=wtT-3u6i_9A (Método f2l)

## Introdução a outros modelos:
- Elking.com: https://elking.com.br/blog/tipos-de-cubos-magico/?srsltid=AfmBOorkT09Q8MRxA3YLCYskip6mDnRWl5QJhoSiQhuO7JolI8vuZ8hR

## Cubo mágico 2x2 

- Cubo velocidade: (site por Renan Cerpe)
  
https://cubovelocidade.com.br/tutorial/cubo-magico-2x2x2-metodo-basico/ (tutorial básico)

https://cubovelocidade.com.br/tutorial/cubo-magico-2x2x2-metodo-avancado-ortega/ (Método avançado Ortega)

https://cubovelocidade.com.br/tutorial/cubo-magico-2x2x2-metodo-avancado-guimond/ (Método avançado Guimond)

- Vídeos:
  
https://www.youtube.com/watch?v=u7G7dNX0Bj0 (Método básico 1)

https://www.youtube.com/watch?v=IHkJL3EmJdk (Método básico 2)

https://www.youtube.com/watch?v=Prd2gk_IrRo (Método básico 3)


## Cubo mágico 4x4

- Speedcube.com: https://www-speedcube-com-au.translate.goog/blogs/speedcubing-solutions/how-to-solve-a-4x4-rubiks-cube-complete-beginners-guide?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc (Como resolver um cubo 4x4)

- Vídeos: https://www.youtube.com/watch?v=ItEg5mozMzU (Por 
O Cubo - Adel Fonseca, guia de como resolver um 4x4)

## Pyraminx

- Speedcube.com: https://www-speedcube-com-au.translate.goog/blogs/speedcubing-solutions/how-to-solve-a-pyraminx-easy-to-follow-beginners-steps?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc (Como resolver um pyraminx)

- Vídeos: 
https://www.youtube.com/watch?v=okSXGUno6XM (Como resolver um pyraminx)

## Megaminx

- Speedcube.com: https://www-speedcube-com-au.translate.goog/blogs/speedcubing-solutions/how-to-solve-a-megaminx-layer-by-layer-easy-to-follow-beginners-steps?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc (Como montar um megaminx)

- Vídeos: 
https://www.youtube.com/watch?v=wjkj2uc-Rzw (Como montar um megaminx)

# Prompts

## Primeiro prompt
- No primeiro prompt, o foco será aprender o cubo 3x3 do zero, focando nas fórmulas básicas e movimentos necessários para completar um cubo mágico pela primeira vez:

`Chat, imagine que você está ensinando um iniciante a montar um cubo mágico pela primeria vez. Explique os movimentos e fórmulas básicas para que esse iniciante consiga montar um cubo mágico 3x3 pela primeira vez.`

`Não utilize fórmulas avançadas ou complexas, foque no simples. Coloque o resultado organizado em tópicos para facilitar a compreensão.`

Foram utilizadas as seguintes técnicas de engenharia de prompt:

- Instruções claras: Foram usadas orientações claras e objetivas, logo no início do prompt.
- Contexto ou configuração: Foi explicado ao chatbot que tipo de situação ele se encontra (explicando algo para um iniciante), ajudando a definir um papel para a IA.
- Guardrails: Utilizado para definir um limite claro (sem fórmulas complexas ou avançadas), fazendo com que o chatbot se mantenha apenas com as informações básicas.
- Preparando a saída: Foi especificado o uso de tópicos para a saída, facilitando o aprendizado e a organização.

### Saída: 

`Bem-vindo à sua primeira jornada com o cubo mágico! Para começar, vamos focar no Método Básico, que resolve o cubo camada por camada`

`Aqui está um guia simplificado para você dar os primeiros passos:`
`1. Conheça as peças`
`- Centros: São fixos e definem a cor de cada face`
`- Meios: Têm duas cores e ficam entre as quinas`
`- Quinas: Têm três cores e ficam nas pontas`

`2. A linguagem do cubo (Notação)`
`Cada letra representa um lado do cubo. Se houver um apóstrofo ('), o movimento é anti-horário`
`- R (Right): Lado direito`
`- L (Left): Lado esquerdo`
`- U (Up): Camada de cima`
`- F (Front): Face da frente`

`3. Passos e Fórmulas Básicas`
`- A Margarida: Coloque quatro meios brancos ao redor do centro amarelo (intuitivo)`
`- Cruz Branca: Alinhe a cor lateral do meio com o centro correspondente e gire a face duas vezes para levar o branco para baixo`
`- Primeira Camada (Quinas): Alinhe a quina e use R U R' (ou o inverso L' U' L) para encaixá-la na base`
`-Segunda Camada (Meios): Para colocar um meio na direita, use: U R U' R' U' F' U F`
`- Cruz Amarela: Para transformar o "L" ou a "Linha" em cruz, use: F R U R' U' F'`
`- Face Amarela (Sune): Para deixar o topo todo amarelo, use: R U R' U R U2 R'`
`- Finalizar Quinas: Use R B' R F2 R' B R F2 R2 para alinhar as pontas`
`- Finalizar Meios: Use F2 U L R' F2 L' R U F2 para terminar o cubo`

`Você está com o seu cubo em mãos para tentarmos o primeiro passo? Se preferir, podemos começar detalhando como fazer a "Margarida" inicial!`

# Prompts II

## Segundo prompt
- No segundo prompt, o foco muda para as técnicas avançadas. Iremos perguntar sobre movimentos e fórmulas mais avançados e como eles podem ser aplicados.

`Chat, imagine que você vai ajudar uma pessoa que já aprendeu todos os movimentos básicos e está passando para os movimentos mais avançados. Explique os movimentos e fórmulas avançados de um cubo 3x3 na ordem em que eles devem ser aprendidos.`

`Explique com detalhes e utilizando a estrutura de tópicos para facilitar o aprendizado.`

- Foram utilizadas as mesmas técnicas do prompt anterior, com exceção dos Guardrails, já que agora não é preciso ter cuidado com quais técnicas o chatbot irá ensinar.

### Saída:

`Para elevar o seu nível, o caminho padrão é a transição para o método Fridrich (CFOP). Este método utiliza até 119 fórmulas para otimizar cada etapa da resolução`

`Aqui está a ordem lógica de aprendizado para dominar os movimentos avançados:`

`1. Notação Avançada`
`Antes de novas fórmulas, você deve dominar a leitura de movimentos complexos:`
`- Letra "w" (ex: Rw, Uw): Indica o giro de duas camadas simultaneamente`
`-M (Middle): Movimento da camada central do cubo`
`- X, Y, Z: Rotações do cubo inteiro nos eixos das faces R, U e F, respectivamente`

`2. Cross (Cruz Avançada)`
`- O objetivo é resolver a cruz inicial diretamente na base (geralmente a face branca) e de uma só vez`
`- Eficiência: Uma cruz bem feita deve ser resolvida em no máximo 8 movimentos`
`- Dica: Aprenda a ignorar as cores dos centros durante a execução, focando na ordem relativa das cores laterais, alinhando tudo apenas no final`

`3. F2L (First Two Layers)`
`- Nesta etapa, você resolve as duas primeiras camadas ao mesmo tempo, encaixando pares compostos por uma quina e um meio`
`- Existem 41 casos fundamentais`
`- O segredo é o Look Ahead: identificar o próximo par enquanto ainda executa o atual para evitar pausas`

`4. OLL (Orientation of the Last Layer)`
`- Esta fase serve para orientar todas as peças da última camada (deixando o topo todo amarelo) com apenas uma fórmula`
`- São 57 fórmulas no total`
`- Sugestão: Comece aprendendo os 7 casos onde a cruz amarela já está pronta (como o Sune) antes de partir para os casos mais complexos`

`5. PLL (Permutation of the Last Layer)`
`O passo final que permuta as peças do topo para resolver o cubo completamente`
`- Possui 21 fórmulas`
`- Para facilitar, divida as fórmulas em "blocos" de movimentos em vez de tentar decorar letras individuais`

`Faz sentido começar pela Notação Avançada para você conseguir ler as novas fórmulas, ou prefere focar em melhorar sua Cruz primeiro?`

# Prompt III

## Terceiro prompt
- O chat já ensinou as técnicas básicas e avançadas do cubo "base" (3x3), então agora é o momento de trocar de modelo. O terceiro prompt tem como objetivo escolher o próximo modelo para alguém que acabou de aprender o 3x3.

`Chat, imagine que alguém acabou de aprender a montar 3x3 de forma avançada, dominando todos os movimentos e fórmulas disponíveis. Qual o próximo modelo recomendado para essa pessoa?`

`Recomende um modelo que seja fácil de aprender e dominar, tal qual o 3x3. Se precisar, faça um rank com as principais escolhas, seguindo o mesmo formato em tópicos.`

### Saída

`Para quem já domina o 3x3 avançado, o próximo passo ideal é explorar modelos que utilizam a mesma lógica de base, mas com novos desafios de percepção.`

`Aqui está o ranking dos modelos recomendados:`

`1. Cubo 2x2x2: É a progressão mais natural, pois é essencialmente um 3x3 sem os meios.`
`- Você utiliza as mesmas fórmulas de quinas que já conhece;`
`- É muito fácil de aprender, exigindo pouquíssimas fórmulas novas para ser dominado.`

`2. Pyraminx: Um quebra-cabeça em forma de pirâmide (tetraedro) considerado muito simples para quem já tem experiência.`
`- Possui poucos passos e movimentos intuitivos para alinhar pontas e centros.`

`3. Cubo 4x4x4: Conhecido como "A Vingança de Rubik", ele utiliza o Método da Redução, que consiste em transformar o 4x4 em um 3x3 através do pareamento de centros e meios. O desafio extra são as "paridades", situações impossíveis no 3x3 tradicional.`

`4. Megaminx: Embora tenha 12 faces e 50 peças móveis, a lógica de resolução é praticamente idêntica à do 3x3. Se você sabe resolver o 3x3, já sabe a base para o Megaminx; ele apenas leva mais tempo por ter mais peças.`

`Qual desses modelos mais desperta sua curiosidade agora: o desafio de agilidade do 2x2 ou a complexidade visual do Megaminx?`

# Mini guia de Estudo

Como resultado, temos todas as fórmulas e movimentos para dominar o cubo mágico comum (3x3) e a introdução de outros modelos. Abaixo estão os temas e tópicos que podem ser aprendidos com esse chatbot.

## 1. Cubo Mágico 3x3x3
- 1.1 Anatomia e Notação: Conhecer os três tipos de peças (centros, meios e quinas) e as letras que representam os movimentos (R, L, U, D, F, B);
- 1.2 Método Básico: Resolução em 8 passos, focando na construção de camadas (Margarida, Cruz, Quinas, Segunda Camada e o topo amarelo);
- 1.2.1 Dicas de Performance: Como otimizar o método básico para resolver o cubo em menos de 30 segundos;
- 1.3 Método Avançado (CFOP/Fridrich): Introdução à resolução veloz através de Cross (Cruz na base), F2L (Duas primeiras camadas juntas), OLL (Orientação do topo) e PLL (Permutação final).

## 2. Cubo 2x2x2 
2.1 Semelhança com o 3x3: Aprendendo as familiaridades com fórmulas do 3x3x3;
2.2 Método Básico: Dividido em apenas 3 passos simples (primeira camada, orientação e permutação das quinas amarelas);
2.3 Métodos para Velocidade: Introdução aos métodos Ortega e Guimond para baixar os tempos.

## 3. Pyraminx 
- 3.1 Estrutura: Aprendendo sobre a estrutura única em forma de tetraedro com pontas (tips), centros e meios;
- 3.2 Método de Resolução: Resolução intuitiva das pontas e centros, seguida pelo encaixe dos meios da base e da última camada.

## 4. Cubo 4x4x4
4.1 Método da Redução: Consiste em agrupar as peças internas para formar centros e parear os meios, transformando o 4x4 em um "3x3 gigante";
4.2 Casos de Paridade: Fórmulas específicas para resolver situações impossíveis no 3x3, como meios invertidos ou quinas trocadas na última camada.

## 5. Megaminx
5.1 Lógica Básica de Montagem: Utiliza a mesma lógica do 3x3 (Camada por Camada), começando com uma estrela em vez de uma cruz;
5.2 Sequência de Montagem: Progressão por camadas até chegar à face cinza (oposta à branca), exigindo algoritmos de orientação e permutação de cantos e meios

## 6. História e Contexto
- 6.1 A Origem do Cubo Mágico: A origem do cubo em 1974 na Hungria como ferramenta didática para explicar relações espaciais.

# Prompts reutilizáveis

1. `Chat, imagine que você está ensinando um iniciante a montar um [modelo de cubo] pela primeria vez. Explique os movimentos e fórmulas básicas para que esse iniciante consiga montar um [modelo de cubo] pela primeira vez.`

`Não utilize fórmulas avançadas ou complexas, foque no simples. Coloque o resultado organizado em tópicos para facilitar a compreensão.`

2. `Chat, imagine que você vai ajudar uma pessoa que já aprendeu todos os movimentos básicos e está passando para os movimentos mais avançados. Explique os movimentos e fórmulas avançados de um [modelo de cubo] na ordem em que eles devem ser aprendidos.`

`Explique com detalhes e utilizando a estrutura de tópicos para facilitar o aprendizado.`

3. `Chat, gere uma fórmula de embaralhamento para treinamento do [modelo do cubo].`
