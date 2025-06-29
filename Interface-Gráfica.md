# Menus
Os menus são um meio do usuário interagir com o sistema, podendo selecionar opções com o mouse ao clicar nos botões. Foram feitos usando a biblioteca `Swing` e seus componentes.<br>

## O menu inicial
Antes de se aventurar no jogo do Pac-Man, o usuário tem acesso a um menu com 4 opções:<br>

- Novo Jogo: começa o jogo do zero, a partir do mapa inicial 
- Continuar: retorna ao jogo que foi salvo anteriormente, restaurando o progresso
- Opções: submenu para controlar o volume da música
- Sair: opção que não deve ser clicada porque faz o programa se encerrar (blasfêmia)

## O menu de pausa
Dentro do jogo é possível pausar com a tecla `ESC`, o que interrompe o jogo e dá ao usuário 3 opções:<br>

- Continuar: retorna ao jogo que estava sendo jogado
- Salvar: salva o jogo atual naquele instante para poder ser jogado depois
- Voltar para o Menu: sai do jogo e retorna ao menu inicial

# No jogo
A interface gŕafica exibida para o usuário do jogo também foi construída usando o `Swing`, e o usuário pode interagir com ela por meio da movimentação do Pac-Man.<br>

## UI
Informações úteis como pontuação, vidas, mapa atual e um "Ouch!" quando se leva dano podem ser vistas nas bordas do jogo. O canto superior esquerdo mostra a pontuação, e inclusive acusa quando se fez o suficiente pra uma vida extra! O canto superior direito mostra o mapa atual em que se está jogando, mas também pode mudar para acusar quando o usuário colide com um Fantasma ou quando comeu uma Super Fruta.<br>

No canto inferior direito o usuário pode checar bolinhas amarelas, que representam as vidas do Pac-Man. Caso ganhe mais vidas durante o jogo, mais mini Pac-Mans vão aparecer. Que fofo!<br>

## Sprites
Os sprites renderizados para visualização (e outros também usados no projeto) foram todos feitos a mão no software *Aseprite*. Eles são inicialmente postos na posição dada pelo arquivo de mapa carregado

