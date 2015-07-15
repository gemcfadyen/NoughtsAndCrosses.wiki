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
