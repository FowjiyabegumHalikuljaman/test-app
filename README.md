Quiz CLI

An interactive command-line quiz game for learning and reviewing JavaScript, Node.js, and general programming concepts. Choose a topic, answer multiple-choice questions, and review your score and any incorrect answers.

Key features

• Three quiz categories: JavaScript Basics, Node.js Fundamentals, and General Programming.
• Choose to answer all questions or select a supported quiz length.
• Questions are shuffled for each quiz.
• Immediate feedback, with explanations when provided in the question data.
• Progress indicator and end-of-quiz score.
• Review of incorrect answers.
• Optional replay without restarting the program.
• Colored terminal output using built-in ANSI escape codes.

Technology stack

• Node.js with ES modules.
• JavaScript for application logic.
• JSON for quiz questions and category data.
• Node.js built-in modules: node:fs/promises, node:path, node:url, and node:readline.

The application has no external package dependencies.

Prerequisites

• Node.js 18 or newer.
• A terminal capable of running interactive command-line programs.

Check your Node.js version:

node --version

Installation and setup

The Node.js application is in the repository’s test-app/ directory. Run its commands from that directory:

cd test-app

No dependency installation is required because the project uses only Node.js built-in modules. You can run npm install if desired to initialize npm metadata locally, but there are no external packages to install.

Running the application

From test-app/, start the quiz with:

npm start

The equivalent direct command is:

node index.js

The application displays a category menu. Enter the number beside your choice, then choose the number of questions when prompted. Enter answers by their displayed numbers. The game provides feedback after each response and shows your results when the quiz is complete.

When asked whether you want to play again, enter y to start another quiz or n to finish.

Application functionality and usage

The quiz data is loaded from data/questions.json when the program starts. Each category contains a name and a list of questions. A question includes its text, answer options, the zero-based index of the correct option, and optionally an explanation.

The available categories are:

Category	Topic
JavaScript Basics	JavaScript syntax and behavior
Node.js Fundamentals	Node.js concepts and tools
General Programming	Programming concepts and terminology

Each category currently contains five questions. The application offers all questions, three questions, or five questions where the category has enough questions. Selected questions are shuffled before they are presented. For the three-question option, the application takes the first three entries in the category data and then shuffles those questions.

During a quiz, the application displays a progress bar, question number, and answer choices. It reports whether each answer is correct, shows an explanation if the data provides one, and displays the final score and percentage at the end. Incorrect responses are listed for review.

To add or change quiz content, edit test-app/data/questions.json, following the existing category and question structure. The answer value is an index into the question’s options array, starting at 0.

Tests

The package.json defines this test command:

npm test

It runs Node.js’s built-in test runner using node --test. No test files were present in the inspected repository files, so there is no project test suite documented here.

Project directory structure

.
├── README.md
└── test-app/
    ├── package.json
    ├── index.js
    ├── data/
    │   └── questions.json
    └── src/
        ├── colors.js
        ├── input.js
        └── quiz.js

Path	Responsibility
README.md	Repository-level documentation.
test-app/package.json	Application metadata, Node.js version requirement, module type, and npm scripts.
test-app/index.js	Application entry point; loads quiz data, runs the interactive menu and quiz loop, and handles errors.
test-app/data/questions.json	Category definitions and question content.
test-app/src/input.js	Readline interface and reusable prompts for choices, confirmation, and continuing.
test-app/src/quiz.js	Quiz state, question shuffling, answer evaluation, progress display, and results summary.
test-app/src/colors.js	Terminal text styling using ANSI escape codes.

Dependencies and npm scripts

There are no external package dependencies. The application relies on Node.js built-in modules.

The package metadata declares the project as an ES-module package with "type": "module" and requires Node.js >=18.0.0.

Script	Command	Description
npm start	node index.js	Starts the interactive quiz.
npm test	node --test	Invokes the Node.js built-in test runner.

Troubleshooting

• Node.js version error or unsupported syntax: Verify that Node.js 18 or newer is installed with node --version.
• Cannot find package.json or npm script: Run npm start and npm test from the test-app/ directory.
• Quiz data cannot be loaded: Confirm that test-app/data/questions.json exists and contains valid JSON.
• A menu choice is rejected: Enter a number within the range shown by the prompt.
• Terminal colors or symbols appear incorrectly: The output uses ANSI escape codes and Unicode characters; display quality depends on terminal support.

Known limitations

• Questions are stored locally in a JSON file; there is no remote data source or API.
• Each category currently has five questions.
• The three-question option uses the first three questions in the category’s data before shuffling; it does not randomly sample three from the full category.
• The test script invokes Node.js’s test runner, but no test files were present in the inspected repository files.
• No separate build or deployment process is defined in the inspected project files.
• The package metadata declares the license as MIT; no separate license file was present in the inspected file listing.
