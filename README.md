# To-Do List Application: Event Handling and Event Delegation

Week 5 assignment for **CS 2205: Web Programming** at the University of the People.

A to-do list page where a user can add, edit, remove, and complete tasks. The main idea practiced is **event delegation**: one click listener on the whole list handles every Edit button, Remove button, and checkbox, including tasks added later.

**Live demo:** https://swe-kileo.github.io/web-programming-unit5-todo-list/ *(after enabling GitHub Pages, see below)*

## Features

- **Add:** type a task and click **Add Task** or press Enter. Empty entries are rejected with a message.
- **Edit:** opens a prompt pre-filled with the current text. Cancel or a blank answer keeps the old text.
- **Remove:** deletes the task.
- **Complete:** ticking the checkbox adds a `completed` class, and CSS draws a line through the text.
- Task text is inserted with `textContent`, so typed text is never treated as HTML.
- The list starts with two sample tasks, matching the figure in the assignment.

## How event delegation works

```javascript
taskList.addEventListener("click", handleTaskListClick);

function handleTaskListClick(event) {
  const clickedElement = event.target;        // what was actually clicked
  const taskItem = clickedElement.parentElement;  // the <li> it belongs to

  if (clickedElement.classList.contains("edit-button")) {
    editTask(taskItem);
  } else if (clickedElement.classList.contains("remove-button")) {
    removeTask(taskItem);
  } else if (clickedElement.type === "checkbox") {
    updateCompletedState(taskItem, clickedElement.checked);
  }
}
```

Without delegation, every new task would need its own listeners.

## Technologies

HTML5, CSS3, and vanilla JavaScript in a single file. No libraries or build step.

## Run it

1. Clone the repo:
   ```bash
   git clone https://github.com/SWE-Kileo/web-programming-unit5-todo-list.git
   ```
2. Open `index.html` in any modern browser.

> Tasks are kept in memory only, so they reset when the page is refreshed.

## Project structure

```
.
├── index.html   # markup, styles, and script
├── .gitignore
└── README.md
```

## Author

Innocent Exaud Kileo, Computer Science, University of the People

## Publish with GitHub Pages (optional)

In the repository, go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. The live demo link above will work after a minute or two.
