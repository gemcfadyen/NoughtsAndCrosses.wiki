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

    private Score alphaBetaMiniMax(Grid grid, int depth, int alpha, int beta, boolean isMaxPlayer) {
//        System.out.println("Starting grid: ");
//        prompt.display(grid.rows());

        List<Score> scores = newArrayList();
        int bestMove = -1;
        int overallScore = -1;

        GameStatus gameStatus = grid.evaluateWinningStatus();
        if (depth == 0 || gameStatus.hasWinner()) {
            return new Score(calculateScore(grid, depth));
        }

        List<Cell> possibleMoves = grid.getVacantCells();

        for (Cell possibleMove : possibleMoves) {
            grid.update(possibleMove.getOffset(), isMaxPlayer ? symbol : opponent());
            Score value = alphaBetaMiniMax(grid, depth - 1, alpha, beta, isMaxPlayer ? false : true);
            grid.resetCellAfterMinMax(possibleMove.getOffset(), Symbol.VACANT);

            scores.add(new Score(possibleMove.getOffset(), value.getScore()));

            //set alpha
            if (isMaxPlayer) {
                alpha = Math.max(value.getScore(), alpha);
            } else {
                beta = Math.min(value.getScore(), beta);
            }
            if (alpha > beta) break;
        }

        if (isMaxPlayer) {
            return max(scores);
        } else {
            return min(scores);
        }
//        throw new RuntimeException();

//        return new Score(bestMove, overallScore);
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

        if (isMaxPlayer) {
            return max(scores);
        } else {
            return min(scores);
        }
    }

    private Score max(List<Score> scores) {
        int bestScore = -100;
        int bestMove = -1;
        for (Score score : scores) {
//            System.out.println("Maxy score " + score.getPosition() + " " + score.getScore());
            if (score.getScore() > bestScore) {
                bestScore = score.getScore();
                bestMove = score.getPosition();
            }
        }
        return new Score(bestMove, bestScore);
    }

    private Score min(List<Score> scores) {
        int bestScore = 100;
        int bestMove = -1;

        for (Score score : scores) {
//            System.out.println("Miny score " + score.getPosition() + " " + score.getScore());
            if (score.getScore() < bestScore) {
                bestScore = score.getScore();
                bestMove = score.getPosition();
            }
        }
        return new Score(bestMove, bestScore);
    }

    @Override
    public int nextMoveOn(Grid grid) {
        List<Cell> possibleMoves = grid.getVacantCells();
//        Score move = minimax(grid, possibleMoves.size(), true);
        Score move = alphaBetaMiniMax(grid, possibleMoves.size(), -100, 100, true);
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
