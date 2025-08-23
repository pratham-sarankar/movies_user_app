id: setup-codelab
summary: "This codelab will guide you through creating a React application with Vite and DaisyUI, from initial setup to running your first component."
categories: Web, React, Vite, DaisyUI
environments: Web
status: Published
author: Pratham Sarankar
feedback link: https://github.com/pratham-sarankar/movies_user_app

# Building a React App with Vite and DaisyUI

## Overview

In this codelab, you'll learn how to create a modern React application using **Vite** as the build tool and **DaisyUI** for beautiful UI components. You'll build a simple login page that demonstrates the power of these tools working together.

**What you'll learn:**

- How to set up a new React project with Vite
- How to integrate Tailwind CSS and DaisyUI using the latest approach
- How to configure the project for development
- How to run and build your application

**What you'll build:**

- A modern React application with Vite and DaisyUI integration
- Basic project structure ready for development
- Tailwind CSS and DaisyUI properly configured

**Prerequisites:**

- Basic knowledge of HTML, CSS, and JavaScript
- Node.js installed on your system (version 16 or higher)
- A code editor (VS Code recommended)

**Estimated time:** 30-45 minutes

## Setup

### Step 1: Create a new Vite project

First, let's create a new Vite project. Open your terminal and run:

```bash
npm create vite@latest movies_user_app -- --template react
cd movies_user_app
```

This command will:

- Create a new directory called `movies_user_app`
- Set up a React project with Vite
- Install basic dependencies

### Step 2: Install dependencies

Now let's install the project dependencies:

```bash
npm install
```

This will install all the packages defined in `package.json`, including:

- React and React DOM
- Vite build tool
- ESLint for code quality

### Step 3: Install Tailwind CSS and DaisyUI

Install Tailwind CSS and DaisyUI using the latest approach:

```bash
npm install tailwindcss@latest @tailwindcss/vite@latest daisyui@latest
```

### Step 4: Add Tailwind CSS to Vite config

Update your `vite.config.js` file to include the Tailwind CSS plugin:

```javascript:vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [
    react(),
    tailwindcss()
  ],
});
```

### Step 5: Configure Tailwind CSS and DaisyUI in CSS

Update your `src/index.css` file to include Tailwind CSS and DaisyUI:

```css:src/index.css
@import "tailwindcss";
@plugin "daisyui";
```

Now you can use daisyUI class names!

## Setting Up the Basic Application

### Step 6: Create a simple App component

Replace the contents of `src/App.jsx` with a basic structure:

```jsx:src/App.jsx
import React from "react";

export default function App() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 flex items-center justify-center">
      <div className="card w-96 bg-base-100 shadow-xl">
        <div className="card-body">
          <h2 className="card-title text-2xl font-bold text-center">Welcome to Your App!</h2>
          <p className="text-center text-gray-600">
            Your React + Vite + DaisyUI project is ready!
          </p>
          <div className="card-actions justify-center mt-4">
            <button className="btn btn-primary">Get Started</button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

### Step 7: Update the main entry point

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

## Running the Application

### Step 8: Start the development server

Now you can run your application! In your terminal, execute:

```bash
npm run dev
```

This will:

- Start the Vite development server
- Open your application in the browser (usually at `http://localhost:5173`)
- Enable hot module replacement for instant updates

### Step 9: View your application

Open your browser and navigate to the URL shown in your terminal (typically `http://localhost:5173`). You should see:

- A beautiful welcome card with a gradient background
- DaisyUI-styled components (card, button)
- Responsive design that works on all screen sizes
- Modern UI components with hover effects

## Testing DaisyUI Components

Now that your project is set up, you can test that DaisyUI is working correctly. The simple welcome card we created uses several DaisyUI classes:

- **Card**: `card`, `card-body`, `card-title`
- **Button**: `btn`, `btn-primary`
- **Layout**: `card-actions`

## Troubleshooting

### Common Issues

**Port already in use:**
If you get a port conflict, Vite will automatically suggest an alternative port.

**Dependencies not found:**
Make sure you've run `npm install` after adding new packages.

**DaisyUI components not styled:**
Ensure you've added the `@plugin "daisyui"` directive to your CSS file.

## Summary

Congratulations! You've successfully:

✅ Created a React application with Vite  
✅ Integrated Tailwind CSS using the latest @tailwindcss/vite approach  
✅ Added DaisyUI for beautiful UI components  
✅ Set up a basic project structure ready for development  
✅ Learned how to run your application

### What You've Learned

- **Vite**: A fast build tool for modern web development
- **Tailwind CSS**: Integration using the latest @tailwindcss/vite plugin
- **DaisyUI**: A component library that works seamlessly with Tailwind CSS
- **Project Setup**: How to configure a modern React development environment

### Next Steps

- Explore more DaisyUI components in their [documentation](https://daisyui.com/)
- Learn about Tailwind CSS utilities and customization
- Start building your application features
- Add more pages and implement routing
- Integrate with a backend API

Your React application is now ready for development! The combination of Vite, Tailwind CSS, and DaisyUI provides a powerful foundation for building modern, beautiful web applications.
