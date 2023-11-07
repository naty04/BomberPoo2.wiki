Padrão Factory:
O padrão Factory Method define uma interface para criação de objetos, mas permite que as subclasses alterem o tipo de objetos que serão criados.

Código: `public class PlayerFactory implements Serializable {`
    `public Player createPlayer(int x, int y, int vida, int score, Bomber jogo) {`
        `Player player = new Player(x, y, vida, score, jogo);`
        `player.setPlayerState(x, y, vida, score); // Configura o estado do jogador`
        `return player;`
    `}`
`}`

Padrão Observer:
 O padrão Observer é um padrão comportamental que define uma relação de um para muitos entre objetos, de modo que quando um objeto sofre uma alteração de estado, todos os seus dependentes são notificados e atualizados automaticamente.

Código: `public class Player implements BoosterObserver, Serializable {`
 `...`

    `@Override`
    `public void update(Player player, int boosterTipo) {`
        `if (boosterTipo == Bomber.BOOSTER_PONTUACAO) {`
            `this.score += Bomber.scoreBooster;`
        `} else if (boosterTipo == Bomber.BOOSTER_VIDA) {`
            `this.vida += 10;`
        `}`
    `}`
`}`

Padrão State:
O padrão State permite que um objeto altere seu comportamento quando seu estado interno muda. O objeto parecerá ter mudado de classe.


Código: `public class Bomber extends JPanel implements ActionListener {`
    `// ...`

    `private GameMenu currentState = new GameProgress(this);`

    `public void setGameState(GameMenu newState) {`
        `currentState = newState; // Define o novo estado`
    `}`

Padrão Command:
O padrão Command encapsula uma solicitação como um objeto, permitindo parametrizar clientes com operações, enfileirar solicitações e suportar operações desfazer.

código: `BombaCommand bombacommand = new BombaCommand(jogador, dano);`
`bombas.add(bomba);`
`// ...`
`bombacommand.colocarBomba(tabuleiro, jogador1, jogador2, 3000); // 3 segundos até a explosão.`

Padrão Singleton:
O padrão Singleton é um padrão de projeto de criação que garante a existência de apenas uma instância de uma classe em um programa, fornecendo um ponto de acesso global para essa instância. 

Código: `public class Bomber extends JPanel implements ActionListener {`
     `...`
    `private static Bomber instance;`

    `public static Bomber getInstance() {`
        `if (instance == null) {`
            `instance = new Bomber();`
        `}`
        `return instance;`
    `}`

Padrão Memento:
O padrão Memento é um padrão de projeto que permite capturar e externalizar o estado interno de um objeto, de modo que o objeto possa ser restaurado para esse estado posteriormente. 

Código: `public void salvarJogo() {`
    `GameState gameState = new GameState(this.tabuleiro, this.bombas, this.jogador1, this.jogador2);`
`...`
`}`



