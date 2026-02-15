<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Valentine's Day ❤️</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', serif;
            background: linear-gradient(135deg, #1e3a8a 0%, #3b82f6 50%, #06b6d4 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
            position: relative;
        }

        /* Floating hearts background */
        .heart-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .heart {
            position: absolute;
            font-size: 20px;
            color: rgba(147, 197, 253, 0.4);
            animation: float 15s infinite;
        }

        @keyframes float {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 1;
            }
            90% {
                opacity: 1;
            }
            100% {
                transform: translateY(-100px) rotate(360deg);
                opacity: 0;
            }
        }

        /* Main card */
        .valentine-card {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 30px;
            padding: 60px 50px;
            max-width: 600px;
            width: 90%;
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.3);
            text-align: center;
            position: relative;
            z-index: 2;
            animation: slideIn 0.8s ease-out;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .big-heart {
            font-size: 80px;
            color: #06b6d4;
            animation: heartbeat 1.5s infinite;
            display: inline-block;
            margin-bottom: 20px;
            filter: drop-shadow(0 0 20px rgba(6, 182, 212, 0.5));
        }

        @keyframes heartbeat {
            0%, 100% {
                transform: scale(1);
            }
            10%, 30% {
                transform: scale(1.1);
            }
            20%, 40% {
                transform: scale(1);
            }
        }

        h1 {
            color: #e0f2fe;
            font-size: 48px;
            margin-bottom: 20px;
            font-weight: bold;
            text-shadow: 0 0 30px rgba(6, 182, 212, 0.6);
        }

        .subtitle {
            color: #bfdbfe;
            font-size: 20px;
            margin-bottom: 30px;
            font-style: italic;
        }

        .message {
            color: #f0f9ff;
            font-size: 18px;
            line-height: 1.8;
            margin-bottom: 30px;
        }

        .love-button {
            background: linear-gradient(135deg, #0891b2 0%, #06b6d4 100%);
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 18px;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(6, 182, 212, 0.4);
        }

        .love-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(6, 182, 212, 0.6);
            background: linear-gradient(135deg, #0e7490 0%, #0891b2 100%);
        }

        .love-button:active {
            transform: translateY(-1px);
        }

        /* Modal overlay */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.7);
            z-index: 10;
            justify-content: center;
            align-items: center;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            padding: 40px;
            border-radius: 20px;
            text-align: center;
            max-width: 400px;
            animation: popIn 0.5s ease-out;
        }

        @keyframes popIn {
            from {
                opacity: 0;
                transform: scale(0.8);
            }
            to {
                opacity: 1;
                transform: scale(1);
            }
        }

        .modal-heart {
            font-size: 100px;
            animation: heartbeat 1.5s infinite;
            filter: drop-shadow(0 0 30px rgba(6, 182, 212, 0.7));
        }

        .modal h2 {
            color: #e0f2fe;
            font-size: 32px;
            margin: 20px 0;
            text-shadow: 0 0 20px rgba(6, 182, 212, 0.5);
        }

        .modal p {
            color: #f0f9ff;
            font-size: 18px;
            margin-bottom: 20px;
        }

        .close-button {
            background: #0891b2;
            color: white;
            border: none;
            padding: 10px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
        }

        .close-button:hover {
            background: #06b6d4;
        }

        /* Responsive design */
        @media (max-width: 600px) {
            .valentine-card {
                padding: 40px 30px;
            }

            h1 {
                font-size: 36px;
            }

            .subtitle {
                font-size: 18px;
            }

            .message {
                font-size: 16px;
            }

            .big-heart {
                font-size: 60px;
            }
        }
    </style>
</head>
<body>
    <!-- Floating hearts -->
    <div class="heart-container" id="heartContainer"></div>

    <!-- Main Valentine's Card -->
    <div class="valentine-card">
        <div class="big-heart">❤️</div>
        <h1>Happy valentine day 🙂</h1>
        <p class="message">
            May your day be filled with love, joy, and sweet moments.<br>
            I never celebrate this, but I hope that one day I will and you also 💗<br>
            (I made this code for fun hhh hope you like it)
        </p>
        <button class="love-button" onclick="showLove()">Send Love 💕</button>
    </div>

    <!-- Modal popup -->
    <div class="modal" id="loveModal">
        <div class="modal-content">
            <div class="modal-heart">💖</div>
            <h2>Love Sent!</h2>
            <p>Your love and positive vibes have been sent into the universe! 🌟</p>
            <button class="close-button" onclick="closeModal()">Close</button>
        </div>
    </div>

    <script>
        // Create floating hearts
        function createHeart() {
            const heart = document.createElement('div');
            heart.className = 'heart';
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + '%';
            heart.style.animationDuration = (Math.random() * 10 + 10) + 's';
            heart.style.fontSize = (Math.random() * 20 + 15) + 'px';
            document.getElementById('heartContainer').appendChild(heart);

            // Remove heart after animation
            setTimeout(() => {
                heart.remove();
            }, 15000);
        }

        // Generate hearts periodically
        setInterval(createHeart, 800);

        // Create initial hearts
        for (let i = 0; i < 10; i++) {
            setTimeout(createHeart, i * 300);
        }

        // Show love modal
        function showLove() {
            document.getElementById('loveModal').classList.add('active');
            
            // Create burst of hearts
            for (let i = 0; i < 20; i++) {
                setTimeout(createHeart, i * 100);
            }
        }

        // Close modal
        function closeModal() {
            document.getElementById('loveModal').classList.remove('active');
        }

        // Close modal when clicking outside
        document.getElementById('loveModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeModal();
            }
        });
    </script>
</body>
</html>
