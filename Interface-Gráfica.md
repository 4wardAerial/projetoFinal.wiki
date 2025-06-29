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
Informações úteis como pontuação, vidas, mapa atual e um "Ouch!" quando se leva dano podem ser vistas 