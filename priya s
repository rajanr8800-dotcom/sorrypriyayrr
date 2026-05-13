<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>सॉरी प्रिया 💖</title>

<style>
    body{
        margin:0;
        padding:0;
        font-family: Arial, sans-serif;
        background: linear-gradient(to right,#ffd6e7,#fff0f5);
        overflow-x:hidden;
    }

    .container{
        text-align:center;
        padding:40px;
    }

    h1{
        color:#ff2e74;
        font-size:50px;
    }

    p{
        font-size:22px;
        color:#444;
        max-width:850px;
        margin:auto;
        line-height:1.8;
    }

    .card{
        background:white;
        padding:30px;
        border-radius:20px;
        box-shadow:0 10px 25px rgba(0,0,0,0.15);
        margin-top:30px;
        display:inline-block;
    }

    img{
        width:300px;
        border-radius:20px;
        margin-top:20px;
        box-shadow:0 5px 15px rgba(0,0,0,0.2);
    }

    button{
        margin-top:25px;
        padding:15px 35px;
        border:none;
        background:#ff4f87;
        color:white;
        font-size:20px;
        border-radius:50px;
        cursor:pointer;
        transition:0.3s;
    }

    button:hover{
        background:#ff2168;
        transform:scale(1.05);
    }

    .heart{
        position:fixed;
        color:red;
        font-size:25px;
        animation:float 5s linear infinite;
    }

    @keyframes float{
        0%{
            transform:translateY(100vh);
            opacity:1;
        }
        100%{
            transform:translateY(-10vh);
            opacity:0;
        }
    }
</style>
</head>

<body>

<div class="container">

    <div class="card">
        <h1>प्रिय प्रिया 💖</h1>

        <p>
            मुझे सच में बहुत बुरा लग रहा है कि तुम मुझसे नाराज़ हो।  
            अगर मेरी किसी बात से तुम्हें दुख पहुँचा हो, तो उसके लिए दिल से माफ़ी चाहता हूँ।  
            तुम मेरे लिए बहुत खास हो और मैं कभी नहीं चाहूँगा कि हमारी दोस्ती में दूरी आए।  
            <br><br>
            कृपया गुस्सा छोड़ दो ना 😊  
            तुम्हारी मुस्कान बहुत प्यारी है और तुम्हारा खुश रहना मेरे लिए बहुत मायने रखता है।
        </p>

        <img src="https://images.unsplash.com/photo-1518199266791-5375a83190b7?q=80&w=1000&auto=format&fit=crop" alt="Cute Flowers">

        <br>

        <button onclick="showMessage()">
            मुझे माफ़ कर दो 💌
        </button>
    </div>
</div>

<script>
function showMessage(){
    alert("प्रिया 😊\n\nतुम सबसे अच्छी दोस्त हो।\nकृपया अब गुस्सा मत रहो 💖");
}

function createHeart(){
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "💖";

    heart.style.left = Math.random() * 100 + "vw";
    heart.style.animationDuration = (Math.random()*3 + 2) + "s";

    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 5000);
}

setInterval(createHeart, 300);
</script>

</body>
</html>
