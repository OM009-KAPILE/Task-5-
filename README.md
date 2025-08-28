// Import express
const express = require("express");
const app = express();
const port = 3000;

// Middleware to parse JSON
app.use(express.json());

// Sample student data
let students = [
  { id: 1, name: "Om", marks: 85 },
  { id: 2, name: "Aarav", marks: 92 },
  { id: 3, name: "Riya", marks: 45 }
];

// GET route → return all students
app.get("/students", (req, res) => {
  res.json(students);
});

// POST route → add new student
app.post("/students", (req, res) => {
  const newStudent = {
    id: students.length + 1,
    name: req.body.name,
    marks: req.body.marks
  };
  students.push(newStudent);
  res.json({ message: "Student added successfully!", student: newStudent });
});

// Start the server
app.listen(port, () => {
  console.log(`Server running at http://localhost:${port}`);
});
