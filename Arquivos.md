
# Leitura de mapas
Os mapas usados no jogo são feitos em arquivos de texto (.txt). Esses são abertos por uma classe tratadora específica (`TratadorMapa`), que primeiro checa a viabilidade do mapa (não permite mapas maiores que certo tamanho, ou com símbolos não esperados ou que não seguem certas regras descritas mais a frente) e depois o transforma numa matriz de `String`, para que possa ser usada pelo resto do sistema.<br>

## Mapas prontos
O jogo conta com 5 mapas pré-prontos que são usados em sequência, feitos artesanalmente para garantir uma curva de dificuldade justa. Os mapas podem ser vistos a seguir:
- Mapa 0:<br>
<img src="https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/mapa0.png" width="640" height="362"><br>
- Mapa 1:<br>
<img src="https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/mapa1.png" width="640" height="362"><br>
- Mapa 2:<br>
<img src="https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/mapa2.png" width="640" height="362"><br>
- Mapa 3:<br>
<img src="https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/mapa3.png" width="640" height="362"><br>
- Mapa 4:<br>
<img src="https://github.com/lucasUnicamp/projetoFinal/blob/main/src/misc/mapa4.png" width="640" height="362"><br>

## Mapas customizados
Caso o usuário queira customizar sua experiência Pac-Man, é possível criar mapas personalizados ou alterar os já existentes a partir de arquivos de texto. No entanto, esses devem seguir algumas regras, pois, caso contrário, o sistema tratará o mapa como corrompido lançando uma excecção personalizada (`ArquivoCorrompidoException`) e usará o mapa genérico (Mapa 0) no lugar.<br>

### Caracteres
Abaixo há uma tabela dos caracteres permitidos no arquivo e seus significados para o jogo<br>

|  Simbolo |    Significado    |                               Requerimento                               |
|:--------:|:-----------------:|:------------------------------------------------------------------------:|
|     P    |      Pac-Man      |                            deve haver exatamente 1                       |
|     #    |       parede      |                                     -                                    |
|     .    |      pastilha     |                                     -                                    |
|     O    |       fruta       |                                     -                                    |
|nada<br>ou<br>_|       vazio       |                                     -                                    |
|     <    |       túnel       | deve ter um correspondente no lado oposto<br>deve ser posto nas laterais |
|     V    | Fantasma Vermelho |                                     -                                    |
|     R    |   Fantasma Rosa   |                                     -                                    |
|     G    |   Fantasma Verde  |                                     -                                    |

### Nomenclatura
O arquivo de texto deve ser nomeado seguindo o modelo: `mapaX.txt`, com `X` sendo um número que mantenha a ordem crescente dos outros mapas. Caso não seja, o Tratador irá ignorá-lo e usar o mapa genérico no lugar.

### Diretório
Os mapas devem ser armazenados na pasta `src/PacMan/resources/mapas`

# Arquivo de salvamento
O jogo também conta com a opção de salvar seu progresso durante a partida! Se por algum motivo o usuário queira sair do jogo (embora não haja motivo para isso), é possível pausar usando a tecla `ESC` e salvar seu progresso. Depois de um jogo salvo, é possível retornar ao mesmo pela opção `Carregar Save` no menu principal, que retorna tudo exatamente ao estado em que foi deixado.<br>

As informações consideradas importantes para o jogo (como as posições das entidades, vidas do Pac-Man, pontuação, mapa escolhido, etc) são guardadas numa classe serializável, `DadosJogo`. Ser serializável permite gravar informações em um arquivo binário (.dat), o que é feito por meio de uma classe salvadora auxiliar, o `GameLoader`, que é quem de fato coleta os dados para serem salvos. Essa mesma classe também funciona como carregadora, pegando as informações do arquivo de salvamento e alterando o estado do jogo para condizer com o progresso do usuário.<br>

### Diretório
O arquivo de salvamento é armazenado na pasta `src/PacMan/resources/saves`