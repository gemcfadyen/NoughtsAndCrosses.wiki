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
    public void takesWinningMoveInTopRow() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(X, X, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(O, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, O, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(2));
    }

    @Test
    public void takesWinningMoveInMiddleRow() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(VACANT, VACANT, O, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, X, X, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, O, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(3));
    }


    @Test
    public void takesWinningMoveInBottomRow() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(VACANT, VACANT, O, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, O, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(X, VACANT, X, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(7));
    }


    @Test
    public void takesWinningMoveInLeftColumn() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(X, O, O, 0).build(),
                aRowBuilder().withHorizontalRow(X, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(6));
    }

    @Test
    public void takesWinningMoveInMiddleColumn() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(O, VACANT, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, X, O, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, X, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(1));
    }

    @Test
     public void takesWinningMoveInRightColumn() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(VACANT, VACANT, X, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, O, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(O, VACANT, X, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(5));
    }

    @Test
    public void takesWinningMoveInForwardDiagonal() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(VACANT, O, X, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(X, VACANT, O, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(4));
    }

    @Test
    public void takesWinningMoveInBackDiagonal() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(VACANT, O, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, X, O, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, X, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(0));
    }

    @Test
    public void blocksOpponentsWinInLeftVerticalColumn() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(O, VACANT, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, X, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(O, X, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(3));
    }

    @Test
    public void blocksOpponentsWinInMiddleVerticalColumn() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(X, VACANT, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, O, X, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, O, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(1));
    }

    @Test
    public void blocksOpponentsWinInRightVerticalColumn() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(X, X, O, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, O, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(8));
    }

    @Test
    public void blocksOpponentsWinInTopRow() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(O, VACANT, O, 0).build(),
                aRowBuilder().withHorizontalRow(X, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, X, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(1));
    }

    @Test
    public void blocksOpponentsMoveInBottomRow() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(VACANT, VACANT, X, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, X, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(O, VACANT, O, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(7));
    }

    @Test
    public void blocksOpponentsWinInMiddleRow() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(X, VACANT, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(O, O, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(X, VACANT, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(5));
    }

    @Test
    public void blocksOpponentsWinInBackDiagonal() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(O, X, X, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(VACANT, VACANT, O, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(4));
    }

    @Test
    public void blocksOpponentsWinInForwardDiagonal() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(X, VACANT, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(VACANT, O, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(O, X, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(2));
    }
}


player
------


package tictactoe.player;

import com.google.common.collect.Lists;
import com.google.common.collect.Maps;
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
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import static com.google.common.collect.Lists.newArrayList;

public class AutomatedPlayer implements Player {

    private final Symbol symbol;
    private final GamePlan[] orderedGamePlan;
    private final Prompt prompt;

    public AutomatedPlayer(Symbol symbol, Prompt prompt) {
        this.symbol = symbol;
        this.prompt = prompt;
        this.orderedGamePlan = orderedGamePlan();
    }

    private int calculateScore(Grid grid, int depth) {
        GameStatus gameStatus = grid.evaluateWinningStatus();

        if (gameStatus.hasWinner()) {
            if (gameStatus.winningSymbol() == symbol) {
//                System.out.println("AI Wins");
                return 10 + depth;
            } else {
//                System.out.println("Opponent Wins");
                return -10 - depth;
            }
        }
//        System.out.println("Draw");
        return 0;
    }

    private Symbol opponent() {
        if (symbol.equals(Symbol.X)) {
            return Symbol.O;
        } else {
            return Symbol.X;
        }
    }


    private Score minimax(Grid grid, int depth, boolean isMaxPlayer) {
//        System.out.println("Starting grid: ");
//        prompt.display(grid.rows());

        List<Score> scores = newArrayList();

        GameStatus gameStatus = grid.evaluateWinningStatus();
        if (depth == 0 || gameStatus.hasWinner()) {
            return new Score(calculateScore(grid, depth));
        }

        List<Cell> possibleMoves = grid.getVacantCells();

        for (Cell possibleMove : possibleMoves) {
            grid.update(possibleMove.getOffset(), isMaxPlayer ? symbol : opponent());
            Score value = minimax(grid, depth - 1, isMaxPlayer ? false : true);
//            System.out.println("value of grid is posnt score : " + value.getPosition() + " " + value.getScore());
//            prompt.display(grid.rows());
            grid.resetCellAfterMinMax(possibleMove.getOffset(), Symbol.VACANT);
            scores.add(new Score(possibleMove.getOffset(), value.getScore()));

        }

        if(isMaxPlayer) {
            return max(scores);
        } else {
            return min(scores);
        }
    }

    private Score max(List<Score> scores ) {
        int bestScore = -100;
        int bestMove = -1;
        for (Score score : scores) {
//            System.out.println("Maxy score " + score.getPosition() + " " + score.getScore());
            if(score.getScore() >= bestScore) {
                bestScore = score.getScore();
                bestMove = score.getPosition();
            }
        }
        return new Score(bestMove, bestScore);
    }

    private Score min(List<Score> scores ) {
        int bestScore = 100;
        int bestMove = -1;

        for (Score score : scores) {
//            System.out.println("Miny score " + score.getPosition() + " " + score.getScore());
            if(score.getScore() < bestScore) {
                bestScore = score.getScore();
                bestMove = score.getPosition();
            }
        }
        return new Score( bestMove, bestScore);
    }

    @Override
    public int nextMoveOn(Grid grid) {
        List<Cell> possibleMoves = grid.getVacantCells();
        Score move = minimax(grid, possibleMoves.size(), true);
        return move.getPosition();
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

class Score {
    private int position;
    private int score;

    public Score(int position, int score) {
        this.position = position;
        this.score = score;
    }

    public Score(int score) {
        this.score = score;
    }

    public int getPosition() {
        return position;
    }

    public int getScore() {
        return score;
    }
}
