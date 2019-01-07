# Diário (Semanal [Ou quase]) de Trabalho
### 07/01/2018
Com o final do período e o recesso de final de ano o projeto ficou um pouco parado, mas mesmo assim avanços significativos foram feitos.
* Agora o jogo já mostra ao jogador o personagem andando, empurrando e olhando sem a ajuda do console criado.
* O tiro e o cavar já foram implementados, só faltam as animações. Por enquanto é mostrado usando Console.

Vou atualizar o planejamento e focar em terminar o jogo em janeiro, para não atrasar mais ainda o resto do projeto.

### 24/10/2018
**Game Design**

Não teve mudanças significativas no GD do jogo.

**Programação**

Esta semana tive problemas com tempo, mas consegui programar um sistema de seleção de comandos. O usuário pode selecionar um ou vários comandos. O sistema de mover as instruções já funciona, mas não pelo input do usuário. Futuramente o usuário poderá arrastar os comandos selecionados para alguma posição da lista de instruções.

**Arte**

Os sprites tiveram significativos avanços graças a Vinicius Garcia, meu amigo que está me ajudando na arte do jogo. Os sprites que ele fez estão [aqui](https://drive.google.com/folderview?id=1HEFpEFO49rkXn-RfSYTt_gti6MG6I2Sw), junto com alguns mockups do mapa.

### 18/10/2018
Reformulação dos sprites:

![](https://i.imgur.com/lJKQLoz.png)

Nesta semana foi feito planejamento dos algoritmos e arquitetura do sistema.

![](https://i.imgur.com/Iz8vDtY.jpg)
![](https://i.imgur.com/3OZ0Gtb.jpg)
![](https://i.imgur.com/5iW2Arz.jpg)

Sobre a estrutura da UI do jogo:

![](https://i.imgur.com/PPRx94K.png)

### 10/10/2018
Hoje foi dia de trabalhar no GDD e fazer tanto protótipo de tela quanto design de fases para testes. O foco é planejar bem o jogo antes de botar a mão na massa. Coloco aqui o planejamento:

|Data|Entrega|
|--------|---------|
|11/10|GDD Finalizado e planejamento|
|18/10|Primeiro protótipo do jogo com mecânicas básicas|
|25/10|Segundo protótipo do jogo com ajustes da versão anterior e mais mecânicas|
|02/11|Terceiro protótipo do jogo com menus e ajustes da versão anterior|
|09/11|Primeira versão pronta para testes com o público-alvo|

Também foi criado um [quadro no Trello](https://trello.com/invite/b/cLCgU5pX/83c7f4d8ed62db52ea29f5d264aca330/mapa-do-tesouro) para organização e acompanhamento de progresso.

O plano é que todo dia eu tire no mínimo 30 minutos para produzir algo do projeto.

## Anteriores
### 10/08 - Sexta-feira
Depois de uma reunião no Google Hangouts eu me senti motivado a começar logo a produzir o jogo usando o conceito discutido com a equipe do projeto. Um dos meus deveres era construir um GDD e depois disso discutir na reunião do grupo sobre possíveis novas ideias. Escrevi o início do GDD listando a mecânica, mas percebi que o jogo era muito simples e construir um documento muito grande poderia ser inútil. Resolvi então começar logo o projeto fazendo os sistemas básicos. Trabalhei por 2 horas seguidas e fui dormir.

### 11/08 - Sabado
Acordei e voltei a mexer no jogo por mais umas 4 horas e terminei o que seria a primeira versão. Coloquei no grupo do WhatsApp esperando por feedback, que foi bem positivo. Nesta versão não tinha modo tutorial, apenas o jogo em si. Isso torna difícil simplesmente compartilhar com muitas outras pessoas, pois elas não sabem como jogar.

### 16/08 - Quinta-feira - Reunião LUDES
Reunião foi cancelada.

### 17/08 - Sexta-feira
Após reunião com o professor Xexeo, decidi que o melhor seria criar um tutorial para o jogo e depois compartilhar com todo o grupo. Semanalmente vamos começar a fazer ciclos de feedback e ação em que:

* (i) Feedback: O pessoal do grupo joga o jogo e dá opiniões.
* (ii) Ação: Eu escolho alguns pontos e modifico o jogo para torná-lo mais divertido e eficaz.

Acho importante que o produto esteja em uma versão satisfatória para ai sim ser testado por crianças, o verdadeiro público-alvo, creio.

### Recapitulação
Se passou muito tempo desde que eu escrevi o diário pela última vez. Bom, recapitulando tudo:
* Mudamos a ideia e agora estamos focando em um jogo que visa em primeiro lugar ensinar como funcionam algoritmos - considerando um algoritmo como uma sequência de instruções.
* O jogo vai ter algumas mecânicas que ensinem também paralelismo (comp. conc.).

### 20/09 - Quinta-feira - Reunião LUDES
Durante a parte da manhã trabalhei no que restava do GDD fazendo alguns sprites para ilustrar e também desenvolvi algumas mecânicas que estavam soltas. 

Por enquanto o maior desafio tem sido não tornar maçante ao público um jogo que quer ensinar algo tão formal. Sinto que algumas coisas tem que ser muito simplificadas para ser bem fácil de crianças entenderem e acharem divertido, mas isso é delicado, pois algumas simplificações fazem a essência ser perdida.

Algumas questões que foram levantadas na reunião:
* O quanto a sorte influencia no jogo: um jogador pode montar um algoritmo pensando em uma solução e algo imprevisível acontecer e interromper sua execução? Na minha opinião isso vai contra a parte exata da programação. É como se o computador te obrigasse a tomar uma decisão e construir uma sequencia de instruções sem te dar todo o problema. Seria induzir ao erro quase.
* Futuros passos para ensinar outras coisas além de algoritmos. Variáveis, Funções, etc.

Foi decidido que eu ia fazer um protótipo para semana que vem.
