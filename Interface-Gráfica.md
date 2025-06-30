# Menus
Os menus são um meio do usuário interagir com o sistema, podendo selecionar opções com o mouse ao clicar nos botões. Foram feitos usando a biblioteca `Swing` e seus componentes.<br>

## O menu inicial
Antes de se aventurar no jogo do Pac-Man, o usuário tem acesso a um menu com 4 opções:<br>

- Novo Jogo: começa o jogo do zero, a partir do mapa inicial<br>
- Continuar: retorna ao jogo que foi salvo anteriormente, restaurando o progresso<br>
- Opções: submenu para controlar o volume da música<br>
- Sair: opção que não deve ser clicada porque faz o programa se encerrar (blasfêmia)<br>

<img src="https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/menu.png" width="500" height="350"><br>
<sup>*Menu inicial do jogo*</sup>

## O menu de pausa
Dentro do jogo é possível pausar com a tecla `ESC`, o que interrompe o jogo e dá ao usuário 3 opções:<br>

- Continuar: retorna ao jogo que estava sendo jogado
- Salvar: salva o jogo atual naquele instante para poder ser jogado depois
- Voltar para o Menu: sai do jogo e retorna ao menu inicial

# No jogo
A interface gŕafica exibida para o usuário do jogo também foi construída usando o `Swing`, e o usuário pode interagir com ela por meio da movimentação do Pac-Man.<br>

## UI
Informações úteis como pontuação, vidas, mapa atual e um "Ouch!" quando se leva dano podem ser vistas nas bordas do jogo. O canto superior esquerdo mostra a pontuação, e inclusive acusa quando se fez o suficiente pra uma vida extra! O canto superior direito mostra o mapa atual em que se está jogando, mas também pode mudar para acusar quando o usuário colide com um Fantasma ou quando comeu uma Super Fruta.<br>

[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/exemploUI.png|alt:Exemplo do que pode aparecer na UI]]<br>
<sup>*Exemplos do que pode aparecer na UI do jogo*</sup>

No canto inferior direito o usuário pode checar bolinhas amarelas, que representam as vidas do Pac-Man. Caso ganhe mais vidas durante o jogo, mais mini Pac-Mans vão aparecer. Que fofo!<br>

[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/exemploVidas.png|alt:Exemplo de 3 vidas]]<br>
<sup>*Exemplos de um Pac-Man com 3 vidas*</sup>

## Sprites
Os sprites renderizados para visualização (e outros também usados no projeto) foram todos feitos a mão no software *Aseprite*. Eles são inicialmente postos na posição dada pelo arquivo de mapa carregado

[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/paredeBordaGrande.png|alt:Parede de Borda]]&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/olhoGrande.png|alt:Olhos]]&emsp;[[https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/paredeLadoGrande.png|alt:Parede de Lateral]]<br>
<sup>*Exemplos de belos sprites usados no jogo*</sup>