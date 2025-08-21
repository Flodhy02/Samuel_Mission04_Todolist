# Samuel_Mission04_Todolist
Resipitory untuk menyimpan Tugas mission 4_Samuel Rudianto Pakpahan_16081
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Aplikasi To Do List</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f4f6f8;
    }
    header {
      background: #007bff;
      color: white;
      padding: 20px;
      text-align: center;
    }
    .profile {
      margin: 10px 0;
    }
    .container {
      max-width: 900px;
      margin: 20px auto;
      padding: 20px;
      background: white;
      border-radius: 10px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    textarea {
      width: 100%;
      height: 60px;
      padding: 10px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    select, button {
      padding: 10px;
      margin-top: 10px;
      border-radius: 5px;
      border: none;
      cursor: pointer;
    }
    button {
      background: #007bff;
      color: white;
      margin-right: 5px;
    }
    button:hover {
      background: #0056b3;
    }
    .task {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px;
      margin: 5px 0;
      border-radius: 5px;
    }
    .task.low { background: #e8f5e9; }
    .task.medium { background: #fff8e1; }
    .task.high { background: #ffebee; }
    .done {
      text-decoration: line-through;
      color: gray;
    }
    h2 {
      margin-top: 20px;
      border-bottom: 2px solid #007bff;
      padding-bottom: 5px;
    }
  </style>
</head>
<body>

<header>
  <h1>Aplikasi To-Do List</h1>
  <div class="profile">
    <p><b>Nama:</b> Samuel Rudianto Pakpahan</p>
    <p><b>Jabatan:</b> Student Developer</p>
    <p id="date"></p>
  </div>
</header>

<div class="container">
  <h2>Buat To Do</h2>
  <textarea id="taskInput" placeholder="Tulis aktivitas di sini..."></textarea>
  <br>
  <select id="priority">
    <option value="low">Low Priority</option>
    <option value="medium">Medium Priority</option>
    <option value="high">High Priority</option>
  </select>
  <br>
  <button onclick="addTask()">Submit</button>
  <button onclick="deleteAll()">Delete All</button>

  <h2>To Do</h2>
  <div id="todoList"></div>

  <h2>Done</h2>
  <div id="doneList"></div>
</div>

<script>
  // tampilkan tanggal hari ini
  const dateElement = document.getElementById("date");
  const today = new Date();
  const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
  dateElement.textContent = today.toLocaleDateString('id-ID', options);

  function addTask() {
    const taskInput = document.getElementById("taskInput");
    const priority = document.getElementById("priority").value;
    const todoList = document.getElementById("todoList");

    if (taskInput.value.trim() === "") {
      alert("Tuliskan tugas terlebih dahulu!");
      return;
    }

    // buat elemen task
    const taskDiv = document.createElement("div");
    taskDiv.className = "task " + priority;

    const checkbox = document.createElement("input");
    checkbox.type = "checkbox";
    checkbox.onchange = function() {
      if (checkbox.checked) {
        moveToDone(taskDiv, taskInput.value);
      }
    };

    const taskText = document.createElement("span");
    taskText.textContent = taskInput.value;

    const delBtn = document.createElement("button");
    delBtn.textContent = "Delete";
    delBtn.onclick = function() {
      taskDiv.remove();
    };

    taskDiv.appendChild(checkbox);
    taskDiv.appendChild(taskText);
    taskDiv.appendChild(delBtn);

    todoList.appendChild(taskDiv);

    taskInput.value = "";
  }

  function moveToDone(taskDiv, text) {
    const doneList = document.getElementById("doneList");
    taskDiv.querySelector("span").classList.add("done");
    taskDiv.querySelector("input").disabled = true;
    doneList.appendChild(taskDiv);
  }

  function deleteAll() {
    document.getElementById("todoList").innerHTML = "";
    document.getElementById("doneList").innerHTML = "";
  }
</script>

</body>
</html>
