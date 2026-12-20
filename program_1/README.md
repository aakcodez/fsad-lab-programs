# Program 1: Online Book Cart CRUD API (Node.js & Express)

Demonstration of a complete RESTful API to perform **CRUD** (Create, Read, Update, Delete) operations on an online Book Cart repository using Node.js and the Express framework.

---

## Aim
To design and implement a Node.js and Express.js application that performs CRUD operations on an online Book Cart using an in-memory JSON data store.

## Software Required
- Node.js & npm
- Express.js
- VS Code / Ubuntu Terminal
- Postman, Thunder Client, or `curl`

---

## Project Architecture
- **`booksrep.js` (Repository / Data Layer):** Stores the in-memory `books` array and exports helper functions (`getBooks`, `addBook`, `deleteBook`, `updateBook`).
- **`booksauthority.js` (Controller / Server Layer):** Configures the Express server, parses incoming JSON bodies with `express.json()`, defines the REST API routes, calls repository helpers, and returns JSON responses.

---

## Step 1: Project Setup

```bash
mkdir -p program_1
cd program_1
npm init -y
npm install express

##Step 2: Source Code
#booksrep.js
// program_1/booksrep.js
const books = [
  { id: 1, title: 'The Great Gatsby', author: 'F. Scott Fitzgerald' },
  { id: 2, title: 'To Kill a Mockingbird', author: 'Harper Lee' },
  { id: 3, title: '1984', author: 'George Orwell' }
];

console.log('Inside the booksrep.js file');

function getBooks() {
  return books;
}

function addBook(id, title, author) {
  const book = { "id": id, "title": title, "author": author };
  books.push(book);
}

function deleteBook(id) {
  const index = books.findIndex(book => book.id === id);
  if (index !== -1) {
    books.splice(index, 1);
  }
}

function updateBook(id, updatedBook) {
  const index = books.findIndex(book => book.id === id);
  if (index !== -1) {
    books[index] = { ...books[index], ...updatedBook };
  }
}

module.exports = { getBooks, addBook, deleteBook, updateBook };

// program_1/booksauthority.js
const express = require('express');
const { getBooks, addBook, deleteBook, updateBook } = require('./booksrep');

const app = express();
const port = 3000;

app.use(express.json()); // Middleware to parse JSON request bodies

// 1. READ (GET method)
app.get('/', (req, res) => {
  res.status(200).json(getBooks());
});

// 2. CREATE (POST method)
app.post('/', (req, res) => {
  const { id, title, author } = req.body;
  addBook(id, title, author); // Pass values individually to match repository arguments
  res.status(201).json({ message: 'Book added successfully', currentCart: getBooks() });
});

// 3. DELETE (DELETE method)
app.delete('/:id', (req, res) => {
  const id = parseInt(req.params.id);
  deleteBook(id);
  res.status(200).json(getBooks());
});

// 4. UPDATE (PUT method)
app.put('/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const updatedBook = req.body;
  updateBook(id, updatedBook);
  res.status(200).json(getBooks());
});

app.listen(port, () => {
  console.log(`CRUD Server is running on http://localhost:${port}`);
});

##Step 3: Run the Server
Bash

node booksauthority.js

Expected Terminal Output:
Plaintext

Inside the booksrep.js file
CRUD Server is running on http://localhost:3000

##Step 4: Test CRUD Endpoints (curl / Postman)

Open a second terminal tab while the server is running and run:

    READ All Books (GET /):
    Bash

    curl http://localhost:3000/

    Response (200 OK): Returns the JSON array of the 3 initial books.

    CREATE a New Book (POST /):
    Bash

    curl -X POST http://localhost:3000/ \
      -H "Content-Type: application/json" \
      -d '{"id": 4, "title": "Brave New World", "author": "Aldous Huxley"}'

    Response (201 Created): Returns "Book added successfully" and currentCart with all 4 books.

    UPDATE a Book (PUT /:id):
    Bash

    curl -X PUT http://localhost:3000/4 \
      -H "Content-Type: application/json" \
      -d '{"title": "Brave New World (Updated Ed.)"}'

    Response (200 OK): Returns the updated array with book id: 4 modified.

    DELETE a Book (DELETE /:id):
    Bash

    curl -X DELETE http://localhost:3000/1

    Response (200 OK): Removes book id: 1 and returns the remaining books.
