# Quiz CLI

An interactive command-line quiz game for practicing JavaScript, Node.js, and general programming concepts. Choose a category and quiz length, answer multiple-choice questions, and review your score and incorrect answers.

## Key features

- Three categories: JavaScript Basics, Node.js Fundamentals, and General Programming.
- Choose all questions, three questions, or five questions when the category has enough questions.
- Shuffled question order for each quiz.
- Immediate answer feedback and explanations when provided in the question data.
- Question progress display and a final score and percentage.
- Review of incorrect answers.
- Option to play again without restarting the application.
- Terminal styling using built-in ANSI escape codes.

Each category currently contains five questions. The three-question option takes the first three questions in that category’s data and then shuffles them; it does not randomly choose three from all five.

## Technology stack

- JavaScript running on Node.js.
- ES modules.
- JSON for category and question data.
- Node.js built-in modules: `node:fs/promises`, `node:path`, `node:url`, and `node:readline`.
- No external package dependencies.

## Project structure

```text
.
├── README.md
└── test-app/
    ├── data/
    │   └── questions.json
    ├── src/
    │   ├── colors.js
    │   ├── input.js
    │   └── quiz.js
    ├── index.js
    └── package.json
```

| Path | Responsibility |
| --- | --- |
| `test-app/package.json` | Application metadata, ES module setting, Node.js requirement, and npm scripts. |
| `test-app/index.js` | Entry point. Loads quiz data, runs the interactive category and question-count menus, manages the quiz/replay loop, and handles errors. |
| `test-app/data/questions.json` | Category definitions and question content, including answer indexes and optional explanations. |
| `test-app/src/quiz.js` | Quiz state, question shuffling, answer evaluation, progress display, scoring, and incorrect-answer review. |
| `test-app/src/input.js` | Readline interface and prompts for selections, replay confirmation, and continuing. |
| `test-app/src/colors.js` | Terminal text styling using ANSI escape codes. |

## Prerequisites

- Node.js 18 or newer.
- A terminal that supports interactive command-line input.

Check your Node.js version:

```sh
node --version
```

## Installation and setup

Run the application commands from the `test-app/` directory:

```sh
cd test-app
```

No dependency installation is needed: the application uses only Node.js built-in modules.

## Environment configuration

No environment variables or separate environment configuration files are identified in the project.

## Running the application

From `test-app/`, start the quiz with:

```sh
npm start
```

Alternatively, run the entry point directly:

```sh
node index.js
```

The application prompts you to choose a category and question count. Enter the number corresponding to an option, then enter the number of your answer for each question. After the quiz, review your score and any incorrect answers. When asked whether you want to play again, enter `y` or `n`.

## Quiz data

Quiz content is loaded from `test-app/data/questions.json`. It currently defines:

- **JavaScript Basics** — JavaScript syntax and behavior.
- **Node.js Fundamentals** — Node.js concepts and tools.
- **General Programming** — programming concepts and terminology.

Each category currently contains five questions. A question has a prompt, an array of answer options, the zero-based index of the correct option, and optionally an explanation. For example:

```json
{
  "question": "What keyword is used to declare a constant in JavaScript?",
  "options": ["var", "let", "const", "define"],
  "answer": 2,
  "explanation": "The 'const' keyword declares a block-scoped constant that cannot be reassigned."
}
```

To add or change quiz content, edit the JSON file and follow its existing category and question structure. The `answer` value must be a zero-based index into the `options` array.

## Dependencies and scripts

The package is configured as an ES-module project with `"type": "module"` and requires Node.js `>=18.0.0`. It declares no external package dependencies.

| Command | Script | Description |
| --- | --- | --- |
| `npm start` | `node index.js` | Starts the interactive quiz. |
| `npm test` | `node --test` | Invokes Node.js’s built-in test runner. |

## Testing

Run the configured test command from `test-app/`:

```sh
npm test
```

No test files were present in the inspected repository structure, so a project test suite was not identified.

## Build and deployment

No separate build or deployment process is defined in the inspected project files. Run the application directly with Node.js.

## Troubleshooting

- **Node.js version or syntax issue:** Confirm that Node.js 18 or newer is installed with `node --version`.
- **`package.json` or npm script not found:** Run the command from the `test-app/` directory.
- **Quiz data cannot be loaded:** Check that `test-app/data/questions.json` exists and contains valid JSON.
- **A menu choice is rejected:** Enter a number within the range shown by the prompt.
- **Colors or symbols display incorrectly:** The output uses ANSI escape codes and Unicode characters; rendering depends on terminal support.

## Known limitations

- Questions are stored locally in JSON; there is no remote data source or API.
- Each category currently contains five questions.
- The three-question option uses the first three questions in the category data before shuffling.
- The test script invokes Node.js’s test runner, but no test files were present in the inspected repository structure.
- No separate build or deployment process was identified.
- `package.json` declares the MIT license; no separate license file was present in the inspected file listing.

## Contributing

No contribution guidelines were present in the inspected repository files. When proposing changes, keep quiz data in the existing JSON structure and run the available `npm test` command from `test-app/`.

---

### Documentation validation

Inspected the repository’s `README.md`, `test-app/package.json`, `test-app/index.js`, `test-app/data/questions.json`, and all three files under `test-app/src/`. The repository listing contained only those files and directories.

Technologies identified: JavaScript, Node.js 18+, ES modules, JSON, and Node.js built-in modules. This README documents the verified setup, scripts, quiz behavior, data format, and module responsibilities. No files were unavailable in the inspected listing. No environment configuration, external dependencies, API, build/deployment process, or test files were identified.
