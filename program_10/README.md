# Program 10: Multi-Page React Application using `react-router-dom`

Single Page Application (SPA) implementing client-side routing across **Home**, **About**, and **Contact** pages using `BrowserRouter`, `Routes`, `Route`, and `Link`.

---

## Step 1: Project Initialization & Dependency Installation

```bash
npx create-react-app program_10
cd program_10
npm install react-router-dom axios cors

Step 2: Page Components (src/pages/)
src/pages/Home.js
JavaScript

import React from 'react';

function Home() {
  return (
    <div>
      <h1>Home Page</h1>
      <p>Welcome to the homepage of our application!</p>
    </div>
  );
}

export default Home;

src/pages/About.js
JavaScript

import React from 'react';

function About() {
  return (
    <div>
      <h1>About Us</h1>
      <p>This is the about page, where you can learn more about us.</p>
    </div>
  );
}

export default About;

src/pages/Contact.js
JavaScript

import React from 'react';

function Contact() {
  return (
    <div>
      <h1>Contact Page</h1>
      <p>Get in touch with us through this contact page.</p>
    </div>
  );
}

export default Contact;

Step 3: Routing & Navigation (src/App.js)
JavaScript

import React from 'react';
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';
import Home from './pages/Home';
import About from './pages/About';
import Contact from './pages/Contact';
import './App.css';

function App() {
  return (
    <BrowserRouter>
      <div className="App">
        <nav>
          <ul>
            <li>
              <Link to="/">Home</Link>
            </li>
            <li>
              <Link to="/about">About</Link>
            </li>
            <li>
              <Link to="/contact">Contact</Link>
            </li>
          </ul>
        </nav>

        <main>
          <Routes>
            <Route path="/" element={<Home/>} />
            <Route path="/about" element={<About/>} />
            <Route path="/contact" element={<Contact/>} />
          </Routes>
        </main>
      </div>
    </BrowserRouter>
  );
}

export default App;

Step 4: Horizontal Navbar Styling (src/App.css)
CSS

.App {
  text-align: center;
  font-family: Arial, sans-serif;
}

nav {
  border-bottom: 1px solid #ddd;
  padding: 15px 0;
  margin-bottom: 40px;
}

nav ul {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  gap: 35px;
}

nav a {
  text-decoration: none;
  color: #555;
  font-size: 16px;
  padding-bottom: 6px;
}

nav a:hover,
nav a:focus {
  color: #1976d2;
  border-bottom: 2px solid #1976d2;
}

Step 5: Execution & Expected Output
Bash

npm start

    Top Navigation Bar: Displays Home, About, and Contact side by side on a single horizontal line.

    Route /: Renders Home Page without reloading the browser.

    Route /about: Renders About Us without reloading the browser.

    Route /contact: Renders Contact Page without reloading the browser.
