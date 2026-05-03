<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>عيد ميلاد سعيد 🎉</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: linear-gradient(135deg, #ff758c, #ff7eb3);
    overflow: hidden;
    color: white;
    text-align: center;
}

/* شاشة الهدية */
.gift-screen {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    cursor: pointer;
}

.gift {
    font-size: 80px;
    animation: bounce 1s infinite;
}

@keyframes bounce {
    0%,100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
}

/* الكارت */
.card {
    display: none;
    position: relative;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(0,0,0,0.4);
    padding: 20px;
    border-radius: 20px;
    width: 90%;
    max-width: 350px;
    margin: auto;
}

img {
    width: 100%;
    border-radius: 15px;
    margin-top: 10px;
}

button {
    margin-top: 15px;
    padding: 10px 20px;
    border: none;
    border-radius: 10px;
    background: white;
    color: #ff4d6d;
    font-weight: bold;
    cursor: pointer;
}

p {
    white-space: pre-line;
}

/* القلوب */
.heart {
    position: absolute;
    color: red;
    font-size: 20px;
    animation: float 6s linear infinite;
}

@keyframes float {
    0% {
        transform: translateY(100vh);
        opacity: 1;
    }
    100% {
        transform: translateY(-10vh);
        opacity: 0;
    }
}
</style>

</head>
<body>

<!-- شاشة الهدية -->
<div class="gift-screen" onclick="openGift()">
    <div class="gift">🎁</div>
    <p>اضغط على الهدية 🎁</p>
</div>

<!-- الكارت -->
<div class="card" id="card">
    <h2>عيد ميلاد سعيد يا منة ❤️</h2>

    <p id="message">اضغط هنا وشوف المفاجأة 🎁</p>

    <button onclick="showMessage()">افتح الرسالة</button>

    <div id="images" style="display:none;">
        <img src="photo1.jpg">
        <img src="photo2.jpg">
    </div>

    <div id="music" style="display:none;">
        <iframe width="250" height="140"
        src="https://www.youtube.com/embed/pE49WK-oNjU?autoplay=1"
        frameborder="0" allow="autoplay"></iframe>
    </div>
</div>

<script>
function openGift() {
    document.querySelector(".gift-screen").style.display = "none";
    document.getElementById("card").style.display = "block";
}

function showMessage() {
    document.getElementById("message").innerText =
`النهاردة اهم يوم عندي هو عيد ميلاد اهم حاجة حصلتلي واهم شخص جالي في حياتي. 
من ساعة ما عرفتك يا حياتي وانتي كنتي مصدر سعادة وحياتي رجعتي من تاني بسببك وحبيت كل تفصيلا فيكي وخليتي يومي يبقي مش مكتمل من غيرك وحياتي احلي بيكي وبكلامك وتفاصيلك معايا.
بتوحشيني لما بتكوني مشغولة ودايما علي بالي كل يوم وكل دقيقة في حياتي...
كل سنة وانتي معايا يا احلي هدية جاتلي في حياتي ❤️`;

    document.getElementById("images").style.display = "block";
    document.getElementById("music").style.display = "block";

    createHearts();
}

function createHearts() {
    for (let i = 0; i < 30; i++) {
        let heart = document.createElement("div");
        heart.className = "heart";
        heart.innerHTML = "❤️";
        heart.style.left = Math.random() * 100 + "vw";
        heart.style.animationDuration = (Math.random() * 3 + 3) + "s";
        document.body.appendChild(heart);

        setTimeout(() => {
            heart.remove();
        }, 6000);
    }
}
</script>

</body>
</html>
