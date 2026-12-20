# Program 7: MongoDB Comparison & Logical Selectors

Develop MongoDB queries using **Comparison Selectors** (`$gt`, `$lte`, `$in`, `$ne`, `$gte`, `$lt`) and **Logical Selectors** (`$and`, `$or`) for the `Company` database.

---

## Aim
To insert sample employee documents into the `Company.employees` collection and execute MongoDB queries demonstrating comparison selectors, logical selectors, and combined complex queries.

## Software Required
- MongoDB Server & MongoDB Shell (`mongosh`)
- VS Code / Ubuntu Terminal

---

## Execution Command

```bash
cd program_7
mongosh < queries.js
Setup: Sample employees Collection   JavaScriptdb.employees.insertMany([
  {
    employee_id: 101,
    name: "Sonia Rao",
    department: "Engineering",
    salary: 95000,
    hire_date: new Date("2023-01-15"),
    performance_score: 4.5,
    status: "Active"
  },
  {
    employee_id: 102,
    name: "Rajesh Kumar",
    department: "HR",
    salary: 68000,
    hire_date: new Date("2024-03-22"),
    performance_score: 4.1,
    status: "Active"
  },
  {
    employee_id: 103,
    name: "Arjun Singh",
    department: "Engineering",
    salary: 120000,
    hire_date: new Date("2022-06-01"),
    performance_score: 4.8,
    status: "Active"
  },
  {
    employee_id: 104,
    name: "Priya Mehta",
    department: "Sales",
    salary: 85000,
    hire_date: new Date("2023-11-10"),
    performance_score: 4.2,
    status: "Active"
  },
  {
    employee_id: 105,
    name: "Vikram Reddy",
    department: "Sales",
    salary: 85000,
    hire_date: new Date("2024-08-01"),
    status: "On Leave"
  }
]);

##Queries & Expected Matches
#1. Comparison Selectors
$gt & $lte (Salary > 90,000 and <= 120,000):
JavaScript
db.employees.find({ salary: { $gt: 90000,$lte: 120000 } })
Matches: Sonia Rao, Arjun Singh

$in (Department is HR or Sales):
JavaScript
db.employees.find({ department: { $in: ["HR", "Sales"] } })
Matches: Rajesh Kumar, Priya Mehta, Vikram Reddy

$ne (Status is not "On Leave"):
JavaScript
db.employees.find({ status: { $ne: "On Leave" } })
Matches: Sonia Rao, Rajesh Kumar, Arjun Singh, Priya Mehta

2. Logical Selectors
$and (Implicit — Engineering with performance_score >= 4.5):
JavaScript
db.employees.find({
  department: "Engineering",
  performance_score: { $gte: 4.5 }
})
Matches: Sonia Rao, Arjun Singh

$or (HR department OR salary > 100,000):
JavaScript
db.employees.find({
  $or: [
    { department: "HR" },
    { salary: { $gt: 100000 } }
  ]
})
Matches: Rajesh Kumar, Arjun Singh

3. Combined Complex Query
Active employees in Engineering or Sales hired before 2024:
JavaScript
db.employees.find({
  status: "Active",
  department: { $in: ["Engineering", "Sales"] },
  hire_date: { $lt: new Date("2024-01-01") }
})
Matches: Sonia Rao, Arjun Singh, Priya Mehta


