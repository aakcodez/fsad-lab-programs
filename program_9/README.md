# Program 9: Employee Management System using RESTful APIs in React

Full CRUD application built with React, Axios, and JSON Server.

## Setup & Execution
1. Install dependencies: `npm install`
2. Start REST API server: `npx json-server --watch db.json --port 5000`
3. Start React app: `npm start`


Step 2: Create the Mock REST API Database (db.json)

Create db.json in the root directory of program_9 with initial employee records:
JSON

{
  "employees": [
    { "id": 1, "firstName": "John", "lastName": "Doe", "email": "john.doe@example.com" },
    { "id": 2, "firstName": "Jane", "lastName": "Smith", "email": "jane.smith@example.com" }
  ]
}

Step 3: Implement the React CRUD Application (src/App.js)

Replace src/App.js with the complete Employee Management component:
JavaScript

import React, { useState, useEffect } from 'react';
import axios from 'axios';
import './App.css'; // For basic styling

// API URL
const API_URL = "http://localhost:5000/employees";

function App() {
  // State to hold the list of employees
  const [employees, setEmployees] = useState([]);

  // State for the form data. 'null' if we are not editing/adding.
  const [currentEmployee, setCurrentEmployee] = useState(null);

  // Fetch employees when the component loads
  useEffect(() => {
    fetchEmployees();
  }, []);

  // R: Read employees from the API
  const fetchEmployees = async () => {
    const response = await axios.get(API_URL);
    setEmployees(response.data);
  };

  // C & U: Handle form submission for Create and Update
  const handleSave = async (employee) => {
    if (employee.id) {
      // Update existing employee
      await axios.put(`${API_URL}/${employee.id}`, employee);
    } else {
      // Create new employee
      await axios.post(API_URL, employee);
    }
    fetchEmployees(); // Refresh the list
    setCurrentEmployee(null); // Hide the form
  };

  // D: Delete an employee
  const handleDelete = async (id) => {
    await axios.delete(`${API_URL}/${id}`);
    fetchEmployees(); // Refresh the list
  };

  // Handlers to show the form
  const handleAdd = () => {
    setCurrentEmployee({ firstName: '', lastName: '', email: '' }); // Show form with empty fields
  };

  const handleEdit = (employee) => {
    setCurrentEmployee(employee); // Show form with pre-filled data
  };

  // If 'currentEmployee' is not null, show the form. Otherwise, show the list.
  if (currentEmployee) {
    return <EmployeeForm employee="{currentEmployee}" onCancel="{()" onSave="{handleSave}"> setCurrentEmployee(null)} />;
  }

  return (
    <div className="container">
      <h2>Employees List</h2>
      <button onClick={handleAdd}>Add Employee</button>
      <table>
        <thead>
          <tr>
            <th>First Name</th>
            <th>Last Name</th>
            <th>Email</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          {employees.map(emp => (
            <tr key={emp.id}>
              <td>{emp.firstName}</td>
              <td>{emp.lastName}</td>
              <td>{emp.email}</td>
              <td>
                <button onClick={() => handleEdit(emp)}>Edit</button>
                <button onClick={() => handleDelete(emp.id)}>Delete</button>
              </td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}

// A simple form component defined in the same file
const EmployeeForm = ({ employee, onSave, onCancel }) => {
  const [formData, setFormData] = useState({ ...employee });

  const handleSubmit = (e) => {
    e.preventDefault();
    onSave(formData);
  };

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
  };

  return (
    <form onSubmit={handleSubmit}>
      <h2>{formData.id ? 'Edit Employee' : 'Add Employee'}</h2>
      <input name="firstName" value={formData.firstName} onChange={handleChange} placeholder="First Name" required />
      <input name="lastName" value={formData.lastName} onChange={handleChange} placeholder="Last Name" required />
      <input name="email" value={formData.email} onChange={handleChange} placeholder="Email" required />
      <button type="submit">Save</button>
      <button type="button" onClick={onCancel}>Cancel</button>
    </form>
  );
};

export default App;

Step 4: Add Table and Form Styling (src/App.css)
CSS

.container, form {
  max-width: 700px;
  margin: 30px auto;
  font-family: Arial, sans-serif;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 15px;
}

th, td {
  border: 1px solid #ccc;
  padding: 10px;
  text-align: left;
}

th {
  background-color: #f4f4f4;
}

button {
  margin-right: 6px;
  padding: 6px 12px;
  cursor: pointer;
}

input {
  display: block;
  width: 100%;
  padding: 8px;
  margin-bottom: 10px;
  box-sizing: border-box;
}

Step 5: Execution Commands (Two Terminals)

    Terminal 1 — Start the JSON REST API Server on Port 5000:
    Bash

    npx json-server --watch db.json --port 5000

    Expected Output:
    Plaintext

    JSON Server started on PORT :5000
    Endpoints:
    http://localhost:5000/employees

    Terminal 2 — Start the React Development Server on Port 3000:
    Bash

    npm start

    Expected Output:
    Plaintext

    Compiled successfully!
    Local: http://localhost:3000

Step 6: Expected Browser Output & CRUD Verification

    Read (GET /employees): Displays the Employees List table populated with John Doe and Jane Smith.

    Create (POST /employees): Clicking Add Employee opens a form; submitting adds the new employee to the table and updates db.json.

    Update (PUT /employees/:id): Clicking Edit pre-fills the form with that employee's details; submitting saves changes to the table and db.json.

    Delete (DELETE /employees/:id): Clicking Delete removes the employee from both the UI table and db.json.
    EOF
