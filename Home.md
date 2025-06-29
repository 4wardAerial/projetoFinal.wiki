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
[...]