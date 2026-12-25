<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./images/hero-phone.svg">
    <img alt="Mastery. Two example learners start with the same questions. One gets everything right and moves up to hard questions. The other gets only the easy ones and is brought back to them." src="./images/hero.svg" width="840">
  </picture>
</p>

<p align="center">
  <a href="https://yashk3105.github.io/mastery/"><strong>Try it live</strong></a>
  &nbsp;·&nbsp;
  <a href="#the-problem-it-solves">The problem it solves</a>
  &nbsp;·&nbsp;
  <a href="#see-it">See it</a>
  &nbsp;·&nbsp;
  <a href="#the-details">The details</a>
</p>

Mastery teaches engineers through short lessons, a notebook that runs in the browser, and practice that adapts. It began with Python and now also covers SQL and data, machine learning, AI engineering and system design. The two learners in the picture start with the same questions. Then their answers take them to different places.

[Answer a few questions yourself](https://yashk3105.github.io/mastery/) and watch what the app thinks you know, and why it asks the next one. Or let a perfect learner play, and then one who gets everything wrong.

**This is my personal project.** It isn't connected to, sponsored by or endorsed by any employer, past or present.

## The problem it solves

Most training gives everyone the same course in the same order. People who know the topic sit through it, people who don't get lost, and the report at the end says who finished, not who understood.

| What goes wrong | What it costs | What Mastery does |
|---|---|---|
| Everyone gets the same questions | Paid hours on things people already know | Picks each question for this learner, so that about 3 in 4 go right |
| "Wrong" is all the feedback there is | The same mistake again, later, in real work | Every wrong option stands for one misunderstanding and gets its own explanation |
| Finishing a course counts as knowing it | Nobody sees the gap until it matters | Shows how likely a right answer is, topic by topic, and checks its own predictions |
| AI answers everything | The learner stops thinking, and the bill grows with use | Ordinary code picks and checks. The AI coach answers only when asked, within a daily limit |

**Who it could help:** companies that train new engineers, and schools or bootcamps with mixed groups. I built it for my own learning.

## See it

### Watch it run

Any example can be played line by line, with every value drawn as it changes.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./images/watch-phone.svg">
    <img alt="A program goes line by line. a and b are two names for one list, so appending to b also changes a. c is a copy and stays as it was. It prints 3 2." src="./images/watch.svg" width="840">
  </picture>
</p>

*The two screens below use made-up sample data. The numbers in them are not results.*

### Practice that adapts

A wrong answer says what was misunderstood. The same idea returns a few questions later with other values, and the topic's level changes at once.

![A practice question about copying a list. The chosen answer is marked, the right one is shown, and a note explains that a slice makes a real copy](images/practice.png)

<details>
<summary><strong>A notebook that checks the work</strong>: the input, what was expected and what came back</summary>

The code runs in the browser. A failed check shows the input, what was expected and what came back.

![A notebook in dark mode with a five-line function. Two of four tests passed, and the first failing one shows expected and actual results](images/problem.png)

</details>

## The details

<details>
<summary><strong>Choosing the next question without a black box</strong>: one number for each topic, replayed from every answer</summary>

- For each topic the app keeps one number: how well it is known. A right answer raises it, a wrong one lowers it, and a surprise moves it more.
- That number gives the chance of a right answer now, which decides the topic, the level and what to read next.
- Nothing is stored as a score. Each request replays all answers in order, so a better rule applies to the whole history at once.
- The learner can say how sure they are before answering. Sure and wrong moves the number one and a half times as far, and another version of that question returns two questions later.
- After three misses in a row the topic rests, and the app sends me back to the lesson.
- After 20 answers it shows how well its predictions matched, so the model is judged too.

</details>

<details>
<summary><strong>Running a learner's code safely</strong>: a sandbox that reaches nothing</summary>

- Python runs in a sandboxed frame that can't reach my files, the app's data or the internet.
- The Python files are downloaded once and checked by hash. After that, lessons work offline.

</details>

<details>
<summary><strong>Content that can't be wrong quietly</strong>: every example is run before it is published</summary>

- Lessons, questions and solutions are built by a script that runs every example and compares it with the marked answer. One mismatch stops the build.
- Practice comes from 592 questions of 230 kinds, so a returning idea has new values. The app has 118 lessons.
- Concept Studio has 20 animated explanations that can be changed and broken, from hash maps and recursion to attention and retrieval.

</details>

<details>
<summary><strong>Changing it without breaking it</strong>: a new version runs beside the old one first</summary>

- A new version is built beside the running one, previewed, and swapped in only when I say so.
- Tests use throwaway databases, never the real one.

</details>

<details>
<summary><strong>Built with</strong>: Next.js, FastAPI, PostgreSQL, and Python in the browser</summary>

| | |
|---|---|
| **Frontend** | Next.js 16, React 19, TypeScript, Tailwind CSS, CodeMirror 6 |
| **Python in the browser** | Pyodide (WebAssembly), in a sealed frame |
| **Backend** | Python, FastAPI, PostgreSQL |
| **Coach** | An AI reviewer, with a daily token limit |
| **Tests** | Server tests, a test of every "Watch it run" example, and browser checks of the main flows, all on throwaway databases |

</details>

<details>
<summary><strong>How the live demo relates to the app</strong>: 36 of the app's questions, and the rule it started with</summary>

The demo page is a small JavaScript copy of the first rule that picked questions. When I made it, I compared it with the app's own rule on 4,000 choices in 250 random sessions, and every choice was the same. The app has grown since: it also counts how sure the learner was and how long an answer took, counts lessons and written programs, gives topics different weights, and waits days before it asks a known topic again.

</details>

Built with AI coding agents; I set the requirements, made the design decisions and reviewed the results. The source code is private. **A walkthrough is available on request** through my [GitHub profile](https://github.com/yashk3105).
