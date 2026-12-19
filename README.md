# sorryyy-betaa

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>I'm Sorry ❤️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Arial', sans-serif;
    overflow: hidden;
}

/* FIRST PAGE */

#page1 {
    height: 100vh;
    width: 100%;
    background: linear-gradient(135deg, #ff9aaf, #ffb6c9);
    display: flex;
    justify-content: center;
    align-items: center;
}

.card {
    background: white;
    padding: 50px 65px;
    border-radius: 25px;
    text-align: center;
    box-shadow: 0 10px 35px #d94d7b55;
}

.card h1 {
    color: #ff5c91;
    font-size: 28px;
    margin-bottom: 20px;
}

.card p {
    color: #777;
    margin-bottom: 25px;
}

button {
    border: none;
    background: #ff5c91;
    color: white;
    padding: 13px 35px;
    font-size: 18px;
    border-radius: 30px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #ff2874;
    transform: scale(1.08);
}

/* SECOND PAGE */

#page2 {
    display: none;
    height: 100vh;
    width: 100%;
    background: linear-gradient(135deg, #ffb6c9, #ff5c91);
    position: relative;
    overflow: hidden;
    text-align: center;
}

.message {
    position: absolute;
    top: 40%;
    width: 100%;
    z-index: 10;
}

.message h1 {
    color: white;
    font-size: 55px;
    text-shadow: 2px 3px 10px #d6336c;
}

.message p {
    color: white;
    font-size: 22px;
    margin-top: 15px;
}

.sorry {
    position: absolute;
    top: -50px;
    color: white;
    font-size: 22px;
    font-weight: bold;
    text-shadow: 1px 2px 5px #e91e63;
    animation: rain linear forwards;
    pointer-events: none;
}

@keyframes rain {
    to {
        transform: translateY(115vh) rotate(360deg);
    }
}

.heart {
    position: absolute;
    font-size: 25px;
    animation: rain linear forwards;
    top: -40px;
    pointer-events: none;
}
</style>
</head>

<body>

<!-- FIRST PAGE -->

<div id="page1">
    <div class="card">
        <h1>❤️ Click for see ❤️</h1>
        <p>I have something for you...</p>
        <button onclick="showSorry()">Click 💗</button>
    </div>
</div>

<!-- SECOND PAGE -->

<div id="page2">

    <div class="message">
        <h1>I'm Sorry! ❤️</h1>
        <p>Please forgive me... 🥺</p>
        <p>You are special to me 💗</p>
    </div>

</div>

<script>

function showSorry() {

    document.getElementById("page1").style.display = "none";
    document.getElementById("page2").style.display = "block";

    // Sorry Rain
    setInterval(() => {

        let item = document.createElement("div");

        item.className = "sorry";
        item.innerHTML = Math.random() > 0.3
            ? "SORRY ❤️"
            : "I'M SORRY 🥺";

        item.style.left = Math.random() * 100 + "vw";
        item.style.animationDuration = (2 + Math.random() * 4) + "s";

        document.getElementById("page2").appendChild(item);

        setTimeout(() => {
            item.remove();
        }, 6000);

    }, 100);

    // Heart Rain
    setInterval(() => {

        let heart = document.createElement("div");

        heart.className = "heart";
        heart.innerHTML = "💗";

        heart.style.left = Math.random() * 100 + "vw";
        heart.style.animationDuration = (3 + Math.random() * 3) + "s";

        document.getElementById("page2").appendChild(heart);

        setTimeout(() => {
            heart.remove();
        }, 6000);

    }, 300);

}

</script>

</body>
</html>
