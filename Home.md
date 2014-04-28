Sample gist:

{code}
   public class Game {
        private Player[] players = new Player[] { new HumanPlayer(X), new AutomatedPlayer(O) };
        private Grid grid;
        private Prompt commandPrompt;
        private PlayerFactory playerFactory;
        private GridFactory gridFactory;
        private static final int FIRST_PLAYER = 0;	
        private static final int SECOND_PLAYER = 1;

        Game() {
            playerFactory = new PlayerFactory();
            gridFactory = new GridFactory();
            commandPrompt = setupCommandPrompt();
        }

        private Prompt setupCommandPrompt() {
            BufferedReader bufferedReader = new BufferedReader(new InputStreamReader(System.in));
            BufferedWriter bufferedWriter = new BufferedWriter(new OutputStreamWriter(System.out));
            return new CommandPrompt(bufferedReader, bufferedWriter);
        }

        public static void main(String[] args) {
            Game game = new Game();
            game.play();
        }

        public void play() {
            initialiseGridToSpecifiedDimension();

            int playersIndex = 0;
            while (gameIsInProgress()) {
                players[playersIndex].takesGo(grid);
                playersIndex = (playersIndex == FIRST_PLAYER) ? SECOND_PLAYER : FIRST_PLAYER;
            }
            evaluateGame();
        }

        private void initialiseGridToSpecifiedDimension() {
            commandPrompt.promptForGridDimension();
            Integer gridDimension = commandPrompt.readGridDimension();
            grid = gridFactory.createGridWithDimension(gridDimension);
        }

        private void evaluateGame() {
            commandPrompt.printGameOverStatement(grid.getWinningSymbol());
        }

        private boolean gameIsInProgress() {
            ValidSymbol winningStatus = grid.getWinningSymbol();
            return winningStatus == noWinner() && grid.hasFreeSlot();
        }

        private ValidSymbol noWinner() {
            return NO_WINNING_SYMBOL;
        }
    }

{code}