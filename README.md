<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>محمد اريد اعترفلك بشي</title>
<style>
    body {
        margin: 0;
        padding: 0;
        overflow: hidden;
        font-family: Arial, sans-serif;
        text-align: center;
        color: white;
    }

    body::before {
        content: "";
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: linear-gradient(45deg, #ff4b69, #ff1744, #ff6e7f, #ff003c);
        background-size: 400% 400%;
        animation: gradient 10s ease infinite;
        z-index: -2;
    }

    @keyframes gradient {
        0% { background-position: 0% 50%; }
        50% { background-position: 100% 50%; }
        100% { background-position: 0% 50%; }
    }

    .heart {
        position: fixed;
        bottom: -20px;
        color: red;
        font-size: 24px;
        animation: floatUp 5s linear infinite;
    }

    @keyframes floatUp {
        0% { transform: translateY(0) scale(1); opacity: 1; }
        100% { transform: translateY(-800px) scale(1.5); opacity: 0; }
    }

    h1 {
        margin-top: 120px;
        font-size: 3rem;
        text-shadow: 0 0 10px #ffbfd0;
    }

    .heart-btn {
        background-color: #ff1744;
        border: none;
        color: white;
        padding: 15px 25px;
        font-size: 16px;
        border-radius: 50%;
        cursor: pointer;
        margin: 20px;
        width: 180px;
        height: 180px;
        transition: 0.3s;
        box-shadow: 0 0 15px rgba(255, 0, 72, 0.7);
    }

    .heart-btn:hover {
        transform: scale(1.1);
    }

    #msg {
        margin-top: 40px;
        font-size: 2rem;
        color: white;
    }
</style>
</head>
<body>

<h1 id="mainText">محمد اريد اعترفلك بشي ♥</h1>

<button id="btnYes" class="heart-btn" onclick="showMessage()">شنو هوه</button>
<button id="btnNo" class="heart-btn" onclick="hideMessage()">ماريد اعرف</button>

<div id="msg"></div>

<audio autoplay loop>
    <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_7c878f2c39.mp3?filename=romantic-melody-10937.mp3" type="audio/mp3">
</audio>

<script>
    function createHeart() {
        const heart = document.createElement("div");
        heart.classList.add("heart");
        heart.innerHTML = "❤";
        heart.style.left = Math.random() * 100 + "vw";
        heart.style.animationDuration = (Math.random() * 3 + 3) + "s";
        document.body.appendChild(heart);
        setTimeout(() => heart.remove(), 5000);
    }

    setInterval(createHeart, 300);

    function showMessage() {
        document.getElementById('mainText').textContent = "I Love You Mohammed ♥";
        document.getElementById('msg').textContent = "";
    }

    function hideMessage() {
        document.getElementById('msg').textContent = "";
    }
</script>

</body>
</html>
