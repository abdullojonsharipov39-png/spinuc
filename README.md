<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>UC Spin Wheel</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: radial-gradient(circle at center, #0f0f0f, #000000);
      font-family: 'Poppins', sans-serif;
      color: #fff;
      overflow: hidden;
    }

    h1 {
      position: absolute;
      top: 20px;
      font-size: 28px;
      text-align: center;
      width: 100%;
      color: gold;
      text-shadow: 0 0 15px orange, 0 0 30px red;
    }

    .wheel-container {
      position: relative;
      width: 450px;
      height: 450px;
      border-radius: 50%;
      border: 12px solid gold;
      box-shadow: 0 0 40px gold, 0 0 80px orange;
      overflow: hidden;
    }

    canvas {
      width: 100%;
      height: 100%;
      border-radius: 50%;
    }

    .spin-btn {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background: radial-gradient(circle, gold, orange);
      border: none;
      padding: 25px 45px;
      border-radius: 50%;
      font-size: 22px;
      font-weight: bold;
      cursor: pointer;
      box-shadow: 0 0 20px yellow, 0 0 40px red;
      transition: 0.3s;
    }

    .spin-btn:hover {
      transform: translate(-50%, -50%) scale(1.1);
    }

    .pointer {
      position: absolute;
      top: -25px;
      left: 50%;
      transform: translateX(-50%);
      width: 0;
      height: 0;
      border-left: 25px solid transparent;
      border-right: 25px solid transparent;
      border-bottom: 40px solid red;
      filter: drop-shadow(0 0 10px yellow);
    }

    .result {
      margin-top: 20px;
      font-size: 24px;
      font-weight: bold;
      text-align: center;
      color: #00ffea;
      text-shadow: 0 0 10px cyan, 0 0 20px blue;
    }
  </style>
</head>
<body>
  <h1>🎯 PUBG UC Spin Wheel 🎯</h1>
  <div class="wheel-container">
    <div class="pointer"></div>
    <canvas id="wheel"></canvas>
    <button class="spin-btn" onclick="spin()">SPIN</button>
  </div>
  <div class="result" id="result"></div>

  <script>
    const wheel = document.getElementById("wheel");
    const ctx = wheel.getContext("2d");
    const result = document.getElementById("result");

    let slices = [
      "60 UC", "120 UC", "300 UC", 
      "500 UC", "Nothing", "Royal Pass", 
      "Classic Crate", "Lucky Spin"
    ];
    let colors = [
      "#FFD700", "#FF4500", "#32CD32", 
      "#1E90FF", "#DC143C", "#9400D3", 
      "#00CED1", "#FF1493"
    ];
    let startAngle = 0;

    function drawWheel() {
      let arc = Math.PI * 2 / slices.length;
      for (let i = 0; i < slices.length; i++) {
        ctx.beginPath();
        ctx.fillStyle = colors[i];
        ctx.moveTo(225, 225);
        ctx.arc(225, 225, 225, startAngle, startAngle + arc);
        ctx.fill();
        ctx.save();
        ctx.translate(225, 225);
        ctx.rotate(startAngle + arc / 2);
        ctx.fillStyle = "white";
        ctx.font = "bold 18px Arial";
        ctx.fillText(slices[i], 90, 10);
        ctx.restore();
        startAngle += arc;
      }
    }

    function spin() {
      let spinAngle = Math.random() * 360 + 3600; 
      let duration = 5000;
      let start = null;

      function animate(timestamp) {
        if (!start) start = timestamp;
        let progress = timestamp - start;
        let rotation = easeOut(progress, 0, spinAngle, duration);
        ctx.clearRect(0, 0, 500, 500);
        ctx.save();
        ctx.translate(225, 225);
        ctx.rotate(rotation * Math.PI / 180);
        ctx.translate(-225, -225);
        drawWheel();
        ctx.restore();

        if (progress < duration) {
          requestAnimationFrame(animate);
        } else {
          let degrees = rotation % 360;
          let index = Math.floor((slices.length - (degrees / (360 / slices.length))) % slices.length);
          result.textContent = "🎉 You won: " + slices[index];
        }
      }
      requestAnimationFrame(animate);
    }

    function easeOut(t, b, c, d) {
      t /= d;
      return -c * t*(t-2) + b;
    }

    drawWheel();
  </script>
</body>
</html>
