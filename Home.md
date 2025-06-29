# O jogo

A ideia é comer todas as pastilhas (pontos brancos) no mapa sem colidir com algum dos fantasmas, que perseguem o Pac-Man no mapa. O usuário pode controlar o Pac-Man com as teclas AWSD enquanto os fantasmas são movidos automaticamente por algoritmos próprios.<br>

As pastilhas podem ser comidas simplesmente se movendo em sua direção, rendendo 10 pontos cada. Já as pastilhas maiores, as frutas, dão ao Pac-Man, por alguns segundos, o poder de comer os fantasmas, que vão fugir apavorados!

## Pac-Man&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/pacmanComeGrande.gif|alt:Gif Pac-Man]]
É o personagem que o usuário controla, movido usando as teclas A (oeste), W (norte), S (sul) e D (leste). Começa o jogo com 3 vidas, que pode perder caso colida com um fantasma. Caso chegue a 0 vidas, o jogo acaba!<br>

Colide também com paredes e pode atravessar túneis, marcados no mapa com setas, para atravessar o labirinto mais facilmente.

## Fantasmas&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/fantasmaVermelhoGrande.png|alt:Fantasma Vermelho]]&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/fantasmaRosaGrande.png|alt:Fantasma Rosa]]&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/fantasmaVerdeGrande.png|alt:Fantasma Verde]]&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/fantasmaFogeGrande.png|alt:Fantasma Vulnerável]]
São os personagens que tentam atacar o Pac-Man, dificultando a coleta das pastilhas. Há 3 tipos para se atentar:
- Vermelho: o mais feroz segue o Pac-Man sem parar
- Rosa: um pouco tímido, segue o Pac-Man mas tenta manter uma distância
- Verde: o mais perdido, dá voltas no mapa indo de canto à canto

Fantasmas não podem atravessar túneis, então use-os para despistá-los. Eles também se tornam vulneráveis ao comer uma fruta, e, ao serem comidos, voltam para sua posição inicial, dando mais tempo para você comer suas pastilhas.<br>

# O código
As duas classes principais do código são

## Fantasma
Classe abstrata que herda de Entidade, usada para instanciar tipos específicos de fantasmas no jogo, ao variar a maneira em que se movem. Contém o algoritmo de busca por um caminho, métodos abstratos que são usados enquanto os fantasmas estiverem se movendo, e implementação do mecanismo de fuga.  
- Classe FantasmaRosa: Tipo de Fantasma que busca estar próximo ao pac-man, mas mantendo uma distância. Ela é responsável por “cercar” o pac-man durante o modo de perseguição. O mecanismo de movimento funciona primeiramente selecionando uma posicao aleatória que esteja próxima ao pac-man, mas a uma distancia pré-definida de acordo com o mapa do jogo. Caso não seja possível encontrar esta posição, a posição de busca será a do pac-man.    
- Classe FantasmaVermelho: O fantasma clássico do jogo, e o mais assertivo. Assim como todos, implementa um algoritmo em que dada a posição do pac-man, define o menor trajeto a partir da atual posição do fantasma. Ele atualiza o trajeto a no máximo cada 5 avanços de posições, e aumenta a frequência de atualização deste trajeto enquanto estiver próximo ao pac-man.  
- Classe FantasmaVerde: O Fantasma menos agressivo, mas nem por isso inofensivo. Durante o modo de perseguição alterna entre os cantos do mapa. Primeiramente ele calcula os quatro cantos do mapa, seleciona aleatóriamente um deles, e por fim executa uma busca em diração à posição selecionada.<br>

A partir da seleção da posição de destino, todos os fantasmas executam o mesmo algoritmo de encontrar um caminho até esta posição. O algoritmo usado se assemelha ao A*, em que dada uma estimativa minima de distância (neste caso, caso não houvesse obstáculos), prioriza as posicoes em que mais se aproximam a um destino pré-determinado. <br>

Mesmo enquanto os fantasmas estiverem fugindo do pac-man, o algoritmo A* foi utilizado ao negativar o retorno da função de Heuristica (neste caso, a estimativa de distância), agora definindo o maior caminho possível, e atualizando este caminho frequentemente.


[...]