# Apresentação Bimestral - Orientação a Objetos

### Identificação

- Aluno: Tiago Steffler
- Professora: Andrea Schwertner Charão
- Disciplina: Paradigmas de Programação - ELC117

## Material utilizado:

Para demonstrar conceitos de orientação a objetos, foi utilizado o código fonte do seguinte repositório: https://github.com/kishanrajput23/Java-Projects-Collections.git

Esse repositório é uma coletânea de projetos simples em Java. Para a demonstração, foi escolhido o projeto "ChessGame", que se trata de um jogo de xadrez utilizando uma interface Swing.

## Perguntas

### Identifique um tipo de objeto definido no código.

Objetos são instâncias de uma Classe. Nesse projeto, podemos determinar 4 classes distintas: ``ChessGameUI``, ``ChessGameEngine``, ``PieceValidation`` e ``SpecialMoves ``.
Utilizando essas classes, pode-se encontrar os seguintes objetos:

Em [``ChessGameUI.java``](ChessGame/ChessGameUI.java), ``boardPanel`` é um objeto do tipo ``JPanel`` e ``squares`` é do tipo ``JButton`` (ambos pertencentes à biblioteca Swing importada). Já ``ui`` é um objeto do tipo ``ChessGameUI``, definido pelo projeto:

```java
24           // Create the board panel
25           boardPanel = new JPanel(new GridLayout(BOARD_SIZE, BOARD_SIZE));
26           squares = new JButton[BOARD_SIZE][BOARD_SIZE];
...
95           ChessGameUI ui = new ChessGameUI();
96           ui.setVisible(true);
```

### O que significa ``private`` em alguns pontos do código?

Significa que são métodos ou variáveis visíveis e disponíveis apenas para a própria classe. Pode ser considerado como funções e variáveis "particulares" para "uso interno", invisíveis fora da classe. O próprio compilador indica, ao compilar, que o acesso à um método/variável do tipo ``private`` por alguma rotina fora da classe é inválido.

![gif](exerc2.gif)

### Se trocarmos o nome da classe por Main, teremos erro de compilação. O que fazer para trocar o nome e não ter erro de compilação?

Simples! Podemos renomear o arquivo para ``Main.java``, se este mesmo ainda não existir. **Mas se já existir um arquivo ```Main.java?```** Bom, não pode existir mais de uma classe com o mesmo nome, então devemos renomear a classe com outro nome.

E outra: todas as ocorrências da classe devem ser renomeadas para o novo nome para o código funcionar corretamente 😉

![gif](exerc3.gif)

## Metodologia

- Tutorial para configuração do ambiente Java no VS Code: [clique aqui](https://code.visualstudio.com/docs/java/java-tutorial)
- Download parcial de um repositório: https://download-directory.github.io/