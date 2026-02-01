<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Be My Valentine?</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      background: linear-gradient(135deg, #ffdee9, #b5fffc);
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
    }
    .card {
      background: white;
      padding: 30px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      width: 300px;
    }
    button {
      padding: 10px 20px;
      margin: 10px;
      border: none;
      border-radius: 20px;
      font-size: 16px;
      cursor: pointer;
    }
    .yes {
      background: #ff4d6d;
      color: white;
    }
    .no {
      background: #ccc;
    }
  </style>
</head>
<body>

  <div class="card" id="page1">
    <h2>💖 Will you be my Valentine Soumyadip? 💖</h2>
    <p>🌸🥰</p>
    <button class="yes" onclick="yesClicked()">Yes</button>
    <button class="no" onclick="noClicked()">No</button>
  </div>

  <div class="card" id="page2" style="display:none;">
    <h2>YAYYYYY!!! 💕🎉</h2>
    <p>I always knew you are the one 😍</p>
    <p>💖💖💖</p>
  </div>

  <div class="card" id="page3" style="display:none;">
    <h2>🥺 Oh this is also Yes</h2>
    <p>As if you have an option HAHA HAHAAA</p>
  </div>

  <script>
    function yesClicked() {
      document.getElementById("page1").style.display = "none";
      document.getElementById("page2").style.display = "block";
    }
    function noClicked() {
      document.getElementById("page1").style.display = "none";
      document.getElementById("page3").style.display = "block";
    }
  </script>

</body>
</html>
