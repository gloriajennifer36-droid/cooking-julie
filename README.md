<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
  <title>🍔 Game Masak-Masak: Burger Stack | Kursor & Tombol</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      background: linear-gradient(145deg, #2d1b0e 0%, #4a3620 100%);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Segoe UI', 'Poppins', system-ui, sans-serif;
      padding: 20px;
      margin: 0;
    }
    .game-container {
      background: #fbe9d2;
      border-radius: 60px 60px 40px 40px;
      padding: 25px 30px 30px;
      box-shadow: 0 30px 40px rgba(0,0,0,0.5), inset 0 2px 10px rgba(255,255,200,0.7);
      border: 4px solid #b87c4f;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    canvas {
      display: block;
      margin: 0 auto;
      border-radius: 40px;
      background: #ffecd6;
      box-shadow: inset 0 0 25px #b2906b, 0 20px 25px rgba(0,0,0,0.4);
      cursor: none; /* Kustom kursor akan menggantikan kursor bawaan */
      width: 100%;
      height: auto;
      border: 3px solid #d4945c;
    }
    .panel {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 20px;
      background: #f3d5b5;
      padding: 12px 25px;
      border-radius: 100px;
      box-shadow: inset 0 4px 8px rgba(0,0,0,0.15), 0 8px 12px rgba(0,0,0,0.3);
      border: 2px solid #b76e40;
    }
    .score-box {
      background: #7c4a2e;
      color: #ffd78b;
      font-weight: bold;
      font-size: 1.8rem;
      padding: 5px 25px;
      border-radius: 40px;
      letter-spacing: 2px;
      text-shadow: 2px 2px 0 #4a2c1a;
      box-shadow: inset 0 -3px 0 #3b1f0b;
    }
    .buttons {
      display: flex;
      gap: 15px;
      align-items: center;
    }
    .btn {
      background: #f15f3b;
      border: none;
      color: white;
      font-weight: bold;
      font-size: 1.2rem;
      padding: 12px 25px;
      border-radius: 40px;
      cursor: pointer;
      background: #e76f51;
      box-shadow: 0 6px 0 #9e4026, 0 8px 14px rgba(0,0,0,0.3);
      transition: all 0.08s ease;
      border: 2px solid #ffb28b;
      text-transform: uppercase;
      letter-spacing: 1px;
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .btn:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #7a2e1a, 0 5px 10px rgba(0,0,0,0.3);
      background: #d45d3a;
    }
    .btn.reset {
      background: #6b8c5c;
      box-shadow: 0 6px 0 #3f5530;
      border-color: #b1cf8b;
    }
    .hint {
      color: #5e3a22;
      font-weight: 600;
      margin-left: 15px;
      font-size: 0.9rem;
      background: #ffe0b5;
      padding: 6px 18px;
      border-radius: 20px;
      display: flex;
      align-items: center;
      gap: 5px;
    }
    @media (max-width: 600px) {
      .panel {
        flex-wrap: wrap;
        justify-content: center;
        gap: 12px;
      }
    }
  </style>
</head>
<body>
<div style="display: flex; flex-direction: column; align-items: center;">
  <div class="game-container">
    <canvas id="gameCanvas" width="500" height="500" aria-label="Game memasak burger, gerakkan kursor atau sentuh untuk menangkap bahan"></canvas>
    <div class="panel">
      <div class="score-box">
        🍔 <span id="scoreDisplay">0</span>
      </div>
      <div class="buttons">
        <button class="btn" id="restartButton"><span>🔥</span> MASAK LAGI</button>
      </div>
      <div class="hint">
        <span>🖱️</span> Gerakkan mouse / sentuh
      </div>
    </div>
  </div>
  <div style="color: #f7d9aa; margin-top: 12px; font-weight: 500; text-shadow: 1px 1px 2px black;">
    ⭐ Tangkap bahan jatuh • Susun burger tertinggi!
  </div>
</div>

<script>
  (function() {
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const scoreSpan = document.getElementById('scoreDisplay');

    // Dimensi tetap
    const CW = 500, CH = 500;

    // --- State game ---
    let score = 0;

    // Pemain (piring / penangkap)
    const catcher = {
      x: CW / 2,
      y: CH - 65,
      width: 90,
      height: 28
    };

    // Bahan-bahan yang jatuh
    let ingredients = [];

    // Status game
    let gameOver = false;
    let gameActive = true;

    // Kecepatan jatuh & spawn
    const BASE_SPEED = 2.4;
    let currentSpeed = BASE_SPEED;
    const SPAWN_RATE = 38; // frame interval spawn (lebih kecil = lebih sering)
    let frameCounter = 0;

    // Tipe bahan (burger topping)
    const itemTypes = [
      { name: 'roti_bawah', emoji: '🍞', color: '#e0a46b', points: 1 },
      { name: 'daging', emoji: '🥩', color: '#a34f2c', points: 1 },
      { name: 'selada', emoji: '🥬', color: '#7ba238', points: 1 },
      { name: 'tomat', emoji: '🍅', color: '#e6392e', points: 1 },
      { name: 'keju', emoji: '🧀', color: '#f5c542', points: 1 },
      { name: 'roti_atas', emoji: '🍔', color: '#d4943a', points: 2 } // bonus
    ];

    // --- Mouse / Touch kontrol (kursor custom) ---
    let mouseX = catcher.x;
    let mouseInside = true; // anggap awal di dalam

    function updateCatcherPosition(clientX) {
      const rect = canvas.getBoundingClientRect();
      const scaleX = CW / rect.width;   // konversi koordinat layar ke kanvas
      let canvasX = (clientX - rect.left) * scaleX;
      // Batasi agar catcher tidak keluar
      canvasX = Math.min(Math.max(canvasX, catcher.width / 2), CW - catcher.width / 2);
      mouseX = canvasX;
      catcher.x = canvasX;
    }

    // Event mouse
    canvas.addEventListener('mousemove', (e) => {
      e.preventDefault();
      mouseInside = true;
      updateCatcherPosition(e.clientX);
    });

    canvas.addEventListener('mouseenter', (e) => {
      mouseInside = true;
      updateCatcherPosition(e.clientX);
    });

    canvas.addEventListener('mouseleave', () => {
      mouseInside = false;
      // Tidak menghilangkan catcher, tetap di posisi terakhir tapi tanpa kursor terlihat
    });

    // Touch events (mobile)
    canvas.addEventListener('touchmove', (e) => {
      e.preventDefault();
      if (e.touches.length > 0) {
        mouseInside = true;
        updateCatcherPosition(e.touches[0].clientX);
      }
    }, { passive: false });

    canvas.addEventListener('touchstart', (e) => {
      e.preventDefault();
      if (e.touches.length > 0) {
        mouseInside = true;
        updateCatcherPosition(e.touches[0].clientX);
      }
    }, { passive: false });

    canvas.addEventListener('touchend', (e) => {
      e.preventDefault();
      // Biarkan catcher di tempat, mouseInside false agar kursor tidak digambar
      mouseInside = false;
    });

    // --- Fungsi reset game ---
    function restartGame() {
      gameOver = false;
      gameActive = true;
      score = 0;
      ingredients = [];
      currentSpeed = BASE_SPEED;
      frameCounter = 0;
      catcher.x = CW / 2;
      mouseX = catcher.x;
      mouseInside = true; // reset agar kursor muncul
      updateScoreDisplay();
    }

    // Tombol restart
    document.getElementById('restartButton').addEventListener('click', restartGame);

    // --- Spawn bahan baru ---
    function spawnIngredient() {
      const type = itemTypes[Math.floor(Math.random() * itemTypes.length)];
      // Ukuran bahan bervariasi sedikit
      const radius = 16 + Math.floor(Math.random() * 8); // 16-23px
      ingredients.push({
        type: type,
        x: 25 + Math.random() * (CW - 50),
        y: -20 - Math.random() * 30,
        radius: radius,
        speedY: currentSpeed + Math.random() * 1.2,
        emoji: type.emoji,
        points: type.points,
        color: type.color
      });
    }

    // --- Deteksi tabrakan (lingkaran vs kotak catcher) ---
    function checkCollision(ingredient, catcherObj) {
      // Catcher berbentuk persegi panjang (piring)
      const catLeft = catcherObj.x - catcherObj.width / 2;
      const catRight = catcherObj.x + catcherObj.width / 2;
      const catTop = catcherObj.y - catcherObj.height / 2;
      const catBottom = catcherObj.y + catcherObj.height / 2;

      // Cari titik terdekat pada persegi panjang ke pusat lingkaran
      const closestX = Math.max(catLeft, Math.min(ingredient.x, catRight));
      const closestY = Math.max(catTop, Math.min(ingredient.y, catBottom));

      const dx = ingredient.x - closestX;
      const dy = ingredient.y - closestY;
      const distance = Math.sqrt(dx * dx + dy * dy);

      return distance < ingredient.radius;
    }

    // --- Update game ---
    function updateGame() {
      if (!gameActive || gameOver) return;

      // Spawn bahan berdasarkan frame
      frameCounter++;
      if (frameCounter % SPAWN_RATE === 0) {
        spawnIngredient();
        // Sedikit tingkatkan kecepatan seiring waktu (maksimal)
        if (currentSpeed < 5.2) {
          currentSpeed += 0.08;
        }
      }

      // Update posisi bahan
      for (let i = ingredients.length - 1; i >= 0; i--) {
        const ing = ingredients[i];
        ing.y += ing.speedY;

        // Cek tabrakan dengan catcher
        if (!gameOver && checkCollision(ing, catcher)) {
          // Tambah skor
          score += ing.points;
          updateScoreDisplay();
          // Hapus bahan yang tertangkap
          ingredients.splice(i, 1);
          continue;
        }

        // Jika bahan jatuh melewati bawah (hilang) -> game over
        if (ing.y - ing.radius > CH + 15) {
          gameOver = true;
          gameActive = false; // hentikan update lebih lanjut
          // Tidak hapus bahan agar terlihat jatuh, tapi kita set gameover
          // Biarkan loop selesai, tapi hentikan interaksi.
        }

        // Hapus bahan yang sudah sangat jauh (optional bersihkan)
        if (ing.y - ing.radius > CH + 60) {
          ingredients.splice(i, 1);
        }
      }

      // Jika game over, kita tetap stop logika baru
      if (gameOver) {
        gameActive = false;
      }
    }

    function updateScoreDisplay() {
      scoreSpan.textContent = score;
    }

    // --- Gambar semua elemen (termasuk custom cursor) ---
    function draw() {
      ctx.clearRect(0, 0, CW, CH);

      // Latar dapur dengan ubin
      drawKitchenBackground();

      // Gambar semua bahan jatuh
      for (let ing of ingredients) {
        drawIngredient(ing);
      }

      // Gambar catcher (piring kayu)
      drawCatcher();

      // Tampilan game over
      if (gameOver) {
        ctx.save();
        ctx.globalAlpha = 0.8;
        ctx.fillStyle = '#2d1e0f';
        ctx.fillRect(0, 0, CW, CH);
        ctx.globalAlpha = 1;
        ctx.font = 'bold 34px "Poppins", "Segoe UI", sans-serif';
        ctx.fillStyle = '#ffb78c';
        ctx.shadowColor = '#4a2a1a';
        ctx.shadowBlur = 14;
        ctx.textAlign = 'center';
        ctx.fillText('🍽️ GAME OVER', CW/2, CH/2 - 20);
        ctx.font = '20px "Poppins"';
        ctx.fillText('Klik "Masak Lagi"', CW/2, CH/2 + 55);
        ctx.shadowBlur = 0;
        ctx.shadowColor = 'transparent';
        ctx.restore();
      }

      // Gambar custom cursor (hanya jika mouse di dalam area dan game aktif/tidak gameover boleh tampil, tapi tetap nyaman)
      if (mouseInside && gameActive && !gameOver) {
        drawCustomCursor(mouseX, catcher.y - 12);
      } else if (mouseInside && gameOver) {
        // Tampilkan kursor kecil meskipun game over agar tidak bingung
        drawCustomCursor(mouseX, catcher.y - 12, true);
      }
    }

    function drawKitchenBackground() {
      // Ubin kotak-kotak
      const tileSize = 40;
      for (let i = 0; i < CW; i += tileSize) {
        for (let j = 0; j < CH; j += tileSize) {
          ctx.fillStyle = ( (i/tileSize + j/tileSize) % 2 === 0 ) ? '#fae1c3' : '#f5cf9c';
          ctx.fillRect(i, j, tileSize, tileSize);
        }
      }
      // Meja dapur bawah
      ctx.fillStyle = '#b08968';
      ctx.fillRect(0, CH-28, CW, 35);
      ctx.fillStyle = '#8b6b4d';
      ctx.fillRect(0, CH-22, CW, 18);
    }

    function drawIngredient(ing) {
      ctx.save();
      ctx.shadowColor = '#5e3a1a';
      ctx.shadowBlur = 6;
      // Lingkaran bahan
      ctx.beginPath();
      ctx.arc(ing.x, ing.y, ing.radius, 0, Math.PI * 2);
      ctx.fillStyle = ing.color;
      ctx.fill();
      ctx.strokeStyle = '#ffffffcc';
      ctx.lineWidth = 2.5;
      ctx.stroke();
      // Emoji di tengah
      ctx.font = `${ing.radius * 1.6}px "Segoe UI Emoji", "Apple Color Emoji", system-ui`;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.shadowBlur = 8;
      ctx.fillStyle = '#1a1a1a';
      ctx.fillText(ing.emoji, ing.x, ing.y-1);
      ctx.fillStyle = 'white';
      ctx.shadowBlur = 4;
      ctx.fillText(ing.emoji, ing.x, ing.y-2);
      ctx.restore();
    }

    function drawCatcher() {
      ctx.save();
      ctx.shadowColor = '#4d2e14';
      ctx.shadowBlur = 10;
      // Piring / talenan
      ctx.fillStyle = '#d9a066';
      ctx.strokeStyle = '#7b4a2b';
      ctx.lineWidth = 4;
      // Bentuk persegi dengan sudut melengkung
      const x = catcher.x - catcher.width/2;
      const y = catcher.y - catcher.height/2;
      const w = catcher.width;
      const h = catcher.height;
      ctx.beginPath();
      ctx.roundRect(x, y, w, h, 14);
      ctx.fill();
      ctx.stroke();
      // Hiasan piring
      ctx.fillStyle = '#b5723c';
      ctx.beginPath();
      ctx.roundRect(x+4, y+4, w-8, h-8, 10);
      ctx.fill();
      ctx.fillStyle = '#f7d3a8';
      ctx.font = 'bold 17px "Poppins"';
      ctx.fillText('🍽️', catcher.x-18, catcher.y+7);
      ctx.restore();
    }

    // Helper roundRect
    CanvasRenderingContext2D.prototype.roundRect = function (x, y, w, h, r) {
      if (w < 2 * r) r = w / 2;
      if (h < 2 * r) r = h / 2;
      this.moveTo(x + r, y);
      this.lineTo(x + w - r, y);
      this.quadraticCurveTo(x + w, y, x + w, y + r);
      this.lineTo(x + w, y + h - r);
      this.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
      this.lineTo(x + r, y + h);
      this.quadraticCurveTo(x, y + h, x, y + h - r);
      this.lineTo(x, y + r);
      this.quadraticCurveTo(x, y, x + r, y);
      this.closePath();
      return this;
    };

    function drawCustomCursor(posX, posY, isGameOver = false) {
      ctx.save();
      ctx.shadowBlur = 10;
      ctx.shadowColor = '#2f1d0c';
      // Kursor berbentuk spatula / sendok kayu
      const cursorX = posX;
      const cursorY = posY - 10;
      // Gagang spatula
      ctx.fillStyle = '#b57c48';
      ctx.strokeStyle = '#4f321a';
      ctx.lineWidth = 2.5;
      ctx.beginPath();
      ctx.ellipse(cursorX, cursorY-6, 8, 14, 0, 0, Math.PI*2);
      ctx.fill();
      ctx.stroke();
      // Kepala spatula
      ctx.fillStyle = '#daa06a';
      ctx.beginPath();
      ctx.ellipse(cursorX, cursorY-20, 11, 8, 0, 0, Math.PI*2);
      ctx.fill();
      ctx.stroke();
      // Kilau
      ctx.fillStyle = '#ffe1b3';
      ctx.beginPath();
      ctx.arc(cursorX-3, cursorY-23, 2.5, 0, Math.PI*2);
      ctx.fill();
      if (isGameOver) {
        ctx.fillStyle = '#aaa';
        ctx.font = '16px "Segoe UI"';
        ctx.fillText('🍴', cursorX-10, cursorY-28);
      } else {
        ctx.fillStyle = 'white';
        ctx.font = '14px "Segoe UI Emoji"';
        ctx.fillText('👨‍🍳', cursorX-15, cursorY-32);
      }
      ctx.restore();
    }

    // Game loop
    function gameLoop() {
      updateGame();
      draw();
      requestAnimationFrame(gameLoop);
    }

    // Inisialisasi
    restartGame(); // set awal
    gameLoop();

    // Pastikan canvas responsif tidak merusak koordinat (tapi kita pakai skala)
    window.addEventListener('resize', () => {
      // Tidak perlu tindakan khusus, updateCatcherPosition pakai rect
    });

  })();
</script>
</body>
</html>
