# 📝 Todo Application Using Context API

## 📌 Overview
This project is a simple Todo application built using React Context API.
It demonstrates how global state can be managed without props drilling
or lifting state across multiple components.

---

## 🎯 Objective
- Use Context API as a global state manager
- Avoid passing props between components
- Centralize all todo-related state and actions
- Understand shared state consumption

---

## 🧩 Application Structure

Todos.jsx  

 ├── AddTodo.jsx 
 
 ├── TodoList.jsx  
 
 │    └── TodoItem.jsx  

---

## 🗂 Folder Structure

src/

├── context/

│ └── TodoContext.js

├── components/

│ ├── Todos.jsx

│ ├── AddTodo.jsx

│ ├── TodoList.jsx

│ └── TodoItem.jsx

└── App.js


---

## 🧠 Context Details

### TodoContext manages:
- todos (array)
- addTodo(title)
- deleteTodo(id)

Each todo object:
{
id,
title
}

---

## 🔍 Component Responsibilities

### Todos.jsx
- Acts as Context Provider
- Stores todo state
- Defines add and delete functions

### AddTodo.jsx
- Adds new todos using context

### TodoList.jsx
- Reads todos from context
- Renders TodoItem components

### TodoItem.jsx
- Displays todo title
- Deletes todo using context

---

## ✅ Rules Followed
- No props drilling
- No local state for todos in child components
- Context API used for all data flow
- Clean component separation

---

## 🛠 Technologies Used
- React
- JavaScript
- Context API
- Hooks (useContext, useState)

---

## 🎓 Learning Outcomes
- Context API as a global state manager
- Shared data across components
- Preparation for Redux-like patterns
- Cleaner and scalable React architecture

---

⭐ Feel free to star this repository if you find it useful!
