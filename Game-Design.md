A seguir serão mostrados e explicados os diagramas de Game Design elaborados para o jogo _Hollow_. Estes diagramas servem para facilitar a visualização dos principais elementos do jogo com os quais o jogador irá interagir.

## Game Design 01 - Tela de Jogo

Personagem: o personagem principal do jogo, controlado pelo jogador;

Inimigo: um exemplo de inimigo encontrado no cenário do jogo, servindo de obstáculo ao jogador;

Item: um exemplo de item no cenário do jogo, coletado pelo jogador e servindo para aumentar ou recuperar seus recursos;

Barra de Status: a barra de status do personagem, demonstrando seus recursos atuais e totais.

## Game Design 02 - Barra de Status

Vida Atual e Total: exibe os valores atuais e totais de vida do personagem. O valor total de vida pode ser aumentado durante o jogo, e o atual pode ser recuperado ao coletar um item de Recuperação de Vida. O valor atual de vida é diminuído ao personagem receber dano, e, se chegar a zero, o personagem morre e retorna ao último local onde salvou o jogo;

Mana Atual e Total: exibe os valores atuais e totais de mana do personagem. O valor total de mana pode ser aumentado durante o jogo, e o atual pode ser recuperado ao coletar um item de Recuperação de Mana. O valor atual de mana é diminuído ao personagem utilizar uma magia, e, se for menor que o custo de mana da magia selecionada, a mesma não poderá ser utilizada;

Ouro Total: exibe o valor total de ouro acumulado pelo personagem durante o jogo. Ouro é recebido ao matar inimigos e pode ser utilizado durante o jogo para aumentar os recursos máximos do personagem e adquirir melhorias às suas habilidades e magias.

## Game Design 03 - Personagem

Movimento: o personagem move-se no plano horizontal, em uma velocidade específica, ao ser controlado pelo jogador;

Habilidade: o personagem é capaz de aprender e guardar habilidades em certos pontos do jogo. Estas habilidades estão listadas em uma tela de Menu de Habilidades, e estão sempre ativas e disponíveis ao jogador. O personagem recebe habilidades ao entrar em contato com conceitos relacionados a elas: por exemplo, ele recebe a habilidade de Pulo ao cair de uma plataforma, e a habilidade de Ataque ao sofrer dano de um inimigo;

Pulo: o personagem pode realizar um pulo ao comando do jogador, movendo-se no plano vertical;

Ataque: o personagem pode realizar um ataque ao comando do jogador. Este ataque varia conforme o jogador progride no jogo, porém ele segue o padrão de ser um breve ataque horizontal de curta distância. Inimigos recebem dano ao entrar em contato com o ataque do jogador;

Magia: o personagem é capaz de aprender e guardar magias ao ser atingindo por elas durante o jogo: por exemplo, ele aprenderá a magia Bola de Fogo ao ser atingido, pela primeira vez, por uma bola de fogo lançada por um inimigo. Estas magias estão listadas em uma tela de Menu de Magias, e devem ser selecionadas para serem utilizadas pelo jogador. Apenas uma magia pode ser selecionada e, consequentemente, utilizada por vez. Além disso, cada magia tem seu custo de Mana específico.

## Game Design 04 - Inimigo

Movimento: os inimigos do jogo movem-se de forma padrão definida por sua inteligência artificial: ou seja, eles irão se mover sempre nas mesmas direções e velocidades até o personagem entrar em seu campo de detecção;

Detecção: cada tipo de inimigo possui seu próprio campo de detecção de variadas formas e tamanhos. Ao personagem entrar dentro deste campo, o inimigo abandonará seu movimento padrão e perseguirá o personagem;

Dano (Contato): os inimigos do jogo causaram dano ao personagem ao colidirem com o mesmo;

Ataque: alguns inimigos do jogo possuem a capacidade de realizar um ataque para causar dano ao jogador sem entrar em contato com o mesmo. Os tipos de ataque variam entre os inimigos;

Drop de Item: há uma chance dos inimigos do jogo, ao morrerem, deixarem para trás itens para o jogador coletar.

## Game Design 05 - Item

Recuperação de Vida: um item com chance de ser deixado para trás na morte de um inimigo. Aumenta o valor atual de vida do personagem se o mesmo for inferior ao seu valor total de vida;

Recuperação de Mana: um item com chance de ser deixado para trás na morte de um inimigo. Aumenta o valor atual de mana do personagem se o mesmo for inferior ao seu valor total de mana;

Coleta: os itens do jogo são coletados ao personagem entrar em contato com eles. Ao serem coletados, desaparecem do cenário.