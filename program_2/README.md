# Program 2: Student Information Portal (GET & POST)

Write a Node.js program using the Express framework to accept user Name, Branch, and Semester from a web page and display the information with:
1. Handling of both **GET** and **POST** methods
2. **Branch** underlined (`<u>...</u>`)
3. **Name** in bold face (`<b>...</b>`)

---

## Aim
To build a full-stack Node.js and Express.js application that serves an HTML form to collect student details (Name, Branch, Semester) and displays them dynamically using both `GET` and `POST` HTTP methods.

## Software Required
- Node.js & npm
- Express.js
- Web Browser & VS Code / Ubuntu Terminal

---

## Step 1: Project Setup

```bash
npm init -y
npm install express

##Step 2: Source Code
#index.html
HTML

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Information</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; }
        .container { max-width: 500px; margin: auto; }
        h2 { text-align: center; }
        form { margin-bottom: 20px; border: 1px solid #ccc; padding: 20px; border-radius: 8px; }
        label { display: block; margin-bottom: 5px; }
        input[type="text"] { width: 100%; padding: 8px; margin-bottom: 10px; box-sizing: border-box; }
        button { padding: 10px 15px; cursor: pointer; }
        .output { margin-top: 20px; padding: 15px; border: 1px solid #007BFF; background-color: #e6f2ff; border-radius: 8px; }
    </style>
</head>
<body>
    <div class="container">
        <h2>Student Information Form</h2>

        <form action="/submit-get" method="get">
            <h3>Using GET Method</h3>
            <label for="name-get">Name:</label>
            <input type="text" id="name-get" name="name" required>
            <label for="branch-get">Branch:</label>
            <input type="text" id="branch-get" name="branch" required>
            <label for="semester-get">Semester:</label>
            <input type="text" id="semester-get" name="semester" required>
            <button type="submit">Submit (GET)</button>
        </form>

        <form action="/submit-post" method="post">
            <h3>Using POST Method</h3>
            <label for="name-post">Name:</label>
            <input type="text" id="name-post" name="name" required>
            <label for="branch-post">Branch:</label>
            <input type="text" id="branch-post" name="branch" required>
            <label for="semester-post">Semester:</label>
            <input type="text" id="semester-post" name="semester" required>
            <button type="submit">Submit (POST)</button>
        </form>
    </div>
</body>
</html>

#server.js
JavaScript

const express = require('express');
const path = require('path');
const app = express();
const port = 3000;

app.use(express.static(path.join(__dirname)));
app.use(express.urlencoded({ extended: true }));

// GET method handler
app.get('/submit-get', (req, res) => {
    const name = req.query.name;
    const branch = req.query.branch;
    const semester = req.query.semester;

    const htmlResponse = `
        <h2>Student Information (GET)</h2>
        <p>Name: <b>${name}</b></p>
        <p>Branch: <u>${branch}</u></p>
        <p>Semester: ${semester}</p>
        <br>
        <a href="/">Go Back</a>
    `;
    res.send(htmlResponse);
});

// POST method handler
app.post('/submit-post', (req, res) => {
    const name = req.body.name;
    const branch = req.body.branch;
    const semester = req.body.semester;

    const htmlResponse = `
        <h2>Student Information (POST)</h2>
        <p>Name: <b>${name}</b></p>
        <p>Branch: <u>${branch}</u></p>
        <p>Semester: ${semester}</p>
        <br>
        <a href="/">Go Back</a>
    `;
    res.send(htmlResponse);
});

app.listen(port, () => {
    console.log(`Server is listening at http://localhost:${port}`);
    console.log('Open your browser and navigate to http://localhost:3000/index.html');
});

##Step 3: Execution & Expected Output
Bash

node server.js

Open http://localhost:3000/index.html in your browser:

    Student Information Form: Displays two form cards (Using GET Method and Using POST Method).

    GET Output: Data is appended to the URL as query parameters (req.query), displaying Name in bold and Branch underlined.

    POST Output: Data is sent inside the HTTP request body (req.body), hidden from the URL, displaying Name in bold and Branch underlined.
