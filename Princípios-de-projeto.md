Princípio de Responsabilidade Única(SRP):
Esse princípio afirma que uma classe deve ter apenas uma razão para mudar, ou seja, deve ter uma única responsabilidade bem definida. Isso leva a código mais coeso, mais fácil de entender e manter.

Código: public class Player implements BoosterObserver, Serializable {
    // ...
}

public class Bomba implements Serializable {
   // ...
}


Princípio da Substituição de Liskov(LSP):
O LSP estabelece que as classes derivadas devem ser substituíveis por suas classes base, mantendo a consistência do programa.

Código: public class Bomber extends JPanel implements ActionListener {
    private GameMenu currentState = new GameProgress(this);
    // ...
}


Princípio da Inversão de Dependência(DIP):
O DIP incentiva que o código dependa de abstrações e interfaces, em vez de implementações concretas. Isso permite maior flexibilidade e facilita a troca de componentes específicos.

Código: public class Player implements BoosterObserver, Serializable {
    public Player(int x, int y, int vida, int score, Bomber jogo) {
        this.x = x;
        this.y = y;
        this.vida = vida;
        this.score = score;
        this.jogo = jogo; // Injeta a dependência da instância do jogo
    }
    // ...
}
