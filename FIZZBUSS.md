fIZZBUSSTEST

private String[] drinkingGame = new String[100];

	@Before
	public void setup() {
		for (int index = 0; index < 100; index++) {
			drinkingGame[index] = Integer.toString(index);
		}
		printOutDrinkingGame();
	}

	@Test
	public void shouldPrintFizzIfValueIsDivisibleBy3() {
		drinkingGame = setWordsInArraySlotThatDivideBy(3, "Fizz");

		for (int indexIsDivisibleBy3 = 3; indexIsDivisibleBy3 < 100; indexIsDivisibleBy3 = indexIsDivisibleBy3 + 3) {
			assertThat(drinkingGame[indexIsDivisibleBy3], is("Fizz"));
		}
		printOutDrinkingGame();
	}

	@Test
	public void shouldPrintWhizzIfValueIsDivisibleBy5() {
		drinkingGame = setWordsInArraySlotThatDivideBy(5, "Whizz");

		for (int indexIsDivisibleBy5 = 5; indexIsDivisibleBy5 < 100; indexIsDivisibleBy5 = indexIsDivisibleBy5 + 5) {
			assertThat(drinkingGame[indexIsDivisibleBy5], is("Whizz"));
		}
		printOutDrinkingGame();
	}

	@Test
	public void shouldPrintFizzForEntriesDivisibleBy3OnlyAndWhizzForThoseDivisibleBy5OnlyAndFizzWhizzForBoth() {
		drinkingGame = setWordsInArraySlotThatDivideBy(3, "Fizz");
		drinkingGame = setWordsInArraySlotThatDivideBy(5, "Whizz");

		for (int index = 0; index < 100; index = index + 1) {

			String entry = drinkingGame[index];
			if (index % 3 == 0 && index % 5 == 0) {
				assertThat(entry, is("FizzWhizz"));
			} else if (index % 3 == 0) {
				assertThat(entry, is("Fizz"));
			} else if (index % 5 == 0) {
				assertThat(entry, is("Whizz"));
			} else {
				assertThat(valueOf(entry) < 100, is(true));
			}
		}
		printOutDrinkingGame();
	}

	private void printOutDrinkingGame() {
		for (int index = 0; index < 100; index++) {
			System.out
					.println("key: " + index + " val: " + drinkingGame[index]);
		}
	}

	private String[] setWordsInArraySlotThatDivideBy(int interval, String value) {
		for (int index = 0; index < 100; index++) {
			if (isDivisibleBy(interval, index)) {
				if (drinkingGame[index].contains("Fizz")) {
					drinkingGame[index] = drinkingGame[index].concat(value);
				} else {
					drinkingGame[index] = value;
				}
			}
		}
		return drinkingGame;
	}

	private boolean isDivisibleBy(int number, int index) {
		if (index % number == 0) {
			return true;
		}
		return false;

	}
