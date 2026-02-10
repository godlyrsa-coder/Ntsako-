# Ntsako-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Be My Valentine 💖</title>

  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: 'Comic Sans MS', cursive, sans-serif;
      overflow: hidden;
    }

    .container {
      text-align: center;
      background: rgba(255, 255, 255, 0.85);
      padding: 30px 40px;
      border-radius: 25px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      max-width: 90%;
    }

    h1 {
      font-size: 2.2em;
      color: #d6336c;
      margin-bottom: 10px;
    }

    p {
      font-size: 1.2em;
      margin-bottom: 25px;
    }

    .decor {
      font-size: 2em;
      margin-bottom: 15px;
    }

    button {
      font-size: 1.1em;
      padding: 12px 25px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      margin: 10px;
    }

    #yesBtn {
      background-color: #ff4d6d;
      color: white;
    }

    #noBtn {
      background-color: #adb5bd;
      color: white;
      position: absolute;
    }

    .message {
      display: none;
      font-size: 1.5em;
      color: #e03131;
      margin-top: 20px;
    }
  </style>
</head>

<body>
  <div class="container">
    <div class="decor">💘💝💘</div>
    <h1>TSHOLETSO 💖</h1>
    <p>Will you be my Valentine?</p>

    <button id="yesBtn">Yes 💕</button>
    <button id="noBtn">No 😢</button>

    <div class="message" id="loveMessage">
      YAY TSHOLETSO!! 💖  
      I knew you’d say yes 🥰
    </div>
  </div>

  <script>
    const noBtn = document.getElementById("noBtn");
    const yesBtn = document.getElementById("yesBtn");
    const message = document.getElementById("loveMessage");

    noBtn.addEventListener("mouseover", () => {
      const x = Math.random() * (window.innerWidth - 100);
      const y = Math.random() * (window.innerHeight - 50);
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    });

    yesBtn.addEventListener("click", () => {
      message.style.display = "block";
      yesBtn.style.display = "none";
      noBtn.style.display = "none";
    });
  </script>
</body>
</html>
