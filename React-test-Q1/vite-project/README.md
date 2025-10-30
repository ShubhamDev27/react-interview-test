# Todo List (with Local Storage)

A small React app that allows you to add, delete and toggle todos. Todos are saved to `localStorage` so they persist across page reloads.

## Features
- Add todos
- Mark todo as completed (click the text)
- Delete todos
- Persists todos to `localStorage`

## Prerequisites
- Node.js (v14+) and npm installed
- Basic knowledge of React

## Project Structure 
vite-project/
├─ node_modules/
├─ public/
├─ src/
│  ├─ App.js
│  ├─ TodoApp.js
│  ├─ index.js
│  └─ main.jsx
|  ├─ index.css
├─ package.json
└─ README.md
```

## Step-by-step: Run locally

1. Create a new React app
bash
npx create-react-app vite-project
cd vite-todo


2. **Create `TodoApp.js` inside `src/`**
Paste this code into `src/TodoApp.js`

3. **Update `src/App.js`**
Replace with this to render the Todo app:
```javascript
import React from "react";
import TodoApp from "./TodoApp";

function App() {
  return (
    <div>
      <TodoApp />
    </div>
  );
}

export default App;
```

4. **Start the dev server**
```bash
npm install
npm run dev
```
Open `http://localhost:3000` in your browser.


