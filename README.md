<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hadiah Spesial</title>
    <link rel="stylesheet" href="css/style.css">
    <style>
        body {
            background: linear-gradient(135deg, #fbc2eb, #a6c1ee);
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
        }
        h1 {
            color: white;
            font-size: 2.5rem;
            margin-bottom: 20px;
            animation: fadeIn 2s ease-in;
        }
        img {
            width: 250px;
            animation: float 3s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        audio {
            margin-top: 30px;
        }
    </style>
</head>
<body>
    <h1>💖 Ini bunga untuk kamu 💖</h1>
    <img src="img/flowers.png" alt="Bunga Cantik">

    <!-- Musik Moon River -->
    <audio controls autoplay loop>
        <source src="music/moon_river.mp3" type="audio/mpeg">
        Browser kamu tidak mendukung pemutar musik 😢
    </audio>
</body>
</html>
