# will-you-be-my-galentines<3
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Will You Be My Valentine? 💘</title>
<style>
body {
    margin:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    font-family:Arial, sans-serif;
    background: linear-gradient(135deg, #ff758c, #ff7eb3);
    overflow:hidden;
}

.container {
    text-align:center;
    color:white;
}

h1 {
    font-size:2.5rem;
}

button {
    padding:15px 30px;
    font-size:1.2rem;
    margin:10px;
    border:none;
    border-radius:50px;
    cursor:pointer;
    transition:0.3s;
}

#yesBtn {
    background:white;
    color:#ff4d6d;
}

#noBtn {
    background:#ff4d6d;
    color:white;
    position:absolute;
}

.celebrate {
    font-size:3rem;
    animation: pop 0.5s ease-in-out forwards;
}

@keyframes pop {
    0% { transform:scale(0); }
    100% { transform:scale(1); }
}
</style>
</head>
<body>

<div class="container">
    <h1 id="question">Will You Be My Valentine? 💘</h1>
    <button id="yesBtn">YES ❤️</button>
    <button id="noBtn">NO 💔</button>
</div>

<script>
const noBtn = document.getElementById("noBtn");
const yesBtn = document.getElementById("yesBtn");
const question = document.getElementById("question");

noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 50);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
});

yesBtn.addEventListener("click", () => {
    question.innerHTML = "YAY!!! 💍💖 You Just Made Me The Happiest Person Alive!";
    document.body.style.background = "linear-gradient(135deg, #ff4d6d, #c9184a)";
    noBtn.style.display = "none";
    yesBtn.style.display = "none";

    const celebration = document.createElement("div");
    celebration.className = "celebrate";
    celebration.innerHTML = "💖💖💖";
    document.body.appendChild(celebration);
});
</script>

</body>
</html>
