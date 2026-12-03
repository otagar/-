<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sana Bir Sorum Var ❤️</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body {
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #ff758c 100%);
            overflow: hidden;
            text-align: center;
            padding: 20px;
        }

        .container {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(10px);
            padding: 40px 30px;
            border-radius: 25px;
            box-shadow: 0 15px 35px rgba(255, 75, 110, 0.25);
            max-width: 500px;
            width: 100%;
            z-index: 10;
            transition: all 0.5s ease;
        }

        h1 {
            color: #d6336c;
            font-size: 2rem;
            margin-bottom: 30px;
            line-height: 1.4;
        }

        .buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        button {
            background: linear-gradient(45deg, #ff4b72, #ff758c);
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.2rem;
            font-weight: 600;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 8px 20px rgba(255, 75, 114, 0.4);
            transition: transform 0.2s, box-shadow 0.2s;
        }

        button:hover {
            transform: scale(1.08);
            box-shadow: 0 12px 25px rgba(255, 75, 114, 0.6);
        }

        button:active {
            transform: scale(0.95);
        }

        /* İkinci ekran (Mesaj) */
        #final-message {
            display: none;
            animation: fadeIn 1s ease forwards;
        }

        #final-message p {
            color: #b5179e;
            font-size: 1.4rem;
            font-weight: 600;
            line-height: 1.6;
        }

        /* Sıçrayan Kalpler Animasyonu */
        .heart {
            position: fixed;
            font-size: 24px;
            user-select: none;
            pointer-events: none;
            z-index: 5;
            animation: flyUp linear forwards;
        }

        @keyframes flyUp {
            0% {
                transform: translateY(0) scale(0.5) rotate(0deg);
                opacity: 1;
            }
            50% {
                opacity: 1;
            }
            100% {
                transform: translateY(-110vh) scale(1.5) rotate(360deg);
                opacity: 0;
            }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.9); }
            to { opacity: 1; transform: scale(1); }
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- İlk Ekran -->
        <div id="question-screen">
            <h1>Benimle çıkar mısın? ❤️</h1>
            <div class="buttons">
                <button onclick="evetTiklandi()">Evet</button>
                <button onclick="evetTiklandi()">Evet</button>
            </div>
        </div>

        <!-- İkinci Ekran -->
        <div id="final-message">
            <p>Seni seviyorum, hayatımın geri kalanını seninle devam ettirmek istiyorum. Tekrardan soruyorum, benimle çıkar mısın? 💖</p>
        </div>
    </div>

    <script>
        const kalpler = ['❤️', '💖', '💗', '💓', '💞', '💕', '💜', '💛', '💚', '💙', '🧡', '✨', '🌸'];

        function kalpOlustur() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            
            // Rastgele renkli kalp veya parıltı seç
            heart.innerText = kalpler[Math.floor(Math.random() * kalpler.length)];
            
            // Ekranın altından rastgele bir yatay konumdan başlat
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.bottom = '-50px';
            
            // Rastgele boyut ve hız
            const size = Math.random() * 25 + 20; // 20px ile 45px arası
            heart.style.fontSize = size + 'px';
            
            const duration = Math.random() * 2 + 2; // 2 ile 4 saniye arası
            heart.style.animationDuration = duration + 's';

            document.body.appendChild(heart);

            // Animasyon bitince elementi temizle
            setTimeout(() => {
                heart.remove();
            }, duration * 1000);
        }

        function evetTiklandi() {
            // Butonları gizle
            document.getElementById('question-screen').style.display = 'none';

            // Ekrana yoğun bir şekilde kalpler sıçrat
            for (let i = 0; i < 40; i++) {
                setTimeout(kalpOlustur, i * 25);
            }

            // Sürekli kalp yağmuru devam etsin
            setInterval(kalpOlustur, 150);

            // Tam 1 saniye (1000 milisaniye) sonra mesajı göster
            setTimeout(() => {
                document.getElementById('final-message').style.display = 'block';
            }, 1000);
        }
    </script>

</body>
</html>
