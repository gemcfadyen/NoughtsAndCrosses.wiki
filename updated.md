package tictactoe.player;

import tictactoe.Symbol;
import tictactoe.grid.Cell;
import tictactoe.grid.Grid;
import tictactoe.grid.status.GameStatus;
import tictactoe.player.gameplan.Block;
import tictactoe.player.gameplan.GamePlan;
import tictactoe.player.gameplan.TakeCentreMove;
import tictactoe.player.gameplan.TakeVacantCell;
import tictactoe.player.gameplan.cornermoves.TakeEmptyCorner;
import tictactoe.player.gameplan.cornermoves.TakeOppositeCornerToOpponent;
import tictactoe.player.gameplan.cornermoves.TopLeftCorner;
import tictactoe.player.gameplan.forking.BlockOpponentFormingCornerTrapFork;
import tictactoe.player.gameplan.forking.BlockOpponentFormingForksInRows;
import tictactoe.player.gameplan.forking.ForkFormationFromBottomRowWhenCentreIsVacant;
import tictactoe.player.gameplan.forking.ForkFormationFromTopRowWhenCentreIsVacant;
import tictactoe.player.gameplan.forking.ForkFormationInDiagonalsWhenCentreIsVacant;
import tictactoe.player.gameplan.forking.ForkFormationInVerticalRowsWhenCentreIsVacant;
import tictactoe.player.gameplan.forking.ForkFormationWhenCentreCellIsOccupied;
import tictactoe.player.gameplan.winningmoves.TakeWinningMove;
import tictactoe.prompt.Prompt;

import java.util.ArrayList;
import java.util.List;

import static com.google.common.collect.Lists.newArrayList;

public class AutomatedPlayer implements Player {
    private static final int NO_WINNING_MOVE = -1;

    private final Symbol symbol;
    private final GamePlan[] orderedGamePlan;
    private final Prompt prompt;

    public AutomatedPlayer(Symbol symbol, Prompt prompt) {
        this.symbol = symbol;
        this.prompt = prompt;
        this.orderedGamePlan = orderedGamePlan();
    }

    private int calculateScore(Grid grid) {
        GameStatus gameStatus = grid.evaluateWinningStatus();

        if (gameStatus.hasWinner()) {
            if (gameStatus.winningSymbol() == symbol) {
                System.out.println("AI Wins");
                return 10;
            } else {
                System.out.println("Opponent Wins");
                return -10;
            }
        }
        System.out.println("Draw");
        return 0;
    }

    private Symbol opponent() {
        if (symbol.equals(Symbol.X)) {
            return Symbol.O;
        } else {
            return Symbol.X;
        }
    }

    private Score minimax(Grid grid, int depth, boolean maxPlayer) {
        List<Cell> possibleMoves = grid.getVacantCells();
        List<Score> scores = newArrayList();
        GameStatus gameStatus = grid.evaluateWinningStatus();
        if (depth == 0 || gameStatus.hasWinner()) {
            int score = calculateScore(grid);
            System.out.println("score on end state is " + score);

            return new Score(-1, score);
        }

        if (maxPlayer) {

            int bestValue = -100;
            for (Cell cell : possibleMoves) {
                grid.update(cell.getOffset(), symbol);
                Score score = minimax(grid, depth - 1, false);
                bestValue = Math.max(bestValue, score.getScore());
                System.out.println("Automated: Move " + cell.getOffset() + " scores " + bestValue);
                prompt.display(grid.rows());
                grid.resetCellAfterMinMax(cell.getOffset(), Symbol.VACANT);
                scores.add(new Score(cell.getOffset(), bestValue));
            }
        } else {
            int bestValue = 100;
            for (Cell cell : possibleMoves) {
                grid.update(cell.getOffset(), opponent());
                Score score = minimax(grid, depth - 1, true);

                bestValue = Math.min(bestValue, score.getScore());
                System.out.println("Opponent: Move " + cell.getOffset() + " scores " + bestValue);
                prompt.display(grid.rows());

                grid.resetCellAfterMinMax(cell.getOffset(), Symbol.VACANT);
                scores.add(new Score(cell.getOffset(), bestValue));

            }
        }

        System.out.println("scores is: ");
        Score starting = scores.get(0);
        if (maxPlayer) {
            for (Score score : scores) {
                if (score.getScore() > starting.getScore()) {
                    starting = score;
                }
                System.out.println("offset: " + score.getPosition());
                System.out.println("score: " + score.getScore());
            }
        } else {
            for (Score score : scores) {
                if (score.getScore() < starting.getScore()) {
                    starting = score;
                }
                System.out.println("offset: " + score.getPosition());
                System.out.println("score: " + score.getScore());
            }
        }
        return starting;
//        throw new NoMovesAvailableException("No moves available for player");
    }

    @Override
    public int nextMoveOn(Grid grid) {
        List<Cell> possibleMoves = grid.getVacantCells();
        Score score = minimax(grid, possibleMoves.size(), true);

        System.out.println("After algo the grid is");
        prompt.display(grid.rows());
        return score.getPosition();

        /**
         *
         *
         * function minimax(node, depth, maximizingPlayer)

         if depth = 0 or node is a terminal node -- IF THE GAME IS OVER
         return the heuristic value of node   -- RETURN THE SCORE FROM AUTOMATED PLAYERS PERSPECTIVE

         -- GET ALL POSSIBLE GAME STATES

         if maximizingPlayer   -- IF AUTOMATED PLAYER
         bestValue := -∞
         for each child of node -- FOR EACH GAME STATE
         val := minimax(child, depth - 1, FALSE)
         bestValue := max(bestValue, val)
         return bestValue
         else
         bestValue := +∞
         for each child of node
         val := minimax(child, depth - 1, TRUE)
         bestValue := min(bestValue, val)
         return bestValue

         */

//        for (GamePlan gamePlan : orderedGamePlan) {
//            int move = gamePlan.execute(grid, symbol);
//            if (move != NO_WINNING_MOVE) {
//                prompt.display(symbol, move);
//                return move;
//            }
//        }

//        throw new NoMovesAvailableException("No moves available for player");
    }

    @Override
    public Symbol getSymbol() {
        return symbol;
    }

    private GamePlan[] orderedGamePlan() {
        return new GamePlan[]{
                new TakeWinningMove(),
                new Block(new TakeWinningMove()),

                new TopLeftCorner(),

                new ForkFormationWhenCentreCellIsOccupied(),
                new ForkFormationFromTopRowWhenCentreIsVacant(),
                new ForkFormationInVerticalRowsWhenCentreIsVacant(),
                new ForkFormationFromBottomRowWhenCentreIsVacant(),
                new ForkFormationInDiagonalsWhenCentreIsVacant(),

                new TakeCentreMove(),
                new TakeOppositeCornerToOpponent(),

                new BlockOpponentFormingCornerTrapFork(),
                new BlockOpponentFormingForksInRows(),

                new TakeEmptyCorner(),
                new TakeVacantCell()
        };
    }
}

class NoMovesAvailableException extends RuntimeException {

    public NoMovesAvailableException(String message) {
        super(message);
    }
}

class Score {
    private int position;
    private int score;

    public Score(int position, int score) {
        this.position = position;
        this.score = score;
    }

    public int getPosition() {
        return position;
    }

    public int getScore() {
        return score;
    }

}

test
----
package tictactoe.player;

import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.runners.MockitoJUnitRunner;
import tictactoe.grid.Grid;
import tictactoe.prompt.Prompt;
import tictactoe.prompt.PromptFactory;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.is;
import static tictactoe.Symbol.O;
import static tictactoe.Symbol.VACANT;
import static tictactoe.Symbol.X;
import static tictactoe.grid.Grid.BOTTOM_ROW_OFFSET;
import static tictactoe.grid.Grid.NUMBER_OF_CELLS_IN_ROW;
import static tictactoe.grid.RowBuilder.aRowBuilder;

@RunWith(MockitoJUnitRunner.class)
public class AutomatedPlayerTest {
    private Prompt prompt = PromptFactory.createCommandLinePrompt();
    private Player automatedPlayer;

    @Before
    public void setup() {
        automatedPlayer = new AutomatedPlayer(X, prompt);
    }

    @Test
    public void takesWinningHorizontalMoveInTopRow() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(VACANT, X, X, 0).build(),
                aRowBuilder().withHorizontalRow(O, VACANT, O, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(0));

    }

    @Test
    public void blocksOpponentFromWinningInTopRow() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(O, VACANT, O, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, X, X, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(1));

    }

    @Test
    public void openingMove() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(7));
    }

    @Test
    public void takesWinningVerticalMoveInMiddleColumn() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(O, X, O, 0).build(),
                aRowBuilder().withHorizontalRow(O, X, X, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(X, VACANT, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(7));

    }

    @Test
    public void blocksOpponentWinningInMiddleColumn() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(X, O, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(O, O, X, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(7));

    }

    @Test
    public void takesWinningMoveDiagonally() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(X, O, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(X, X, O, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(O, VACANT, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(8));

    }

    @Test
    public void blocksOpponentFromWinningDiagonally() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(VACANT, VACANT, O, 0).build(),
                aRowBuilder().withHorizontalRow(X, O, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(6));

    }

    @Test
    public void takesBlockingMove() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(VACANT, VACANT, X, 0).build(),
                aRowBuilder().withHorizontalRow(O, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(O, X, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(0));

    }

    @Test
    public void takesBlockingMoveDiagonally() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(VACANT, X, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, O, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(O, X, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(2));

    }

}

