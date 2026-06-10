# ✅ Todo App - Week 4 Project

A simple, responsive Todo List application built with **vanilla JavaScript** and **Tailwind CSS**.

## 🚀 Features

| Feature | Description |
|---------|-------------|
| ✅ Add Tasks | Type a task and click "Add" or press Enter |
| ✅ Delete Tasks | Remove individual tasks with ✗ button |
| ✅ Clear All | Delete all tasks with confirmation |
| ✅ Responsive | Works perfectly on mobile, tablet, and desktop |
| ✅ Enter Key Support | Press Enter to add tasks faster |

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Structure |
| Tailwind CSS | Styling and responsive design |
| Vanilla JavaScript | Logic (add, delete, clear, render) |

## 📱 Responsive Design

| Device | Screen Width | Layout |
|--------|--------------|--------|
| 📱 Mobile | < 640px | Stacked layout, full-width buttons |
| 📟 Tablet | 640px - 768px | Side-by-side input and button |
| 💻 Desktop | > 768px | Centered card, comfortable spacing |

## 📁 Project Structure
todo-app/
│
├── todo-responsive.html # Main application file
└── README.md # Project documentation


## 🎯 What I Learned

### JavaScript Concepts

javascript
// Arrays - storing tasks
let tasks = [];

// Array methods
tasks.push("New task")      // Add to array
tasks.splice(index, 1)      // Remove from array

// DOM Manipulation
document.createElement('li')
element.innerHTML = '...'
element.appendChild(child)

// Event Handling
button.addEventListener('click', function)
input.addEventListener('keypress', function)

Tailwind CSS Concepts
/* Responsive Classes */
flex-col sm:flex-row      /* Stack on mobile, row on tablet */
w-full sm:w-auto          /* Full width on mobile, auto on desktop */
break-words               /* Long text wraps properly */

🚀 How to Run Locally

Download or clone the repository
git clone https://github.com/nvn17kpa/todo-app.git

Open the file
cd week4-todo-app
open todo-responsive.html




