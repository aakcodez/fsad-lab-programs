# Program 3: Job Aspirant Resume Using React Components & CSS

Design a resume of a job aspirant using React **Class** and **Function** components and style it using CSS.

---

## Aim
To design and style a resume web application using React.js components (`Resume_Header`, `Resume_Person_Info`, `Education`, `EdTable`, and `EdRow`) and external CSS.

## Software Required
- Node.js & npm
- React.js (`create-react-app`)
- VS Code / Ubuntu Terminal
- Web Browser

---

## Project Structure
- `src/ResumeCreate/Resume_Header.js` — Displays the **Resume Details** heading.
- `src/ResumeCreate/Resume_Person_Info.js` — Displays Name, Address, Phone No, and email id.
- `src/ResumeCreate/Education.js` — Contains `Education`, `EdTable`, and `EdRow` components to render the education table using `.map()` and `this.props`.
- `src/index.js` — Entry point that mounts all three resume components inside `ReactDOM.createRoot`.
- `src/index.css` — Styles the borders, spacing, colors, and table layout.

---

## Execution Steps

```bash
npx create-react-app program3
cd program3


Step 1: Create the Folder & Component Files

Open your terminal inside program3 and run:
Bash

cd ~/Documents/3rd\ sem/FSAD/fsad-lab-programs/program3
mkdir -p src/ResumeCreate

1. src/ResumeCreate/Education.js
Bash

cat << 'EOF' > src/ResumeCreate/Education.js
import React from "react";

class EdTable extends React.Component {
  render() {
    const education = [
      {
        id: 1,
        name: "National Public School",
        place: "Bengaluru",
        stddeg: "10th",
        grade: "A+",
      },
      {
        id: 2,
        name: "Indian Institute of Science",
        place: "Bengaluru",
        stddeg: "under grade",
        grade: "9.8",
      },
    ];

    const edudetails = education.map((educ) => (
      <EdRow
        key={educ.id}
        id={educ.id}
        name={educ.name}
        place={educ.place}
        stddeg={educ.stddeg}
        grade={educ.grade}
      />
    ));

    return (
      <table>
        <thead>
          <tr>
            <th>id</th>
            <th>name</th>
            <th>place</th>
            <th>education</th>
            <th>grade</th>
          </tr>
        </thead>
        <tbody>{edudetails}</tbody>
      </table>
    );
  }
}

class EdRow extends React.Component {
  render() {
    return (
      <tr>
        <td>{this.props.id}</td>
        <td>{this.props.name}</td>
        <td>{this.props.place}</td>
        <td>{this.props.stddeg}</td>
        <td>{this.props.grade}</td>
      </tr>
    );
  }
}

class Education extends React.Component {
  render() {
    return (
      <section>
        <EdTable />
      </section>
    );
  }
}

export default Education;
EOF

2. src/ResumeCreate/Resume_Header.js
Bash

cat << 'EOF' > src/ResumeCreate/Resume_Header.js
import React from "react";

class Resume_Header extends React.Component {
  render() {
    return <h1>Resume Details</h1>;
  }
}

export default Resume_Header;
EOF

3. src/ResumeCreate/Resume_Person_Info.js
Bash

cat << 'EOF' > src/ResumeCreate/Resume_Person_Info.js
import React from "react";

class Resume_Person_Info extends React.Component {
  render() {
    return (
      <div>
        <div>
          Name : <p>Prashanth K</p>
        </div>
        <br />
        <div>
          Address : <p>Kengeri</p>
        </div>
        <br />
        <div>
          Phone No : <p>1234567890</p>
        </div>
        <br />
        <div>
          email id : <p>prashanthk@rvce.edu.in</p>
        </div>
      </div>
    );
  }
}

export default Resume_Person_Info;
EOF

4. src/index.js
Bash

cat << 'EOF' > src/index.js
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import Resume_Header from './ResumeCreate/Resume_Header';
import Resume_Person_Info from './ResumeCreate/Resume_Person_Info';
import Education from './ResumeCreate/Education';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <Resume_Header />
    <Resume_Person_Info />
    <Education />
  </React.StrictMode>
);
EOF

5. src/index.css (Matches the Output Screenshot)
Bash

cat << 'EOF' > src/index.css
body {
  font-family: Arial, sans-serif;
  margin: 20px;
}

#root {
  border: 2px solid #9999ff;
  padding: 15px;
  display: inline-block;
}

div > div {
  border: 1px solid blue;
  padding: 8px;
  display: inline-block;
  margin-bottom: 5px;
}

p {
  border: 1px solid green;
  padding: 4px 8px;
  margin: 0 0 0 6px;
  display: inline-block;
}

table {
  border: 3px solid blue;
  border-collapse: separate;
  border-spacing: 3px;
  margin-top: 10px;
}

th {
  background-color: blueviolet;
  color: cyan;
  border: 2px solid cyan;
  padding: 6px 12px;
}

td {
  background-color: blueviolet;
  color: yellow;
  border: 2px solid yellow;
  padding: 6px 12px;
  text-align: center;
}
EOF

##Step 2: Run the App
Bash

npm start

Your browser will open http://localhost:3000 showing Resume Details, the personal info boxes, and the styled Education table
.


