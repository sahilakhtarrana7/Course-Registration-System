# Course-Registration-System
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Course Registration System with Greedy Algorithm</title>

  <style>

    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family:Arial, sans-serif;
    }

    body{
      background:#f4f4f4;
      color:#333;
    }

    header{
      background:#1e3a8a;
      color:white;
      text-align:center;
      padding:20px;
    }

    nav{
      margin-top:10px;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin:0 15px;
      font-weight:bold;
    }

    .hero{
      background:linear-gradient(to right,#1e3a8a,#3b82f6);
      color:white;
      text-align:center;
      padding:80px 20px;
    }

    .hero button{
      margin-top:20px;
      padding:10px 20px;
      border:none;
      border-radius:5px;
      cursor:pointer;
      background:white;
      color:#1e3a8a;
      font-size:16px;
    }

    .about{
      padding:50px 20px;
      text-align:center;
    }

    .cards{
      display:flex;
      justify-content:center;
      flex-wrap:wrap;
      gap:20px;
      margin-top:30px;
    }

    .card{
      background:white;
      width:250px;
      padding:20px;
      border-radius:10px;
      box-shadow:0 2px 10px rgba(0,0,0,0.1);
    }

    .registration{
      background:white;
      padding:50px 20px;
      text-align:center;
    }

    .form-box{
      max-width:400px;
      margin:auto;
      display:flex;
      flex-direction:column;
      gap:15px;
    }

    input, select{
      padding:12px;
      border:1px solid #ccc;
      border-radius:5px;
    }

    button{
      padding:12px;
      border:none;
      border-radius:5px;
      background:#2563eb;
      color:white;
      cursor:pointer;
    }

    .result{
      margin-top:30px;
      font-size:18px;
      font-weight:bold;
    }

    .developer{
      padding:50px 20px;
      text-align:center;
    }

    .developer-box{
      background:white;
      max-width:500px;
      margin:auto;
      padding:25px;
      border-radius:10px;
      box-shadow:0 2px 10px rgba(0,0,0,0.1);
    }

    footer{
      background:#111827;
      color:white;
      text-align:center;
      padding:15px;
      margin-top:20px;
    }

  </style>
</head>

<body>

<header>

  <h1>Course Registration System with Greedy Algorithm</h1>

  <nav>
    <a href="#">Home</a>
    <a href="#">Features</a>
    <a href="#">Registration</a>
    <a href="#">Developer</a>
  </nav>

</header>

<section class="hero">

  <h2>Smart Course Allocation System</h2>

  <p>
    A simple project using Greedy Algorithm for course registration.
  </p>

  <button onclick="welcomeMessage()">
    Start Registration
  </button>

</section>

<section class="about">

  <h2>Project Features</h2>

  <div class="cards">

    <div class="card">
      <h3>Course Allocation</h3>
      <p>Allocates courses based on priority.</p>
    </div>

    <div class="card">
      <h3>Greedy Algorithm</h3>
      <p>Uses a simple greedy approach for selection.</p>
    </div>

    <div class="card">
      <h3>Real-Time Result</h3>
      <p>Displays instant registration results.</p>
    </div>

  </div>

</section>

<section class="registration">

  <h2>Course Registration</h2>

  <div class="form-box">

    <input type="text" id="student" placeholder="Enter Student Name">

    <select id="course">

      <option value="">Select Course</option>

      <option value="Cyber Security">
        Cyber Security
      </option>

      <option value="Artificial Intelligence">
        Artificial Intelligence
      </option>

      <option value="Data Science">
        Data Science
      </option>

    </select>

    <input type="number" id="priority"
    placeholder="Enter Priority (1 Highest)">

    <button onclick="registerCourse()">
      Register Course
    </button>

  </div>

  <div class="result" id="result"></div>

</section>

<section class="developer">

  <h2>Developer Details</h2>

  <div class="developer-box">

    <h3>Group Members</h3>

    <p>Syed Sahil Akhtar Rana</p>

    <p>Husne Ramjan</p>

    <p>Ripul Deka</p>

    <br>

    <p><b>Course:</b> BCA in Cybersecurity</p>

    <p><b>University:</b> Assam down town University</p>

    <br>

    <p>
      This project is developed using HTML, CSS and JavaScript
      to demonstrate a Course Registration System with Greedy Algorithm.
    </p>

  </div>

</section>

<footer>

  <p>
    © 2026 Course Registration System | Group 48
  </p>

</footer>

<script>

  function welcomeMessage(){

    alert("Welcome to Course Registration System!");

  }

  function registerCourse(){

    let student =
    document.getElementById("student").value;

    let course =
    document.getElementById("course").value;

    let priority =
    document.getElementById("priority").value;

    let result =
    document.getElementById("result");

    if(student === "" || course === "" || priority === ""){

      result.innerHTML =
      "Please fill all fields.";

      result.style.color = "red";

      return;
    }

    if(priority == 1){

      result.innerHTML =
      student + " successfully got " + course +
      " course using Greedy Algorithm.";

      result.style.color = "green";
    }

    else{

      result.innerHTML =
      student + " added to waiting list for " +
      course + ".";

      result.style.color = "orange";
    }

  }

</script>

</body>
</html>
