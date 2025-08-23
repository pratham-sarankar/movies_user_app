id: routing-codelab
summary: "This codelab will guide you through setting up routing in your React application using react-router-dom, creating a multi-page application with proper navigation."
categories: Web, React, Routing, React Router
environments: Web
status: Published
author: Pratham Sarankar
feedback link: https://github.com/pratham-sarankar/movies_user_app

# Setting Up Routing with React Router DOM

## Overview

In this codelab, you'll learn how to set up routing in your React application using **react-router-dom**. You'll create a multi-page application with three pages: Login, Register, and Home, and implement proper navigation between them.

**What you'll learn:**

- How to install and configure react-router-dom
- How to set up route definitions
- How to create navigation between pages
- How to structure your application for routing

**What you'll build:**

- A React application with proper routing setup
- Three page components (Login, Register, Home)
- Navigation between pages using React Router
- A clean routing structure ready for development

**Prerequisites:**

- Completed the setup-codelab or have a React + Vite project ready
- Basic knowledge of React components and JSX
- Understanding of the previous codelab concepts

**Estimated time:** 20-30 minutes

## Setup

### Step 1: Install react-router-dom

First, let's install the routing library. In your project directory, run:

```bash
npm install react-router-dom
```

This will add react-router-dom to your project dependencies.

### Step 2: Create page components

Let's create the three page components. First, create a `pages` directory in your `src` folder:

```bash
mkdir src/pages
```

Now create the three page components:

**Login Page** (`src/pages/Login.jsx`):

```jsx:src/pages/Login.jsx
import React from "react";

export default function Login() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 flex items-center justify-center">
      <div className="card w-96 bg-base-100 shadow-xl">
        <div className="card-body">
          <h2 className="card-title text-2xl font-bold text-center">Login</h2>
          <p className="text-center text-gray-600">
            Welcome back! Please sign in to your account.
          </p>
          <div className="card-actions justify-center mt-4">
            <button className="btn btn-primary">Sign In</button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

**Register Page** (`src/pages/Register.jsx`):

```jsx:src/pages/Register.jsx
import React from "react";

export default function Register() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-green-50 to-emerald-100 flex items-center justify-center">
      <div className="card w-96 bg-base-100 shadow-xl">
        <div className="card-body">
          <h2 className="card-title text-2xl font-bold text-center">Register</h2>
          <p className="text-center text-gray-600">
            Create a new account to get started.
          </p>
          <div className="card-actions justify-center mt-4">
            <button className="btn btn-success">Create Account</button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

**Home Page** (`src/pages/Home.jsx`):

```jsx:src/pages/Home.jsx
import React from "react";
import { useNavigate } from "react-router-dom";

export default function Home() {
  const navigate = useNavigate();

  const handleLoginClick = () => {
    navigate("/login");
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-purple-50 to-pink-100">
      <div className="container mx-auto px-4 py-8">
        <h1 className="text-4xl font-bold text-center mb-8">Welcome Home!</h1>
        <p className="text-center text-gray-600 text-lg mb-8">
          This is your home page. You've successfully set up routing!
        </p>
        <div className="text-center">
          <button
            className="btn btn-primary btn-lg"
            onClick={handleLoginClick}
          >
            Login
          </button>
        </div>
      </div>
    </div>
  );
}
```

### Step 3: Set up the router configuration

Now let's update your main `App.jsx` to include the router setup. The router will be at the root level, and each page will be completely separate:

```jsx:src/App.jsx
import React from "react";
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
import Login from "./pages/Login";
import Register from "./pages/Register";
import Home from "./pages/Home";

export default function App() {
  return (
    <Router>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/login" element={<Login />} />
        <Route path="/register" element={<Register />} />
      </Routes>
    </Router>
  );
}
```

### Step 4: Update the main entry point

Make sure your `src/main.jsx` file looks like this:

```jsx:src/main.jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
```

## Testing the Routing

### Step 5: Start the development server

Run your application to test the routing:

```bash
npm run dev
```

### Step 6: Test navigation

Open your browser and navigate to `http://localhost:5173`. You should see:

- The Home page displayed by default with a welcome message
- A Login button in the center of the page
- Clicking the Login button should take you to the Login page
- Each page has a different background color to distinguish them
- No persistent navigation header - each page is completely separate

## Understanding the Routing Structure

### How it works:

1. **Router Setup**: The `BrowserRouter` wraps your entire application
2. **Routes**: The `Routes` component contains all your route definitions
3. **Route**: Each `Route` maps a path to a component
4. **Navigation**: The `useNavigate` hook provides programmatic navigation between routes

### Route Definitions:

- **`/`** → Home component (default route)
- **`/login`** → Login component
- **`/register`** → Register component

### Navigation Components:

- **`useNavigate`**: Hook for programmatic navigation (used for button clicks and form submissions)
- **`useParams`**: Hook for accessing route parameters
- **`useLocation`**: Hook for accessing current location information

## Adding Programmatic Navigation

### Step 7: Enhance the Login page with navigation

Let's add some functionality to the Login page to demonstrate programmatic navigation:

```jsx:src/pages/Login.jsx
import React from "react";
import { useNavigate } from "react-router-dom";

export default function Login() {
  const navigate = useNavigate();

  const handleLogin = () => {
    // Simulate login process
    console.log("Logging in...");
    // Navigate to home page after successful login
    navigate("/");
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 flex items-center justify-center">
      <div className="card w-96 bg-base-100 shadow-xl">
        <div className="card-body">
          <h2 className="card-title text-2xl font-bold text-center">Login</h2>
          <p className="text-center text-gray-600">
            Welcome back! Please sign in to your account.
          </p>
          <div className="card-actions justify-center mt-4">
            <button className="btn btn-primary" onClick={handleLogin}>
              Sign In
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

### Step 8: Enhance the Register page with navigation

Similarly, let's add navigation to the Register page:

```jsx:src/pages/Register.jsx
import React from "react";
import { useNavigate } from "react-router-dom";

export default function Register() {
  const navigate = useNavigate();

  const handleRegister = () => {
    // Simulate registration process
    console.log("Creating account...");
    // Navigate to login page after successful registration
    navigate("/login");
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-green-50 to-emerald-100 flex items-center justify-center">
      <div className="card w-96 bg-base-100 shadow-xl">
        <div className="card-body">
          <h2 className="card-title text-2xl font-bold text-center">Register</h2>
          <p className="text-center text-gray-600">
            Create a new account to get started.
          </p>
          <div className="card-actions justify-center mt-4">
            <button className="btn btn-success" onClick={handleRegister}>
              Create Account
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

## Troubleshooting

### Common Issues

**Routes not working:**

- Make sure you've wrapped your app with `BrowserRouter`
- Check that all imports are correct
- Verify that the route paths match exactly

**Navigation not updating:**

- Ensure you're using `Link` components from react-router-dom
- Check that the `Routes` component is properly configured

**Page not found errors:**

- Verify that all route paths are correctly defined
- Make sure component imports are working

## Summary

Congratulations! You've successfully:

✅ Set up React Router DOM in your application  
✅ Created three page components (Login, Register, Home)  
✅ Implemented proper routing between pages  
✅ Added programmatic navigation with buttons  
✅ Learned about clean, separate page routing

### What You've Learned

- **React Router DOM**: A powerful routing library for React applications
- **Route Configuration**: How to define routes and map them to components
- **Programmatic Navigation**: Using the `useNavigate` hook for button-based navigation
- **Clean Page Structure**: How to create separate, independent pages without nested navigation

### Next Steps

- Add more pages to your application
- Implement protected routes (authentication)
- Add route parameters for dynamic content
- Create nested routes for complex layouts
- Add route guards and error handling
- Implement breadcrumb navigation

Your React application now has a solid routing foundation! You can easily add more pages and implement complex navigation patterns as your application grows.

## Additional Resources

- [React Router Documentation](https://reactrouter.com/)
- [React Router Tutorial](https://reactrouter.com/en/main/start/tutorial)
- [Advanced Routing Patterns](https://reactrouter.com/en/main/start/concepts)
