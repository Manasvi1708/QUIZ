# 🧠 Quiz Application

A simple and interactive web-based Quiz Application built using HTML, CSS, and JavaScript. Users can enter their name, attempt multiple-choice questions, receive instant feedback, and track their scores.

## 🚀 Project Overview

This project provides a beginner-friendly quiz experience with a clean interface and interactive question-answer functionality.

Users can enter their name to start the quiz, answer multiple-choice questions, and view their scores based on correct answers.

## ✨ Features

- 👤 **Player Name Entry** – Enter your name before starting the quiz.
- 📝 **Multiple-Choice Questions** – Answer questions with four available options.
- ⚡ **Instant Answer Feedback** – Correct and incorrect options are highlighted immediately.
- 📊 **Score Tracking** – Automatically calculates the score for correct answers.
- ➡️ **Question Navigation** – Move through questions using the Next button.
- 📂 **JSON-Based Questions** – Quiz questions and answers are stored separately in a JSON file.
- 🎨 **Simple User Interface** – Clean and user-friendly design.
- 💾 **Local Storage** – Stores the player's name using browser local storage.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and layout |
| JavaScript (ES6) | Quiz logic and interactivity |
| JSON | Question and answer storage |
| Local Storage | Storing player name |
| Toastify.js | Notification library |

## 📁 Project Structure

```text
QUIZ/
│
├── index.html       # Welcome page and player name input
├── welcome.js       # Player name handling
├── quiz.html        # Main quiz interface
├── quiz.js          # Quiz functionality and score calculation
├── quiz.json        # Questions, options and correct answers
└── README.md        # Project documentation
```

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Manasvi1708/QUIZ.git
```

### 2. Navigate to the Project Folder

```bash
cd QUIZ
```

### 3. Run the Application

Open the project folder in VS Code.

You can run the application using the **Live Server** extension:

1. Open `index.html`.
2. Right-click inside the editor.
3. Select **Open with Live Server**.
4. Enter your name and start the quiz.

**Note:** Run the application through a local development server so that the JSON question file can be fetched correctly.

## 🔄 Application Workflow

1. User opens the welcome page.
2. User enters their name.
3. The name is stored in browser Local Storage.
4. User is redirected to the quiz page.
5. Questions are loaded dynamically from `quiz.json`.
6. User selects an answer from the available options.
7. The application checks the selected answer.
8. Correct and incorrect options are highlighted.
9. The score is updated for correct answers.
10. User proceeds through the quiz until completion.

## 🧩 Key Concepts Implemented

- DOM Manipulation
- JavaScript Event Handling
- Arrow Functions
- Arrays and Objects
- Asynchronous JavaScript
- Fetch API
- JSON Data Handling
- Browser Local Storage
- Dynamic HTML Element Creation
- Conditional Logic

## 🔮 Future Enhancements

- Add a final result summary screen.
- Introduce a countdown timer.
- Add different quiz categories.
- Include difficulty levels.
- Add a question progress indicator.
- Implement a leaderboard.
- Improve mobile responsiveness.
- Add a restart quiz option.

## 👩‍💻 Author

**Manasvi Mahesh Gome**

Computer Engineering Student

GitHub: [@Manasvi1708](https://github.com/Manasvi1708)

## 📄 License

This project is developed for educational and learning purposes.
