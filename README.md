# React Basics Learning Project

This repository contains my React learning journey. The goal of this project is to build a strong foundation in React by understanding the core concepts, practicing hands-on examples, and creating small components before moving to advanced topics such as state management, routing, performance optimization, testing, and full-stack applications.

## 🎯 Learning Objectives

* Understand how React works
* Learn component-based architecture
* Build reusable UI components
* Manage data and application state
* Handle user interactions
* Work with APIs
* Prepare for advanced React development

---

## 📚 Topics Covered

### 1. JavaScript Fundamentals for React

Before learning React, it is important to understand modern JavaScript:

* `let` and `const`
* Arrow Functions
* Template Literals
* Destructuring
* Spread Operator (`...`)
* Array Methods

  * `map()`
  * `filter()`
  * `find()`
  * `reduce()`
* Promises
* Async/Await
* Modules (`import` / `export`)
* Optional Chaining (`?.`)
* Nullish Coalescing (`??`)

---

### 2. React Fundamentals

* What is React?
* Creating a React Project with Vite
* JSX Syntax
* Rendering Elements
* React Components

  * Functional Components
* Component Composition
* React Fragments

---

### 3. Props

* Passing Data to Components
* Reusable Components
* Default Props
* Prop Drilling Basics

Example:

```jsx
function Welcome({ name }) {
  return <h1>Hello {name}</h1>;
}
```

---

### 4. State Management

* Introduction to State
* `useState`
* Updating State
* Managing Multiple State Values

Example:

```jsx
const [count, setCount] = useState(0);
```

---

### 5. Event Handling

* Button Click Events
* Form Events
* Input Handling
* Event Parameters

Example:

```jsx
<button onClick={handleClick}>Click Me</button>
```

---

### 6. Conditional Rendering

* `if` Statements
* Ternary Operators
* Logical AND (`&&`)

Example:

```jsx
{
  isLoggedIn ? <Dashboard /> : <Login />;
}
```

---

### 7. Lists and Keys

* Rendering Arrays
* Using `map()`
* React Keys
* Dynamic Lists

Example:

```jsx
{
  users.map(user => <li key={user.id}>{user.name}</li>);
}
```

---

### 8. Forms

* Controlled Components
* Handling User Input
* Form Submission
* Basic Validation

---

### 9. React Hooks

#### useState

* Manage Component State

#### useEffect

* Side Effects
* API Calls
* Dependency Arrays

Example:

```jsx
useEffect(() => {
  fetchData();
}, []);
```

---

### 10. Component Communication

* Parent to Child
* Child to Parent
* Lifting State Up

---

### 11. Styling React Applications

* CSS Files
* Inline Styles
* CSS Modules
* Basic Responsive Design

---

### 12. Working with APIs

* Fetch API
* Async/Await
* Loading States
* Error Handling

Example:

```jsx
const response = await fetch(url);
const data = await response.json();
```

---

### 13. Project Structure

```text
src/
│
├── components/
├── pages/
├── hooks/
├── services/
├── assets/
├── App.jsx
└── main.jsx
```

---

## 🛠 Practice Projects

To strengthen React fundamentals, build:

### Beginner

* Counter App
* To-Do List
* Calculator
* Weather App
* Digital Clock

### Intermediate

* Expense Tracker
* Movie Search App
* Notes App
* Product Catalog
* User Management Dashboard

---

## 🚀 Next Learning Path

After mastering the topics above, move to a separate advanced React project and learn:

* React Router
* Context API
* Custom Hooks
* Performance Optimization
* React Query / TanStack Query
* Authentication & Authorization
* Redux Toolkit
* Form Libraries
* Unit Testing
* TypeScript with React
* Next.js
* Server Components
* Full Stack React Applications

---

## 💡 Goal

The objective of this repository is not to build a production application but to gain a solid understanding of React fundamentals and modern JavaScript concepts that are required for professional React development.

Happy Learning! 🚀
