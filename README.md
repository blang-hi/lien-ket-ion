
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bài 11 - Liên kết ion | Hóa học 10</title>

<!-- FONT -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700;800;900&family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">

<style>
:root {
  --green: #b9dfc2;
  --green-dark: #4e8967;
  --blue: #c8e4f5;
  --blue-dark: #5686aa;
  --purple: #d9cef0;
  --purple-dark: #8068ad;
  --cream: #fff5e5;
  --ink: #344253;
  --muted: #748091;
  --white: #ffffff;
  --shadow: 0 15px 45px rgba(80,100,120,.10);
}

* { box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
  margin: 0;
  font-family: 'Be Vietnam Pro', sans-serif;
  color: var(--ink);
  background:
    radial-gradient(circle at 10% 15%, #e1f2e5 0, transparent 30%),
    radial-gradient(circle at 90% 80%, #e6def7 0, transparent 35%),
    #f6f9fc;
  min-height: 100vh;
  overflow: hidden;
}

button { font-family: inherit; cursor: pointer; }

/* TOP BAR */

.topbar {
  height: 64px;
  padding: 0 5%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 20;
  background: rgba(255,255,255,.78);
  backdrop-filter: blur(15px);
  border-bottom: 1px solid rgba(150,170,180,.15);
}

.brand {
  font-weight: 900;
  font-size: 14px;
  color: var(--green-dark);
  letter-spacing: 1px;
}

.brand span { color: var(--purple-dark); }

.top-actions { display: flex; gap: 9px; }

.small-btn {
  border: 1px solid #e3e8ed;
  background: white;
  color: var(--ink);
  border-radius: 12px;
  padding: 9px 13px;
  font-size: 12px;
  font-weight: 700;
  transition: .2s;
}

.small-btn:hover {
  background: var(--purple);
  transform: translateY(-2px);
}

/* PROGRESS */

.progress-track {
  position: fixed;
  top: 64px;
  left: 0;
  width: 100%;
  height: 4px;
  background: #e8edf1;
  z-index: 21;
}

.progress-bar {
  height: 100%;
  width: 5%;
  background: linear-gradient(90deg, #8bc99c, #9ecce8, #b39cda);
  transition: width .5s ease;
}

/* SLIDES */

main {
  height: 100vh;
  padding: 86px 5% 90px;
}

.slide {
  display: none;
  height: 100%;
  width: 100%;
  max-width: 1200px;
  margin: auto;
  overflow-y: auto;
  padding: 20px 12px;
  animation: slideIn .55s ease;
  scrollbar-width: thin;
}

.slide.active { display: block; }

@keyframes slideIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  color: var(--green-dark);
  background: #e4f3e7;
  border-radius: 30px;
  padding: 8px 14px;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 1px;
  margin-bottom: 17px;
}

h1, h2, h3, p { margin-top: 0; }

h1 {
  font-size: clamp(40px, 6vw, 76px);
  line-height: 1.15;
  font-weight: 900;
  letter-spacing: -2px;
}

h2 {
  font-size: clamp(27px, 4vw, 43px);
  line-height: 1.25;
  font-weight: 900;
  letter-spacing: -1px;
  margin-bottom: 14px;
}

h3 { font-size: 17px; }

p {
  line-height: 1.8;
  color: #637184;
  font-size: 14px;
}

.subtitle {
  font-size: clamp(15px, 2vw, 20px);
  line-height: 1.8;
  max-width: 700px;
}

.gradient-text {
  background: linear-gradient(90deg, #5c9a70, #679dc3, #9078b7);
  -webkit-background-clip: text;
  color: transparent;
}

.section-label {
  color: var(--purple-dark);
  font-size: 11px;
  font-weight: 900;
  letter-spacing: 2px;
  margin-bottom: 10px;
}

/* LAYOUT */

.grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0,1fr));
  gap: 18px;
  margin-top: 25px;
}

.grid.three { grid-template-columns: repeat(3,minmax(0,1fr)); }

.card {
  background: rgba(255,255,255,.88);
  border: 1px solid rgba(180,195,205,.25);
  border-radius: 22px;
  padding: 23px;
  box-shadow: var(--shadow);
  transition: .25s;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 20px 40px rgba(80,100,120,.13);
}

.card.green { background: #e8f5ea; }
.card.blue { background: #e9f4fb; }
.card.purple { background: #f0eafa; }
.card.cream { background: #fff5e5; }

.card p:last-child { margin-bottom: 0; }

.icon {
  width: 48px;
  height: 48px;
  display: grid;
  place-items: center;
  font-size: 25px;
  border-radius: 16px;
  background: white;
  margin-bottom: 15px;
}

.big-equation {
  font-family: 'Nunito', sans-serif;
  font-size: clamp(23px,4vw,36px);
  font-weight: 900;
  color: var(--purple-dark);
  padding: 18px;
  text-align: center;
  background: #f1eafb;
  border-radius: 17px;
  margin: 15px 0;
}

.formula {
  font-family: 'Nunito', sans-serif;
  font-size: 25px;
  font-weight: 900;
  color: var(--green-dark);
}

.note {
  padding: 16px 20px;
  border-left: 4px solid #92c9a1;
  background: #edf7ef;
  border-radius: 0 14px 14px 0;
  margin: 18px 0;
  line-height: 1.8;
  font-size: 13px;
}

.pill {
  display: inline-block;
  padding: 6px 12px;
  background: #eee8fa;
  color: var(--purple-dark);
  border-radius: 30px;
  font-size: 11px;
  font-weight: 800;
  margin: 3px;
}

.center { text-align: center; }

.cover {
  min-height: 100%;
  display: grid;
  grid-template-columns: 1.2fr .8fr;
  align-items: center;
  gap: 30px;
}

.cover-art {
  min-height: 360px;
  border-radius: 40px;
  background: linear-gradient(145deg,#d9f0df,#d7eafa,#e6dcf5);
  display: grid;
  place-items: center;
  position: relative;
  overflow: hidden;
}

.cover-art:before, .cover-art:after {
  content: "";
  position: absolute;
  border-radius: 50%;
  background: rgba(255,255,255,.3);
}

.cover-art:before { width: 250px; height: 250px; top: -70px; right: -50px; }
.cover-art:after { width: 180px; height: 180px; bottom: -60px; left: -30px; }

.atom-art {
  width: 220px;
  height: 220px;
  position: relative;
  z-index: 1;
  animation: float 5s ease-in-out infinite;
}

.atom-art:before, .atom-art:after {
  content: "";
  position: absolute;
  border: 4px solid rgba(91,132,155,.5);
  width: 200px;
  height: 75px;
  border-radius: 50%;
  top: 72px;
  left: 10px;
}

.atom-art:before { transform: rotate(55deg); }
.atom-art:after { transform: rotate(-55deg); }

.nucleus {
  position: absolute;
  width: 52px;
  height: 52px;
  background: linear-gradient(135deg,#85c999,#80a9d2);
  border-radius: 50%;
  top: 83px;
  left: 84px;
  box-shadow: 0 0 35px #ffffff;
}

.electron {
  width: 17px;
  height: 17px;
  background: #8a72bb;
  border: 3px solid white;
  border-radius: 50%;
  position: absolute;
  top: 25px;
  left: 101px;
  box-shadow: 0 0 14px #ffffff;
  animation: orbit 5s linear infinite;
}

@keyframes orbit {
  from { transform: rotate(0deg) translateX(100px) rotate(0deg); }
  to { transform: rotate(360deg) translateX(100px) rotate(-360deg); }
}

@keyframes float {
  50% { transform: translateY(-12px); }
}

/* ELECTRON TRANSFER MODEL */

.transfer {
  background: linear-gradient(120deg,#e6f4e8,#e9f3fb);
  border-radius: 25px;
  padding: 28px;
  margin: 20px 0;
}

.atom-row {
  display: flex;
  justify-content: space-around;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.atom {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 27px;
  font-weight: 900;
  position: relative;
  box-shadow: inset -8px -10px 18px rgba(0,0,0,.06), 0 12px 25px rgba(0,0,0,.07);
}

.atom.na { background: #c8e7d0; }
.atom.cl { background: #d9d0ef; }

.arrow {
  font-size: 36px;
  color: var(--purple-dark);
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  50% { transform: scale(1.2); opacity: .6; }
}

.electron-dot {
  position: absolute;
  width: 13px;
  height: 13px;
  background: #8c72b9;
  border: 2px solid white;
  border-radius: 50%;
  top: 4px;
  left: 50%;
  animation: transferElectron 2.8s ease-in-out infinite;
}

@keyframes transferElectron {
  0%,15% { left: 50%; opacity: 1; }
  80% { left: calc(100% + 90px); opacity: 1; }
  100% { left: calc(100% + 90px); opacity: 0; }
}

/* TABLE */

table {
  width: 100%;
  border-collapse: collapse;
  background: white;
  border-radius: 16px;
  overflow: hidden;
  font-size: 13px;
}

th, td {
  padding: 14px;
  text-align: center;
  border-bottom: 1px solid #edf0f3;
}

th {
  background: #e6f3e9;
  color: #477b59;
  font-weight: 800;
}

tr:last-child td { border-bottom: 0; }

/* CRYSTAL MODEL */

.lattice {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 12px;
  max-width: 420px;
  margin: 25px auto;
  padding: 25px;
  background: linear-gradient(135deg,#e8f4e9,#eee8fa);
  border-radius: 22px;
  perspective: 500px;
  transform: rotateX(8deg);
}

.ion {
  aspect-ratio: 1;
  display: grid;
  place-items: center;
  border-radius: 50%;
  font-weight: 900;
  font-size: 13px;
  box-shadow: inset -5px -6px 10px rgba(0,0,0,.08), 0 5px 12px rgba(0,0,0,.07);
  animation: float 3s ease-in-out infinite;
}

.ion:nth-child(even) { background: #d9cef0; color: #705d9e; }
.ion:nth-child(odd) { background: #c5e7ce; color: #4b825d; }
.ion:nth-child(3n) { animation-delay: .6s; }

/* QUIZ */

.quiz-list {
  display: grid;
  gap: 14px;
  margin-top: 20px;
}

.question {
  background: white;
  border: 1px solid #e8edf0;
  border-radius: 19px;
  padding: 20px;
  box-shadow: var(--shadow);
}

.question h3 {
  font-size: 14px;
  line-height: 1.7;
}

.answers {
  display: grid;
  grid-template-columns: repeat(2,1fr);
  gap: 9px;
}

.answer {
  border: 1px solid #e5e9ed;
  background: #f8fafb;
  border-radius: 12px;
  padding: 12px;
  text-align: left;
  font-size: 12px;
  font-weight: 700;
  color: var(--ink);
  transition: .2s;
}

.answer:hover:not(:disabled) {
  background: #e8f4e9;
  border-color: #9dceaa;
}

.answer.correct {
  background: #dff3e4;
  border-color: #65b67d;
  color: #317249;
}

.answer.wrong {
  background: #fae5e8;
  border-color: #d995a0;
  color: #a04e5b;
}

.answer:disabled { cursor: default; opacity: 1; }

.feedback {
  margin-top: 12px;
  font-size: 12px;
  line-height: 1.7;
  color: var(--green-dark);
  font-weight: 700;
  min-height: 20px;
}

.score-box {
  padding: 25px;
  text-align: center;
  border-radius: 22px;
  background: linear-gradient(120deg,#e0f1e3,#e1edf9,#eee5fa);
  margin-top: 22px;
}

.score-number {
  font-size: 45px;
  font-weight: 900;
  color: var(--purple-dark);
}

.restart {
  border: 0;
  border-radius: 30px;
  padding: 12px 22px;
  background: var(--green-dark);
  color: white;
  font-weight: 800;
  margin-top: 10px;
}

/* BOTTOM NAV */

.bottombar {
  position: fixed;
  bottom: 0;
  width: 100%;
  height: 75px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 18px;
  background: rgba(255,255,255,.88);
  backdrop-filter: blur(15px);
  border-top: 1px solid #e9edf0;
  z-index: 20;
}

.nav-btn {
  border: 0;
  background: #e9f3eb;
  color: var(--green-dark);
  font-size: 13px;
  font-weight: 800;
  padding: 12px 22px;
  border-radius: 14px;
  transition: .2s;
}

.nav-btn.primary {
  background: linear-gradient(100deg,#79b58a,#7fa9ca,#9b87c2);
  color: white;
}

.nav-btn:hover { transform: translateY(-3px); }

.counter {
  font-size: 12px;
  font-weight: 800;
  color: var(--muted);
  min-width: 60px;
  text-align: center;
}

/* RESPONSIVE */

@media(max-width:750px) {
  main { padding: 82px 4% 90px; }
  .cover { grid-template-columns: 1fr; }
  .cover-art { min-height: 240px; }
  .atom-art { transform: scale(.8); }
  .grid, .grid.three { grid-template-columns: 1fr; }
  h1 { font-size: 43px; }
  .topbar { padding: 0 3%; }
  .brand { font-size: 11px; }
  .small-btn { padding: 8px; font-size: 10px; }
  .bottombar { gap: 8px; }
  .nav-btn { padding: 11px 14px; font-size: 11px; }
  .answers { grid-template-columns: 1fr; }
  .atom { width: 90px; height: 90px; font-size: 21px; }
}

@media(prefers-reduced-motion: reduce) {
  *, *:before, *:after {
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
    transition-duration: .01ms !important;
  }
}
</style>
</head>

<body>

<header class="topbar">
  <div class="brand">✦ CHEMISTRY <span>STUDIO</span> · 10</div>
  <div class="top-actions">
    <button class="small-btn" onclick="toggleOverview()">☷ Danh sách</button>
    <button class="small-btn" onclick="toggleFullscreen()">⛶ Toàn màn hình</button>
  </div>
</header>

<div class="progress-track">
  <div class="progress-bar" id="progress"></div>
</div>

<main id="presentation">

<!-- SLIDE 1 -->
<section class="slide active">
  <div class="cover">
    <div>
      <div class="eyebrow">✦ HÓA HỌC 10 · BÀI 11</div>
      <div class="section-label">CHEMISTRY PRESENTATION</div>
      <h1><span class="gradient-text">LIÊN KẾT<br>ION</span></h1>
      <p class="subtitle">Khám phá cách các nguyên tử nhường và nhận electron để hình thành ion, tạo nên những hợp chất quen thuộc trong cuộc sống.</p>
      <div style="margin-top:28px">
        <span class="pill">Kết nối tri thức với cuộc sống</span>
        <span class="pill">Cute × Modern Science</span>
      </div>
      <p style="margin-top:30px;font-weight:700;color:#748091">
        NHÓM: ........................................<br>
        LỚP: ............................................
      </p>
    </div>
    <div class="cover-art">
      <div class="atom-art">
        <div class="nucleus"></div>
        <div class="electron"></div>
      </div>
      <div style="position:absolute;bottom:20px;right:25px;font-weight:900;color:#668e81">Na⁺ · Cl⁻</div>
    </div>
  </div>
</section>

<!-- SLIDE 2 -->
<section class="slide">
  <div class="eyebrow">01 · KHỞI ĐỘNG</div>
  <h2>Điều gì khiến muối ăn <span class="gradient-text">đặc biệt?</span></h2>
  <p class="subtitle">Chúng ta sử dụng muối ăn mỗi ngày, nhưng đã bao giờ tự hỏi vì sao nó tồn tại dưới dạng tinh thể rắn?</p>
  <div class="grid three">
    <div class="card green">
      <div class="icon">🧂</div>
      <h3>Muối ăn là gì?</h3>
      <p>Muối ăn chủ yếu là sodium chloride, có công thức hóa học NaCl.</p>
    </div>
    <div class="card blue">
      <div class="icon">💎</div>
      <h3>Vì sao có tinh thể?</h3>
      <p>Các ion được sắp xếp có trật tự trong mạng tinh thể ba chiều.</p>
    </div>
    <div class="card purple">
      <div class="icon">⚡</div>
      <h3>Có dẫn điện không?</h3>
      <p>NaCl rắn không dẫn điện, nhưng NaCl nóng chảy hoặc dung dịch NaCl có thể dẫn điện.</p>
    </div>
  </div>
  <div class="note">Câu hỏi trung tâm: Lực nào giữ các ion trong tinh thể NaCl liên kết chặt chẽ với nhau?</div>
</section>

<!-- SLIDE 3 -->
<section class="slide">
  <div class="eyebrow">02 · MỤC TIÊU</div>
  <h2>Chúng ta sẽ khám phá những gì?</h2>
  <div class="grid">
    <div class="card green">
      <div class="icon">⚛️</div>
      <h3>01. Sự hình thành ion</h3>
      <p>Giải thích quá trình nguyên tử nhường hoặc nhận electron để tạo thành cation và anion.</p>
    </div>
    <div class="card blue">
      <div class="icon">🔗</div>
      <h3>02. Liên kết ion</h3>
      <p>Hiểu bản chất lực hút tĩnh điện giữa các ion mang điện tích trái dấu.</p>
    </div>
    <div class="card purple">
      <div class="icon">💎</div>
      <h3>03. Tinh thể ion</h3>
      <p>Tìm hiểu cấu trúc mạng tinh thể và cách các ion sắp xếp trong không gian.</p>
    </div>
    <div class="card cream">
      <div class="icon">🌍</div>
      <h3>04. Tính chất và ứng dụng</h3>
      <p>Liên hệ cấu trúc với tính chất vật lí và những ứng dụng trong cuộc sống.</p>
    </div>
  </div>
</section>

<!-- SLIDE 4 -->
<section class="slide">
  <div class="eyebrow">03 · KIẾN THỨC NỀN TẢNG</div>
  <h2>Quy tắc octet – Cơ sở hình thành ion</h2>
  <p class="subtitle">Trong nhiều trường hợp, nguyên tử có xu hướng đạt cấu hình electron bền vững giống khí hiếm.</p>
  <div class="grid">
    <div class="card green">
      <h3>🌿 Quy tắc octet</h3>
      <p>Nguyên tử của các nguyên tố nhóm chính thường có xu hướng nhường, nhận hoặc góp chung electron để đạt 8 electron ở lớp ngoài cùng.</p>
      <div class="big-equation">8e⁻</div>
    </div>
    <div class="card blue">
      <h3>⚛️ Vì sao cần electron?</h3>
      <p>Cấu hình electron lớp ngoài cùng có liên quan đến độ bền và khả năng phản ứng của nguyên tử.</p>
      <p>Trong bài học này, ta tập trung vào trường hợp nhường và nhận electron để tạo ion.</p>
    </div>
  </div>
  <div class="note">Lưu ý: Quy tắc octet là quy tắc gần đúng, có những trường hợp ngoại lệ. Hạt nhân nguyên tử không thay đổi trong quá trình tạo ion thông thường.</div>
</section>

<!-- SLIDE 5 -->
<section class="slide">
  <div class="eyebrow">04 · SỰ HÌNH THÀNH ION</div>
  <h2>Ion là gì?</h2>
  <p class="subtitle">Ion là nguyên tử hoặc nhóm nguyên tử mang điện tích do nhường hoặc nhận electron.</p>
  <div class="grid">
    <div class="card green center">
      <div class="icon" style="margin:auto auto 15px">＋</div>
      <h3>CATION – ION DƯƠNG</h3>
      <div class="big-equation">Na → Na⁺ + e⁻</div>
      <p>Nguyên tử nhường electron, số proton lớn hơn số electron nên ion mang điện tích dương.</p>
      <span class="pill">Ví dụ: Na⁺, Mg²⁺, Ca²⁺</span>
    </div>
    <div class="card purple center">
      <div class="icon" style="margin:auto auto 15px">－</div>
      <h3>ANION – ION ÂM</h3>
      <div class="big-equation">Cl + e⁻ → Cl⁻</div>
      <p>Nguyên tử nhận electron, số electron lớn hơn số proton nên ion mang điện tích âm.</p>
      <span class="pill">Ví dụ: Cl⁻, O²⁻, S²⁻</span>
    </div>
  </div>
  <div class="note">Điện tích ion được xác định bằng chênh lệch giữa số proton và số electron. Số proton không đổi khi nguyên tử tạo ion.</div>
</section>

<!-- SLIDE 6 -->
<section class="slide">
  <div class="eyebrow">05 · CATION</div>
  <h2>Sự hình thành ion dương Na⁺</h2>
  <div class="grid">
    <div class="card green">
      <h3>Nguyên tử sodium (Na)</h3>
      <div class="big-equation">2 – 8 – 1</div>
      <p>Na có 11 proton và 11 electron. Lớp ngoài cùng có 1 electron.</p>
      <h3>Sau khi nhường electron</h3>
      <div class="big-equation">Na → Na⁺ + e⁻</div>
      <p>Na⁺ có 11 proton và 10 electron, mang điện tích +1.</p>
    </div>
    <div class="card blue center">
      <div class="icon" style="margin:auto">⚛️</div>
      <h3>Thay đổi cấu hình electron</h3>
      <p>Trước khi nhường electron:</p>
      <div class="formula">Na: 2, 8, 1</div>
      <p>Sau khi nhường electron:</p>
      <div class="formula">Na⁺: 2, 8</div>
      <span class="pill">Đạt cấu hình bền của Ne</span>
    </div>
  </div>
  <div class="note">Na⁺ có ít hơn nguyên tử Na một electron nhưng vẫn giữ nguyên 11 proton. Vì vậy, điện tích của ion là +1.</div>
</section>

<!-- SLIDE 7 -->
<section class="slide">
  <div class="eyebrow">06 · ANION</div>
  <h2>Sự hình thành ion âm Cl⁻</h2>
  <div class="grid">
    <div class="card purple">
      <h3>Nguyên tử chlorine (Cl)</h3>
      <div class="big-equation">2 – 8 – 7</div>
      <p>Cl có 17 proton và 17 electron. Lớp ngoài cùng có 7 electron.</p>
      <h3>Sau khi nhận electron</h3>
      <div class="big-equation">Cl + e⁻ → Cl⁻</div>
      <p>Cl⁻ có 17 proton và 18 electron, mang điện tích -1.</p>
    </div>
    <div class="card blue center">
      <div class="icon" style="margin:auto">⚛️</div>
      <h3>Thay đổi cấu hình electron</h3>
      <p>Trước khi nhận electron:</p>
      <div class="formula">Cl: 2, 8, 7</div>
      <p>Sau khi nhận electron:</p>
      <div class="formula">Cl⁻: 2, 8, 8</div>
      <span class="pill">Đạt cấu hình bền của Ar</span>
    </div>
  </div>
  <div class="note">Khi nhận một electron, số electron của Cl tăng lên 18 nhưng số proton vẫn là 17. Vì vậy, ion có điện tích -1.</div>
</section>

<!-- SLIDE 8 -->
<section class="slide">
  <div class="eyebrow">07 · VÍ DỤ TRỌNG TÂM</div>
  <h2>Quá trình hình thành NaCl</h2>
  <p class="subtitle">Sodium nhường electron cho chlorine. Sau quá trình chuyển electron, hai ion trái dấu được hình thành.</p>
  <div class="transfer">
    <div class="atom-row">
      <div class="atom na">Na
        <div class="electron-dot"></div>
      </div>
      <div class="arrow">→ e⁻ →</div>
      <div class="atom cl">Cl</div>
    </div>
    <div class="center" style="margin-top:22px;font-weight:900;color:#648d78">
      Na⁺ &nbsp;&nbsp; ⟷ &nbsp;&nbsp; Cl⁻
    </div>
  </div>
  <div class="grid">
    <div class="card green">
      <h3>Bước 1 – Nhường electron</h3>
      <div class="formula">Na → Na⁺ + e⁻</div>
    </div>
    <div class="card purple">
      <h3>Bước 2 – Nhận electron</h3>
      <div class="formula">Cl + e⁻ → Cl⁻</div>
    </div>
  </div>
  <div class="big-equation">2Na + Cl₂ → 2NaCl</div>
  <div class="note">Lưu ý: Phương trình trên là phương trình phản ứng tổng quát đã cân bằng. Electron được chuyển từ Na sang Cl trong quá trình tạo hợp chất.</div>
</section>

<!-- SLIDE 9 -->
<section class="slide">
  <div class="eyebrow">08 · MỞ RỘNG VÍ DỤ</div>
  <h2>Trường hợp calcium chloride – CaCl₂</h2>
  <p class="subtitle">Một nguyên tử calcium nhường hai electron, còn hai nguyên tử chlorine mỗi nguyên tử nhận một electron.</p>
  <div class="grid">
    <div class="card green">
      <h3>Calcium nhường electron</h3>
      <div class="big-equation">Ca → Ca²⁺ + 2e⁻</div>
      <p>Ca có cấu hình electron 2, 8, 8, 2. Sau khi nhường hai electron, Ca²⁺ có cấu hình 2, 8, 8.</p>
    </div>
    <div class="card purple">
      <h3>Hai chlorine nhận electron</h3>
      <div class="big-equation">2Cl + 2e⁻ → 2Cl⁻</div>
      <p>Mỗi nguyên tử Cl nhận một electron để đạt cấu hình electron bền vững.</p>
    </div>
  </div>
  <div class="big-equation">Ca²⁺ + 2Cl⁻ → CaCl₂</div>
  <div class="note">Tổng điện tích: (+2) + 2 × (-1) = 0. Vì vậy, tỉ lệ ion trong công thức CaCl₂ là 1 Ca²⁺ : 2 Cl⁻.</div>
</section>

<!-- SLIDE 10 -->
<section class="slide">
  <div class="eyebrow">09 · KHÁI NIỆM CỐT LÕI</div>
  <h2>Bản chất của <span class="gradient-text">liên kết ion</span></h2>
  <div class="card purple center" style="padding:35px">
    <div class="icon" style="margin:auto auto 18px">🔗</div>
    <h3 style="font-size:20px">ĐỊNH NGHĨA</h3>
    <p style="font-size:18px;color:#51456f;font-weight:800;line-height:1.9">
      Liên kết ion là liên kết được hình thành bởi lực hút tĩnh điện giữa các ion mang điện tích trái dấu.
    </p>
  </div>
  <div class="grid three">
    <div class="card green">
      <h3>Ion dương</h3>
      <div class="formula">Na⁺</div>
      <p>Mang điện tích dương.</p>
    </div>
    <div class="card blue">
      <h3>Lực hút</h3>
      <div class="formula">F</div>
      <p>Lực hút tĩnh điện giữa hai điện tích trái dấu.</p>
    </div>
    <div class="card purple">
      <h3>Ion âm</h3>
      <div class="formula">Cl⁻</div>
      <p>Mang điện tích âm.</p>
    </div>
  </div>
  <div class="note">Phân biệt: Sự chuyển electron giúp hình thành ion; liên kết ion có bản chất là lực hút tĩnh điện giữa các ion trái dấu.</div>
</section>

<!-- SLIDE 11 -->
<section class="slide">
  <div class="eyebrow">10 · CÔNG THỨC HỢP CHẤT ION</div>
  <h2>Vì sao công thức có tỉ lệ khác nhau?</h2>
  <p class="subtitle">Hợp chất ion phải trung hòa về điện. Tổng điện tích dương phải bằng tổng độ lớn điện tích âm.</p>
  <table>
    <thead>
      <tr><th>Hợp chất</th><th>Ion dương</th><th>Ion âm</th><th>Kiểm tra điện tích</th></tr>
    </thead>
    <tbody>
      <tr><td><b>NaCl</b></td><td>Na⁺</td><td>Cl⁻</td><td>+1 - 1 = 0</td></tr>
      <tr><td><b>MgO</b></td><td>Mg²⁺</td><td>O²⁻</td><td>+2 - 2 = 0</td></tr>
      <tr><td><b>CaCl₂</b></td><td>Ca²⁺</td><td>Cl⁻</td><td>+2 - 2 = 0</td></tr>
      <tr><td><b>Na₂O</b></td><td>Na⁺</td><td>O²⁻</td><td>+2 - 2 = 0</td></tr>
    </tbody>
  </table>
  <div class="note">Công thức hợp chất ion thể hiện tỉ lệ số ion tối giản để tổng điện tích bằng 0, không nhất thiết là một phân tử riêng biệt.</div>
</section>

<!-- SLIDE 12 -->
<section class="slide">
  <div class="eyebrow">11 · TINH THỂ ION</div>
  <h2>Hợp chất ion không tồn tại chỉ dưới dạng từng cặp ion</h2>
  <div class="grid">
    <div class="card green">
      <h3>Mạng tinh thể</h3>
      <p>Trong chất rắn ion, các ion sắp xếp có trật tự, lặp lại trong không gian ba chiều, tạo thành mạng tinh thể.</p>
      <p>Mỗi ion chịu tác dụng của lực hút và lực đẩy từ các ion xung quanh.</p>
    </div>
    <div class="card blue">
      <h3>Đặc điểm sắp xếp</h3>
      <p>Các ion trái dấu thường nằm ở những vị trí xen kẽ phù hợp để tạo nên cấu trúc bền vững.</p>
      <p>Toàn bộ tinh thể trung hòa về điện.</p>
    </div>
  </div>
  <div class="lattice">
    <div class="ion">Na⁺</div><div class="ion">Cl⁻</div><div class="ion">Na⁺</div><div class="ion">Cl⁻</div>
    <div class="ion">Cl⁻</div><div class="ion">Na⁺</div><div class="ion">Cl⁻</div><div class="ion">Na⁺</div>
    <div class="ion">Na⁺</div><div class="ion">Cl⁻</div><div class="ion">Na⁺</div><div class="ion">Cl⁻</div>
    <div class="ion">Cl⁻</div><div class="ion">Na⁺</div><div class="ion">Cl⁻</div><div class="ion">Na⁺</div>
  </div>
  <p class="center" style="font-weight:800">Mô hình minh họa sự sắp xếp xen kẽ của các ion.</p>
</section>

<!-- SLIDE 13 -->
<section class="slide">
  <div class="eyebrow">12 · CẤU TRÚC NaCl</div>
  <h2>Khám phá mạng tinh thể NaCl</h2>
  <div class="grid">
    <div class="card blue">
      <h3>Kiểu cấu trúc</h3>
      <p>NaCl có cấu trúc tinh thể kiểu rock-salt, thuộc hệ lập phương.</p>
      <h3>Số phối trí</h3>
      <div class="big-equation">6 : 6</div>
      <p>Mỗi Na⁺ có 6 Cl⁻ gần nhất bao quanh và mỗi Cl⁻ cũng có 6 Na⁺ gần nhất bao quanh.</p>
    </div>
    <div class="card green">
      <h3>Ý nghĩa cấu trúc</h3>
      <p>Các ion phân bố theo một trật tự không gian xác định, tạo nên mạng tinh thể bền vững.</p>
      <p>Trong một ô mạng lập phương quy ước của NaCl có 4 đơn vị công thức NaCl.</p>
    </div>
  </div>
  <div class="note">Lưu ý: Mô hình 2D ở slide trước chỉ minh họa sự xen kẽ. Tinh thể NaCl thực tế là cấu trúc ba chiều.</div>
</section>

<!-- SLIDE 14 -->
<section class="slide">
  <div class="eyebrow">13 · TÍNH CHẤT VẬT LÍ</div>
  <h2>Vì sao hợp chất ion thường có nhiệt độ nóng chảy cao?</h2>
  <div class="grid">
    <div class="card purple">
      <div class="icon">🔥</div>
      <h3>Lực hút tĩnh điện</h3>
      <p>Trong mạng tinh thể, các ion trái dấu hút nhau mạnh. Muốn phá vỡ trật tự mạng tinh thể cần cung cấp năng lượng.</p>
    </div>
    <div class="card green">
      <div class="icon">🌡️</div>
      <h3>Nhiệt độ nóng chảy</h3>
      <p>Do cần năng lượng đáng kể để làm mất trật tự mạng tinh thể, hợp chất ion thường có nhiệt độ nóng chảy cao.</p>
    </div>
  </div>
  <div class="big-equation">Tinh thể ion → Cần năng lượng để nóng chảy</div>
  <div class="note">Nhiệt độ nóng chảy cụ thể phụ thuộc vào cấu trúc tinh thể, điện tích ion, kích thước ion và nhiều yếu tố khác.</div>
</section>

<!-- SLIDE 15 -->
<section class="slide">
  <div class="eyebrow">14 · TÍNH CHẤT VẬT LÍ</div>
  <h2>Vì sao tinh thể ion khá giòn?</h2>
  <div class="grid">
    <div class="card green">
      <h3>01. Trạng thái ban đầu</h3>
      <p>Các ion dương và âm sắp xếp xen kẽ trong mạng tinh thể.</p>
      <div class="big-equation">＋ − ＋ −</div>
    </div>
    <div class="card purple">
      <h3>02. Khi chịu tác động</h3>
      <p>Các lớp ion có thể bị dịch chuyển, làm những ion cùng dấu tiến lại gần nhau.</p>
      <div class="big-equation">＋ ＋ &nbsp; − −</div>
    </div>
  </div>
  <div class="card blue" style="margin-top:18px">
    <h3>03. Mạng tinh thể bị phá vỡ</h3>
    <p>Lực đẩy giữa các ion cùng dấu tăng mạnh khi chúng ở gần nhau, khiến tinh thể có thể bị tách vỡ.</p>
  </div>
  <div class="note">Đây là một cách giải thích đặc trưng cho tính giòn của tinh thể ion.</div>
</section>

<!-- SLIDE 16 -->
<section class="slide">
  <div class="eyebrow">15 · KHẢ NĂNG DẪN ĐIỆN</div>
  <h2>Hợp chất ion có dẫn điện không?</h2>
  <table>
    <thead><tr><th>Trạng thái</th><th>Khả năng dẫn điện</th><th>Nguyên nhân</th></tr></thead>
    <tbody>
      <tr><td>NaCl rắn</td><td><span class="pill">Không</span></td><td>Ion bị giữ tại các vị trí trong mạng tinh thể.</td></tr>
      <tr><td>NaCl nóng chảy</td><td><span class="pill" style="background:#dff3e4;color:#34754b">Có</span></td><td>Các ion có thể chuyển động và mang điện tích.</td></tr>
      <tr><td>Dung dịch NaCl</td><td><span class="pill" style="background:#dff3e4;color:#34754b">Có</span></td><td>Na⁺ và Cl⁻ chuyển động trong dung dịch.</td></tr>
    </tbody>
  </table>
  <div class="grid">
    <div class="card blue">
      <h3>Trong tinh thể rắn</h3>
      <p>Các ion chỉ dao động quanh vị trí cân bằng, không thể dịch chuyển tự do qua toàn bộ tinh thể.</p>
    </div>
    <div class="card green">
      <h3>Khi nóng chảy hoặc hòa tan</h3>
      <p>Các ion trở nên linh động và có thể di chuyển có hướng dưới tác dụng của điện trường.</p>
    </div>
  </div>
</section>

<!-- SLIDE 17 -->
<section class="slide">
  <div class="eyebrow">16 · LIÊN HỆ THỰC TIỄN</div>
  <h2>Liên kết ion trong cuộc sống</h2>
  <div class="grid three">
    <div class="card green">
      <div class="icon">🧂</div>
      <h3>NaCl – Muối ăn</h3>
      <p>Được sử dụng trong chế biến thực phẩm, bảo quản thực phẩm và sản xuất hóa chất.</p>
    </div>
    <div class="card blue">
      <div class="icon">💧</div>
      <h3>CaCl₂ – Calcium chloride</h3>
      <p>Được dùng làm chất hút ẩm và trong một số ứng dụng công nghiệp, xử lí môi trường.</p>
    </div>
    <div class="card purple">
      <div class="icon">🏭</div>
      <h3>MgO – Magnesium oxide</h3>
      <p>Được dùng trong vật liệu chịu lửa nhờ khả năng chịu nhiệt cao.</p>
    </div>
  </div>
  <div class="note">Cấu trúc và tính chất của hợp chất ion là nền tảng để giải thích nhiều ứng dụng của chúng trong đời sống và sản xuất.</div>
</section>

<!-- SLIDE 18 -->
<section class="slide">
  <div class="eyebrow">17 · HỆ THỐNG HÓA</div>
  <h2>Bản đồ tư duy – Liên kết ion</h2>
  <div class="card center" style="background:linear-gradient(135deg,#e6f3e8,#e8f2fb,#eee6fa);padding:30px">
    <div class="big-equation" style="background:white">LIÊN KẾT ION</div>
    <div class="grid three">
      <div class="card green">
        <h3>HÌNH THÀNH ION</h3>
        <p>Nhường electron → cation</p>
        <p>Nhận electron → anion</p>
      </div>
      <div class="card blue">
        <h3>LIÊN KẾT</h3>
        <p>Lực hút tĩnh điện giữa các ion trái dấu.</p>
      </div>
      <div class="card purple">
        <h3>TINH THỂ</h3>
        <p>Mạng tinh thể có trật tự trong không gian.</p>
      </div>
    </div>
    <div class="card cream" style="margin-top:15px">
      <h3>TÍNH CHẤT ĐẶC TRƯNG</h3>
      <p>Thường là chất rắn · Nhiệt độ nóng chảy cao · Khá giòn · Dẫn điện khi nóng chảy hoặc trong dung dịch thích hợp.</p>
    </div>
  </div>
</section>

<!-- SLIDE 19 -->
<section class="slide">
  <div class="eyebrow">18 · MINI GAME</div>
  <h2>Kiểm tra kiến thức <span class="gradient-text">cùng nhau!</span></h2>
  <p class="subtitle">Chọn một đáp án cho mỗi câu. Mỗi câu đúng được 10 điểm. Hãy thử sức nhé!</p>
  <div id="quizA" class="quiz-list"></div>
  <div class="score-box">
    <div>TỔNG ĐIỂM HIỆN TẠI</div>
    <div class="score-number" id="scoreA">0 / 30</div>
    <p id="statusA">Hoàn thành 3 câu hỏi đầu tiên nhé!</p>
  </div>
</section>

<!-- SLIDE 20 -->
<section class="slide">
  <div class="eyebrow">19 · THỬ THÁCH CUỐI</div>
  <h2>Bạn đã nắm vững liên kết ion chưa?</h2>
  <div id="quizB" class="quiz-list"></div>
  <div class="score-box">
    <div>KẾT QUẢ CUỐI CÙNG</div>
    <div class="score-number" id="finalScore">0 / 60</div>
    <p id="finalMessage">Hãy hoàn thành cả 6 câu để xem kết quả!</p>
    <button class="restart" onclick="restartQuiz()">↻ Chơi lại từ đầu</button>
  </div>
  <div class="center" style="margin-top:28px">
    <h2 class="gradient-text">THANK YOU!</h2>
    <p>Cảm ơn thầy cô và các bạn đã lắng nghe.</p>
    <span class="pill">CHEMISTRY · KNOWLEDGE · DISCOVERY</span>
  </div>
</section>

</main>

<footer class="bottombar">
  <button class="nav-btn" onclick="prevSlide()">← Trước</button>
  <div class="counter" id="counter">01 / 20</div>
  <button class="nav-btn primary" onclick="nextSlide()">Tiếp theo →</button>
</footer>

<script>
/* SLIDE NAVIGATION */

const slides = Array.from(document.querySelectorAll('.slide'));
let current = 0;

function showSlide(index) {
  if (index < 0 || index >= slides.length) return;

  slides[current].classList.remove('active');
  current = index;
  slides[current].classList.add('active');

  slides[current].scrollTop = 0;

  document.getElementById('counter').textContent =
    String(current + 1).padStart(2,'0') + ' / 20';

  document.getElementById('progress').style.width =
    ((current + 1) / slides.length * 100) + '%';
}

function nextSlide() {
  if (current < slides.length - 1) showSlide(current + 1);
}

function prevSlide() {
  if (current > 0) showSlide(current - 1);
}

document.addEventListener('keydown', function(e) {
  if (e.key === 'ArrowRight' || e.key === ' ') {
    e.preventDefault();
    nextSlide();
  }

  if (e.key === 'ArrowLeft') {
    e.preventDefault();
    prevSlide();
  }

  if (e.key === 'Home') showSlide(0);
  if (e.key === 'End') showSlide(slides.length - 1);
});

/* FULLSCREEN */

function toggleFullscreen() {
  if (!document.fullscreenElement) {
    document.documentElement.requestFullscreen?.();
  } else {
    document.exitFullscreen?.();
  }
}

/* OVERVIEW */

function toggleOverview() {
  const list = slides.map((s,i) =>
    (i+1) + '. ' + (s.querySelector('h1,h2')?.innerText || 'Slide')
  ).join('\n');

  const choice = prompt(
    'NHẬP SỐ SLIDE MUỐN ĐẾN (1–20)\n\n' + list,
    String(current + 1)
  );

  if (choice !== null) {
    const number = Number(choice);
    if (Number.isInteger(number) && number >= 1 && number <= 20) {
      showSlide(number - 1);
    }
  }
}

/* QUIZ DATA */

const questions = [
  {
    q: 'Nguyên tử Na hình thành ion Na⁺ bằng cách nào?',
    a: ['Nhận 1 electron','Nhường 1 electron','Nhận 2 electron','Nhường 2 electron'],
    correct: 1,
    why: 'Na có cấu hình 2, 8, 1 và nhường một electron để tạo Na⁺ có cấu hình 2, 8.'
  },
  {
    q: 'Ion nào dưới đây là anion?',
    a: ['Na⁺','Mg²⁺','Cl⁻','Ca²⁺'],
    correct: 2,
    why: 'Cl⁻ mang điện tích âm vì nguyên tử chlorine đã nhận thêm một electron.'
  },
  {
    q: 'Bản chất của liên kết ion là gì?',
    a: [
      'Sự dùng chung electron',
      'Lực hút tĩnh điện giữa các ion trái dấu',
      'Lực hút giữa các nguyên tử trung hòa',
      'Sự chuyển động của proton'
    ],
    correct: 1,
    why: 'Liên kết ion được hình thành do lực hút tĩnh điện giữa cation và anion.'
  },
  {
    q: 'Trong tinh thể NaCl, mỗi ion Na⁺ có bao nhiêu ion Cl⁻ gần nhất?',
    a: ['2','4','6','8'],
    correct: 2,
    why: 'Trong cấu trúc kiểu rock-salt, số phối trí của Na⁺ và Cl⁻ đều bằng 6.'
  },
  {
    q: 'Vì sao NaCl rắn không dẫn điện?',
    a: [
      'Không tồn tại ion',
      'Các ion không thể chuyển động tự do',
      'Không có proton',
      'Không có điện tích'
    ],
    correct: 1,
    why: 'Trong tinh thể rắn, các ion bị giữ tại vị trí mạng tinh thể và không thể dịch chuyển tự do qua chất rắn.'
  },
  {
    q: 'Hợp chất tạo bởi Ca²⁺ và Cl⁻ có công thức nào?',
    a: ['CaCl','Ca₂Cl','CaCl₂','Ca₂Cl₂'],
    correct: 2,
    why: 'Một Ca²⁺ cần hai Cl⁻ để tổng điện tích bằng 0: (+2) + 2(-1) = 0.'
  }
];

/* QUIZ ENGINE */

const answers = {};
const letters = ['A','B','C','D'];

function renderQuiz() {
  const groups = [
    { id: 'quizA', start: 0, end: 3 },
    { id: 'quizB', start: 3, end: 6 }
  ];

  groups.forEach(group => {
    const container = document.getElementById(group.id);

    container.innerHTML = questions.slice(group.start, group.end)
      .map((q, localIndex) => {
        const index = group.start + localIndex;

        return `
          <div class="question" id="question-${index}">
            <h3>Câu ${index + 1}. ${q.q}</h3>
            <div class="answers">
              ${q.a.map((option, j) => `
                <button class="answer"
                  id="answer-${index}-${j}"
                  onclick="chooseAnswer(${index},${j})">
                  ${letters[j]}. ${option}
                </button>
              `).join('')}
            </div>
            <div class="feedback" id="feedback-${index}"></div>
          </div>
        `;
      }).join('');
  });
}

function chooseAnswer(questionIndex, selected) {
  if (answers[questionIndex] !== undefined) return;

  const q = questions[questionIndex];
  const isCorrect = selected === q.correct;

  answers[questionIndex] = selected;

  q.a.forEach((_, j) => {
    const button = document.getElementById(
      `answer-${questionIndex}-${j}`
    );

    button.disabled = true;

    if (j === q.correct) button.classList.add('correct');
    else if (j === selected) button.classList.add('wrong');
  });

  const feedback = document.getElementById(
    `feedback-${questionIndex}`
  );

  feedback.textContent = isCorrect
    ? '✓ Chính xác! ' + q.why
    : '✦ Chưa chính xác. Đáp án đúng là ' +
      letters[q.correct] + '. ' + q.why;

  updateScore();
}

function updateScore() {
  const score = questions.reduce((total, q, i) => {
    return total + (answers[i] === q.correct ? 10 : 0);
  }, 0);

  const done = Object.keys(answers).length;

  document.getElementById('scoreA').textContent =
    questions.slice(0,3).reduce((sum,q,i) =>
      sum + (answers[i] === q.correct ? 10 : 0), 0
    ) + ' / 30';

  document.getElementById('statusA').textContent =
    'Đã hoàn thành ' +
    [0,1,2].filter(i => answers[i] !== undefined).length +
    ' / 3 câu đầu.';

  document.getElementById('finalScore').textContent =
    score + ' / 60';

  const message = document.getElementById('finalMessage');

  if (done === 6) {
    if (score === 60) {
      message.textContent = '🏆 Xuất sắc! Bạn đã nắm vững kiến thức liên kết ion!';
    } else if (score >= 40) {
      message.textContent = '🌟 Rất tốt! Hãy xem lại những câu chưa đúng nhé!';
    } else if (score >= 20) {
      message.textContent = '💚 Cố gắng thêm một chút, bạn đang tiến bộ!';
    } else {
      message.textContent = '📚 Hãy ôn lại bài và thử sức một lần nữa nhé!';
    }
  } else {
    message.textContent = 'Bạn đã trả lời ' + done + ' / 6 câu hỏi.';
  }
}

function restartQuiz() {
  Object.keys(answers).forEach(key => delete answers[key]);
  renderQuiz();
  updateScore();
  showSlide(18);
}

/* START */

renderQuiz();
updateScore();
showSlide(0);

</script>
</body>
</html>
# lien-ket-ion
