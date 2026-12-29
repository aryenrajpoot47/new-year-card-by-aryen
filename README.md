<!DOCTYPE html>
<html lang="ur">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy New Year</title>
  <style>
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: #141418;
      font-family: system-ui, -apple-system, sans-serif;
      color: #fff;
      padding: 20px;
    }
    .card {
      width: 100%;
      max-width: 380px;
      background: #fff8f0;
      color: #222;
      border-radius: 18px;
      padding: 28px 22px;
      box-shadow: 0 20px 50px rgba(0,0,0,.35);
      text-align: center;
      position: relative;
      overflow: hidden;
    }
    .cover {
      background: linear-gradient(135deg, #b91c1c, #7f1d1d);
      color: #fff;
      border-radius: 14px;
      padding: 36px 18px;
      transition: transform 0.6s ease, opacity 0.5s ease;
      transform-origin: left center;
    }
    .ribbon {
      display: inline-block;
      background: #f59e0b;
      color: #1f1300;
      font-weight: 700;
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 13px;
      margin-bottom: 14px;
    }
    button {
      margin-top: 18px;
      background: #fff;
      color: #7f1d1d;
      border: none;
      padding: 12px 24px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 15px;
      cursor: pointer;
    }
    .letter {
      display: none;
      text-align: left;
      line-height: 1.7;
      font-size: 15px;
    }
    .card.open .cover {
      display: none;
    }
    .card.open .letter {
      display: block;
      animation: fadeIn 0.5s ease;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>
  <div class="card" id="giftCard">
    <div class="cover">
      <div class="ribbon">🎀 Ribbon Sealed</div>
      <h1 style="margin:0 0 8px;">Happy New Year</h1>
      <p style="margin:0; opacity:.9;">Aap ke liye aik chota sa gift</p>
      <button type="button" onclick="document.getElementById('giftCard').classList.add('open')">
        Open Gift
      </button>
    </div>
    <div class="letter">
      <h2 style="margin-top:0;">New Year Ki Maafi</h2>
      <p>Assalam-o-Alaikum,</p>
      <p>Naya saal shuru hone se pehle main dil se maafi mangna chahta hoon. Agar meri kisi baat ya harkat se aap ka dil dukha ho to please maaf kar den.</p>
      <p>Dua hai yeh naya saal aap ke liye khushiyan aur sukoon laye.</p>
      <p style="margin-bottom:0;">— Aap ka / aap ki</p>
    </div>
  </div>
</body>
</html>
