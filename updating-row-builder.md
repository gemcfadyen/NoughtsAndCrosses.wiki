IsInGridBoundary
----------------

public class IsInGridBoundary implements InputValidator {
    @Override
    public boolean isValid(String move) {
        int cellIndex = Integer.valueOf(move);
        if (cellIndex < 1 || cellIndex > TOTAL_CELLS) {
            return false;
        }
        return true;
    }
}

Grid
=====

 private Row determineRowFrom(int index) {
        if (index < NUMBER_OF_CELLS_IN_ROW  + 1) {
            return topRow;
        }
        if (index <= BOTTOM_ROW_OFFSET - 1  + 1) {
            return middleRow;
        }
        return bottomRow;
    }

RandomCellPlayer
-----------------
    private int generateRandomCellOffsetWithinRange() {
        return randomNumberGenerator.nextInt((TOTAL_CELLS - MIN_INDEX) + 1) + 1;
    }


RowBuilder - but better to update the bits passed in and leave rowbuilder as it is.
------------

package tictactoe.grid;

import tictactoe.Symbol;

import static tictactoe.grid.Grid.NUMBER_OF_CELLS_IN_ROW;
import static tictactoe.grid.Grid.TOTAL_CELLS;

public final class RowBuilder {
    private Cell[] cells;

    public static RowBuilder aRowBuilder() {
        return new RowBuilder();
    }

    public RowBuilder withHorizontalRow(Symbol zero, Symbol one, Symbol two, int offset) {
        this.cells = new Cell[]{
                new Cell(zero, offset + 1),
                new Cell(one, offset + 2),
                new Cell(two, offset + 3)
        };
        return this;
    }

    public RowBuilder withVerticalRow(Symbol top, Symbol middle, Symbol bottom, int startingOffset) {
        this.cells = new Cell[]{
                new Cell(top, startingOffset + 1),
                new Cell(middle, NUMBER_OF_CELLS_IN_ROW + startingOffset  + 1),
                new Cell(bottom, 2 * NUMBER_OF_CELLS_IN_ROW + startingOffset  + 1)
        };
        return this;
    }

    public RowBuilder withLeftDiagonal(Symbol top, Symbol middle, Symbol bottom) {
        this.cells = new Cell[]{
                new Cell(top, 0  + 1),
                new Cell(middle, NUMBER_OF_CELLS_IN_ROW + 1  + 1),
                new Cell(bottom, TOTAL_CELLS - 1  + 1)
        };
        return this;
    }

    public RowBuilder withRightDiagonal(Symbol top, Symbol middle, Symbol bottom) {
        this.cells = new Cell[]{
                new Cell(top, NUMBER_OF_CELLS_IN_ROW - 1  + 1),
                new Cell(middle, NUMBER_OF_CELLS_IN_ROW + 1  + 1),
                new Cell(bottom, 2 * NUMBER_OF_CELLS_IN_ROW  + 1)
        };
        return this;
    }

    public Row build() {
        return new Row(cells);
    }
}
