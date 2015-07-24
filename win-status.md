remove the game status or rename it: 

package tictactoe.grid.status;

import tictactoe.Symbol;
import tictactoe.grid.WinState;

import static tictactoe.Symbol.VACANT;
import static tictactoe.grid.WinState.NO_WIN;
import static tictactoe.grid.WinState.WIN;

public final class WinStatus {
	private WinState winState;
	private Symbol symbol;

	private WinStatus(WinState winState, Symbol symbol) {
		this.winState = winState;
		this.symbol = symbol;
	}

	public static WinStatus winFor(Symbol symbol) {
		return new WinStatus(WIN, symbol);
	}

	public static WinStatus noWin() {
		return new WinStatus(NO_WIN, VACANT);
	}

	public Symbol winningSymbol() {
		return symbol;
	}

	public boolean hasWinner() {
		return winState == WIN;
	}
}


then the State enum is renamed to and reduced to

public enum WinState {
    WIN, NO_WIN
}



package tictactoe.grid.status;

import org.junit.Test;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.is;
import static tictactoe.Symbol.X;
import static tictactoe.grid.status.WinStatus.noWin;
import static tictactoe.grid.status.WinStatus.winFor;

public class WinStatusTest {

    @Test
    public void returnsWinningDetails() {
        WinStatus winStatus = winFor(X);

        assertThat(winStatus.winningSymbol(), is(X));
        assertThat(winStatus.hasWinner(), is(true));
    }

    @Test
    public void indicatesNoWinner() {
        WinStatus winStatus = noWin();

        assertThat(winStatus.hasWinner(), is(false));
    }
}

