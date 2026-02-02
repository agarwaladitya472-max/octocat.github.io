# octocat.github.io
Happy Valentines Day Sweetu
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>Valentine’s Day 🎡</title>
    <link rel="stylesheet" href="styles.css"/>
</head>
<body>
    <div class="container">
        <h1>💘 Will You Be My Valentine?</h1>
        <div class="btn-group">
            <button id="yesBtn">Yes 💗</button>
            <button id="noBtn">No 💔</button>
        </div>
        <p id="message"></p>
    </div>
    <script src="script.js"></script>
</body>
</html>
body {
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    text-align: center;
    height: 100vh;
    overflow: hidden;
}

.container {
    position: relative;
    top: 20%;
}

h1 {
    font-size: 2.6rem;
    color: white;
    text-shadow: 2px 2px 12px rgba(0,0,0,0.3);
    margin-bottom: 30px;
}

button {
    margin: 10px;
    padding: 15px 30px;
    font-size: 1.2rem;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: transform 0.3s ease;
}

#yesBtn {
    background: #ff4b5c;
    color: white;
}

#noBtn {
    background: #ffafc4;
    color: white;
}

#message {
    font-size: 1.8rem;
    margin-top: 25px;
    color: #fff;
}
const yesBtn = document.getElementById("yesBtn");
const noBtn = document.getElementById("noBtn");
const msg = document.getElementById("message");

// Move NO button randomly when cursor gets close
noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (window.innerWidth - 120);
    const y = Math.random() * (window.innerHeight - 80);
    noBtn.style.position = "absolute";
    noBtn.style.left = `${x}px`;
    noBtn.style.top = `${y}px`;
});

// YES button click
yesBtn.addEventListener("click", () => {
    msg.textContent = "💘 I knew you’d say yes! Happy Valentine’s Day! 💘";
    yesBtn.style.display = "none";
    noBtn.style.display = "none";
});
