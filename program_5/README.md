# Program 5: React Registration Form with Regex Validation

Design and implement a React Form that collects user input for **name**, **email**, and **password**, and validates the form using **Regular Expressions**.

---

## Aim
To build a controlled React registration form that captures user input (`name`, `email`, `password`) and performs client-side validation using Regular Expressions (`/\S+@\S+\.\S+/`).

## Software Required
- Node.js & npm
- React.js (`create-react-app`)
- VS Code / Ubuntu Terminal
- Web Browser

---

## Project Structure
- `src/RegistrationForm.js`: Stateful class component managing form inputs, validation logic (`validate()`), error messages, and form submission (`handleSubmit`).
- `src/index.js`: Mounts `RegistrationForm` into `#root`.
- `src/index.css`: Styles the container, inputs, and submit button.

---

## Validation Rules
- **Name:** Required; must be at least 3 characters long.
- **Email:** Required; must match the regular expression `/\S+@\S+\.\S+/`.
- **Password:** Required; must be at least 8 characters long.

---

## Execution Steps

```bash
cd program5
npm install
npm start


##Step 1: Set Up the Project FolderIf you don't already have program5 created, run:Bashcd ~/Documents/3rd\ sem/FSAD/fsad-lab-programs
npx create-react-app program5
cd program5
(If program5 already exists in your repo, just cd into it.)Step 2: Create src/RegistrationForm.jsBashcat << 'EOF' > src/RegistrationForm.js
import React from "react";

class RegistrationForm extends React.Component {
  state = {
    name: "",
    email: "",
    password: "",
    errors: {}
  };

  validate() {
    const errors = {};
    if (!this.state.name) {
      errors.name = "Name is required";
    } else if (this.state.name.length < 3) {
      errors.name = "Name must be at least 3 letters";
    }
    if (!this.state.email) {
      errors.email = "Email is required";
    } else if (!/\S+@\S+\.\S+/.test(this.state.email)) {
      errors.email = "Email is invalid";
    }
    if (!this.state.password) {
      errors.password = "Password is required";
    } else if (this.state.password.length < 8) {
      errors.password = "Password must be at least 8 letters";
    }
    this.setState({ errors });
    return Object.keys(errors).length === 0;
  }

  handleChange = (e) => {
    this.setState({ [e.target.name]: e.target.value });
  };

  handleSubmit = (e) => {
    e.preventDefault();
    if (this.validate()) {
      alert("Form submitted!");
      // Reset form or further action
      this.setState({ name: "", email: "", password: "", errors: {} });
    }
  };

  render() {
    const { name, email, password, errors } = this.state;

    return (
      <div>
        <h1>Registration form for USER Input:</h1>
        <form onSubmit={this.handleSubmit}>
          <input
            name="name"
            placeholder="Name"
            value={name}
            onChange={this.handleChange}
          />
          <div>{errors.name}</div>

          <input
            name="email"
            placeholder="Email"
            value={email}
            onChange={this.handleChange}
          />
          <div>{errors.email}</div>

          <input
            name="password"
            type="password"
            placeholder="Password"
            value={password}
            onChange={this.handleChange}
          />
          <div>{errors.password}</div>

          <button type="submit">Register</button>
        </form>
      </div>
    );
  }
}

export default RegistrationForm;
EOF
Step 3: Update src/index.js & src/index.cssPoint src/index.js to RegistrationForm and add basic border/layout styling matching the expected output screenshot:   Bashcat << 'EOF' > src/index.js
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import RegistrationForm from './RegistrationForm';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <RegistrationForm />
  </React.StrictMode>
);
EOF
Bashcat << 'EOF' > src/index.css
body {
  font-family: Arial, sans-serif;
  margin: 20px;
}

#root {
  border: 1px solid blue;
  padding: 15px;
  display: inline-block;
}

form {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

input {
  padding: 4px 6px;
}

button {
  padding: 4px 12px;
  cursor: pointer;
}
EOF
##Step 4: Run the AppBashnpm start
Expected Output (http://localhost:3000):Displays Registration form for USER Input: with Name, Email, Password fields and a Register button.   Submitting empty or invalid inputs displays inline error messages ("Name is required", "Name must be at least 3 letters", "Email is invalid", "Password must be at least 8 letters").   Entering valid values triggers an alert Form submitted! and clears the form.
