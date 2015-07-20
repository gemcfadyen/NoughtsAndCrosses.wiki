RowGenratorTest
-----------------

package tictactoe.grid;

import org.junit.Before;
import org.junit.Test;
import tictactoe.Symbol;

import java.util.List;

import static com.google.common.collect.Lists.newArrayList;
import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.contains;
import static org.hamcrest.Matchers.is;
import static tictactoe.RowGenerator.generateRowsForAllDirection;
import static tictactoe.Symbol.O;
import static tictactoe.Symbol.VACANT;
import static tictactoe.Symbol.X;

public class RowGeneratorTest {
    private Grid grid;
    private List<List<Cell>> allRowsInGrid;

    @Before
    public void setup() {
        grid = GridFactory.createGridWith(
                X, O, X,
                VACANT, O, VACANT,
                X, VACANT, O);

        allRowsInGrid = generateRowsForAllDirection(grid.getCells());
    }

    @Test
    public void generatesTheCorrectNumberOfRowsFromGrid() {

        assertThat(allRowsInGrid.size(), is(8));
    }

    @Test
    public void generatesCorrectDiagonalRows() {
        List<List<Symbol>> rowsOfSymbols = transformToRowsOfSymbols(allRowsInGrid);

        assertThat(rowsOfSymbols.get(0), contains(X, O, X));
        assertThat(rowsOfSymbols.get(1), contains(O, O, X));
    }

    @Test
    public void generatesCorrectVerticalRows() {
        List<List<Symbol>> rowsOfSymbols = transformToRowsOfSymbols(allRowsInGrid);

        assertThat(rowsOfSymbols.get(2), contains(X, VACANT, X));
        assertThat(rowsOfSymbols.get(3), contains(O, O, VACANT));
        assertThat(rowsOfSymbols.get(4), contains(X, VACANT, O));
    }

    @Test
    public void generatesCorrectHorizontalRows() {
        List<List<Symbol>> rowsOfSymbols = transformToRowsOfSymbols(allRowsInGrid);

        assertThat(rowsOfSymbols.get(5), contains(X, O, X));
        assertThat(rowsOfSymbols.get(6), contains(VACANT, O, VACANT));
        assertThat(rowsOfSymbols.get(7), contains(X, VACANT, O));
    }

    private List<List<Symbol>> transformToRowsOfSymbols(List<List<Cell>> cells) {
        List<List<Symbol>> eachRowAsSymbols = newArrayList();

        for (List<Cell> cellsInOneRow : cells) {
            List<Symbol> symbolsFromRow = newArrayList();

            for (Cell cell : cellsInOneRow) {
                symbolsFromRow.add(cell.getSymbol());
            }
            eachRowAsSymbols.add(symbolsFromRow);
        }
        return eachRowAsSymbols;
    }
}


RowGenerator
------------

package tictactoe;

import tictactoe.grid.Cell;

import java.util.List;

import static com.google.common.collect.Lists.newArrayList;
import static tictactoe.grid.Grid.NUMBER_OF_CELLS_IN_ROW;
import static tictactoe.grid.Grid.TOTAL_CELLS;

public final class RowGenerator {
    public static List<List<Cell>> generateRowsForAllDirection(List<Cell> cells) {
        List<List<Cell>> horizontalRows = generateHorizontalRows(cells);

        List<List<Cell>> rows = newArrayList();
        rows.addAll(generateDiagonals(horizontalRows));
        rows.addAll(generateVertical(horizontalRows));
        rows.addAll(horizontalRows);

        return rows;
    }

    private static List<List<Cell>> generateHorizontalRows(List<Cell> cells) {
        List<List<Cell>> horizontalRows = newArrayList();
        int startingIndex = 0;
        while (startingIndex < TOTAL_CELLS) {
            horizontalRows.add(cells.subList(startingIndex, startingIndex + NUMBER_OF_CELLS_IN_ROW));
            startingIndex += NUMBER_OF_CELLS_IN_ROW;
        }
        return horizontalRows;
    }

    private static List<List<Cell>> generateVertical(List<List<Cell>> horizontalRows) {
        List<List<Cell>> verticalRows = newArrayList();
        int cellIndex = 0;

        while (cellIndex < NUMBER_OF_CELLS_IN_ROW) {
            List<Cell> verticalRow = newArrayList();
            for (List<Cell> horizontalRow : horizontalRows) {
                verticalRow.add(horizontalRow.get(cellIndex));
            }
            verticalRows.add(verticalRow);
            cellIndex++;
        }

        return verticalRows;
    }

    private static List<List<Cell>> generateDiagonals(List<List<Cell>> horizontalRows) {
        List<List<Cell>> diagonalRows = newArrayList();
        List<Cell> backwardsDiagonal = generateBackwardsDiagonal(horizontalRows);
        List<Cell> forwardDiagonal = generateForwardDiagonal(horizontalRows);

        diagonalRows.add(forwardDiagonal);
        diagonalRows.add(backwardsDiagonal);

        return diagonalRows;
    }

    private static List<Cell> generateForwardDiagonal(List<List<Cell>> horizontalRows) {
        List<Cell> forwardsDiagonal = newArrayList();
        int rowIndex = horizontalRows.size() - 1;
        int cellIndex = 0;
        while (rowIndex >= 0) {
            forwardsDiagonal.add(horizontalRows.get(rowIndex).get(cellIndex));
            cellIndex++;
            rowIndex--;
        }
        return forwardsDiagonal;
    }

    private static List<Cell> generateBackwardsDiagonal(List<List<Cell>> horizontalRows) {
        List<Cell> backwardsDiagonal = newArrayList();
        int startingIndex = NUMBER_OF_CELLS_IN_ROW - 1;
        while (startingIndex >= 0) {
            backwardsDiagonal.add(horizontalRows.get(startingIndex).get(startingIndex));
            startingIndex--;
        }
        return backwardsDiagonal;
    }
}
