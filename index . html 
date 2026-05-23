<!DOCTYPE html><html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Birthday Untuk Mantan</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
    }.card {
  background: white;
  padding: 30px;
  border-radius: 25px;
  text-align: center;
  width: 90%;
  max-width: 400px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  animation: fadeIn 1.2s ease;
}

h1 {
  color: #ff4d6d;
  font-size: 32px;
  margin-bottom: 10px;
}

p {
  color: #444;
  font-size: 16px;
  line-height: 1.6;
}

.btn {
  margin-top: 20px;
  display: inline-block;
  padding: 12px 24px;
  background: #ff4d6d;
  color: white;
  text-decoration: none;
  border-radius: 50px;
  transition: 0.3s;
}

.btn:hover {
  background: #e63956;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.heart {
  position: absolute;
  color: rgba(255,255,255,0.7);
  font-size: 20px;
  animation: float 6s linear infinite;
}

@keyframes float {
  from {
    transform: translateY(100vh) scale(1);
    opacity: 1;
  }
  to {
    transform: translateY(-10vh) scale(1.5);
    opacity: 0;
  }
}

  </style>
</head>
<body>
  <div class="card">
    <h1 id="typing"></h1>
    <p id="message">
      Ada satu hal yang belum berubah sampai sekarang...<br><br>
      Aku masih kangen 😄💖
    </p><a href="#" class="btn" onclick="alert('Selamat ulang tahun yaa 🎉')">Klik Di Sini</a>

  </div>  <script>
    // Text animasi ketik
    const text = 'Selamat Ulang Tahun 🎂';
    let index = 0;
    const typing = document.getElementById('typing');

    function typeText() {
      if (index < text.length) {
        typing.innerHTML += text.charAt(index);
        index++;
        setTimeout(typeText, 120);
      }
    }

    typeText();

    // Efek hati
    // Efek hati
    function createHeart() {
      const heart = document.createElement('div');
      heart.classList.add('heart');
      heart.innerHTML = '❤';
      heart.style.left = Math.random() * 100 + 'vw';
      heart.style.fontSize = Math.random() * 20 + 10 + 'px';
      heart.style.animationDuration = Math.random() * 3 + 3 + 's';
      document.body.appendChild(heart);

      setTimeout(() => {
        heart.remove();
      }, 6000);
    }

    setInterval(createHeart, 300);
  </script></body>
</html>