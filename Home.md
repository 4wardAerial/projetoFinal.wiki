# O jogo

A ideia é comer todas as pastilhas (pontos brancos) no mapa sem colidir com algum dos fantasmas, que perseguem o Pac-Man no mapa. O usuário pode controlar o Pac-Man com as teclas AWSD enquanto os fantasmas são movidos automaticamente por algoritmos próprios.<br>

As pastilhas podem ser comidas simplesmente se movendo em sua direção, rendendo 10 pontos cada. Já as pastilhas maiores, as frutas, dão ao Pac-Man, por alguns segundos, o poder de comer os fantasmas, que vão fugir apavorados!

## Pac-Man&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/pacmanComeGrande.gif|alt:Gif Pac-Man]]
É o personagem que o usuário controla, movido usando as teclas A (oeste), W (norte), S (sul) e D (leste). Começa o jogo com 3 vidas, que pode perder caso colida com um fantasma. Caso chegue a 0 vidas, o jogo acaba!<br>

Colide também com paredes e pode atravessar túneis, marcados no mapa com setas, para atravessar o labirinto mais facilmente.

## Fantasmas&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/fantasmaVermelhoGrande.png|alt:Fantasma Vermelho]]&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/fantasmaRosaGrande.png|alt:Fantasma Rosa]]&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/fantasmaVerdeGrande.png|alt:Fantasma Verde]]&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/fantasmaFogeGrande.png|alt:Fantasma Vulnerável]]
São os personagens que tentam atacar o Pac-Man, dificultando a coleta das pastilhas. Há 3 tipos para se atentar:<br>
- **Vermelho:** o mais feroz segue o Pac-Man sem parar
- **Rosa:** um pouco tímido, segue o Pac-Man mas tenta manter uma distância
- **Verde:** o mais perdido, dá voltas no mapa indo de canto à canto

Fantasmas não podem atravessar túneis, então use-os para despistá-los. Eles também se tornam vulneráveis ao comer uma fruta, e, ao serem comidos, voltam para sua posição inicial, dando mais tempo para você comer suas pastilhas.<br>

# O código

## Pac-Man
É a classe que o usuário controla. O input é lido por um listener a todo momento, para que a movimentação seja responsiva. Durante a movimentação uma animação de abre-fecha boca é feita alternando sprites, que também mudam no variar das direções. O Pac-Man permanece sempre na "grid" do labirinto por uma conversão que usa o tamanho do tile pré-definido (16 pixels) e a escala a ser usada, que varia dependendo do monitor.<br>

## Fantasmas
É uma classe abstrata que herda de `Entidade`, usada para instanciar tipos específicos de fantasmas no jogo ao variar a maneira em que se movem. Contém um algoritmo de busca para formar caminhos, métodos abstratos que são usados enquanto os fantasmas se movem e a implementação de um mecanismo de fuga.<br>
- **Vermelho:** Seu algoritmo pega a posição do Pac-Man e define o menor trajeto até o mesmo, atualizando-o, no máximo, a cada 5 avanços de posições. A frequência dessas atualizações aumentam quando mais próximo do Pac-Man 
- **Rosa:** Responsável por “cercar” o Pac-Man durante a perseguição. Seu mecanismo de movimento seleciona uma posicao aleatória nas proximidades do alvo, mas a uma distancia pré-definida que varia com o mapa. Caso não seja possível encontrar esta posição, ele busca pelo próprio Pac-Man.    
- **Verde:** Sua perseguição consiste em se mover entre os 4 cantos do mapa. Começa calculando a posição desses e seleciona aleatóriamente um deles, executando por fim uma busca na direção do selecionado.<br>

Após selecionar um destino, todos os fantasmas executam o mesmo algoritmo de encontrar um caminho até esta posição, que se assemelha ao A*: é dada uma estimativa minima de distância (neste caso, caso não houvesse obstáculos) que prioriza as posicoes em que mais se aproximam a um destino pré-determinado.<br>

Esse mesmo algoritmo A* foi reutilizado para "fugir" do Pac-Man, simplesmente negativando o retorno da função de Heuristica (neste caso, a estimativa de distância). Essa passa a definir o maior caminho possível, simulando uma fuga.<br>

## PainelJogo
