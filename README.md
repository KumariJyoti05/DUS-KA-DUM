🎮 DUS KA DUM – AI EDITION
A Survey Percentage Prediction Game Powered by Six AI Algorithms

Dus Ka Dum – AI Edition is an interactive, web-based survey prediction game inspired by the popular concept of guessing survey results. Players predict the percentage of people who answered "YES" to different survey questions and earn virtual rewards for accurate guesses.

The project combines an entertaining gaming experience with practical implementations of Artificial Intelligence algorithms, including A*, BFS, DFS, Constraint Satisfaction Problems (CSP), Bayesian reasoning, and Minimax with Alpha-Beta Pruning.

✨ Features
Single Player Mode: Challenge yourself with 10 survey questions.
Two Player Mode: Compete against another player using the same set of questions.
AI-Powered Question Selection: A* search algorithm selects questions while encouraging category variety.
Interactive Guessing: Predict percentages using a slider or numerical input (0–100%).
Reward System: Earn ₹1,00,000 for every correct answer.
Three AI Lifelines: Get hints, a second attempt, or alternative percentage ranges.
Bayesian AI Advice: Receive recommendations based on estimated correctness probability and remaining lifelines.
Minimax Decision Making: Analyze two-player scores using Minimax with Alpha-Beta Pruning.
Live AI Engine Panel: Explore algorithm activity during gameplay.
Results Dashboard: View final scores, correct answers, and winner information.
🧠 AI Algorithms Used

One of the main highlights of this project is the integration of six AI algorithms.

Algorithm	Application in the Game
A* Search	Selects questions while encouraging category diversity.
Breadth-First Search (BFS)	Generates percentage range hints for the Dum Laga lifeline.
Depth-First Search (DFS)	Generates a guided second-chance hint.
Constraint Satisfaction Problem (CSP)	Generates two alternative percentage ranges for the Flip lifeline.
Bayesian Reasoning	Estimates answer probability and recommends whether to use a lifeline.
Minimax with Alpha-Beta Pruning	Evaluates possible score outcomes in two-player mode.
🎯 Lifelines
DUM LAGA (BFS): Provides a helpful percentage range around the correct answer.
DOUBLE DHAMAKA (DFS): Offers a second attempt with directional guidance.
FLIP (CSP): Presents two alternative percentage ranges, one containing the correct answer.
AI ADVICE (Bayesian Reasoning): Suggests whether to guess immediately or use a lifeline.
🎲 How to Play
Open the application.
Select Single Player or Two Players.
A survey question will appear.
Predict the percentage of people who answered YES.
Enter a value between 0 and 100 using the slider or number input.
Submit your answer.
Your guess is considered correct if it falls within ±20 percentage points of the actual answer.
Earn ₹1,00,000 for every correct answer.
Complete all 10 questions and check your final results.

Maximum possible reward: ₹10,00,000 per player.

🛠️ Tech Stack

Backend

Python
Flask
Gunicorn

Frontend

HTML5
CSS3
JavaScript

Artificial Intelligence

A* Search
BFS
DFS
Constraint Satisfaction Problems
Bayesian Reasoning
Minimax Algorithm
Alpha-Beta Pruning

Other Technologies

Flask Sessions
REST APIs
JSON
📂 Project Structure
text
DUS-KA-DUM/
│
├── app.py                  # Flask backend and AI algorithms
│
├── requirements.txt        # Python dependencies
│
├── Procfile                # Deployment configuration
│
├── static/
│   ├── css/
│   │   └── style.css       # Application styling
│   │
│   └── js/
│       └── game.js         # Frontend game logic
│
├── templates/
│   └── index.html          # Main application interface
│
└── README.md               # Project documentation

⚙️ Installation and Setup

Follow these steps to run the project locally.

1. Clone the Repository
bash
git clone https://github.com/KumariJyoti05/DUS-KA-DUM.git

2. Navigate to the Project Directory
bash
cd DUS-KA-DUM

3. Create a Virtual Environment
bash
python -m venv venv


Activate the environment:

Windows:

bash
venv\Scripts\activate


Linux / macOS:

bash
source venv/bin/activate

4. Install Dependencies
bash
pip install -r requirements.txt

5. Run the Application
bash
python app.py

6. Open in Your Browser

Visit:

text
http://127.0.0.1:5000


Enjoy playing Dus Ka Dum!

🔌 API Endpoints

The Flask backend provides the following endpoints:

Method	Endpoint	Description
GET	/	Loads the home page.
POST	/api/new_game	Starts a new game.
GET	/api/question	Retrieves the current question.
POST	/api/answer	Submits and evaluates an answer.
GET	/api/results	Retrieves final game results.
POST	/api/lifeline/dum	Activates the BFS lifeline.
POST	/api/lifeline/double	Activates the second-attempt lifeline.
POST	/api/lifeline/flip	Activates the CSP lifeline.
POST	/api/second_chance	Generates a DFS-based hint.
GET	/api/bayes	Retrieves Bayesian AI advice.
🎓 Learning Outcomes

This project demonstrates how theoretical Artificial Intelligence concepts can be integrated into a practical, interactive application.

Through this project, we explore:

Implementation of classical AI search algorithms.
Application of heuristic-based question selection.
State-space exploration using BFS and DFS.
Constraint-based problem solving.
Probabilistic reasoning using Bayesian concepts.
Competitive decision-making using Minimax.
Backend development and REST API integration using Flask.
Interactive frontend development using HTML, CSS, and JavaScript.
🚀 Future Enhancements
Add a database to store player profiles and scores.
Introduce multiplayer gameplay over the internet.
Add more survey questions and categories.
Implement difficulty levels.
Add a global leaderboard.
Improve AI predictions using real survey datasets.
Introduce animations and sound effects.
🤝 Contributing

Contributions are welcome!

Fork this repository.
Create a new branch:
bash
git checkout -b feature/your-feature

Make your changes.
Commit your changes:
bash
git commit -m "Add your feature"

Push your branch:
bash
git push origin feature/your-feature

Open a Pull Request.
👩‍💻 Author

Kumari Jyoti

GitHub: @KumariJyoti05

📜 License

This project is available for educational and learning purposes. Add a LICENSE file to the repository to specify the terms under which others may use, modify, and distribute the project.

⭐ If you find this project interesting, consider giving the repository a star!

Made with ❤️, Python, and Artificial Intelligence.
