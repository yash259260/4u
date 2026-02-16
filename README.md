<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Will You Marry Me?</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background-color: #f0f8ff;
            color: #333;
            padding: 50px;
            position: relative;
            overflow: hidden;
            transition: background-color 0.5s; /* Smooth transition for theme change */
        }
        body.crying {
            background-color: #d3d3d3; /* Sad gray background */
        }
        h1 {
            color: #ff69b4;
        }
        .buttons {
            margin-top: 30px;
            position: relative;
        }
        button {
            font-size: 18px;
            padding: 10px 20px;
            margin: 10px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            position: absolute;
        }
        #yesBtn {
            background-color: #4CAF50;
            color: white;
            position: static;
        }
        #noBtn {
            background-color: #f44336;
            color: white;
        }
        #message {
            margin-top: 20px;
            font-size: 20px;
            display: none;
        }
        #tease {
            margin-top: 20px;
            font-size: 18px;
            color: #ff69b4;
            font-style: italic;
            display: none;
        }
        .falling {
            position: absolute;
            font-size: 24px;
            animation: fall 3s linear infinite;
            pointer-events: none;
        }
        @keyframes fall {
            0% { top: -50px; opacity: 1; }
            100% { top: 100vh; opacity: 0; }
        }
    </style>
</head>
<body>
    <h1>Will You Marry Me?</h1>
    <p>My dearest Meri sugli pugli cutu si chhoti si bachi Meri pyaari Bahu, you've made my life brighter than a thousand stars. Will you be my partner in adventure forever?</p>
    <div class="buttons">
        <button id="yesBtn">Yes! 💍</button>
        <button id="noBtn">No 😢</button>
    </div>
    <div id="message"></div>
    <div id="tease"></div>

    <script>
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const message = document.getElementById('message');
        const tease = document.getElementById('tease');
        const body = document.body;

        // Array of teasing quotes (with crying emojis for sad theme)
        const quotes = [
            "Aww, come on! Think of all the love notes I wrote just for this moment! 😘😢",
            "Are you sure? I spent hours making this website adorable for you! 💕😭",
            "No? But I practiced this proposal a million times in the mirror! 🪞❤️😔",
            "Think of the adventures we'll have! Like endless movie nights and surprise picnics! 🍿😢",
            "I even picked out the perfect ring! Don't make me return it! 💍😉😭",
            "You're my everything! Saying yes would make me the happiest person alive! 🌟😔",
            "No? But I love you more than pizza, and that's saying something! 🍕😍😢",
            "Come on, babe! All my effort for this big question deserves a yes! 💖😭",
            "Imagine our future: laughs, cuddles, and a lifetime of 'I love you's! 🥰😔",
            "You're teasing me now, but I know you'll say yes eventually! 😉😢"
        ];

        let quoteIndex = 0;
        let moveInterval;

        // Array of crying emojis for rain effect
        const cryingEmojis = ['😢', '😭', '😔', '🥺'];

        // Function to create heart rain effect (for Yes)
        function createHeartRain() {
            for (let i = 0; i < 20; i++) { // Create 20 hearts
                const heart = document.createElement('div');
                heart.className = 'falling';
                heart.innerHTML = '❤️';
                heart.style.left = Math.random() * 100 + 'vw'; // Random horizontal position
                heart.style.animationDelay = Math.random() * 2 + 's'; // Stagger animation
                body.appendChild(heart);
                // Remove heart after animation
                setTimeout(() => {
                    heart.remove();
                }, 3000);
            }
        }

        // Function to create crying emoji rain effect (for No)
        function createCryingRain() {
            for (let i = 0; i < 20; i++) { // Create 20 crying emojis
                const crying = document.createElement('div');
                crying.className = 'falling';
                crying.innerHTML = cryingEmojis[Math.floor(Math.random() * cryingEmojis.length)]; // Random crying emoji
                crying.style.left = Math.random() * 100 + 'vw'; // Random horizontal position
                crying.style.animationDelay = Math.random() * 2 + 's'; // Stagger animation
                body.appendChild(crying);
                // Remove emoji after animation
                setTimeout(() => {
                    crying.remove();
                }, 3000);
            }
        }

        // Function to move the No button randomly
        function moveNoButton() {
            const maxX = window.innerWidth - noBtn.offsetWidth - 20;
            const maxY = window.innerHeight - noBtn.offsetHeight - 100;
            const randomX = Math.random() * maxX;
            const randomY = Math.random() * maxY;
            noBtn.style.left = randomX + 'px';
            noBtn.style.top = randomY + 'px';
        }

        // Event listener for No button
        noBtn.addEventListener('click', () => {
            tease.style.display = 'block';
            message.style.display = 'none';
            // Display a quote
            tease.innerHTML = quotes[quoteIndex % quotes.length];
            quoteIndex++;
            // Change theme to crying (sad background)
            body.classList.add('crying');
            // Create crying emoji rain effect
            createCryingRain();
            // Start moving the button for a short burst (5 moves, every 200ms)
            let moveCount = 0;
            moveInterval = setInterval(() => {
                moveNoButton();
                moveCount++;
                if (moveCount >= 5) {
                    clearInterval(moveInterval);
                }
            }, 200);
        });

        // Event listener for Yes button
        yesBtn.addEventListener('click', () => {
            if (moveInterval) clearInterval(moveInterval);
            // Reset theme to happy
            body.classList.remove('crying');
            // Create heart rain effect for celebration
            createHeartRain();
            message.innerHTML = "Yay! I love you so much! Let's plan our happily ever after! 🎉❤️";
            message.style.display = 'block';
            tease.style.display = 'none';
            // Reset No button position
            noBtn.style.position = 'static';
            noBtn.style.left = 'auto';
            noBtn.style.top = 'auto';
        });
    </script>
</body>
</html>
