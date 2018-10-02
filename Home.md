# Hollow: jogo de plataforma 2D _Metroidvania_

* Curso: Análise e Desenvolvimento de Sistemas
* Discente: Felipe Schmalfuss Theil
* Orientador: Dartagnan Dias de Farias
* Co-orientador: Carlos Vinícius Rasch Alves

## Introdução
_Hollow_ é um jogo de plataforma 2D do subgênero _Metroidvania_ que pretende oferecer uma experiência inovadora ao jogar com as convenções do gênero. Ao controlar um personagem que inicialmente apenas se movimentar, em um cenário 2D de temática minimalista, o jogador irá descobrir conceitos como a "Gravidade", recebendo o poder de pular ao cair de um penhasco; ou a "Morte", recebendo o perigo de morrer ao matar um inimigo. Dessa forma, _Hollow_ irá moldar o personagem não a partir de itens coletáveis, mas a partir das ações tomadas pelo jogador.

## Motivação/Justificativa
Nos últimos anos, o subgênero _Metroidvania_ tem visto uma ressurgência no mercado de games devido a ascensão dos jogos independentes, ou _indies_. Estes jogos independentes, geralmente desenvolvidos por uma equipe pequena de desenvolvedores, ou até mesmo apenas uma pessoa, têm recebido grande aclamação crítica e sucesso financeiro mesmo sem o apoio de grandes desenvolvedoras ou publicadoras. Temos como exemplos recentes os jogos [_Ori and the Blind Forest_](https://www.orithegame.com/blind-forest/) e [_Hollow Knight_](http://hollowknight.com/).

Desta forma, o objetivo de _Hollow_ é aproveitar-se da ressurgência do subgênero, e principalmente do seu sucesso na indústria independente, para introduzir novos conceitos à fórmula dos jogos _Metroidvania_.

## Objetivo Geral
Desenvolver um jogo no subgênero _Metroidvania_ que honre as convenções estabelecidas por seus predecessores ao mesmo tempo que joga com as mesmas, criando uma experiência prazerosa através de um sistema de habilidades inovador que baseia-se nas ações do jogador.

## Objetivos Específicos
Abaixo seguem os objetivos específicos necessários para o desenvolvimento do jogo:
* Elaborar proposta do jogo;
* Definir tecnologias a serem utilizadas;
* Elaborar diagramas do jogo;
* Desenvolver as mecânicas do personagem jogável;
* Desenvolver inimigos que sirvam de obstáculo ao jogador;
* Desenvolver habilidades que alteram as mecânicas do personagem;
* Desenvolver magias para uso pelo personagem;
* Desenvolver o mapa do jogo, o qual o personagem deve explorar;
* Implementar arte para representar os elementos do jogo;
* Implementar áudio (música e efeitos sonoros);
* Escrever o documento de Game Design, detalhando todos os aspectos da criação e documentação do jogo.

## Referencial Teórico
_Metroidvania_ é um subgênero do gênero ação-aventura de games. O termo, cuja origem não é clara, é um amálgama dos títulos _Metroid_ e _Castlevania_, pois são considerados jogos deste subgênero aqueles que possuem características de jogabilidade similares àquelas compartilhadas entre os jogos _Metroid_, lançado para o _Nintendo Entertainment System_ em 1986 e _Castlevania: Symphony of the Night_, lançado para o _PlayStation_ em 1997;

### Sistemas Similares

**_Super Metroid_**: lançado para o _Super Nintendo Entertainment System_ em 1994, este jogo de plataforma ação-aventura faz o jogador viver o papel de Samus Aran, caçadora de recompensas intergalática, em sua terceira aventura. Sua jogabilidade gera em torno da exploração do planeta abandonada Zebes, desconhecido à personagem. Durante o jogo, Samus deve procurar por _upgrades_ para o seu arsenal robótico: novos tipos de disparo laser, mísseis, entre outros. Estes itens são encontrados em salas espalhadas pelo mundo, alguns secretos, outros obrigatórios para a conclusão do jogo.

Um ponto importante a ser destacado é que alguns desses itens e _upgrades_ tinham funcionalidade dupla: eram usados tanto para auxiliar na exploração do mundo como no combate contra os inimigos. Por exemplo, temos o _Ice Beam_ (raio de gelo): com ele, Samus pode congelar certos inimigos, o que a ajuda no combate, mas também permite que ela use-os como plataformas sólidas, permitindo que ela chegue em áreas antes inacessíveis.

O jogo põe grande ênfase na exploração do mundo, mas também tem grande cuidado ao construir sua atmosfera: Zebes é um planeta desolado, destituído de vida humana, e a personagem está sozinha em sua exploração.

**_Castlevania: Symphony of the Night_**: lançado para o _PlayStation_ em 1997, este jogo RPG de plataforma ação-aventura conta a história de Alucard, filho de Dracula, desde seu despertar à sua exploração do castelo de Dracula com o intuito de impedir que seu pai seja ressuscitado e retorne ao mundo. Da mesma forma que a protagonista de _Super Metroid_, Alucard encontra novas armas durante sua exploração, porém os sistemas utilizados são diferentes: em _Super Metroid_, o jogador tem um menu de interação limitada onde ele pode escolher equipar e desequipar os _upgrades_ de Samus; em _Symphony of the Night_, o sistema é típico de jogos RPG, onde o personagem possui um nível próprio, pontos de experiência adquiridos ao enfrentar inimigos que o causam a subir de nível e aumentar seus atributos, um inventário onde inúmeras armas, peças de armadura e acessórios encontrados no jogo podem ser equipados em diversas combinações, cada um com seus próprios bônus de atributos e efeitos especiais.

Da mesma forma, ainda há a aquisição de habilidades que mudem a maneira como o personagem se comporta: Alucard pode encontrar relíquias que permitem sua transformação em um morcego, um lobo e até mesmo uma nuvem de névoa. Estas transformações o auxiliam na exploração do castelo: o morcego pode voar para chegar a alturas normalmente inacessíveis, o lobo tem velocidade e distância horizontal de pulo incomparáveis, e a nuvem de névoa pode passar por paredes sólidas.

O jogo foca na exploração do castelo ao mesmo tempo que encanta o jogador com um cenário extremamente detalhado e graficamente excepcional.

**_Hollow_**: o jogo em desenvolvimento, _Hollow_, foca no sistema de aquisição de habilidades. Enquanto Samus e Alucard encontram novas armas e relíquias espalhadas por seus jogos, o protagonista de _Hollow_ é moldado somente pelas ações do jogador. Até mesmo as mecânicas mais básicas dos jogos de plataforma são habilidades a serem adquiridas: o personagem inicialmente pode apenas se movimentar, nem mesmo pular. Ao sofrer dano de um inimigo, o personagem absorve o conceito da violência, ganhando a capacidade de atacar; ao mesmo tempo, absorve o conceito da morte ao usar violência para matar um inimigo, ganhando o perigo de morrer.

Esse sistema de habilidades foi pensado e posto em prática com o intuito de desafiar as convenções do subgênero _Metroidvania_ e possibilitar diversas experiências, dependendo das ações do jogador, durante o jogo. Itens serão escondidos em lugares que o jogador só poderá acessar se não puder morrer, por exemplo: mas para isso, o jogador não poderá matar nenhum inimigo, forçando-o a encontrar outra maneira de jogar o jogo se ele deseja tais itens secretos.

_Hollow_ pretende expandir esta ideia de absorção de conceitos do personagem com sua narrativa: o personagem é um ser desconhecido até a si próprio, desprovido de conhecimento ou habilidades. Cabe a ele explorar seus arredores e descobrir os segredos do mundo e de seu nascimento.

## Requisitos Funcionais
Abaixo seguem os requisitos funcionais levantados para o jogo:
* [RF 001] O personagem deve possuir uma quantidade de pontos de vida;
* [RF 002] O personagem deve possuir uma quantidade de pontos de mana;
* [RF 003] O personagem deve possuir uma quantidade de ouro;
* [RF 004] O personagem deve causar dano aos inimigos;
* [RF 005] O personagem deve receber dano dos inimigos e obstáculos do jogo;
* [RF 006] O personagem deve adquirir habilidades, magias e itens a serem utilizados durante o jogo;
* [RF 007] O jogador deve poder acessar um menu onde irá visualizar seus recursos, habilidades, magias e itens;
* [RF 008] O jogador deve poder selecionar as magias e itens que deseja utilizar;
* [RF 009] O jogador deve poder acessar um menu onde irá visualizar e adquirir melhorias para suas habilidades;
* [RF 010] O jogador deve poder salvar seu progresso atual;
* [RF 011] O jogador deve poder continuar um jogo previamente salvo.

## Requisitos Não-Funcionais
Abaixo seguem os requisitos não-funcionais levantados para o jogo:
* [RFN 001] O jogo deve estar disponível para o modo de jogo _single-player_;
* [RFN 002] O jogo deve ser executável em sistemas operacionais _Windows_ a partir da versão Vista SP1;
* [RFN 003] O jogo requer placa de vídeo com suporte a DirectX 10 para ser executado;
* [RFN 004] O jogo requer CPU com suporte ao conjunto de instruções SSE2 para ser executado.

## Diagramas de Game Design
Abaixo segue um link para a página onde são exibidos e explicados os diagramas de Game Design elaborados para o jogo:
* [Game Design](https://github.com/gTheil/Hollow/wiki/Game-Design)

## Tecnologias
Abaixo seguem as tecnologias que serão utilizadas no desenvolvimento do jogo:
* O jogo será desenvolvido utilizando a ferramenta _Unity_, versão 2017;
* A linguagem de programação utilizada será C#.

![Unity](https://image.ibb.co/h7SD3y/unity.png)
### _Unity_
_Unity_, também conhecido como _Unity3D_ ou _UnityEngine_, é um motor de jogo proprietário, desenvolvido pela Unity Technologies. É considerada uma das grandes ferramentas de desenvolvimento de jogos da atualidade, juntamente com o _Unreal Engine_ da EpicGames.

O _Unity_ oferece aos usuários ferramentas para a criação de jogos tanto 2D como 3D, suportando as seguintes APIs: Direct3D no Windows e Xbox 360; OpenGL no MacOS e Linux; OpenGL ES no Android e iOS; WebGL na Web. Os usuários possuem duas opções de linguagem de programação para o desenvolvimento dos scripts, que contêm o código do jogo: JavaScript e C#.

Além disso, o _Unity_ é notável por sua capacidade de desenvolvimento de jogos para diversas plataformas. Os usuários têm a opção de criar jogos para desktops, consoles, dispositivos móveis e web browsers. Entre as plataformas suportadas estão: Windows, OS X, Linux, PlayStation 4, PlayStation Vita, Xbox One, Nintendo 3DS, Nintendo Switch, iOS, _Unity_ Web Player, entre outras.

![C#](https://image.ibb.co/nOKbOy/download.png)
### C#
C# é uma linguagem de programação multiparadigma de tipagem forte, em desenvolvimento pela Microsoft desde julho de 2000 como parte da plataforma .NET. Sua sintaxe orientada a objetos foi baseada no C++, porém inclui influências de outras linguagens, como Object Pascal e, principalmente, Java.

Entre os objetivos de design listados para o C#, temos: objetivo de ser uma linguagem simples, moderna, de propósito geral e orientada a objetos; fornecimento de suporte para princípios da engenharia de software, como verificação de tipo forte, de limites de array, detecção de tentativas de utilizar variáveis não inicializadas, entre outros; destino da linguagem à utilização no desenvolvimento de componentes para sistemas distribuídos, entre outros.

O C# é uma linguagem simples, totalmente orientada a objetos, fortemente tipada, flexível, possui suporte a controle de versões, entre outras características. Sua sixtaxe é semelhante a outras linguagens de estilo C, como C++ e Java, possuindo características como: pontos e vírgulas utilizados para denotar o fim de uma declaração; chaves usadas para agrupar delcarações; declarações agrupadas em métodos, métodos em classes e classes em _namespaces_, entre outras.

## Cronograma
![Cronograma](https://i.imgur.com/DmGuq3U.png)

### Legenda
Abaixo segue a legenda do cronograma:
* X - Tarefa prevista;
* O - Tarefa em andamento;
* V - Tarefa realizada.

## Referências
Abaixo seguem as referências utilizadas no desenvolvimento deste relatório:

NUTT, Christian. The undying allure of the Metroidvania. **Gamasutra**, 2015. Disponível em: <https://www.gamasutra.com/view/news/236410/The_undying_allure_of_the_Metroidvania.php>. Acesso em: 25 de jun. de 2018.

VALENS, Ana. Castlevania & Its Influence on Modern Indie Gaming. **Den of Geek**, 2016. Disponível em: <http://www.denofgeek.com/us/games/castlevania/258691/castlevania-its-influence-on-modern-indie-gaming> Acesso em: 25 de jun. de 2018.

Metroidvania. **Wikipedia**, 2018. Disponível em: <https://en.wikipedia.org/wiki/Metroidvania>. Acesso em: 25 de jun. de 2018.

Metroid (video game). **Wikipedia**, 2018. Disponível em: <https://en.wikipedia.org/wiki/Metroid_(video_game)>. Acesso em: 25 de jun. de 2018.

Castlevania: Symphony of the Night. **Wikipedia**, 2018. Disponível em: <https://en.wikipedia.org/wiki/Castlevania:_Symphony_of_the_Night>. Acesso em: 25 de jun. de 2018.

Super Metroid. **Wikipedia**, 2018. Disponível em: <https://en.wikipedia.org/wiki/Super_Metroid>. Acesso em: 27 de jun. de 2018.

Unity. **Wikipedia**, 2018. Disponível em: <https://pt.wikipedia.org/wiki/Unity>. Acesso em: 22 de set. de 2018.

C#. **Wikipedia**, 2018. Disponível em: <https://pt.wikipedia.org/wiki/C_Sharp>. Acesso em: 22 de set. de 2018.