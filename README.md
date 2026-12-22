# Mastery

**A learning app for Python where every answer decides what comes next, and every mistake gets a reason.**

Mastery is a project by [@yashk3105](https://github.com/yashk3105). It teaches Python and problem solving through short lessons, a notebook that runs in the browser, and practice that adapts to what I get right and wrong.

**This is my personal project.** It isn't connected to, sponsored by or endorsed by any employer, past or present.

## Objective

Most practice tools ask everyone the same questions in the same order. Mastery is built around three ideas:

- **Ask what will teach the most now.** Questions are picked so that about 3 in 4 go right: hard enough to teach, not so hard that it discourages.
- **Explain the mistake, not just the answer.** Each wrong option stands for a common misunderstanding and gets its own explanation.
- **Use AI only where it helps.** Choosing questions, checking code and measuring progress are ordinary code. Claude is a coach that answers only when asked.

Built with AI coding agents; I set the requirements, made the design decisions and reviewed the results.

The source code is private. This page covers the design and the engineering. **A walkthrough is available on request** through my [GitHub profile](https://github.com/yashk3105).

| Stack | |
|---|---|
| **Frontend** | Next.js 16, React 19, TypeScript, Tailwind CSS, CodeMirror 6 |
| **Python in the browser** | Pyodide (WebAssembly), in a sealed frame |
| **Backend** | Python, FastAPI, PostgreSQL |
| **Coach** | Claude, with a daily token limit |
| **Tests** | 140 on the server side, all passing, plus browser checks of the main flows |

## Screenshots

*All screenshots use made-up sample data. The numbers in them are not results. Navigation is left out.*

### Practice that adapts

A wrong answer says what was misunderstood. The same idea returns a few questions later with other values, and the topic's level changes at once.

![A practice question about copying a list. The chosen answer is marked, the right one is shown, and a note explains that a slice makes a real copy](images/practice.png)

### A notebook that checks the work

The code runs in the browser. A failed check shows the input, what was expected and what came back.

![A notebook in dark mode with a five-line function. Two of four tests passed, and the first failing one shows expected and actual results](images/problem.png)

## Hard problems and how I solved them

### 1. Choosing the next question without a black box

- For each topic the app keeps one number: how well it is known. A right answer raises it, a wrong one lowers it, and a surprise moves it more.
- That number gives the chance of a right answer now, which decides the topic, the level and what to read next.
- Nothing is stored as a score. Each request replays all answers in order, so a better rule applies to the whole history at once.
- After three misses in a row the topic rests, and the app sends me back to the lesson.
- After 20 answers it shows how well its predictions matched, so the model is judged too.

### 2. Running a learner's code safely

- Python runs in a sandboxed frame that can't reach my files, the app's data or the internet.
- The Python files are downloaded once and checked by hash. After that, lessons work offline.

### 3. Content that can't be wrong quietly

- Lessons, questions and solutions are built by a script that runs every example and compares it with the marked answer. One mismatch stops the build.
- Practice comes from 219 question variants of 73 kinds, so a returning idea has new values.

### 4. Changing it without breaking it

- A new version is built beside the running one, previewed, and swapped in only when I say so.
- Tests use throwaway databases, never the real one.

## Limits

- One learner so far: me. I can't yet say how well it works for others.
- The estimates are about single questions. They don't predict an exam result.

## Contact

For a walkthrough or questions, see my GitHub profile: [@yashk3105](https://github.com/yashk3105).
