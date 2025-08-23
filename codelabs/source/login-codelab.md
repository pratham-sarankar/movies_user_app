id: login-codelab
summary: "This codelab will guide you through designing a login page, calling the login API, and handling user authentication in your React application."
categories: Web, React, Authentication, API
environments: Web
status: Published
author: Pratham Sarankar
feedback link: https://github.com/pratham-sarankar/movies_user_app

# Designing the Login Page and Calling the Login API

## Overview

In this codelab, you'll learn how to create a fully functional login page in your React application. You'll design the UI, handle user input, call a login API, manage the user's session using local storage, and protect routes.

**What you'll learn:**

- How to create a login form with input fields for email and password.
- How to read environment variables from a `.env` file in a Vite project.
- How to make a POST request to a login API.
- How to store authentication tokens and user data in local storage.
- How to redirect users after a successful login.
- How to create a protected route that only logged-in users can access.
- How to prevent logged-in users from accessing the login page.

**What you'll build:**

- A stylish and functional login page.
- A system for calling a login API and handling the response.
- A mechanism for storing user sessions.
- A protected home page and a public login page.

**Prerequisites:**

- Completed the `routing-codelab` or have a React project with `react-router-dom` set up.
- Basic knowledge of React hooks (`useState`, `useEffect`).
- Familiarity with making API requests (e.g., using `fetch` or `axios`).

**Estimated time:** 35-45 minutes

## Setup

### Step 1: Install Axios

We'll use `axios` to make API requests. It's a popular and easy-to-use library.

```bash
npm install axios
```

### Step 2: Update the Login Page

Let's update the `src/pages/Login.jsx` file with a complete login form.

```jsx:src/pages/Login.jsx
import React, { useState, useEffect } from "react";
import { useNavigate } from "react-router-dom";
import axios from "axios";

export default function Login() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const navigate = useNavigate();

  useEffect(() => {
    const token = localStorage.getItem("token");
    if (token) {
      navigate("/");
    }
  }, [navigate]);

  const handleLogin = async (e) => {
    e.preventDefault();
    try {
      const response = await axios.post(
        `${import.meta.env.VITE_API_URL}/auth/login`,
        {
          email,
          password,
        }
      );
      const { token, user } = response.data;
      localStorage.setItem("token", token);
      localStorage.setItem("user", JSON.stringify(user));
      navigate("/");
    } catch (error) {
      console.error("Login failed:", error);
      // You can add more specific error handling here, like showing a message to the user.
    }
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 flex items-center justify-center">
      <div className="card w-96 bg-base-100 shadow-xl">
        <div className="card-body">
          <h2 className="card-title text-2xl font-bold text-center">Login</h2>
          <p className="text-center text-gray-600">
            Welcome back! Please sign in to your account.
          </p>
          <form onSubmit={handleLogin}>
            <div className="form-control">
              <label className="label">
                <span className="label-text">Email</span>
              </label>
              <input
                type="email"
                placeholder="email"
                className="input input-bordered"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                required
              />
            </div>
            <div className="form-control">
              <label className="label">
                <span className="label-text">Password</span>
              </label>
              <input
                type="password"
                placeholder="password"
                className="input input-bordered"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
              />
            </div>
            <div className="form-control mt-6">
              <button className="btn btn-primary">Login</button>
            </div>
          </form>
        </div>
      </div>
    </div>
  );
}
```

### Step 3: Accessing Environment Variables

In Vite, environment variables from `.env` files are exposed on the `import.meta.env` object. We are using `import.meta.env.VITE_API_URL` to get the backend URL.

### Step 4: Update the Home Page

Let's modify the `src/pages/Home.jsx` to be a protected page. It will display user information and a logout button.

```jsx:src/pages/Home.jsx
import React, { useEffect, useState } from "react";
import { useNavigate } from "react-router-dom";

export default function Home() {
  const navigate = useNavigate();
  const [user, setUser] = useState(null);

  useEffect(() => {
    const storedUser = localStorage.getItem("user");
    const token = localStorage.getItem("token");

    if (!token || !storedUser) {
      navigate("/login");
    } else {
      setUser(JSON.parse(storedUser));
    }
  }, [navigate]);

  const handleLogout = () => {
    localStorage.removeItem("token");
    localStorage.removeItem("user");
    navigate("/login");
  };

  if (!user) {
    return null; // or a loading spinner
  }

  return (
    <div className="min-h-screen bg-gradient-to-br from-purple-50 to-pink-100">
      <div className="container mx-auto px-4 py-8">
        <h1 className="text-4xl font-bold text-center mb-8">
          Welcome, {user.name}!
        </h1>
        <p className="text-center text-gray-600 text-lg mb-8">
          You are logged in with the email: {user.email}
        </p>
        <div className="text-center">
          <button className="btn btn-primary btn-lg" onClick={handleLogout}>
            Logout
          </button>
        </div>
      </div>
    </div>
  );
}
```

## How It Works

1.  **Login Page (`Login.jsx`):**
    *   It uses the `useState` hook to manage the `email` and `password` fields.
    *   The `useEffect` hook checks if a token exists in `localStorage`. If it does, it redirects the already logged-in user to the home page (`/`).
    *   `handleLogin` is an `async` function that is called on form submission.
    *   It makes a `POST` request to the `/auth/login` endpoint using `axios`. The URL is constructed using the `VITE_API_URL` from the `.env` file.
    *   On a successful login, the `token` and `user` object from the response are stored in `localStorage`.
    *   The user is then redirected to the home page using `navigate("/")`.
    *   If the login fails, an error is logged to the console.

2.  **Home Page (`Home.jsx`):**
    *   This component now acts as a protected route.
    *   The `useEffect` hook checks for the presence of the `token` and `user` in `localStorage`.
    *   If they don't exist, it redirects the user to the `/login` page.
    *   If they do exist, the user's information is parsed and displayed.
    *   The `handleLogout` function removes the `token` and `user` from `localStorage` and redirects the user back to the login page.

## Testing the Application

### Step 5: Run the App

Start your development server if it's not already running:

```bash
npm run dev
```

### Step 6: Test the Login Flow

1.  Open your browser to `http://localhost:5173`. You should be redirected to the login page.
2.  Try to navigate to the home page directly (`/`). You should be redirected back to the login page.
3.  Enter the credentials:
    *   **Email:** `test@gmail.com`
    *   **Password:** `Test@123`
4.  Click the "Login" button.
5.  You should be redirected to the home page, where you'll see a welcome message with your name and email.
6.  Refresh the page. You should remain on the home page.
7.  Click the "Logout" button. You should be redirected back to the login page.
8.  Try to go to the home page again. You should be blocked and sent to the login page.
9.  Go to the login page. Since you are logged out, you should see the login form.

## Summary

Congratulations! You have successfully:

✅ Created a complete login form.
✅ Fetched API credentials from a `.env` file.
✅ Implemented an API call to a login endpoint.
✅ Handled user authentication and session management using `localStorage`.
✅ Created a protected home page.
✅ Prevented logged-in users from seeing the login page.

### Next Steps

- Implement a registration page and API call.
- Add more sophisticated error handling and display messages to the user.
- Use a state management library like Redux or Zustand to manage user authentication state.
- Create a more robust protected route component.
- Explore other authentication strategies like OAuth.
