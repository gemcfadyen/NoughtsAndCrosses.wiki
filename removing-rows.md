Grid
-----
 private List<Cell> cells;

    public Grid(List<Cell> cells) {
        this.cells = cells;
    }

    public boolean isEmptyAt(int offset) {
        Cell cellWithOffset = getCellWithOffset(offset);
        return cellWithOffset.getSymbol() == VACANT;
    }

    public Cell getCellWithOffset(final int offset) {
        Iterable<Cell> cellWithOffset = filter(cells, new Predicate<Cell>() {
            @Override
            public boolean apply(Cell cell) {
                return cell.getOffset() == offset;
            }
        });
        return getOnlyElement(cellWithOffset);
    }

    public GameStatus evaluateWinningStatus() {

        List<List<Cell>> allRows = generateRowsForAllDirection();

        for (List<Cell> row : allRows) {
            if (isWinningRow(row)) {
                return winFor(row.get(0).getSymbol());
            }
        }
        return noWin();
    }

    public boolean isWinningRow(List<Cell> cells) {
        Symbol symbol = cells.get(FIRST_CELL_INDEX).getSymbol();
        return symbol != VACANT
                && all(cells, checkAllCellsHaveTheSame(symbol));
    }

    private Predicate<Cell> checkAllCellsHaveTheSame(final Symbol firstSymbol) {
        return new Predicate<Cell>() {
            @Override
            public boolean apply(Cell cell) {
                return symbolsMatch(cell);
            }

            private boolean symbolsMatch(Cell cell) {
                return cell.getSymbol() == firstSymbol;
            }
        };
    }

    private List<List<Cell>> generateRowsForAllDirection() {
        List<Cell> top = cells.subList(0, 3);
        List<Cell> middle = cells.subList(3, 6);
        List<Cell> bottom = cells.subList(6, 9);

        List<List<Cell>> rows = Lists.newArrayList();
        rows.add(top);
        rows.add(middle);
        rows.add(bottom);

        rows.addAll(generateVertical(top, middle, bottom));
        rows.addAll(generateDiagonals(top, middle, bottom));

        return rows;
    }

    private List<List<Cell>> generateDiagonals(final List<Cell> top, final List<Cell> middle, final List<Cell> bottom) {
        List<Cell> forward = newArrayList(top.get(0), middle.get(1), bottom.get(2));
        List<Cell> backwards = newArrayList(top.get(2), middle.get(1), bottom.get(0));
        return Lists.newArrayList(forward, backwards);
    }

    private List<List<Cell>> generateVertical(final List<Cell> top, final List<Cell> middle, final List<Cell> bottom) {
        List<Cell> left = newArrayList(top.get(0), middle.get(0), bottom.get(0));
        List<Cell> centre = newArrayList(top.get(1), middle.get(1), bottom.get(1));
        List<Cell> right = newArrayList(top.get(2), middle.get(2), bottom.get(2));

        return Lists.newArrayList(left, centre, right);
    }

    public void update(int offset, Symbol symbol) {
       Cell cellToUpdate = getCellWithOffset(offset);
        cellToUpdate.setSymbol(symbol);
    }

    public List<Cell> getCells() {
        return cells;
    }

    public void reset() {
        for (Cell cell : cells) {
            cell.setSymbol(VACANT);
        }
    }

GridTest
00======
import org.junit.Before;
import org.junit.Test;

import java.util.NoSuchElementException;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.is;
import static tictactoe.Symbol.O;
import static tictactoe.Symbol.VACANT;
import static tictactoe.Symbol.X;

public class GridTest {
    private Grid grid;

    @Before
    public void setup() {
        grid = GridFactory.createGridWith(X, VACANT, X, X, VACANT, VACANT, VACANT, O, X);
    }

    @Test
    public void updateGridAtGivenIndex() {
        grid.update(6, X);

        assertThat(grid.isEmptyAt(6), is(false));
    }

    @Test(expected = NoSuchElementException.class)
    public void exceptionThrownIfOffsetIsOutOfRange() {
        grid.update(10, X);
    }
}

GridContainsWinningRowTest
==========================
package tictactoe.grid;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;

import java.util.Arrays;
import java.util.Collection;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.is;
import static tictactoe.Symbol.O;
import static tictactoe.Symbol.VACANT;
import static tictactoe.Symbol.X;
import static tictactoe.grid.GridFactory.createGridWith;

@RunWith(Parameterized.class)
public class GridContainsWinningRowTest {
    private final Grid gridWithWinningRow;
    private final boolean hasWinningRow;

    public GridContainsWinningRowTest(Grid gridWithWinningRow, boolean hasWinningRow) {
        this.gridWithWinningRow = gridWithWinningRow;
        this.hasWinningRow = hasWinningRow;
    }

    @Parameterized.Parameters
    public static Collection dataSetup() {
        return Arrays.asList(new Object[][]{
                {
                        createGridWith(
                                VACANT, VACANT, VACANT,
                                VACANT, VACANT, VACANT,
                                VACANT, VACANT, VACANT),
                        false
                },
                {
                        createGridWith(
                                X, X, X,
                                VACANT, VACANT, VACANT,
                                VACANT, VACANT, VACANT),
                        true
                },
                {
                        createGridWith(
                                VACANT, VACANT, VACANT,
                                O, O, O,
                                VACANT, VACANT, VACANT),
                        true
                },
                {
                        createGridWith(
                                VACANT, VACANT, VACANT,
                                VACANT, VACANT, VACANT,
                                X, X, X),
                        true
                },
                {
                        createGridWith(
                                X, VACANT, VACANT,
                                X, VACANT, VACANT,
                                X, VACANT, VACANT),
                        true
                },
                {
                        createGridWith(
                                VACANT, X, VACANT,
                                VACANT, X, VACANT,
                                VACANT, X, VACANT),
                        true
                },
                {
                        createGridWith(
                                VACANT, VACANT, X,
                                VACANT, VACANT, X,
                                VACANT, VACANT, X),
                        true
                },
                {
                        createGridWith(
                                X, VACANT, VACANT,
                                VACANT, X, VACANT,
                                VACANT, VACANT, X),
                        true
                },
                {
                        createGridWith(
                                VACANT, VACANT, X,
                                VACANT, X, VACANT,
                                X, VACANT, VACANT),
                        true
                }
        });
    }

    @Test
    public void identifiesWhenAWinningRowExistsInTheGrid() {
        assertThat(gridWithWinningRow.evaluateWinningStatus().hasWinner(), is(hasWinningRow));
    }
}


GridHasFreeCellAtAParticularIndexTest
-------------------------------------
package tictactoe.grid;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;

import java.util.Arrays;
import java.util.Collection;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.is;
import static tictactoe.Symbol.O;
import static tictactoe.Symbol.VACANT;
import static tictactoe.Symbol.X;
import static tictactoe.grid.GridFactory.createEmptyGrid;
import static tictactoe.grid.GridFactory.createGridWith;

@RunWith(Parameterized.class)
public class GridHasFreeCellAtAParticularIndexTest {
    private Grid gridWithFreeCell;
    private final int freeCellIndex;

    public GridHasFreeCellAtAParticularIndexTest(Grid gridWithFreeCell, int index) {
        this.gridWithFreeCell = gridWithFreeCell;
        this.freeCellIndex = index;
    }

    @Parameterized.Parameters
    public static Collection dataSetup() {
        return Arrays.asList(new Object[][]{
                {
                        createEmptyGrid(),
                        0
                },
                {
                        createGridWith(
                                VACANT, X, O,
                                VACANT, VACANT, VACANT,
                                VACANT, VACANT, VACANT),
                        0
                },
                {

                        createGridWith(
                                VACANT, VACANT, VACANT,
                                O, O, VACANT,
                                VACANT, VACANT, VACANT),
                        5
                },
                {

                        createGridWith(
                                VACANT, VACANT, VACANT,
                                VACANT, VACANT, VACANT,
                                X, VACANT, X),
                        7
                }

        });
    }

    @Test
    public void indicatesAGridHasFreeCellAtGivenIndex() {
        assertThat(gridWithFreeCell.isEmptyAt(freeCellIndex), is(true));
    }
}

GridHasNoFreeCellAtIndexTEst
------------------------------
package tictactoe.grid;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;

import java.util.Arrays;
import java.util.Collection;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.is;
import static tictactoe.Symbol.O;
import static tictactoe.Symbol.VACANT;
import static tictactoe.Symbol.X;

@RunWith(Parameterized.class)
public class GridHasNoFreeCellAtIndexTest {
    private Grid gridWithOccupiedCell;
    private final int occupiedCellIndex;

    public GridHasNoFreeCellAtIndexTest(Grid grid, int index) {
        this.gridWithOccupiedCell = grid;
        this.occupiedCellIndex = index;
    }

    @Parameterized.Parameters
    public static Collection dataSetup() {
        return Arrays.asList(new Object[][]{
                {
                        GridFactory.createGridWith(
                                X, O, X,
                                VACANT, VACANT, VACANT,
                                VACANT, VACANT, VACANT),
                        2
                },
                {
                        GridFactory.createGridWith(
                                VACANT, VACANT, VACANT,
                                X, O, X,
                                VACANT, VACANT, VACANT),
                        4
                },
                {
                        GridFactory.createGridWith(
                                VACANT, VACANT, VACANT,
                                VACANT, VACANT, VACANT,
                                X, O, X),
                        8
                }

        });
    }

    @Test
    public void indicatesAGridHasNoFreeCellAtSpecifiedIndex() {
        assertThat(gridWithOccupiedCell.isEmptyAt(occupiedCellIndex), is(false));
    }
}

-RowTest/Row can all go now... and the builder

AutomatedPlayerTest - to parameterize?
--------------------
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
import static tictactoe.grid.GridFactory.createGridWith;

@RunWith(MockitoJUnitRunner.class)
public class AutomatedPlayerTest {
    private Prompt prompt = PromptFactory.createCommandLinePrompt();
    private Player automatedPlayer;

    @Before
    public void setup() {
        automatedPlayer = new AutomatedPlayer(X, prompt);
    }

    @Test
    public void playerHasCorrectSymbol() {
        assertThat(automatedPlayer.getSymbol(), is(X));
    }

    @Test
    public void takesWinningMoveInTopRow() {
        Grid grid = createGridWith(X, X, VACANT, O, VACANT, VACANT, VACANT, VACANT, O);

        assertThat(automatedPlayer.nextMoveOn(grid), is(2));
    }

    @Test
    public void takesWinningMoveInMiddleRow() {
        Grid grid = createGridWith(
                VACANT, VACANT, O,
                VACANT, X, X,
                VACANT, O, VACANT);

        assertThat(automatedPlayer.nextMoveOn(grid), is(3));
    }

    @Test
    public void takesWinningMoveInBottomRow() {
        Grid grid =  createGridWith(
                VACANT, VACANT, O,
                VACANT, O, VACANT,
                X, VACANT, X);

        assertThat(automatedPlayer.nextMoveOn(grid), is(7));
    }

    @Test
    public void takesWinningMoveInLeftColumn() {

        Grid grid =  createGridWith(
                X, O, O,
                X, VACANT, VACANT,
                VACANT, VACANT, VACANT);

        assertThat(automatedPlayer.nextMoveOn(grid), is(6));
    }

    @Test
    public void takesWinningMoveInMiddleColumn() {

        Grid grid =  createGridWith(
                O, VACANT, VACANT,
                VACANT, X, O,
                VACANT, X, VACANT);

        assertThat(automatedPlayer.nextMoveOn(grid), is(1));
    }

    @Test
    public void takesWinningMoveInRightColumn() {

        Grid grid = createGridWith(
                VACANT, VACANT, X,
                VACANT, O, VACANT,
                O, VACANT, X);

        assertThat(automatedPlayer.nextMoveOn(grid), is(5));
    }

    @Test
    public void takesWinningMoveInForwardDiagonal() {

        Grid grid = createGridWith(
                VACANT, O, X,
                VACANT, VACANT, VACANT,
                X, VACANT, O);

        assertThat(automatedPlayer.nextMoveOn(grid), is(4));
    }

    @Test
    public void takesWinningMoveInBackwardsDiagonal() {

        Grid grid =  createGridWith(
                VACANT, O, VACANT,
                VACANT, X, O,
                VACANT, VACANT, X);

        assertThat(automatedPlayer.nextMoveOn(grid), is(0));
    }

    @Test
    public void blocksOpponentsWinInLeftVerticalColumn() {

        Grid grid =  createGridWith(
                O, VACANT, VACANT,
                VACANT, VACANT, X,
                O, X, VACANT);

        assertThat(automatedPlayer.nextMoveOn(grid), is(3));
    }

    @Test
    public void blocksOpponentsWinInMiddleVerticalColumn() {


        Grid grid =  createGridWith(
                X, VACANT, VACANT,
                VACANT, O, X,
                VACANT, O, VACANT);

        assertThat(automatedPlayer.nextMoveOn(grid), is(1));
    }

    @Test
    public void blocksOpponentsWinInRightVerticalColumn() {
        Grid grid =  createGridWith(
                X, X, O,
                VACANT, VACANT, O,
                VACANT, VACANT, VACANT);

        assertThat(automatedPlayer.nextMoveOn(grid), is(8));
    }

    @Test
    public void blocksOpponentsWinInTopRow() {

        Grid grid =  createGridWith(
                O, VACANT, O,
                X, VACANT, VACANT,
                VACANT, X, VACANT);

        assertThat(automatedPlayer.nextMoveOn(grid), is(1));
    }

    @Test
    public void blocksOpponentsWinInMiddleRow() {


        Grid grid = createGridWith(
                X, VACANT, VACANT,
                O, O, VACANT,
                X, VACANT, VACANT);

        assertThat(automatedPlayer.nextMoveOn(grid), is(5));
    }

    @Test
    public void blocksOpponentsMoveInBottomRow() {

        Grid grid =  createGridWith(
                VACANT, VACANT, X,
                VACANT, VACANT, X,
                O, VACANT, O);

        assertThat(automatedPlayer.nextMoveOn(grid), is(7));
    }

    @Test
    public void blocksOpponentsWinInBackwardsDiagonal() {

        Grid grid =  createGridWith(
                O, X, X,
                VACANT, VACANT, VACANT,
                VACANT, VACANT, O);

        assertThat(automatedPlayer.nextMoveOn(grid), is(4));
    }

    @Test
    public void blocksOpponentsWinInForwardDiagonal() {
        Grid grid =  createGridWith(
                X, VACANT, VACANT,
                VACANT, O, VACANT,
                O, X, VACANT);

        assertThat(automatedPlayer.nextMoveOn(grid), is(2));
    }
}

CommandLindProkptTest
----------------------
@Test
    public void displaysGrid() {

        Grid gridForDisplay = GridFactory.createGridWith(X, VACANT, X, X, VACANT, VACANT, VACANT, O, X);
        Prompt commandLinePrompt = createCommandLinePrompt();
        commandLinePrompt.display(gridForDisplay.getCells());

        StringBuffer expectedGridDisplay = new StringBuffer("\n |  X  | (1) |  X  | \n ");
        expectedGridDisplay.append("|  X  | (4) | (5) | \n ");
        expectedGridDisplay.append("| (6) |  O  |  X  | \n\n");

        assertThat(stringWriter.toString(), is(equalTo(expectedGridDisplay.toString())));
    }

FakeTestPrompt
----------------
  @Override
    public void display(List<Cell> cells) {
    }


CommandLinePrompt
-----------------
@Override
    public void display(Symbol symbol, int move) {
        writeToConsole(format("Placing symbol %s at %s", symbol, move));
    }

    private StringBuffer prints(List<Cell> cells) {
        StringBuffer gridDisplay = new StringBuffer();
        gridDisplay.append(" | ");

        int numberOfCells = 0;
        for (Cell cell : cells) {
            numberOfCells = newLineAtEndOfEachRow(gridDisplay, numberOfCells);

            if (cell.getSymbol() == VACANT) {
                gridDisplay.append("(" + cell.getOffset() + ")");
            } else {
                gridDisplay.append(" " + cell.getSymbol() + " ");
            }
            gridDisplay.append(" | ");
            numberOfCells++;
        }

        return gridDisplay.append("\n");
    }
 
private int newLineAtEndOfEachRow(StringBuffer gridDisplay, int numberOfCells) {
        if(numberOfCells == Grid.NUMBER_OF_CELLS_IN_ROW ) {
            gridDisplay.append("\n | ");
            numberOfCells = 0;
        }
        return numberOfCells;
    }

Prompt
------
    void display(List<Cell> cells);

IsInGriBoundary
---------------
  if (cellIndex < 0 || cellIndex >= TOTAL_CELLS) {

Game
----
 private void playGame() {
        int currentPlayerIndex = determineOpeningPlayer();
        prompt.display(grid.getCells());
        for (int i = 0; i < Grid.TOTAL_CELLS; i++) {

            grid.update(playersMove(currentPlayerIndex), playersSymbol(currentPlayerIndex));
            prompt.display(grid.getCells());

            if (isWinningMove()) {
                break;
            }
            currentPlayerIndex = opponent(currentPlayerIndex);
        }
        prompt.displayGameOver();
    }

GridFactory
------------

public class GridFactory {
    private static final int STARTING_INDEX = 0;

    public static Grid createEmptyGrid() {
        return new Grid(withCells(VACANT, VACANT, VACANT, VACANT, VACANT, VACANT, VACANT, VACANT, VACANT));
    }

    public static Grid createGridWith(Symbol... symbols) {
        return new Grid(withCells(symbols));

    }

    private static List<Cell> withCells(Symbol... symbols) {
        List<Cell> cells = Lists.newArrayList();
        int offset = 0;
        for (Symbol symbol : symbols) {
            cells.add(new Cell(symbol, offset));
            offset++;
        }

        return cells;
    }
}