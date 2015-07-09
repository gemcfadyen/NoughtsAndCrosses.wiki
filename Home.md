Row
---


 public List<Cell> getVacantCells() {
        List<Cell> vacantCells = newArrayList();

        for (int i = 0; i < cells.size(); i++) {
            Cell cell = cells.get(i);
            if (cell.getSymbol() == VACANT) {
                vacantCells.add(cell);
            }
        }
        return vacantCells;
    }




Grid
----

   public List<Cell> getVacantCells() {
        List<Cell> vacantCells = topRow.getVacantCells();
        vacantCells.addAll(middleRow.getVacantCells());
        vacantCells.addAll(bottomRow.getVacantCells());

        System.out.println("vacant cells are: ");
        for (Cell vacantCell : vacantCells) {
            System.out.println(vacantCell.getOffset());
        }
        return vacantCells;
    }


AutomatedPlayer
----------------

  private Score calculateScore(Grid grid) {
        GameStatus gameStatus = grid.evaluateWinningStatus();

        if (gameStatus.hasWinner()) {
            if (gameStatus.winningSymbol() == symbol) {
                return new Score(-1, 10);
            } else {
                return new Score(-1, -10);
            }
        }
        return new Score(-1, 0);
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

        GameStatus gameStatus = grid.evaluateWinningStatus();
        if (depth == 0 || gameStatus.hasWinner()) {
            int score = calculateScore(grid);
            System.out.println("score on end state is " + score);
            return new Score(-1, 10);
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
                return new Score(cell.getOffset(), bestValue);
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
                return new Score(cell.getOffset(), bestValue);

            }
        }
        throw new NoMovesAvailableException("No moves available for player");
    }


    @Override
    public int nextMoveOn(Grid grid) {
        List<Cell> possibleMoves = grid.getVacantCells();
        Score score = minimax(grid, possibleMoves.size(), true); //do we need a copy of the grid here? dont think so as i undo the moves now

        System.out.println("After algo the grid is");
        prompt.display(grid.rows());
        return score.getPosition();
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



AutomatedPlayerTest
-------------------
        @Test
    public void takesWinningMove() {
        Grid grid = new Grid(
                aRowBuilder().withHorizontalRow(X, O, VACANT, 0).build(),
                aRowBuilder().withHorizontalRow(X, X, O, NUMBER_OF_CELLS_IN_ROW).build(),
                aRowBuilder().withHorizontalRow(O, VACANT, VACANT, BOTTOM_ROW_OFFSET).build()
        );

        assertThat(automatedPlayer.nextMoveOn(grid), is(8));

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