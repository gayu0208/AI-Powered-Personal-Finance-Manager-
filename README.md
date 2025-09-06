<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Personal Finance Manager</title>
  <style>
    body {
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      margin: 0;
      padding: 0;
      background: linear-gradient(135deg, #a18cd1, #fbc2eb);
      color: #333;
      height: 100vh;
    }
    .page {
      display: none;
      padding: 25px;
      animation: fadeIn 0.6s ease-in-out;
    }
    .active {
      display: block;
    }
    h2 {
      text-align: center;
      color: #4a3f73;
    }
    input, select {
      padding: 10px;
      margin: 10px 0;
      border-radius: 8px;
      border: 1px solid #ccc;
      width: 100%;
      font-size: 15px;
    }
    button {
      margin-top: 15px;
      padding: 10px 18px;
      border: none;
      border-radius: 8px;
      background: #6a5acd;
      color: white;
      font-size: 15px;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover {
      background: #483d8b;
    }
    .card {
      background: white;
      padding: 15px;
      margin: 15px 0;
      border-radius: 12px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.15);
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 15px;
      background: white;
      border-radius: 10px;
      overflow: hidden;
    }
    th, td {
      padding: 12px;
      border-bottom: 1px solid #ddd;
    }
    th {
      background: #6a5acd;
      color: white;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

  <!-- Page 1: Login -->
  <div id="login" class="page active">
    <h2>Login</h2>
    <input type="text" id="username" placeholder="Enter username"><br>
    <input type="password" id="password" placeholder="Enter password"><br>
    <button onclick="login()">Login</button>
    <p id="loginMsg"></p>
  </div>

  <!-- Page 2: Income & Expense Tracker -->
  <div id="tracker" class="page">
    <h2>Income & Expense Tracker</h2>
    <select id="type">
      <option value="income">Income</option>
      <option value="expense">Expense</option>
    </select><br>
    <input type="number" id="amount" placeholder="Enter amount"><br>
    <input type="text" id="category" placeholder="Enter category"><br>
    <button onclick="addEntry()">Add Entry</button>

    <div class="card">
      <p><b>Total Income:</b> ₹<span id="totalIncome">0</span></p>
      <p><b>Total Expense:</b> ₹<span id="totalExpense">0</span></p>
      <p><b>Balance:</b> ₹<span id="balance">0</span></p>
    </div>

    <table>
      <thead>
        <tr>
          <th>Type</th>
          <th>Amount</th>
          <th>Category</th>
        </tr>
      </thead>
      <tbody id="entryList"></tbody>
    </table>
    <button onclick="showPage('charts')">Next ➡️</button>
  </div>

  <!-- Page 3: Charts -->
  <div id="charts" class="page">
    <h2>Expense Chart</h2>
    <canvas id="expenseChart" width="350" height="350"></canvas>
    <button onclick="showPage('goals')">Next ➡️</button>
  </div>

  <!-- Page 4: Goals & AI Detection -->
  <div id="goals" class="page">
    <h2>Goals & AI Advice</h2>
    <input type="number" id="goalAmount" placeholder="Enter saving goal"><br>
    <button onclick="checkGoal()">Check Goal</button>
    <p id="goalMsg"></p>
    <button onclick="showPage('budget')">Next ➡️</button>
  </div>

  <!-- Page 5: Budget Plan -->
  <div id="budget" class="page">
    <h2>Budget Plan for Next Month</h2>
    <div id="budgetPlan" class="card"></div>
    <button onclick="generateBudget()">Generate Plan</button>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
    let income = 0, expense = 0;
    let entries = [];
    let myChart = null; // store chart instance

    function showPage(pageId) {
      document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
      document.getElementById(pageId).classList.add('active');
    }

    // Login
    function login() {
      const user = document.getElementById("username").value;
      const pass = document.getElementById("password").value;
      if(user === "admin" && pass === "1234"){
        document.getElementById("loginMsg").innerText = "Login successful!";
        showPage('tracker');
      } else {
        document.getElementById("loginMsg").innerText = "Invalid credentials!";
      }
    }

    // Add entry
    function addEntry() {
      let type = document.getElementById("type").value;
      let amt = parseFloat(document.getElementById("amount").value);
      let cat = document.getElementById("category").value;

      if(isNaN(amt) || amt <= 0) return alert("Enter valid amount");

      if(type === "income") {
        income += amt;
      } else {
        expense += amt;
      }

      entries.push({type, amt, cat});
      updateUI();
    }

    function updateUI() {
      let balance = income - expense;
      document.getElementById("totalIncome").innerText = income;
      document.getElementById("totalExpense").innerText = expense;
      document.getElementById("balance").innerText = balance;

      let entryHTML = "";
      entries.forEach(e => {
        entryHTML += `<tr><td>${e.type}</td><td>₹${e.amt}</td><td>${e.cat}</td></tr>`;
      });
      document.getElementById("entryList").innerHTML = entryHTML;
      renderChart();
    }

    // Chart
    function renderChart() {
      let ctx = document.getElementById('expenseChart').getContext('2d');
      let categories = {};
      entries.filter(e => e.type === "expense").forEach(e => {
        categories[e.cat] = (categories[e.cat] || 0) + e.amt;
      });

      // Destroy previous chart if exists
      if(myChart) myChart.destroy();

      myChart = new Chart(ctx, {
        type: 'pie',
        data: {
          labels: Object.keys(categories),
          datasets: [{
            data: Object.values(categories),
            backgroundColor: ["#FF6384","#36A2EB","#FFCE56","#4BC0C0","#9966FF","#FF9F40","#C9CBCF"]
          }]
        },
        options: {
          responsive: true,
          plugins: {
            legend: { position: 'bottom' }
          }
        }
      });
    }

    // Goal & AI advice
    function checkGoal() {
      let goal = parseFloat(document.getElementById("goalAmount").value);
      let balance = income - expense;
      let msg = "";
      if(balance >= goal) {
        msg = "✅ You can reach your goal!";
      } else {
        msg = "⚠️ Spend less on unwanted items to reach your goal.";
      }
      document.getElementById("goalMsg").innerText = msg;
    }

    // Budget plan
    function generateBudget() {
      let balance = income - expense;
      let plan = `
        <p>Next Month Budget Suggestion:</p>
        <ul>
          <li>Save 30%: ₹${(balance * 0.3).toFixed(2)}</li>
          <li>Needs 50%: ₹${(balance * 0.5).toFixed(2)}</li>
          <li>Wants 20%: ₹${(balance * 0.2).toFixed(2)}</li>
        </ul>
      `;
      document.getElementById("budgetPlan").innerHTML = plan;
    }
  </script>
</body>
</html>
