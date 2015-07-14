HumanPlayer
------------

package tictactoe.player;

import tictactoe.Symbol;
import tictactoe.grid.Grid;
import tictactoe.player.inputvalidation.InputValidator;
import tictactoe.player.inputvalidation.IsDigit;
import tictactoe.player.inputvalidation.IsInGridBoundary;
import tictactoe.player.inputvalidation.IsVacantCell;
import tictactoe.prompt.Prompt;

public class HumanPlayer implements Player {
    private final Prompt prompt;
    private final Symbol symbol;

    public HumanPlayer(Symbol symbol, Prompt prompt) {
        this.symbol = symbol;
        this.prompt = prompt;
    }

    @Override
    public int nextMoveOn(Grid grid) {
        prompt.promptPlayerForNextMove();
        String nextMove = prompt.readsInput();

//        String zeroBasedIndex = translateToZeroBasedIndexDigit(nextMove);

        return repromptUntilValid(nextMove, grid);
    }

//    private String translateToZeroBasedIndexDigit(String move) {
//        InputValidator transformToDigit = new IsDigit();
//        if (transformToDigit.isValid(move)) {
//            return String.valueOf(Integer.valueOf(move) - 1));
//        }
//    }

    @Override
    public Symbol getSymbol() {
        return symbol;
    }

    private int repromptUntilValid(String nextMove, Grid grid) {
        InputValidator[] validators = getInputValidators(grid);
        String move = nextMove;
        while (!valid(move, validators)) {
            prompt.promptPlayerForNextMove();
            move = prompt.readsInput();
        }
        return Integer.valueOf(move) - 1;
    }

    private boolean valid(String specifiedMove, InputValidator[] validators) {
        String zeroIndexedMove = specifiedMove;
        InputValidator validateNumeric = new IsDigit();
        if(validateNumeric.isValid(zeroIndexedMove)) {
            zeroIndexedMove = String.valueOf(Integer.valueOf(zeroIndexedMove) - 1);
        } else {
            return false;
        }

        for (InputValidator validator : validators) {
            if (!validator.isValid(zeroIndexedMove)) {
                return false;
            }
        }

        return true;
    }

    private InputValidator[] getInputValidators(Grid grid) {
        return new InputValidator[]{
//                new IsDigit(),
                new IsInGridBoundary(),
                new IsVacantCell(grid)};
    }
}


~Human test
-----------
package tictactoe.player;

import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.runners.MockitoJUnitRunner;
import tictactoe.grid.Grid;
import tictactoe.prompt.Prompt;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.equalTo;
import static org.hamcrest.Matchers.is;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;
import static tictactoe.Symbol.X;

@RunWith(MockitoJUnitRunner.class)
public class HumanPlayerTest {
    private static final Integer VACANT_CELL_ENTERED_BY_HUMAN = 3;
    private static final Integer ZERO_INDEXED_VACANT_CELL = 2;

    private static final Integer ZERO_INDEXED_OCCUPIED_CELL = 1;
    @Mock private Prompt prompt;
    @Mock private Grid grid;

    private Player human;

    @Before
    public void setup() {
        human = new HumanPlayer(X, prompt);
    }

    @Test
    public void playerIsPromptedForNextMove() {
        when(prompt.readsInput()).thenReturn(VACANT_CELL_ENTERED_BY_HUMAN.toString());
        when(grid.isEmptyAt(ZERO_INDEXED_VACANT_CELL)).thenReturn(true);

        human.nextMoveOn(grid);

        verify(prompt).promptPlayerForNextMove();
    }

    @Test
    public void playerSpecifiesNextMoveThroughThePrompt() {
        when(prompt.readsInput()).thenReturn(VACANT_CELL_ENTERED_BY_HUMAN.toString());
        when(grid.isEmptyAt(2)).thenReturn(true);

        int indexOfNextMove = human.nextMoveOn(grid);

        verify(prompt).readsInput();
        assertThat(indexOfNextMove, is(equalTo(ZERO_INDEXED_VACANT_CELL)));
    }

    @Test
    public void repromptPlayerWhenTheySpecifyANonNumericInputForNextMove() {
        when(prompt.readsInput()).thenReturn("hello").thenReturn(VACANT_CELL_ENTERED_BY_HUMAN.toString());
        when(grid.isEmptyAt(2)).thenReturn(true);

        human.nextMoveOn(grid);

        verify(prompt, times(2)).promptPlayerForNextMove();
    }

    @Test
    public void repromptPlayerWhenTheySpecifyACellLargerThanGrid() {
        when(prompt.readsInput()).thenReturn("100").thenReturn(VACANT_CELL_ENTERED_BY_HUMAN.toString());
        when(grid.isEmptyAt(ZERO_INDEXED_VACANT_CELL)).thenReturn(true);

        human.nextMoveOn(grid);

        verify(prompt, times(2)).promptPlayerForNextMove();
    }

    @Test
    public void repromptPlayerWhenTheySpecifyACellSmallerThanTheGrid() {
        when(prompt.readsInput()).thenReturn("-50").thenReturn("-1").thenReturn(VACANT_CELL_ENTERED_BY_HUMAN.toString());
        when(grid.isEmptyAt(ZERO_INDEXED_VACANT_CELL)).thenReturn(true);

        human.nextMoveOn(grid);

        verify(prompt, times(3)).promptPlayerForNextMove();
    }

    @Test
    public void repromptPlayerWhenTheySpecifyACellThatIsAlreadyTaken() {
        when(prompt.readsInput()).thenReturn(ZERO_INDEXED_OCCUPIED_CELL.toString()).thenReturn(VACANT_CELL_ENTERED_BY_HUMAN.toString());
        when(grid.isEmptyAt(ZERO_INDEXED_OCCUPIED_CELL)).thenReturn(false);
        when(grid.isEmptyAt(ZERO_INDEXED_VACANT_CELL)).thenReturn(true);

        human.nextMoveOn(grid);

        verify(prompt, times(2)).promptPlayerForNextMove();
    }

    @Test
    public void returnPlayersSymbol() {
        assertThat(human.getSymbol(), is(equalTo(X)));
    }
}

commandlineprompt
0---------------
 private StringBuffer prints(Row row) {
        StringBuffer gridDisplay = new StringBuffer();
        gridDisplay.append(" | ");
        for (Cell cell : row.getCells()) {
            if (cell.getSymbol() == VACANT) {
                gridDisplay.append("(" + (cell.getOffset() + 1) + ")");
            } else {
                gridDisplay.append(" " + cell.getSymbol() + " ");
            }
            gridDisplay.append(" | ");
        }

        return gridDisplay.append("\n");
    }  

and test updated to be +1.
