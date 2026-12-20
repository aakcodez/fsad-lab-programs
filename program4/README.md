# Program 4: Student Registration Portal (Components, State & Props)

Build a student registration portal using React entities: **Components**, **State**, and **Props**.

---

## Aim
To demonstrate React class components, component lifecycle (`componentDidMount`), state management (`this.state` / `this.setState`), and passing data and callback functions via `props` in a Student Registration Portal.

## Software Required
- Node.js & npm
- React.js (`create-react-app`)
- VS Code / Ubuntu Terminal
- Web Browser

---

## Project Structure
- `src/Student.js`
  - `StudentRow`: Renders a single student row using `this.props.stdli`.
  - `StudentsTable`: Maps `this.props.studlist` into `StudentRow` elements inside a table.
  - `StudentAddSubmit`: Controlled/uncontrolled form component that collects Name, USN, and Total Marks and invokes `this.props.CreateStudentAdd`.
  - `StudentListTable`: Parent stateful component holding `newStudList`, loading initial records in `componentDidMount()` via `setTimeout`, and adding new students dynamically.
- `src/index.js`: Mounts `StudentListTable` into `#root`.
- `src/index.css`: Styles the table, borders, colors, and form layout.

---

## Execution Steps

```bash
cd program4
npm install
npm start

Step 1: Set Up the Project FolderIf you don't already have program4 created, run:Bashcd ~/Documents/3rd\ sem/FSAD/fsad-lab-programs
npx create-react-app program4
cd program4
(If program4 already exists in your repo, just cd into it.)Step 2: Create src/Student.jsBashcat << 'EOF' > src/Student.js
import React from "react";

const studlist = [
  {
    slno: 1,
    name: "stud1",
    usn: "rvce1",
    tmarks: 150,
  },
  {
    slno: 2,
    name: "stud2",
    usn: "rvce2",
    tmarks: 145,
  },
];

class StudentRow extends React.Component {
  render() {
    const studl = this.props.stdli;
    return (
      <tr>
        <th>{studl.slno}</th>
        <th>{studl.name}</th>
        <th>{studl.usn}</th>
        <th>{studl.tmarks}</th>
      </tr>
    );
  }
}

class StudentsTable extends React.Component {
  render() {
    const studrows = this.props.studlist.map((studli) => (
      <StudentRow key={studli.slno} stdli={studli} />
    ));
    return (
      <table>
        <thead>
          <tr>
            <th>Sl No</th>
            <th>Student Name</th>
            <th>USN</th>
            <th>Total Marks</th>
          </tr>
        </thead>
        <tbody>{studrows}</tbody>
      </table>
    );
  }
}

class StudentAddSubmit extends React.Component {
  constructor() {
    super();
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleSubmit(e) {
    e.preventDefault();
    const form = document.forms.studAdd;
    const studli = {
      name: form.name.value,
      usn: form.usn.value,
      tmarks: form.tmarks.value,
    };
    console.log("studli - ", studli);
    this.props.CreateStudentAdd(studli);
    form.name.value = "";
    form.usn.value = "";
    form.tmarks.value = "";
  }

  render() {
    return (
      <form name="studAdd" onSubmit={this.handleSubmit}>
        <input type="text" name="name" placeholder="Name" />
        <input type="text" name="usn" placeholder="USN" />
        <input type="text" name="tmarks" placeholder="Total Marks" />
        <button>Add</button>
      </form>
    );
  }
}

class StudentListTable extends React.Component {
  constructor() {
    super();
    this.state = { newStudList: [] };
    this.CreateStudentAdd = this.CreateStudentAdd.bind(this);
  }

  componentDidMount() {
    this.loadData();
  }

  loadData() {
    setTimeout(() => {
      this.setState({ newStudList: studlist });
    }, 5000);
    console.log("i have loaded the student add component also");
  }

  CreateStudentAdd(studli) {
    const studlength = this.state.newStudList.length + 1;
    studli.slno = studlength;
    const newstudlist1 = this.state.newStudList.slice();
    newstudlist1.push(studli);
    this.setState({ newStudList: newstudlist1 });
  }

  render() {
    return (
      <React.Fragment>
        <hr />
        <StudentsTable studlist={this.state.newStudList} />
        <hr />
        <StudentAddSubmit CreateStudentAdd={this.CreateStudentAdd} />
      </React.Fragment>
    );
  }
}

export default StudentListTable;
EOF
##Step 3: Update src/index.js & src/index.cssPoint src/index.js to StudentListTable and add the table styling from the expected output screenshot:   Bashcat << 'EOF' > src/index.js
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import StudentListTable from './Student';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <StudentListTable />
  </React.StrictMode>
);
EOF
Bashcat << 'EOF' > 
##src/index.css
body {
  font-family: Arial, sans-serif;
  margin: 20px;
}

#root {
  border: 1px solid blue;
  padding: 10px;
  display: inline-block;
}

table {
  border: 3px solid blue;
  border-collapse: separate;
  border-spacing: 3px;
}

th {
  background-color: blueviolet;
  color: cyan;
  border: 2px solid cyan;
  padding: 6px 12px;
  text-align: center;
}

form {
  display: flex;
  gap: 6px;
}

input {
  padding: 4px 6px;
}

button {
  padding: 4px 10px;
  cursor: pointer;
}
EOF
##Step 4: Run the AppBashnpm start
Expected Output (http://localhost:3000):Initially, the table header renders empty and waits 5 seconds (setTimeout in loadData()).After 5 seconds, stud1 (rvce1, 150) and stud2 (rvce2, 145) appear automatically.Entering Name, USN, and Total Marks in the form below and clicking Add appends a new student row with an auto-incremented Sl No.   
