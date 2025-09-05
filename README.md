<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>حاسبة الوقت</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      padding: 30px;
      background: #f2f2f2;
    }
    h1 {
      margin-bottom: 20px;
    }
    #timer {
      font-size: 40px;
      font-weight: bold;
      margin: 20px 0;
    }
    select, button {
      padding: 10px;
      margin: 10px;
      font-size: 16px;
    }
    #result {
      font-size: 24px;
      font-weight: bold;
      margin-top: 20px;
      color: #333;
    }
  </style>
</head>
<body>
  <h1>⏱️ حاسبة الوقت</h1>

  <div id="timer">00:00:00</div>

  <div>
    <label>السعر:</label>
    <select id="rate">
      <option value="20">20 جنيه/ساعة</option>
      <option value="25">25 جنيه/ساعة</option>
      <option value="30">30 جنيه/ساعة</option>
    </select>
  </div>

  <div>
    <label>المضاعفة:</label>
    <select id="multiplier">
      <option value="1">×1</option>
      <option value="2">×2</option>
      <option value="3">×3</option>
      <option value="4">×4</option>
    </select>
  </div>

  <div id="result">الإجمالي: 0 جنيه</div>

  <div>
    <button onclick="startTimer()">Start</button>
    <button onclick="stopTimer()">Stop</button>
    <button onclick="resetTimer()">Reset</button>
  </div>

  <script>
    let seconds = 0;
    let timerInterval;

    function updateTimer() {
      let hrs = Math.floor(seconds / 3600);
      let mins = Math.floor((seconds % 3600) / 60);
      let secs = seconds % 60;

      document.getElementById("timer").innerText =
        `${hrs.toString().padStart(2, '0')}:` +
        `${mins.toString().padStart(2, '0')}:` +
        `${secs.toString().padStart(2, '0')}`;

      updateCost();
    }

    function startTimer() {
      if (!timerInterval) {
        timerInterval = setInterval(() => {
          seconds++;
          updateTimer();
        }, 1000);
      }
    }

    function stopTimer() {
      clearInterval(timerInterval);
      timerInterval = null;
    }

    function resetTimer() {
      stopTimer();
      seconds = 0;
      updateTimer();
    }

    function updateCost() {
      let rate = parseInt(document.getElementById("rate").value);
      let multiplier = parseInt(document.getElementById("multiplier").value);
      let hours = seconds / 3600;
      let total = hours * rate * multiplier;

      document.getElementById("result").innerText =
        "الإجمالي: " + total.toFixed(2) + " جنيه";
    }
  </script>
</body>
</html>
