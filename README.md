# 📝 Interactive Quiz Application

An interactive web-based quiz application developed using HTML, CSS and JavaScript. The application allows users to enter their name, answer multiple-choice questions and track their scores through a simple and engaging interface.

## 🚀 Overview

The Interactive Quiz Application provides a simple platform for testing knowledge through multiple-choice questions.

Users enter their name before starting the quiz. Questions and answer options are loaded dynamically from a JSON file, and the application evaluates selected answers while updating the score.

## ✨ Features

- **Player Name Entry:** Users enter their name before starting.
- **Dynamic Questions:** Questions are loaded from an external JSON file.
- **Multiple-Choice Questions:** Each question provides multiple answer options.
- **Answer Validation:** Selected answers are checked against the correct answer.
- **Instant Feedback:** Correct and incorrect answers receive visual feedback.
- **Score Tracking:** The score is updated when the user selects a correct answer.
- **Next Question Navigation:** Users can move through the quiz questions.
- **Browser Storage:** Player name is stored using Local Storage.
- **Simple Interface:** Clean and easy-to-use web interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and layout |
| JavaScript | Quiz logic and interaction |
| JSON | Question and answer storage |
| Local Storage | Stores player name |
| Toastify.js | Notification library integration |

## 📂 Project Structure

```text
QUIZ/
│
├── index.html
├── quiz.html
├── quiz.js
├── quiz.json
├── welcome.js
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Modern web browser
- Visual Studio Code (recommended)
- Git
- Live Server extension (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/Manasvi1708/QUIZ.git
```

### 2. Navigate to the Project

```bash
cd QUIZ
```

### 3. Open the Project

Open the project folder in Visual Studio Code.

### 4. Start a Local Development Server

Because the application loads its question data using JavaScript `fetch()`, use a local development server rather than opening the HTML file directly.

Using the VS Code Live Server extension:

1. Open `index.html`.
2. Right-click the file.
3. Select **Open with Live Server**.
4. Open the local URL in your browser.

Alternatively, if Python is installed:

```bash
python -m http.server 5500
```

Then visit:

```text
http://localhost:5500
```

## 🎮 How to Use

1. Open the application in your browser.
2. Enter your name on the welcome page.
3. Click the Continue button.
4. The quiz page opens.
5. Read the displayed question.
6. Select one of the available options.
7. The application checks the selected answer.
8. Correct and incorrect options receive visual feedback.
9. Click Next to continue.
10. After the final question, the quiz displays the completion message.

## 🧠 Application Workflow

```text
       Start Application
              |
              v
       Enter Player Name
              |
              v
       Store Name in
        Local Storage
              |
              v
       Load Quiz Page
              |
              v
       Fetch Questions
        from quiz.json
              |
              v
       Display Question
              |
              v
       Select an Option
              |
              v
       Check Answer
              |
         +----+----+
         |         |
       Correct   Incorrect
         |         |
      Update     Show Visual
      Score      Feedback
         |         |
         +----+----+
              |
              v
        Next Question
              |
              v
          Quiz Over
```

## 📄 Question Data Format

Questions are maintained in `quiz.json`.

Each question contains:

- `question`: The question text.
- `options`: An array of available answer choices.
- `correct`: The index of the correct option.

Example:

```json
{
  "question": "What does HTML stand for?",
  "options": [
    "HyperText Markup Language",
    "Home Tool Markup Language",
    "Hyper Transfer Markup Language",
    "HyperText Machine Language"
  ],
  "correct": 0
}
```

## 📁 Main Files and Their Responsibilities

| File | Responsibility |
|---|---|
| `index.html` | Player name entry page |
| `welcome.js` | Stores the player's name and navigates to the quiz |
| `quiz.html` | Quiz interface |
| `quiz.js` | Loads questions, checks answers and updates scores |
| `quiz.json` | Stores questions, options and correct answers |

## 🔮 Future Enhancements

- Add different quiz categories.
- Add a countdown timer.
- Add a final result summary.
- Display total marks and percentage.
- Add a leaderboard.
- Add difficulty levels.
- Add question randomization.
- Improve mobile responsiveness.
- Save quiz results for future reference.

## 👩‍💻 Author

**Manasvi Mahesh Gome**

Computer Engineering Student

GitHub: [@Manasvi1708](https://github.com/Manasvi1708)

## 📄 License

Developed for educational and learning purposes.
