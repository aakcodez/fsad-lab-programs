# Program 9: Employee Management System Using RESTful APIs in React

Full **CRUD** (Create, Read, Update, Delete) Employee Management System built with **React**, **Axios**, and **JSON Server**.

---

## Aim
To design and implement a React.js application that consumes RESTful APIs (`GET`, `POST`, `PUT`, `DELETE`) served by `json-server` to manage employee records dynamically.

## Software Required
- Node.js & npm
- React.js (`create-react-app`)
- `axios` & `json-server`
- VS Code / Ubuntu Terminal
- Web Browser

---

## Step 1: Project Setup

```bash
npx create-react-app program_9
cd program_9
npm install axios
Step 2: Create Mock REST API Database (db.json)Create db.json in the root directory of program_9/:{
  "employees": [
    { "id": 1, "firstName": "John", "lastName": "Doe", "email": "john.doe@example.com" },
    { "id": 2, "firstName": "Jane", "lastName": "Smith", "email": "jane.smith@example.com" }
  ]
}
Step 3: Source Codesrc/App.jsJavaScriptimport React, { useState, useEffect } from 'react';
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
    setCurrentEmployee({ firstName: '', lastName: '', email: '' });
  };

  const handleEdit = (employee) => {
    setCurrentEmployee(employee);
  };

  // If 'currentEmployee' is not null, show the form. Otherwise, show the list.
  if (currentEmployee) {
    return (
      <EmployeeForm employee="{currentEmployee}" onCancel="{()" onSave="{handleSave}"> setCurrentEmployee(null)}
      />
    );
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
      <input
        name="firstName"
        value={formData.firstName}
        onChange={handleChange}
        placeholder="First Name"
        required
      />
      <input
        name="lastName"
        value={formData.lastName}
        onChange={handleChange}
        placeholder="Last Name"
        required
      />
      <input
        name="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
        required
      />
      <button type="submit">Save</button>
      <button type="button" onClick={onCancel}>Cancel</button>
    </form>
  );
};

export default App;
src/App.cssCSS.container, form {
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
Step 4: Execution Commands (Two Terminals)
Terminal 1 — Start JSON Server on Port 5000:
Bashnpx json-server --watch 
db.json --port 5000
Expected output:PlaintextJSON Server started on PORT :5000
Endpoints:
http://localhost:5000/employees
Terminal 2 — Start React App on Port 3000:Bashnpm start
Open your browser at http://localhost:3000.Step 5: CRUD VerificationRead (GET /employees): Displays the Employees List table with John Doe and Jane Smith.Create (POST /employees): Click Add Employee, fill the form, and click Save to add a record to the table and db.json.Update (PUT /employees/:id): Click Edit to pre-fill the form, modify fields, and click Save.Delete (DELETE /employees/:id): Click Delete to remove the employee from both the UI table and db.json.
