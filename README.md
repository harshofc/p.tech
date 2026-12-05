<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Parinda Study | Attendance</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f1f5ff;
  color: #172554;
}

header {
  background: linear-gradient(135deg,#2563eb,#6366f1);
  color: white;
  text-align: center;
  padding: 25px;
}

header h1 {
  margin: 0;
}

.container {
  max-width: 1000px;
  margin: 25px auto;
  padding: 15px;
}

.stats {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(150px,1fr));
  gap: 15px;
}

.card {
  background: white;
  padding: 20px;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 3px 12px #0001;
}

.card h2 {
  color: #2563eb;
  margin: 5px;
}

.panel {
  background: white;
  padding: 20px;
  margin-top: 20px;
  border-radius: 12px;
  box-shadow: 0 3px 12px #0001;
}

input {
  padding: 12px;
  border: 1px solid #cbd5e1;
  border-radius: 7px;
  margin: 5px;
}

button {
  padding: 10px 14px;
  border: none;
  border-radius: 7px;
  cursor: pointer;
  color: white;
  margin: 3px;
}

.add { background: #2563eb; }
.present { background: #16a34a; }
.absent { background: #dc2626; }
.delete { background: #64748b; }

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 15px;
}

th, td {
  padding: 12px;
  border-bottom: 1px solid #e2e8f0;
  text-align: center;
}

th {
  background: #eff6ff;
}

.progress {
  height: 10px;
  background: #e2e8f0;
  border-radius: 10px;
  overflow: hidden;
}

#bar {
  height: 100%;
  width: 0%;
  background: #16a34a;
}

@media(max-width:600px) {
  table { font-size: 12px; }
  th,td { padding: 7px 3px; }
  button { padding: 7px; }
}
</style>
</head>

<body>

<header>
  <h1>🐦 Parinda Study</h1>
  <p>Student Attendance Management System</p>
</header>

<div class="container">

<div class="stats">

<div class="card">
  <p>Total Students</p>
  <h2 id="total">0</h2>
</div>

<div class="card">
  <p>Present Today</p>
  <h2 id="presentCount">0</h2>
</div>

<div class="card">
  <p>Absent Today</p>
  <h2 id="absentCount">0</h2>
</div>

<div class="card">
  <p>Attendance Rate</p>
  <h2 id="rate">0%</h2>
</div>

</div>

<div class="panel">

<h3>Manage Attendance</h3>

<input type="date" id="date">

<br><br>

<input type="text" id="studentName"
placeholder="Enter Student Name">

<button class="add" onclick="addStudent()">
+ Add Student
</button>

<br><br>

<input type="text" id="search"
placeholder="Search Student..."
oninput="showStudents()">

<table>

<thead>
<tr>
<th>No.</th>
<th>Student Name</th>
<th>Status</th>
<th>Action</th>
</tr>
</thead>

<tbody id="studentList"></tbody>

</table>

<br>

<h3>Attendance Progress</h3>

<div class="progress">
<div id="bar"></div>
</div>

<br>

<button class="add" onclick="saveData()">
Save Attendance
</button>

<button class="delete" onclick="resetToday()">
Reset Today
</button>

</div>
</div>

<script>

let students = JSON.parse(
localStorage.getItem("parindaStudents")
) || [];

let selectedDate = document.getElementById("date");

selectedDate.value = new Date().toLocaleDateString(
"en-CA"
);

function saveData() {
  localStorage.setItem(
    "parindaStudents",
    JSON.stringify(students)
  );
  alert("Attendance Saved Successfully!");
}

function addStudent() {

  let name = document.getElementById("studentName").value.trim();

  if(name === "") {
    alert("Please Enter Student Name");
    return;
  }

  students.push({
    name: name,
    attendance: {}
  });

  document.getElementById("studentName").value = "";

  saveSilent();
  showStudents();
}

function markAttendance(index,status) {

  let date = selectedDate.value;

  students[index].attendance[date] = status;

  saveSilent();
  showStudents();
}

function deleteStudent(index) {

  if(confirm("Delete this student?")) {
    students.splice(index,1);
    saveSilent();
    showStudents();
  }
}

function resetToday() {

  if(confirm("Reset today's attendance?")) {

    let date = selectedDate.value;

    students.forEach(student => {
      delete student.attendance[date];
    });

    saveSilent();
    showStudents();
  }
}

function saveSilent() {
  localStorage.setItem(
    "parindaStudents",
    JSON.stringify(students)
  );
}

function showStudents() {

  let list = document.getElementById("studentList");
  let search = document.getElementById("search").value.toLowerCase();

  list.innerHTML = "";

  let date = selectedDate.value;

  let present = 0;
  let absent = 0;

  students.forEach((student,index) => {

    let status = student.attendance[date] || "Not Marked";

    if(status === "Present") present++;
    if(status === "Absent") absent++;

    if(!student.name.toLowerCase().includes(search)) return;

    list.innerHTML += `
    <tr>
      <td>${index+1}</td>
      <td>${escapeHTML(student.name)}</td>
      <td>${status}</td>
      <td>
        <button class="present"
        onclick="markAttendance(${index},'Present')">
        Present
        </button>

        <button class="absent"
        onclick="markAttendance(${index},'Absent')">
        Absent
        </button>

        <button class="delete"
        onclick="deleteStudent(${index})">
        Delete
        </button>
      </td>
    </tr>
    `;
  });

  let total = students.length;
  let marked = present + absent;
  let percentage = marked ? Math.round(present/marked*100) : 0;

  document.getElementById("total").innerText = total;
  document.getElementById("presentCount").innerText = present;
  document.getElementById("absentCount").innerText = absent;
  document.getElementById("rate").innerText = percentage+"%";
  document.getElementById("bar").style.width = percentage+"%";
}

function escapeHTML(value) {
  return value.replace(/[&<>"']/g, char => ({
    '&':'&amp;',
    '<':'&lt;',
    '>':'&gt;',
    '"':'&quot;',
    "'":'&#39;'
  })[char]);
}

selectedDate.addEventListener("change",showStudents);

document.getElementById("studentName")
.addEventListener("keydown",function(e) {
  if(e.key === "Enter") addStudent();
});

showStudents();

</script>

</body>
</html>
