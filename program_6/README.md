# Program 6: Inventory Management System (React + Node.js/Express)

Deploy connectivity between a React frontend (port `3000`) and a Node.js / Express backend (port `8000`) for an Inventory Management System using RESTful APIs (`GET` and `POST`).

---

## Aim
To connect a React.js frontend with an Express.js backend using `axios` and `cors` to display and add inventory items dynamically.

## Software Required
- Node.js & npm
- Express.js, `cors`, `axios`
- React.js (`create-react-app`)
- VS Code / Ubuntu Terminal
- Web Browser

---

## Project Structure
- `myinventory.js` — Express server running on `http://localhost:8000` with `GET /` and `POST /add` endpoints.
- `src/to_inventory.js` — Contains `Display_Inventory` (fetches and renders the inventory table) and `AddInventory` (form to submit new items via `POST /add`).
- `src/index.js` — Mounts both components inside `ReactDOM.createRoot`.

---

## Step 1: Setup & Install Dependencies

```bash
npx create-react-app program_6
cd program_6
npm install express cors axios

Step 2: Execution Procedure

Open two terminal tabs inside program_6/:

Terminal 1 — Start Express Backend:
Bash

node myinventory.js

Expected output:
Plaintext

express is working at http://localhost:8000

Terminal 2 — Start React Frontend:
Bash

npm start

Open your browser:

    Backend JSON API: http://localhost:8000

    React UI: http://localhost:3000



##Step 1: Install Required PackagesNavigate to program_6 and ensure express, cors, and axios are installed:   Bashcd ~/Documents/3rd\ sem/FSAD/fsad-lab-programs/program_6
npm install express cors axios

##Step 2: Create the Backend (myinventory.js)In the root of program_6/:Bashcat << 'EOF' > myinventory.js
const express = require('express');
const cors = require('cors');

const app = express();

app.use(cors());
app.use(express.json()); // to support JSON-encoded bodies

const inventory = [
  { id: 1, prodname: "prod1", qty: 12, price: 12 },
  { id: 2, prodname: "prod2", qty: 1, price: 13 },
  { id: 3, prodname: "prod3", qty: 10, price: 14 },
  { id: 4, prodname: "prod4", qty: 19, price: 16 },
];

app.get('/', (req, res) => {
  res.json(inventory);
});

app.post('/add', (req, res) => {
  console.log(req.body.id);
  const invent = {
    id: req.body.id,
    prodname: req.body.prodname,
    qty: req.body.qty,
    price: req.body.price,
  };
  inventory.push(invent);
  res.json(inventory);
});

app.listen(8000, () => {
  console.log('express is working at http://localhost:8000');
});
EOF

##Step 3: Create the Frontend (src/to_inventory.js & src/index.js)Bashcat << 'EOF' > src/to_inventory.js
import React, { useState, useEffect } from "react";
import axios from "axios";

function Display_Inventory() {
  const [res, setres] = useState([]);

  useEffect(() => {
    const resp = async () => {
      const response = await axios.get("http://localhost:8000");
      console.log("inventory data:", response.data);
      setres(response.data);
    };
    resp();
  }, []);

  return (
    <div>
      <h1>Inventory Management</h1>
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Product Name</th>
            <th>Quantity</th>
            <th>Price</th>
          </tr>
        </thead>
        <tbody>
          {res.map((inventory) => (
            <tr key={inventory.id}>
              <td>{inventory.id}</td>
              <td>{inventory.prodname}</td>
              <td>{inventory.qty}</td>
              <td>{inventory.price}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}

function AddInventory() {
  const [id, setId] = useState(0);
  const [prodname, setProdname] = useState("");
  const [qty, setQty] = useState(0);
  const [price, setPrice] = useState(0);
  const [inventory, setInventory] = useState([]);

  const SubmitEvent = async (e) => {
    e.preventDefault();
    const fo = { id: Number(id), prodname: prodname, qty: Number(qty), price: Number(price) };
    console.log("fo ", fo);
    const response = await axios.post("http://localhost:8000/add", fo);
    console.log(response.data);
    const getresponse = await axios.get("http://localhost:8000");
    setInventory(getresponse.data);
  };

  return (
    <div>
      <h1>Inventory Management1</h1>
      <form onSubmit={SubmitEvent}>
        <table>
          <thead>
            <tr>
              <th>Field</th>
              <th>Value</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>id</td>
              <td>
                <input
                  type="number"
                  name="id"
                  value={id}
                  onChange={(e) => setId(e.target.value)}
                />
              </td>
            </tr>
            <tr>
              <td>Product Name</td>
              <td>
                <input
                  type="text"
                  name="prodname"
                  value={prodname}
                  onChange={(e) => setProdname(e.target.value)}
                />
              </td>
            </tr>
            <tr>
              <td>Quantity</td>
              <td>
                <input
                  type="number"
                  name="qty"
                  value={qty}
                  onChange={(e) => setQty(e.target.value)}
                />
              </td>
            </tr>
            <tr>
              <td>Price</td>
              <td>
                <input
                  type="number"
                  name="price"
                  value={price}
                  onChange={(e) => setPrice(e.target.value)}
                />
              </td>
            </tr>
            <tr>
              <td colSpan="2">
                <input type="submit" name="onSubmit" value="Submit" />
              </td>
            </tr>
          </tbody>
        </table>
      </form>
    </div>
  );
}

export { Display_Inventory, AddInventory };
EOF

#Now update src/index.js:   Bashcat << 'EOF' > src/index.js
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import { AddInventory, Display_Inventory } from './to_inventory';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <Display_Inventory />
    <AddInventory />
  </React.StrictMode>
);
EOF

##Step 4: Run Both Servers (Two Terminals)

Terminal 1 (Express Backend — port 8000):Bashcd ~/Documents/3rd\ sem/FSAD/fsad-lab-programs/program_6
node myinventory.js
Expected output: express is working at http://localhost:8000.  

Terminal 2 (React Frontend — port 3000):Bashcd ~/Documents/3rd\ sem/FSAD/fsad-lab-programs/program_6
npm start
Open http://localhost:3000 in your browser. You can also verify the raw JSON backend at http://localhost:8000
