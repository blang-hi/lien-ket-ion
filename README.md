
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bài 11 - Liên kết ion | Hóa học 10</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700;800&family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">

<style>
:root {
  --green: #91C9AD;
  --green-dark: #438B6A;
  --blue: #9CCCEB;
  --blue-dark: #4E8FB8;
  --purple: #B9A6DF;
  --purple-dark: #8066B3;
  --ink: #30445A;
  --muted: #718398;
  --white: #FFFFFF;
  --bg: #F2F9FF;
  --line: #DFEAF2;
  --shadow: 0 12px 35px rgba(75, 111, 145, .10);
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: 'Be Vietnam Pro', sans-serif;
  color: var(--ink);
  background:
    radial-gradient(circle at 10% 10%, rgba(207, 238, 222, .35), transparent 32%),
    radial-gradient(circle at 90% 85%, rgba(218, 211, 246, .28), transparent 34%),
    #F2F9FF;
  min-height: 100vh;
  overflow: hidden;
}

button {
  font-family: inherit;
  cursor: pointer;
}

.presentation {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  padding: 18px 24px 14px;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 14px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 800;
  font-size: 14px;
}

.brand-icon {
  width: 38px;
  height: 38px;
  border-radius: 13px;
  background: linear-gradient(135deg, var(--green), var(--blue));
  display: grid;
  place-items: center;
  color: white;
  font-size: 20px;
}

.top-actions {
  display: flex;
  gap: 8px;
}

.small-btn {
  border: 1px solid var(--line);
  background: white;
  color: var(--ink);
  border-radius: 12px;
  padding: 9px 13px;
  font-size: 12px;
  font-weight: 700;
  box-shadow: 0 3px 10px rgba(75,111,145,.05);
}

.small-btn:hover {
  transform: translateY(-2px);
}

.progress-track {
  height: 5px;
  background: #E3EDF4;
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 15px;
}

.progress-fill {
  height: 100%;
  width: 5%;
  background: linear-gradient(90deg, var(--green), var(--blue), var(--purple));
  border-radius: 10px;
  transition: width .35s ease;
}

.stage {
  flex: 1;
  min-height: 0;
  position: relative;
}

.slide {
  display: none;
  height: 100%;
  overflow-y: auto;
  padding: clamp(16px, 3vw, 38px);
  background: rgba(255,255,255,.88);
  border: 1px solid rgba(220,234,243,.9);
  border-radius: 25px;
  box-shadow: var(--shadow);
  animation: appear .4s ease;
}

.slide.active {
  display: block;
}

@keyframes appear {
  from {opacity: 0; transform: translateY(10px);}
  to {opacity: 1; transform: translateY(0);}
}

.slide-inner {
  max-width: 1120px;
  min-height: 100%;
  margin: auto;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.kicker {
  color: var(--green-dark);
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  margin-bottom: 12px;
}

h1, h2, h3, p {
  margin-top: 0;
}

h1 {
  font-family: 'Nunito', sans-serif;
  font-size: clamp(38px, 6vw, 72px);
  line-height: 1.08;
  margin-bottom: 18px;
  font-weight: 900;
}

h2 {
  font-family: 'Nunito', sans-serif;
  font-size: clamp(27px, 4vw, 43px);
  line-height: 1.15;
  margin-bottom: 15px;
  font-weight: 900;
}

h3 {
  font-size: 17px;
  margin-bottom: 9px;
}

p {
  line-height: 1.75;
  color: var(--muted);
  font-size: 14px;
}

.subtitle {
  font-size: clamp(15px, 2vw, 19px);
  max-width: 720px;
}

.highlight {
  color: var(--green-dark);
}

.purple-text {
  color: var(--purple-dark);
}

.blue-text {
  color: var(--blue-dark);
}

.tag {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 7px 12px;
  border-radius: 30px;
  background: #EAF5EF;
  color: var(--green-dark);
  font-size: 11px;
  font-weight: 800;
  margin: 3px;
}

.tag.blue {
  background: #EAF4FC;
  color: var(--blue-dark);
}

.tag.purple {
  background: #F0ECFA;
  color: var(--purple-dark);
}

.grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0,1fr));
  gap: 15px;
  margin-top: 20px;
}

.grid.three {
  grid-template-columns: repeat(3, minmax(0,1fr));
}

.card {
  background: #FFFFFF;
  border: 1px solid var(--line);
  border-radius: 19px;
  padding: 19px;
  box-shadow: 0 5px 18px rgba(75,111,145,.05);
}

.card.green {
  background: #F0F8F3;
  border-color: #DCEFE3;
}

.card.blue {
  background: #F0F7FC;
  border-color: #DDECF6;
}

.card.purple {
  background: #F5F1FB;
  border-color: #E9E0F6;
}

.card-icon {
  font-size: 27px;
  margin-bottom: 10px;
}

.card p:last-child {
  margin-bottom: 0;
}

.formula {
  font-family: 'Nunito', sans-serif;
  font-size: clamp(21px, 3vw, 30px);
  font-weight: 900;
  color: var(--blue-dark);
  background: #EDF6FC;
  border-radius: 15px;
  padding: 14px 18px;
  display: inline-block;
  margin: 8px 0;
}

.callout {
  border-left: 4px solid var(--green);
  background: #F0F8F3;
  padding: 15px 18px;
  border-radius: 0 14px 14px 0;
  margin-top: 16px;
}

.callout p {
  margin: 0;
}

.callout.purple {
  border-color: var(--purple);
  background: #F5F1FB;
}

.callout.blue {
  border-color: var(--blue);
  background: #F0F7FC;
}

.big-number {
  font-family: 'Nunito', sans-serif;
  font-size: 42px;
  font-weight: 900;
  color: var(--green-dark);
}

ul.clean {
  padding-left: 20px;
  color: var(--muted);
  line-height: 1.9;
  font-size: 14px;
}

ul.clean li::marker {
  color: var(--green-dark);
}

.hero {
  display: grid;
  grid-template-columns: 1.15fr .85fr;
  align-items: center;
  gap: 25px;
}

.hero-art {
  min-height: 300px;
  border-radius: 28px;
  background: linear-gradient(145deg, #EAF7F0, #EAF4FC 55%, #F1ECFA);
  display: grid;
  place-items: center;
  position: relative;
  overflow: hidden;
}

.orbit {
  width: 210px;
  height: 210px;
  border: 2px dashed rgba(95,145,166,.4);
  border-radius: 50%;
  position: relative;
  animation: spin 22s linear infinite;
}

.orbit:before, .orbit:after {
  content: "";
  position: absolute;
  width: 13px;
  height: 13px;
  background: var(--green);
  border-radius: 50%;
  top: 20px;
  left: 25px;
}

.orbit:after {
  background: var(--purple);
  top: auto;
  left: auto;
  bottom: 24px;
  right: 16px;
}

.nucleus {
  width: 74px;
  height: 74px;
  background: linear-gradient(135deg, var(--green), var(--blue));
  border-radius: 50%;
  position: absolute;
  display: grid;
  place-items: center;
  color: white;
  font-weight: 900;
  font-size: 21px;
  box-shadow: 0 8px 25px rgba(76,143,125,.25);
}

@keyframes spin {
  to {transform: rotate(360deg);}
}

.atom-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  flex-wrap: wrap;
  margin: 20px 0;
}

.atom {
  width: 112px;
  height: 112px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  text-align: center;
  font-weight: 900;
  color: var(--ink);
  position: relative;
  font-size: 18px;
}

.atom small {
  display: block;
  font-size: 11px;
  font-weight: 700;
}

.atom.na {
  background: radial-gradient(circle, #DDF1E4, #A9D6BB);
}

.atom.cl {
  background: radial-gradient(circle, #E4EAFB, #B9C8EE);
}

.atom.ion {
  background: radial-gradient(circle, #EDE5FA, #C7B5E8);
}

.arrow {
  font-size: 27px;
  color: var(--purple-dark);
  font-weight: 900;
}

.electron {
  width: 20px;
  height: 20px;
  background: #F1B85D;
  border: 3px solid white;
  border-radius: 50%;
  display: inline-block;
  vertical-align: middle;
  box-shadow: 0 2px 6px rgba(0,0,0,.1);
}

.steps {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 12px;
  margin-top: 20px;
}

.step {
  background: #F5F9FC;
  padding: 16px;
  border-radius: 17px;
  border: 1px solid var(--line);
}

.step-number {
  width: 30px;
  height: 30px;
  background: var(--purple);
  color: white;
  border-radius: 10px;
  display: grid;
  place-items: center;
  font-weight: 900;
  margin-bottom: 10px;
}

.table-wrap {
  overflow-x: auto;
  margin-top: 15px;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13px;
  min-width: 500px;
  background: white;
  border-radius: 15px;
  overflow: hidden;
}

th, td {
  text-align: left;
  padding: 13px 15px;
  border-bottom: 1px solid var(--line);
}

th {
  background: #EAF4F8;
  color: var(--blue-dark);
}

td {
  color: var(--muted);
}

.lattice {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  max-width: 400px;
  margin: 20px auto;
  padding: 22px;
  background: #F0F7FC;
  border-radius: 20px;
}

.lattice span {
  aspect-ratio: 1;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 13px;
  font-weight: 900;
}

.lattice span:nth-child(odd) {
  background: #B7DCC6;
  color: #376B51;
}

.lattice span:nth-child(even) {
  background: #C8B9E7;
  color: #68518F;
}

.quiz-question {
  background: #F5F9FC;
  border: 1px solid var(--line);
  border-radius: 17px;
  padding: 16px;
  margin: 12px 0;
}

.quiz-question h3 {
  font-size: 14px;
}

.option {
  display: block;
  width: 100%;
  text-align: left;
  padding: 11px 13px;
  margin: 7px 0;
  border-radius: 11px;
  border: 1px solid #E1EAF0;
  background: white;
  color: var(--ink);
  font-size: 13px;
  transition: .2s;
}

.option:hover {
  border-color: var(--blue);
  background: #F0F7FC;
}

.option.selected {
  border-color: var(--purple);
  background: #F3EFFA;
}

.option.correct {
  border-color: #80BD9B;
  background: #EAF6EF;
}

.option.wrong {
  border-color: #E5A5A5;
  background: #FFF0F0;
}

.feedback {
  font-size: 12px;
  font-weight: 700;
  margin-top: 8px;
}

.quiz-result {
  padding: 17px;
  border-radius: 16px;
  background: #F0F8F3;
  display: none;
  margin-top: 15px;
  font-weight: 800;
  color: var(--green-dark);
}

.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 12px;
  gap: 12px;
}

.slide-count {
  font-size: 12px;
  color: var(--muted);
  font-weight: 800;
}

.nav-buttons {
  display: flex;
  gap: 8px;
}

.nav-btn {
  border: none;
  padding: 10px 17px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 800;
  background: #EAF4F8;
  color: var(--blue-dark);
}

.nav-btn.primary {
  color: white;
  background: linear-gradient(135deg, var(--green-dark), var(--blue-dark));
}

.nav-btn:disabled {
  opacity: .4;
  cursor: not-allowed;
}

.slide-dots {
  display: flex;
  gap: 5px;
  justify-content: center;
  align-items: center;
}

.dot {
  width: 6px;
  height: 6px;
  border-radius: 20px;
  background: #D8E4EC;
  transition: .2s;
}

.dot.active {
  width: 19px;
  background: var(--purple);
}

.note {
  font-size: 11px;
  color: #91A0AE;
  margin-top: 12px;
}

@media (max-width: 700px) {
  .presentation {
    padding: 10px;
  }

  .topbar {
    margin-bottom: 8px;
  }

  .brand {
    font-size: 11px;
  }

  .small-btn {
    padding: 8px;
    font-size: 10px;
  }

  .slide {
    padding: 20px 16px;
    border-radius: 18px;
  }

  .hero {
    grid-template-columns: 1fr;
  }

  .hero-art {
    min-height: 190px;
  }

  .orbit {
    width: 145px;
    height: 145px;
  }

  .grid, .grid.three {
    grid-template-columns: 1fr;
  }

  .steps {
    grid-template-columns: 1fr;
  }

  .footer {
    flex-wrap: wrap;
  }

  .slide-dots {
    display: none;
  }
}
</style>
</head>

<body>
<div class="presentation">

  <header class="topbar">
    <div class="brand">
      <div class="brand-icon">⚛</div>
      <div>CHEMISTRY 10 <span style="color:#91A0AE">/ BÀI 11</span></div>
    </div>
    <div class="top-actions">
      <button class="small-btn" onclick="toggleFullscreen()">⛶ Toàn màn hình</button>
      <button class="small-btn" onclick="goToSlide(0)">⌂ Trang đầu</button>
    </div>
  </header>

  <div class="progress-track">
    <div class="progress-fill" id="progress"></div>
  </div>

  <main class="stage">

    <!-- SLIDE 1 -->
    <section class="slide active">
      <div class="slide-inner">
        <div class="hero">
          <div>
            <span class="tag">HÓA HỌC 10 · KẾT NỐI TRI THỨC</span>
            <div class="kicker" style="margin-top:20px">CHUYÊN ĐỀ HÓA HỌC</div>
            <h1>BÀI 11<br><span class="highlight">LIÊN KẾT ION</span></h1>
            <p class="subtitle">Khám phá cách các nguyên tử hình thành ion, lực hút tĩnh điện và cấu trúc tinh thể ion trong thế giới vật chất.</p>
            <div style="margin-top:22px">
              <span class="tag">🌿 Cute</span>
              <span class="tag blue">🔬 Modern</span>
              <span class="tag purple">✨ Chemistry</span>
            </div>
            <p class="note">THỰC HIỆN: NHÓM ... · LỚP ...</p>
          </div>
          <div class="hero-art">
            <div class="orbit"></div>
            <div class="nucleus">Na⁺</div>
          </div>
        </div>
      </div>
    </section>

    <!-- SLIDE 2 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">01 · KHỞI ĐỘNG</div>
        <h2>Tại sao muối ăn lại có thể tồn tại dưới dạng tinh thể?</h2>
        <p>Muối ăn quen thuộc trong đời sống nhưng cấu tạo bên trong lại vô cùng thú vị. Những hạt rất nhỏ mang điện tích đã liên kết với nhau bằng lực hút tĩnh điện.</p>
        <div class="grid three">
          <div class="card green">
            <div class="card-icon">🧂</div>
            <h3>Muối ăn</h3>
            <p>Thành phần chính là sodium chloride, có công thức NaCl.</p>
          </div>
          <div class="card blue">
            <div class="card-icon">⚡</div>
            <h3>Điện tích</h3>
            <p>NaCl được cấu tạo từ các ion mang điện tích trái dấu.</p>
          </div>
          <div class="card purple">
            <div class="card-icon">💎</div>
            <h3>Tinh thể</h3>
            <p>Các ion sắp xếp có trật tự trong không gian tạo nên mạng tinh thể.</p>
          </div>
        </div>
        <div class="callout">
          <p><b>Câu hỏi dẫn dắt:</b> Các ion được hình thành như thế nào và vì sao chúng có thể hút nhau?</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 3 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">02 · MỤC TIÊU</div>
        <h2>Chúng ta sẽ khám phá những gì?</h2>
        <div class="grid">
          <div class="card green">
            <div class="card-icon">⚛️</div>
            <h3>1. Sự hình thành ion</h3>
            <p>Giải thích quá trình nguyên tử nhường hoặc nhận electron để tạo thành ion.</p>
          </div>
          <div class="card blue">
            <div class="card-icon">🧲</div>
            <h3>2. Liên kết ion</h3>
            <p>Trình bày bản chất lực hút tĩnh điện giữa các ion trái dấu.</p>
          </div>
          <div class="card purple">
            <div class="card-icon">💎</div>
            <h3>3. Tinh thể ion</h3>
            <p>Mô tả cấu trúc mạng tinh thể và tính chất cơ bản của hợp chất ion.</p>
          </div>
          <div class="card green">
            <div class="card-icon">🧪</div>
            <h3>4. Vận dụng</h3>
            <p>Viết quá trình tạo ion, xác định công thức và liên hệ thực tiễn.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- SLIDE 4 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">03 · KIẾN THỨC NỀN TẢNG</div>
        <h2>Electron và lớp electron ngoài cùng</h2>
        <p>Electron là hạt mang điện tích âm, chuyển động xung quanh hạt nhân. Các electron lớp ngoài cùng có vai trò quan trọng trong sự hình thành liên kết hóa học.</p>
        <div class="grid three">
          <div class="card green">
            <div class="big-number">−1</div>
            <h3>Electron</h3>
            <p>Mang điện tích âm, kí hiệu e.</p>
          </div>
          <div class="card blue">
            <div class="big-number">+1</div>
            <h3>Proton</h3>
            <p>Mang điện tích dương trong hạt nhân.</p>
          </div>
          <div class="card purple">
            <div class="big-number">0</div>
            <h3>Neutron</h3>
            <p>Không mang điện, nằm trong hạt nhân.</p>
          </div>
        </div>
        <div class="callout blue">
          <p>Trong nguyên tử trung hòa về điện, số proton bằng số electron. Khi nguyên tử nhường hoặc nhận electron, nó trở thành ion.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 5 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">04 · SỰ HÌNH THÀNH ION</div>
        <h2>Ion là gì?</h2>
        <p>Ion là nguyên tử hoặc nhóm nguyên tử mang điện tích do sự nhường hoặc nhận electron.</p>
        <div class="grid">
          <div class="card green">
            <div class="card-icon">➕</div>
            <h3>Ion dương (cation)</h3>
            <p>Được tạo thành khi nguyên tử nhường một hay nhiều electron.</p>
            <div class="formula">Na → Na⁺ + e⁻</div>
            <p>Ví dụ: Na⁺, Mg²⁺, Al³⁺.</p>
          </div>
          <div class="card purple">
            <div class="card-icon">➖</div>
            <h3>Ion âm (anion)</h3>
            <p>Được tạo thành khi nguyên tử nhận một hay nhiều electron.</p>
            <div class="formula">Cl + e⁻ → Cl⁻</div>
            <p>Ví dụ: Cl⁻, O²⁻, S²⁻.</p>
          </div>
        </div>
        <div class="callout">
          <p><b>Lưu ý:</b> Khi tạo ion, số proton trong hạt nhân không thay đổi; chỉ có số electron thay đổi.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 6 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">05 · ION DƯƠNG</div>
        <h2>Nguyên tử sodium nhường electron</h2>
        <p>Nguyên tử Na có 11 electron, phân bố theo các lớp là 2, 8, 1. Sodium có xu hướng nhường 1 electron lớp ngoài cùng để tạo ion Na⁺.</p>
        <div class="atom-row">
          <div class="atom na">Na<small>2, 8, 1</small></div>
          <div class="arrow">→</div>
          <div style="text-align:center">
            <span class="electron"></span>
            <p style="font-size:11px">1 electron được nhường</p>
          </div>
          <div class="arrow">→</div>
          <div class="atom ion">Na⁺<small>2, 8</small></div>
        </div>
        <div class="formula">Na → Na⁺ + e⁻</div>
        <div class="callout">
          <p>Na nhường 1 electron nên số electron giảm từ 11 xuống 10, trong khi điện tích hạt nhân vẫn là +11. Vì vậy ion thu được mang điện tích +1.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 7 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">06 · ION ÂM</div>
        <h2>Nguyên tử chlorine nhận electron</h2>
        <p>Nguyên tử Cl có 17 electron, phân bố 2, 8, 7. Chlorine nhận thêm 1 electron để lớp ngoài cùng đạt 8 electron.</p>
        <div class="atom-row">
          <div class="atom cl">Cl<small>2, 8, 7</small></div>
          <div class="arrow">+</div>
          <div style="text-align:center">
            <span class="electron"></span>
            <p style="font-size:11px">1 electron được nhận</p>
          </div>
          <div class="arrow">→</div>
          <div class="atom ion">Cl⁻<small>2, 8, 8</small></div>
        </div>
        <div class="formula">Cl + e⁻ → Cl⁻</div>
        <div class="callout purple">
          <p>Cl nhận 1 electron nên có 18 electron, nhiều hơn số proton là 1 hạt. Vì vậy ion thu được mang điện tích −1.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 8 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">07 · SO SÁNH</div>
        <h2>Ion dương và ion âm khác nhau thế nào?</h2>
        <div class="table-wrap">
          <table>
            <tr><th>Tiêu chí</th><th>Ion dương</th><th>Ion âm</th></tr>
            <tr><td>Quá trình hình thành</td><td>Nhường electron</td><td>Nhận electron</td></tr>
            <tr><td>Số electron</td><td>Ít hơn nguyên tử ban đầu</td><td>Nhiều hơn nguyên tử ban đầu</td></tr>
            <tr><td>Điện tích</td><td>Dương (+)</td><td>Âm (−)</td></tr>
            <tr><td>Ví dụ</td><td>Na⁺, Mg²⁺, Al³⁺</td><td>Cl⁻, O²⁻, S²⁻</td></tr>
          </table>
        </div>
        <div class="callout blue">
          <p><b>Ghi nhớ:</b> Nhường electron → ion dương. Nhận electron → ion âm.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 9 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">08 · LIÊN KẾT ION</div>
        <h2>Liên kết ion được hình thành như thế nào?</h2>
        <p>Khi Na nhường electron cho Cl, hai ion Na⁺ và Cl⁻ được hình thành. Các ion trái dấu hút nhau bằng lực hút tĩnh điện.</p>
        <div class="atom-row">
          <div class="atom na">Na<small>nhường e⁻</small></div>
          <div class="arrow">→</div>
          <div class="atom ion">Na⁺<small>cation</small></div>
          <div class="arrow">＋</div>
          <div class="atom ion">Cl⁻<small>anion</small></div>
        </div>
        <div class="formula">Na⁺ + Cl⁻ → NaCl</div>
        <div class="callout">
          <p><b>Định nghĩa:</b> Liên kết ion là liên kết được hình thành bởi lực hút tĩnh điện giữa các ion mang điện tích trái dấu.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 10 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">09 · VÍ DỤ ĐIỂN HÌNH</div>
        <h2>Sự hình thành hợp chất sodium chloride</h2>
        <div class="steps">
          <div class="step">
            <div class="step-number">1</div>
            <h3>Na nhường electron</h3>
            <div class="formula">Na → Na⁺ + e⁻</div>
            <p>Nguyên tử sodium tạo thành ion dương.</p>
          </div>
          <div class="step">
            <div class="step-number">2</div>
            <h3>Cl nhận electron</h3>
            <div class="formula">Cl + e⁻ → Cl⁻</div>
            <p>Nguyên tử chlorine tạo thành ion âm.</p>
          </div>
          <div class="step">
            <div class="step-number">3</div>
            <h3>Các ion hút nhau</h3>
            <div class="formula">Na⁺ + Cl⁻</div>
            <p>Lực hút tĩnh điện tạo nên liên kết ion.</p>
          </div>
        </div>
        <div class="callout purple">
          <p>Phương trình phản ứng tổng quát: <b>2Na + Cl₂ → 2NaCl</b>.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 11 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">10 · VÍ DỤ MỞ RỘNG</div>
        <h2>Sự hình thành calcium chloride</h2>
        <p>Calcium có 2 electron lớp ngoài cùng nên có thể nhường 2 electron để tạo Ca²⁺. Mỗi nguyên tử chlorine nhận 1 electron để tạo Cl⁻.</p>
        <div class="grid">
          <div class="card green">
            <h3>Quá trình nhường electron</h3>
            <div class="formula">Ca → Ca²⁺ + 2e⁻</div>
          </div>
          <div class="card purple">
            <h3>Quá trình nhận electron</h3>
            <div class="formula">2Cl + 2e⁻ → 2Cl⁻</div>
          </div>
        </div>
        <div class="callout blue">
          <p>Ion Ca²⁺ cần kết hợp với hai ion Cl⁻ để tổng điện tích bằng 0. Vì vậy công thức hợp chất là <b>CaCl₂</b>.</p>
        </div>
        <div class="formula">Ca²⁺ + 2Cl⁻ → CaCl₂</div>
      </div>
    </section>

    <!-- SLIDE 12 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">11 · CÔNG THỨC HÓA HỌC</div>
        <h2>Nguyên tắc trung hòa điện tích</h2>
        <p>Trong hợp chất ion, tổng điện tích dương phải bằng tổng độ lớn điện tích âm. Do đó, hợp chất ion thường trung hòa về điện.</p>
        <div class="grid three">
          <div class="card green">
            <h3>Sodium chloride</h3>
            <div class="formula">NaCl</div>
            <p>1Na⁺ và 1Cl⁻</p>
          </div>
          <div class="card blue">
            <h3>Magnesium oxide</h3>
            <div class="formula">MgO</div>
            <p>1Mg²⁺ và 1O²⁻</p>
          </div>
          <div class="card purple">
            <h3>Calcium chloride</h3>
            <div class="formula">CaCl₂</div>
            <p>1Ca²⁺ và 2Cl⁻</p>
          </div>
        </div>
        <div class="callout">
          <p>Ví dụ: CaCl₂ có tổng điện tích: (+2) + 2 × (−1) = 0.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 13 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">12 · MẠNG TINH THỂ ION</div>
        <h2>Hợp chất ion không tồn tại dưới dạng từng phân tử riêng biệt</h2>
        <p>Trong tinh thể ion, các cation và anion sắp xếp luân phiên có trật tự trong không gian, tạo thành mạng tinh thể ion.</p>
        <div class="grid">
          <div>
            <div class="lattice">
              <span>Na⁺</span><span>Cl⁻</span><span>Na⁺</span><span>Cl⁻</span>
              <span>Cl⁻</span><span>Na⁺</span><span>Cl⁻</span><span>Na⁺</span>
              <span>Na⁺</span><span>Cl⁻</span><span>Na⁺</span><span>Cl⁻</span>
              <span>Cl⁻</span><span>Na⁺</span><span>Cl⁻</span><span>Na⁺</span>
            </div>
            <p style="text-align:center;font-size:11px">Minh họa sơ đồ sắp xếp ion (2D)</p>
          </div>
          <div class="card blue">
            <h3>Đặc điểm cấu trúc</h3>
            <ul class="clean">
              <li>Các ion trái dấu hút nhau.</li>
              <li>Các ion cùng dấu đẩy nhau.</li>
              <li>Các ion sắp xếp theo trật tự xác định.</li>
              <li>Mạng tinh thể được duy trì bởi tương tác tĩnh điện trong toàn mạng.</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- SLIDE 14 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">13 · CẤU TRÚC NaCl</div>
        <h2>Tinh thể sodium chloride</h2>
        <div class="grid">
          <div class="card green">
            <div class="card-icon">💎</div>
            <h3>Cấu trúc kiểu rock-salt</h3>
            <p>NaCl có mạng tinh thể kiểu lập phương tâm mặt, trong đó mỗi ion được bao quanh gần nhất bởi 6 ion trái dấu.</p>
            <div class="big-number">6 : 6</div>
            <p>Số phối trí của Na⁺ và Cl⁻ đều bằng 6.</p>
          </div>
          <div class="card purple">
            <div class="card-icon">🔬</div>
            <h3>Ô mạng cơ sở</h3>
            <p>Ô mạng lập phương quy ước của NaCl chứa 4 đơn vị công thức NaCl.</p>
            <div class="big-number">4 NaCl</div>
            <p>Đây là mô hình cấu trúc không gian, không phải phân tử NaCl riêng lẻ.</p>
          </div>
        </div>
        <div class="callout blue">
          <p>Hình minh họa ở slide trước chỉ thể hiện ý tưởng sắp xếp luân phiên trong mặt phẳng; cấu trúc thật của tinh thể là không gian ba chiều.</p>
        </div>
      </div>
    </section>
<!-- SLIDE BỔ SUNG: VIDEO NUÔI TINH THỂ -->
<section class="slide">
  <div class="slide-inner">
    <div class="kicker">14+ · KHÁM PHÁ THỰC TẾ</div>
    <h2>Video: Hành trình nuôi tinh thể</h2>

    <p>
      Từ những chất tan trong dung dịch, các hạt có thể
      sắp xếp thành cấu trúc tinh thể khi điều kiện thích hợp.
      Hãy quan sát quá trình phát triển của tinh thể phèn chua!
    </p>

    <div class="card blue" style="padding:12px">
      <div style="
        position:relative;
        width:100%;
        aspect-ratio:16/9;
        overflow:hidden;
        border-radius:15px;
        background:#EAF4FC;
      ">
        <iframe
          width="100%"
          height="100%"
          src="https://www.youtube.com/embed/VIDEO_ID"
          title="Video quá trình nuôi tinh thể"
          frameborder="0"
          allowfullscreen
          style="position:absolute;inset:0">
        </iframe>
      </div>
    </div>

    <div class="grid">
      <div class="card green">
        <h3>🔬 Quan sát</h3>
        <p>
          Tinh thể dần hình thành và phát triển khi các hạt
          trong dung dịch kết tinh.
        </p>
      </div>
      <div class="card purple">
        <h3>💡 Liên hệ</h3>
        <p>
          Trong tinh thể ion, các ion được sắp xếp có trật tự
          trong không gian.
        </p>
      </div>
    </div>

    <div class="callout">
      <p>
        <b>Câu hỏi:</b> Vì sao các hạt trong tinh thể có thể
        tạo thành một cấu trúc có trật tự?
      </p>
    </div>
  </div>
</section>

    <!-- SLIDE 15 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">14 · TÍNH CHẤT VẬT LÍ</div>
        <h2>Những tính chất đặc trưng của hợp chất ion</h2>
        <div class="grid three">
          <div class="card green">
            <div class="card-icon">🌡️</div>
            <h3>Nhiệt độ nóng chảy cao</h3>
            <p>Các ion hút nhau mạnh trong mạng tinh thể nên cần nhiều năng lượng để phá vỡ cấu trúc.</p>
          </div>
          <div class="card blue">
            <div class="card-icon">🧊</div>
            <h3>Thường ở thể rắn</h3>
            <p>Nhiều hợp chất ion tồn tại ở trạng thái rắn tinh thể trong điều kiện thường.</p>
          </div>
          <div class="card purple">
            <div class="card-icon">💥</div>
            <h3>Giòn, dễ vỡ</h3>
            <p>Khi các lớp ion bị xê dịch, các ion cùng dấu có thể nằm gần nhau và đẩy nhau mạnh.</p>
          </div>
        </div>
        <div class="callout">
          <p>Không phải mọi hợp chất ion đều có tính chất giống hệt nhau; tính chất cụ thể phụ thuộc vào cấu trúc và thành phần của từng chất.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 16 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">15 · KHẢ NĂNG DẪN ĐIỆN</div>
        <h2>Khi nào hợp chất ion dẫn điện?</h2>
        <div class="grid">
          <div class="card purple">
            <div class="card-icon">🧂</div>
            <h3>Ở trạng thái rắn</h3>
            <p>Các ion bị giữ tại vị trí xác định trong mạng tinh thể, không thể chuyển động tự do để tải điện.</p>
            <span class="tag purple">Không dẫn điện</span>
          </div>
          <div class="card green">
            <div class="card-icon">💧</div>
            <h3>Khi nóng chảy hoặc tan trong nước</h3>
            <p>Các ion có thể chuyển động tương đối tự do và dịch chuyển về các điện cực trái dấu.</p>
            <span class="tag">Có thể dẫn điện</span>
          </div>
        </div>
        <div class="callout blue">
          <p>Ví dụ: NaCl rắn không dẫn điện, nhưng NaCl nóng chảy hoặc dung dịch NaCl có thể dẫn điện.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 17 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">16 · LIÊN HỆ THỰC TIỄN</div>
        <h2>Hợp chất ion quanh chúng ta</h2>
        <div class="grid three">
          <div class="card green">
            <div class="card-icon">🧂</div>
            <h3>NaCl</h3>
            <p>Muối ăn, nguyên liệu quan trọng trong chế biến thực phẩm và nhiều ngành công nghiệp.</p>
          </div>
          <div class="card blue">
            <div class="card-icon">🧊</div>
            <h3>CaCl₂</h3>
            <p>Được sử dụng làm chất hút ẩm và trong một số ứng dụng xử lí băng tuyết.</p>
          </div>
          <div class="card purple">
            <div class="card-icon">🔥</div>
            <h3>MgO</h3>
            <p>Có nhiệt độ nóng chảy cao, được sử dụng làm vật liệu chịu lửa.</p>
          </div>
        </div>
        <div class="callout">
          <p>Việc hiểu liên kết ion giúp giải thích nhiều tính chất của vật liệu và ứng dụng của chúng trong đời sống, sản xuất.</p>
        </div>
      </div>
    </section>

    <!-- SLIDE 18 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">17 · TỔNG KẾT</div>
        <h2>Hệ thống hóa kiến thức</h2>
        <div class="steps">
          <div class="step">
            <div class="step-number">1</div>
            <h3>Tạo ion</h3>
            <p>Nguyên tử nhường hoặc nhận electron để trở thành ion.</p>
          </div>
          <div class="step">
            <div class="step-number">2</div>
            <h3>Tạo liên kết</h3>
            <p>Các ion trái dấu hút nhau bằng lực hút tĩnh điện.</p>
          </div>
          <div class="step">
            <div class="step-number">3</div>
            <h3>Tạo tinh thể</h3>
            <p>Các ion sắp xếp có trật tự thành mạng tinh thể ion.</p>
          </div>
        </div>
        <div class="callout purple">
          <p><b>Ba ý quan trọng nhất:</b> Sự hình thành ion – Bản chất liên kết ion – Cấu trúc và tính chất hợp chất ion.</p>
        </div>
        <div style="text-align:center;margin-top:20px">
          <span class="tag">🧠 READY FOR QUIZ?</span>
        </div>
      </div>
    </section>

    <!-- SLIDE 19 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">18 · THỬ THÁCH KIẾN THỨC</div>
        <h2>Mini Quiz – Phần 1</h2>
        <p>Chọn đáp án đúng cho mỗi câu hỏi. Hãy thử tự trả lời trước khi xem kết quả nhé!</p>
        <div id="quizA"></div>
        <div class="quiz-result" id="resultA"></div>
        <button class="nav-btn primary" onclick="checkQuiz('A')">Kiểm tra đáp án</button>
      </div>
    </section>

    <!-- SLIDE 20 -->
    <section class="slide">
      <div class="slide-inner">
        <div class="kicker">19 · THỬ THÁCH KIẾN THỨC</div>
        <h2>Mini Quiz – Phần 2</h2>
        <p>Hoàn thành ba câu cuối để tổng kết bài học!</p>
        <div id="quizB"></div>
        <div class="quiz-result" id="resultB"></div>
        <button class="nav-btn primary" onclick="checkQuiz('B')">Kiểm tra đáp án</button>
        <button class="nav-btn" onclick="resetQuiz()">Làm lại bài quiz</button>
        <div class="callout blue">
          <p><b>Cảm ơn thầy cô và các bạn đã lắng nghe!</b> Hy vọng bài học giúp mọi người hiểu rõ hơn về liên kết ion.</p>
        </div>
      </div>
    </section>

  </main>

  <footer class="footer">
    <div class="slide-count" id="counter">01 / 20</div>
    <div class="slide-dots" id="dots"></div>
    <div class="nav-buttons">
      <button class="nav-btn" id="prev" onclick="changeSlide(-1)">← Trước</button>
      <button class="nav-btn primary" id="next" onclick="changeSlide(1)">Tiếp theo →</button>
    </div>
  </footer>

</div>

<script>
const slides = document.querySelectorAll('.slide');
let current = 0;

const progress = document.getElementById('progress');
const counter = document.getElementById('counter');
const dots = document.getElementById('dots');
const prev = document.getElementById('prev');
const next = document.getElementById('next');

slides.forEach((slide, index) => {
  const dot = document.createElement('span');
  dot.className = 'dot' + (index === 0 ? ' active' : '');
  dot.title = 'Slide ' + (index + 1);
  dot.addEventListener('click', () => goToSlide(index));
  dots.appendChild(dot);
});

function updateSlide() {
  slides.forEach((slide, index) => {
    slide.classList.toggle('active', index === current);
  });

  document.querySelectorAll('.dot').forEach((dot, index) => {
    dot.classList.toggle('active', index === current);
  });

  progress.style.width = ((current + 1) / slides.length * 100) + '%';
  counter.textContent =
    String(current + 1).padStart(2, '0') + ' / ' +
    String(slides.length).padStart(2, '0');

  prev.disabled = current === 0;
  next.disabled = current === slides.length - 1;
}

function changeSlide(step) {
  current = Math.max(0, Math.min(slides.length - 1, current + step));
  updateSlide();
}

function goToSlide(index) {
  current = Math.max(0, Math.min(slides.length - 1, index));
  updateSlide();
}

document.addEventListener('keydown', (event) => {
  if (event.key === 'ArrowRight' || event.key === ' ') {
    event.preventDefault();
    changeSlide(1);
  }

  if (event.key === 'ArrowLeft') {
    changeSlide(-1);
  }

  if (event.key === 'Home') goToSlide(0);
  if (event.key === 'End') goToSlide(slides.length - 1);
});

function toggleFullscreen() {
  if (!document.fullscreenElement) {
    document.documentElement.requestFullscreen?.();
  } else {
    document.exitFullscreen?.();
  }
}

/* QUIZ DATA */
const questions = {
  A: [
    {
      q: 'Câu 1. Ion dương được hình thành khi nguyên tử:',
      options: [
        'A. Nhận thêm electron',
        'B. Nhường electron',
        'C. Nhận thêm proton',
        'D. Nhường neutron'
      ],
      answer: 1,
      explain: 'Ion dương hình thành khi nguyên tử nhường một hay nhiều electron.'
    },
    {
      q: 'Câu 2. Nguyên tử chlorine nhận 1 electron sẽ tạo thành:',
      options: [
        'A. Cl⁺',
        'B. Cl²⁺',
        'C. Cl⁻',
        'D. Cl²⁻'
      ],
      answer: 2,
      explain: 'Chlorine nhận 1 electron nên tạo thành ion Cl⁻.'
    },
    {
      q: 'Câu 3. Bản chất của liên kết ion là:',
      options: [
        'A. Sự dùng chung electron',
        'B. Lực hút tĩnh điện giữa các ion trái dấu',
        'C. Lực hút giữa các nguyên tử trung hòa',
        'D. Sự góp chung proton'
      ],
      answer: 1,
      explain: 'Liên kết ion được hình thành bởi lực hút tĩnh điện giữa các ion trái dấu.'
    }
  ],
  B: [
    {
      q: 'Câu 4. Công thức hợp chất tạo bởi Ca²⁺ và Cl⁻ là:',
      options: [
        'A. CaCl',
        'B. Ca₂Cl',
        'C. CaCl₂',
        'D. Ca₂Cl₂'
      ],
      answer: 2,
      explain: 'Một Ca²⁺ kết hợp với hai Cl⁻ để tổng điện tích bằng 0.'
    },
    {
      q: 'Câu 5. NaCl rắn không dẫn điện vì:',
      options: [
        'A. Không có ion',
        'B. Các ion không thể chuyển động tự do',
        'C. Không có electron trong chất',
        'D. NaCl không mang điện tích tổng cộng'
      ],
      answer: 1,
      explain: 'Trong tinh thể rắn, các ion bị giữ tại vị trí xác định trong mạng tinh thể.'
    },
    {
      q: 'Câu 6. Tinh thể ion được duy trì chủ yếu nhờ:',
      options: [
        'A. Liên kết cộng hóa trị',
        'B. Liên kết kim loại',
        'C. Lực hút tĩnh điện giữa các ion',
        'D. Lực hấp dẫn giữa các phân tử'
      ],
      answer: 2,
      explain: 'Lực hút tĩnh điện giữa các ion trái dấu duy trì cấu trúc mạng tinh thể.'
    }
  ]
};

const selectedAnswers = { A: {}, B: {} };
const checked = { A: false, B: false };

function renderQuiz(group) {
  const container = document.getElementById('quiz' + group);
  container.innerHTML = '';

  questions[group].forEach((question, qi) => {
    const wrapper = document.createElement('div');
    wrapper.className = 'quiz-question';

    const heading = document.createElement('h3');
    heading.textContent = question.q;
    wrapper.appendChild(heading);

    question.options.forEach((option, oi) => {
      const button = document.createElement('button');
      button.className = 'option';
      button.textContent = option;

      if (selectedAnswers[group][qi] === oi) {
        button.classList.add('selected');
      }

      if (checked[group]) {
        button.disabled = true;
        if (oi === question.answer) button.classList.add('correct');
        if (selectedAnswers[group][qi] === oi && oi !== question.answer) {
          button.classList.add('wrong');
        }
      }

      button.addEventListener('click', () => {
        if (checked[group]) return;
        selectedAnswers[group][qi] = oi;
        renderQuiz(group);
      });

      wrapper.appendChild(button);
    });

    if (checked[group]) {
      const feedback = document.createElement('div');
      feedback.className = 'feedback';
      feedback.textContent =
        (selectedAnswers[group][qi] === question.answer ? '✓ Chính xác! ' : '✗ Chưa đúng. ') +
        question.explain;
      feedback.style.color =
        selectedAnswers[group][qi] === question.answer ? '#438B6A' : '#B46C6C';
      wrapper.appendChild(feedback);
    }

    container.appendChild(wrapper);
  });
}

function checkQuiz(group) {
  if (checked[group]) return;

  const total = questions[group].length;
  const answered = Object.keys(selectedAnswers[group]).length;

  if (answered < total) {
    alert('Bạn hãy chọn đáp án cho tất cả câu hỏi trước nhé!');
    return;
  }

  checked[group] = true;
  let score = 0;

  questions[group].forEach((q, i) => {
    if (selectedAnswers[group][i] === q.answer) score++;
  });

  renderQuiz(group);

  const result = document.getElementById('result' + group);
  result.style.display = 'block';
  result.textContent =
    '🎉 Bạn trả lời đúng ' + score + '/' + total + ' câu! ' +
    (score === total ? 'Xuất sắc!' : 'Hãy xem lại phần giải thích nhé.');
}

function resetQuiz() {
  selectedAnswers.A = {};
  selectedAnswers.B = {};
  checked.A = false;
  checked.B = false;

  ['A', 'B'].forEach(group => {
    document.getElementById('result' + group).style.display = 'none';
    renderQuiz(group);
  });

  goToSlide(18);
}

renderQuiz('A');
renderQuiz('B');
updateSlide();
</script>
</body>
</html>
