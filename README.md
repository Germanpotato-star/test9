# test9
bouncing ball
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bouncing Ball</title>

<style>
body {
    margin: 0;
    background: #222;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    font-family: Arial, sans-serif;
}

canvas {
    background: white;
    border: 4px solid black;
}

#info {
    position: absolute;
    top: 20px;
    color: white;
    font-size: 24px;
}
</style>
</head>
<body>

<div id="info">Bounces: 0</div>

<canvas id="gameCanvas" width="800" height="500"></canvas>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

let bounceCount = 0;

const ball = {
    x: 400,
    y: 250,
    radius: 20,
    dx: 5,
    dy: 4
};

function update() {
    ball.x += ball.dx;
    ball.y += ball.dy;

    // Left / Right walls
    if (ball.x + ball.radius >= canvas.width ||
        ball.x - ball.radius <= 0) {
        ball.dx *= -1;
        bounceCount++;
    }

    // Top / Bottom walls
    if (ball.y + ball.radius >= canvas.height ||
        ball.y - ball.radius <= 0) {
        ball.dy *= -1;
        bounceCount++;
    }

    document.getElementById("info").textContent =
        "Bounces: " + bounceCount;
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    ctx.beginPath();
    ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
    ctx.fillStyle = "red";
    ctx.fill();
    ctx.closePath();
}

function gameLoop() {
    update();
    draw();
    requestAnimationFrame(gameLoop);
}

gameLoop();
</script>

</body>
</html>
