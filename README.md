# Bulls and Cows

Guess four distinct digits from 1 to 9. A bull is a correct digit in the right position. A cow is a correct digit in a different position. For a secret of `1234`, the guess `4836` earns one bull and one cow.

This Java exercise separates [scoring](src/service/BullsAndCowsLogic.java) from [game state](src/service/BullsAndCowsGame.java). The game shows past guesses after each turn and writes a text file to `history/` after a win.

## Play locally

From the project root with JDK 25, run the following commands.

```sh
javac -encoding UTF-8 -d out -sourcepath src src/app/BullsAndCowsAppl.java
java -cp out app.BullsAndCowsAppl
```

Use a simple nickname and four distinct digits for each guess. The [10 JUnit tests](src/tests) cover scoring, move history and the win condition.
