# Diagramas de Game Design
Os seguintes diagramas servirão para exemplificar e facilitar a visualização dos principais elementos do jogo com os quais o jogador irá interagir.

## Game Design 01 - Tela de Jogo
![GD1 - Tela de Jogo](https://image.ibb.co/ezAm6J/Capturar1.png)

* Barra de Status: a barra de status do personagem, demonstrando seus recursos atuais e totais.

* Personagem: o personagem principal do jogo, controlado pelo jogador;

* Inimigo: um exemplo de inimigo encontrado no cenário do jogo, servindo de obstáculo ao jogador;

* Item: um exemplo de item no cenário do jogo, coletado pelo jogador e servindo para recuperar seus recursos;

## Game Design 02 - Barra de Status
![GD2 - Barra de Status](https://image.ibb.co/cRov0d/Capturar2.png)

* Valor atual e total de vida: exibe os valores atuais e totais de vida do personagem. O valor total de vida pode ser aumentado durante o jogo, e o atual pode ser recuperado ao personagem utilizar uma poção de vida. O valor atual de vida é diminuído ao personagem receber dano, e, se chegar a zero, o personagem morre e retorna ao início ou ao último local onde salvou o jogo;

* Valor atual e total de mana: exibe os valores atuais e totais de mana do personagem. O valor total de mana pode ser aumentado durante o jogo, e o atual pode ser recuperado ao personagem utilizar uma poção de mana. O valor atual de mana é diminuído ao personagem utilizar uma magia, e, se for menor que o custo de mana da magia selecionada, a mesma não poderá ser utilizada;

* Quantidade de Ouro: exibe o valor total de ouro acumulado pelo personagem durante o jogo. Ouro é recebido ao matar inimigos e pode ser utilizado durante o jogo para aumentar os recursos máximos do personagem e adquirir melhorias às suas habilidades e magias;

* Item Selecionado: exibe o item atualmente selecionado pelo jogador. O jogador pode visualizar seus itens coletados na Tela de Menu de Itens, e subsequentemente selecionar um para uso rápido. O item selecionado é exibido na barra de status e pode ser utilizado pelo jogador quando ele desejar através de um comando específico.

## Game Design 03 - Personagem
![GD3 - Personagem](https://image.ibb.co/fH6hfd/Capturar3.png)

* Mover-se: o personagem move-se no plano horizontal, em uma velocidade específica, ao ser controlado pelo jogador;

* Pular: o personagem pode realizar um pulo ao comando do jogador, movendo-se no plano vertical;

* Atacar: o personagem pode realizar um ataque ao comando do jogador. Este ataque varia conforme o jogador progride no jogo, porém ele segue o padrão de ser um breve ataque horizontal de curta distância. Inimigos recebem dano ao entrar em contato com o ataque do jogador;

* Causar e receber dano: o personagem causa dano aos inimigos, diminuindo suas vidas, utilizando seu ataque e algumas magias. Da mesma forma, o personagem recebe dano dos ataques de inimigos e alguns obstáculos do cenário, tendo sua vida diminuída. Se sua vida chegar a zero, o personagem morre;

* Morrer: ao morrer, o jogador perde o controle do personagem por alguns instantes e após isso retorna ao início do jogo, ou ao ponto do jogo em que estava quando salvou o jogo pela última vez;

* Aprender e usar habilidades: o personagem é capaz de aprender e guardar habilidades em certos pontos do jogo. Estas habilidades estão listadas em uma tela de Menu de Habilidades, e estão sempre ativas e disponíveis ao jogador. O personagem recebe habilidades ao entrar em contato com conceitos relacionados a elas: por exemplo, ele recebe a habilidade de Pulo ao cair de uma plataforma, e a habilidade de Ataque ao sofrer dano de um inimigo;

* Aprender e usar magias: o personagem é capaz de aprender e guardar magias ao ser atingindo por elas durante o jogo: por exemplo, ele aprenderá a magia Bola de Fogo ao ser atingido, pela primeira vez, por uma bola de fogo lançada por um inimigo. Estas magias estão listadas em uma tela de Menu de Magias, e devem ser selecionadas para serem utilizadas pelo jogador. Apenas uma magia pode ser selecionada e, consequentemente, utilizada por vez. Além disso, cada magia tem seu custo de mana específico.

## Game Design 04 - Inimigo
![GD4 - Inimigo](https://image.ibb.co/eXLVYy/Capturar4.png)

* Mover-se: certos tipos de inimigos movem-se em direções, velocidades e intervalos fixos;

* Detectar o personagem: certos tipos de inimigos possuem um campo de detecção. Ao personagem entrar dentro deste campo, o inimigo perseguirá o personagem até que ele saia de seu campo de detecção;

* Atacar: certos tipos de inimigos possuem a capacidade de realizar ataques para causar dano ao jogador. Os tipos de ataque variam entre os tipos inimigos;

* Causar e receber dano: a maioria dos inimigos, até mesmo aqueles incapazes de atacar, causarão dano ao personagem se entrarem em contato com o mesmo, diminuindo sua vida. Da mesma forma, recebem dano dos ataques e algumas magias do personagem, tendo suas vidas diminuídas. Ao sua vida chegar a zero, um inimigo morrerá;

* Morrer: quando um inimigo morre, ele simplesmente desaparece do cenário;

* Deixar itens para trás: há uma chance dos inimigos, ao morrerem, deixarem para trás itens para o jogador coletar.

## Game Design 05 - Item
![GD5 - Item](https://image.ibb.co/jKOjty/Capturar5.png)

* Poção de vida: aumenta o valor atual de vida do personagem se o mesmo for inferior ao seu valor total de vida;

* Poção de mana: aumenta o valor atual de mana do personagem se o mesmo for inferior ao seu valor total de mana.