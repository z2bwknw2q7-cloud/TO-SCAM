<!DOCTYPE html>  
<html lang="pl">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>💘 Walentynka</title>  
  
    <style>  
        body {  
            margin: 0;  
            height: 100vh;  
            background: linear-gradient(135deg, #ff416c, #ff4b2b);  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            font-family: 'Arial', sans-serif;  
            overflow: hidden;  
        }  
  
        .card {  
            background: rgba(255, 255, 255, 0.15);  
            backdrop-filter: blur(10px);  
            padding: 30px 20px;  
            border-radius: 20px;  
            text-align: center;  
            width: 90%;  
            max-width: 350px;  
            color: white;  
        }  
  
        h1 {  
            font-size: 22px;  
            margin-bottom: 25px;  
        }  
  
        .buttons {  
            position: relative;  
            height: 120px;  
        }  
  
        button {  
            padding: 14px 22px;  
            font-size: 16px;  
            border-radius: 12px;  
            border: none;  
            cursor: pointer;  
            position: absolute;  
            transition: 0.2s;  
        }  
  
        #yes {  
            background: #2ecc71;  
            color: white;  
            left: 20px;  
            bottom: 20px;  
        }  
  
        #no {  
            background: #e74c3c;  
            color: white;  
            right: 20px;  
            bottom: 20px;  
        }  
    </style>  
</head>  
<body>  
  
<div class="card">  
    <h1>Czy zostaniesz moją walentynką? 💖</h1>  
  
    <div class="buttons">  
        <button id="yes" onclick="yesClick()">Tak 💘</button>  
        <button id="no" ontouchstart="moveNo()" onmouseover="moveNo()">Nie 💔</button>  
    </div>  
</div>  
  
<script>  
    function moveNo() {  
        const noBtn = document.getElementById("no");  
        const maxX = window.innerWidth - noBtn.offsetWidth - 20;  
        const maxY = window.innerHeight - noBtn.offsetHeight - 20;  
  
        const x = Math.random() * maxX;  
        const y = Math.random() * maxY;  
  
        noBtn.style.left = x + "px";  
        noBtn.style.top = y + "px";  
    }  
  
    function yesClick() {  
        document.body.innerHTML = `  
            <div style="  
                color:white;  
                text-align:center;  
                font-size:26px;  
                padding:20px;">  
                Wiedziałem 😍💖<br><br>  
                Chodź uprawiać sex mała! 💘  
            </div>  
        `;  
    }  
</script>  
  
</body>  
</html>  
