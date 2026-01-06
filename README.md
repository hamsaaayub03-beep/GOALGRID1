<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GoalGrid</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>GoalGrid 🌟</h1>
        <p>Visualize and track your goals!</p>
    </header>

   <main>
        <section class="goal-form">
            <h2>Add a New Goal</h2>
            <form id="goalForm">
                <input type="text" id="goalTitle" placeholder="Goal Title" required>
                <input type="date" id="goalDate" required>
                <select id="goalCategory">
                    <option value="Personal">Personal</option>
                    <option value="Academic">Academic</option>
                    <option value="Career">Career</option>
                    <option value="Fitness">Fitness</option>
                </select>
                <input type="text" id="goalImage" placeholder="Image URL (optional)">
                <button type="submit">Add Goal</button>
            </form>
        </section>

   <section class="goal-board">
            <h2>My Vision Board</h2>
            <div id="goalsContainer" class="goals-container">
                <!-- Goals will appear here -->
            </div>
        </section>
    </main>

  <script src="script.js"></script>
</body>
</html>/* Basic reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background-color: #f0f8ff;
    color: #333;
    line-height: 1.6;
}

header {
    text-align: center;
    padding: 20px;
    background-color: #4CAF50;
    color: white;
}

header h1 {
    margin-bottom: 5px;
}

main {
    padding: 20px;
    max-width: 900px;
    margin: auto;
}

.goal-form, .goal-board {
    margin-bottom: 30px;
    padding: 20px;
    background-color: #fff;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

.goal-form input, .goal-form select, .goal-form button {
    display: block;
    width: 100%;
    margin-bottom: 10px;
    padding: 10px;
    border-radius: 5px;
    border: 1px solid #ccc;
}

.goal-form button {
    background-color: #4CAF50;
    color: white;
    border: none;
    cursor: pointer;
}

.goal-form button:hover {
    background-color: #45a049;
}

.goals-container {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
}

.goal-card {
    background-color: #e0f7fa;
    padding: 15px;
    border-radius: 10px;
    width: calc(50% - 15px);
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    position: relative;
}

.goal-card img {
    width: 100%;
    max-height: 150px;
    object-fit: cover;
    border-radius: 5px;
    margin-bottom: 10px;
}

.goal-card h3 {
    margin-bottom: 5px;
}

.goal-card p {
    font-size: 0.9em;
    margin-bottom: 5px;
}

.progress-bar {
    height: 10px;
    background-color: #b2dfdb;
    border-radius: 5px;
    overflow: hidden;
    margin-top: 5px;
}

.progress-bar-inner {
    height: 100%;
    background-color: #00796b;
    width: 0%;
}

.delete-btn {
    position: absolute;
    top: 10px;
    right: 10px;
    background-color: #e57373;
    border: none;
    color: white;
    padding: 5px 8px;
    border-radius: 50%;
    cursor: pointer;
}// Get DOM elements
const goalForm = document.getElementById('goalForm');
const goalsContainer = document.getElementById('goalsContainer');

// Load goals from localStorage
let goals = JSON.parse(localStorage.getItem('goals')) || [];
displayGoals();

// Add new goal
goalForm.addEventListener('submit', (e) => {
    e.preventDefault();

   const title = document.getElementById('goalTitle').value;
    const date = document.getElementById('goalDate').value;
    const category = document.getElementById('goalCategory').value;
    const image = document.getElementById('goalImage').value;

   const newGoal = {
        id: Date.now(),
        title,
        date,
        category,
        image,
        progress: 0 // start at 0%
    };

   goals.push(newGoal);
    localStorage.setItem('goals', JSON.stringify(goals));

  goalForm.reset();
    displayGoals();
});

// Display goals on board
function displayGoals() {
    goalsContainer.innerHTML = '';
    goals.forEach(goal => {
        const card = document.createElement('div');
        card.classList.add('goal-card');

  card.innerHTML = `
        ${goal.image ? `<img src="${goal.image}" alt="${goal.title}">` : ''}
 <h3>${goal.title}</h3>
       <p>Category: ${goal.category}</p>
            <p>Target Date: ${goal.date}</p>
            <label>Progress: </label>
            <input type="range" min="0" max="100" value="${goal.progress}" class="progress-range">
            <div class="progress-bar">
                <div class="progress-bar-inner" style="width:${goal.progress}%"></div>
            </div>
            <button class="delete-btn">X</button>
        `;

    // Update progress dynamically
 const rangeInput = card.querySelector('.progress-range');
        const progressBarInner = card.querySelector('.progress-bar-inner');
        rangeInput.addEventListener('input', () => {
            goal.progress = rangeInput.value;
            progressBarInner.style.width = `${goal.progress}%`;
            localStorage.setItem('goals', JSON.stringify(goals));
        });

     // Delete goal
   const deleteBtn = card.querySelector('.delete-btn');
        deleteBtn.addEventListener('click', () => {
            goals = goals.filter(g => g.id !== goal.id);
            localStorage.setItem('goals', JSON.stringify(goals));
            displayGoals();
        });
goalsContainer.appendChild(card);
    });
}
