# Quiz Board

A game-show review game for the classroom: categories across the top, point values down each column, Daily Doubles and a Final Round. Paste a board, press **Play**, and project it.

It is one web page (`index.html`). It needs no accounts and no internet once it has loaded, and it keeps nothing about students. Boards and scores stay in the browser on the computer you play on.

## 1. Put it online with GitHub Pages

1. In this repository on GitHub, open **Settings**, then **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set the branch to **`main`** and the folder to **`/ (root)`**, then press **Save**.
4. Wait a minute or two, then refresh the page. GitHub shows the site link at the top.

On a free GitHub account the repository has to be **public**, so anyone can see the site and the files in it. Don't put anything private in this repository, such as student names.

## 2. Your link

```
https://<username>.github.io/<repo>/
```

Replace `<username>` with your GitHub user name and `<repo>` with this repository's name. Bookmark it on the classroom computer.

## 3. Make a board

1. On the start screen, press **AI instructions**.
2. Type the topic (or paste the text the class read), the grade, how many categories and clues, and the team names.
3. Press **Copy prompt**, paste it into any AI chatbot, and copy the board it writes back.
4. Paste the board into the big box on the start screen and press **Play**.

If something in the board is off, Quiz Board lists the lines to fix, like `Line 14: a clue needs a question and an answer separated by |`. Click a line number to jump to it.

You can also build a board by hand: press **Open in editor**, fill in the boxes, then press **Play this board** or **Download .txt** to keep a copy. **Load example** shows a small finished board.

### The board format

```
TITLE: Our Solar System
TEAMS: Team A, Team B

CATEGORY: Planets
100 | This planet is closest to the Sun. | What is Mercury?
200 | This planet is the largest in our solar system. | What is Jupiter?
*300 | This planet is called the Red Planet. | What is Mars?

CATEGORY: The Moon
100 | The Moon travels around this planet. | What is Earth?

FINAL: Stars | This is the star closest to Earth. | What is the Sun?
```

- `TITLE` and `TEAMS` are optional. Use 2 to 4 teams.
- Use 1 to 6 categories, with 1 to 6 clues in each.
- Each clue is `value | clue | answer`. Values are optional; without them the rows count 100, 200, 300 and so on.
- A `*` before a value makes that clue a Daily Double.
- `FINAL` is optional and adds a Final Round.
- Blank lines and lines that start with `#` are skipped.

### From a spreadsheet

Make columns **Category, Value, Clue, Answer, Daily Double** (type `yes` for a Daily Double, or leave it blank). Select the cells in Google Sheets or Excel, copy, and paste into the box. A saved `.csv` file works too. To add a title, teams or a Final Round, add rows whose first cell is `TITLE: ...`, `TEAMS: ...` or `FINAL: Stars` (with the clue and answer in their usual columns).

## 4. If github.io is blocked at school

1. Open `index.html` in this repository, press the **Download raw file** button, and save it to a USB drive or the computer.
2. Double-click the file. It opens in the browser and works without the internet.

## Playing

- Click a tile to show its clue. Press **Show answer** (or Space or Enter).
- Mark each team **+** or **−**, then press **Done**. Press **No one** if nobody got it. The tile goes dark.
- **Esc** goes back to the board. If the answer wasn't shown yet, the tile stays open.
- Daily Double: pick the team, type the wager (up to the team's score or the board's top value, whichever is higher), then show the clue.
- Final Round: press **Final** on the board, show the category, type each team's wager, show the clue, show the answer, then mark each team right or wrong.
- Click a team at the bottom to rename it or fix its score. **Undo** takes back the last score.
- **Full screen** fills the projector. In Chrome, hold Esc to leave full screen.
- The game saves itself in the browser, so a reload picks up where you left off. **New game** resets the scores and tiles.
