
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ION — The Invisible Force | Chemistry 10</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700;800;900&family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">

<style>
:root{
  --bg:#F1F8FF;
  --ink:#243B53;
  --muted:#71869B;
  --green:#8BC9A8;
  --green2:#DDF3E5;
  --greenDark:#397C5C;
  --blue:#8FC6E9;
  --blue2:#DDEFFC;
  --blueDark:#397FA9;
  --purple:#B8A4E2;
  --purple2:#EEE7FA;
  --purpleDark:#795CA8;
  --white:#FFFFFF;
  --shadow:0 24px 70px rgba(66,105,140,.13);
}

*{box-sizing:border-box}

html,body{
  margin:0;
  width:100%;
  height:100%;
  overflow:hidden;
}

body{
  font-family:'Be Vietnam Pro',sans-serif;
  color:var(--ink);
  background:
    radial-gradient(circle at 10% 15%,rgba(203,238,218,.45),transparent 28%),
    radial-gradient(circle at 90% 80%,rgba(207,224,250,.55),transparent 30%),
    var(--bg);
}

button{font:inherit;cursor:pointer}

#app{
  width:100vw;
  height:100dvh;
  display:flex;
  flex-direction:column;
  padding:14px 22px 12px;
  gap:10px;
}

.top{
  display:flex;
  align-items:center;
  justify-content:space-between;
  flex-shrink:0;
}

.logo{
  display:flex;
  align-items:center;
  gap:10px;
  font-weight:900;
  letter-spacing:1px;
  font-size:12px;
}

.logo-mark{
  width:34px;height:34px;
  display:grid;place-items:center;
  color:white;
  border-radius:12px;
  background:linear-gradient(135deg,var(--greenDark),var(--blueDark),var(--purpleDark));
  box-shadow:0 5px 16px rgba(80,130,160,.2);
  font-size:18px;
}

.top-right{display:flex;gap:8px;align-items:center}

.top-btn{
  border:1px solid #DCE8F1;
  background:rgba(255,255,255,.75);
  border-radius:11px;
  padding:8px 12px;
  color:var(--ink);
  font-size:11px;
  font-weight:800;
}

.top-btn:hover{background:white;transform:translateY(-2px)}

.progress{
  height:4px;
  background:#DFEAF2;
  border-radius:20px;
  overflow:hidden;
  flex-shrink:0;
}

.progress-fill{
  height:100%;
  width:0;
  background:linear-gradient(90deg,var(--greenDark),var(--blueDark),var(--purpleDark));
  transition:width .5s ease;
}

.viewport{
  position:relative;
  flex:1;
  min-height:0;
  width:100%;
  max-width:1500px;
  margin:auto;
  aspect-ratio:16/9;
}

.slide{
  display:none;
  position:absolute;
  inset:0;
  overflow:hidden;
  border-radius:25px;
  background:rgba(255,255,255,.91);
  border:1px solid rgba(216,232,243,.9);
  box-shadow:var(--shadow);
  padding:clamp(20px,3.3vw,52px);
}

.slide.active{
  display:flex;
  animation:slideIn .55s cubic-bezier(.2,.8,.2,1) both;
}

.slide.exit{
  animation:slideOut .25s ease both;
}

@keyframes slideIn{
  from{opacity:0;transform:translateX(35px) scale(.985)}
  to{opacity:1;transform:translateX(0) scale(1)}
}
@keyframes slideOut{
  to{opacity:0;transform:translateX(-25px)}
}

.inner{
  width:100%;
  height:100%;
  min-height:0;
  display:flex;
  flex-direction:column;
  justify-content:center;
  position:relative;
  z-index:2;
}

.eyebrow{
  font-size:10px;
  letter-spacing:2px;
  text-transform:uppercase;
  color:var(--greenDark);
  font-weight:900;
  margin-bottom:12px;
}

h1,h2,h3,p{margin-top:0}

h1,h2{
  font-family:'Nunito',sans-serif;
  font-weight:900;
  letter-spacing:-1.5px;
}

h1{
  font-size:clamp(42px,6.5vw,90px);
  line-height:.98;
  margin-bottom:18px;
}

h2{
  font-size:clamp(28px,4vw,52px);
  line-height:1.05;
  margin-bottom:14px;
}

h3{font-size:clamp(13px,1.3vw,18px);margin-bottom:8px}

p{
  color:var(--muted);
  font-size:clamp(11px,1.15vw,15px);
  line-height:1.75;
  margin-bottom:10px;
}

.green-text{color:var(--greenDark)}
.blue-text{color:var(--blueDark)}
.purple-text{color:var(--purpleDark)}

.lead{
  font-size:clamp(14px,1.55vw,20px);
  max-width:650px;
}

.mini{
  font-size:10px;
  color:var(--muted);
  letter-spacing:.4px;
}

.pill{
  display:inline-flex;
  align-items:center;
  gap:6px;
  border-radius:50px;
  padding:7px 12px;
  background:var(--green2);
  color:var(--greenDark);
  font-size:10px;
  font-weight:900;
  margin:3px;
}

.pill.blue{background:var(--blue2);color:var(--blueDark)}
.pill.purple{background:var(--purple2);color:var(--purpleDark)}

.accent-line{
  width:55px;height:4px;
  border-radius:10px;
  background:linear-gradient(90deg,var(--green),var(--blue),var(--purple));
  margin:12px 0 18px;
}

.grid2{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:18px;
  align-items:center;
}

.grid3{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:14px;
}

.panel{
  background:#F6FAFD;
  border:1px solid #E2EDF4;
  border-radius:20px;
  padding:clamp(13px,1.7vw,23px);
  min-width:0;
}

.panel.green{background:#F0F8F3;border-color:#DDEFE3}
.panel.blue{background:#F0F7FC;border-color:#DDECF6}
.panel.purple{background:#F5F1FB;border-color:#E8E0F5}

.panel-icon{
  width:42px;height:42px;
  display:grid;place-items:center;
  border-radius:14px;
  font-size:21px;
  margin-bottom:12px;
  background:var(--green2);
}
.panel.blue .panel-icon{background:var(--blue2)}
.panel.purple .panel-icon{background:var(--purple2)}

.big-equation{
  display:inline-block;
  font-family:'Nunito',sans-serif;
  font-size:clamp(22px,3vw,38px);
  font-weight:900;
  letter-spacing:.5px;
  background:linear-gradient(110deg,#E8F5ED,#EAF4FC,#F1ECFA);
  padding:13px 20px;
  border-radius:16px;
  color:var(--ink);
  margin:10px 0;
}

.callout{
  background:#F0F8F3;
  border-left:4px solid var(--green);
  border-radius:0 14px 14px 0;
  padding:12px 16px;
  margin-top:14px;
}
.callout.blue{background:#F0F7FC;border-color:var(--blue)}
.callout.purple{background:#F5F1FB;border-color:var(--purple)}
.callout p{margin:0}

.hero{
  display:grid;
  grid-template-columns:1.1fr .9fr;
  gap:24px;
  align-items:center;
  height:100%;
}

.hero-art{
  height:100%;
  min-height:240px;
  position:relative;
  overflow:hidden;
  border-radius:24px;
  background:
    radial-gradient(circle at 50% 50%,#FFFFFF 0,#EDF7F8 35%,#E8F0FC 100%);
  display:grid;
  place-items:center;
}

.hero-art:before,.hero-art:after{
  content:"";
  position:absolute;
  border:1px solid rgba(107,158,179,.2);
  border-radius:50%;
  width:70%;aspect-ratio:1;
  animation:orbit 18s linear infinite;
}
.hero-art:after{
  width:90%;
  animation-direction:reverse;
}
@keyframes orbit{to{transform:rotate(360deg)}}

.hero-core{
  width:clamp(85px,11vw,150px);
  aspect-ratio:1;
  border-radius:50%;
  display:grid;
  place-items:center;
  background:linear-gradient(135deg,var(--green),var(--blue),var(--purple));
  color:white;
  font-family:'Nunito';
  font-weight:900;
  font-size:clamp(24px,3vw,42px);
  box-shadow:0 15px 45px rgba(96,151,166,.28);
  animation:float 3s ease-in-out infinite;
  z-index:2;
}
@keyframes float{50%{transform:translateY(-12px)}}

.floating{
  position:absolute;
  border-radius:50%;
  animation:float 4s ease-in-out infinite;
}
.f1{width:17px;height:17px;background:var(--green);top:20%;left:22%}
.f2{width:12px;height:12px;background:var(--purple);right:20%;top:24%;animation-delay:.7s}
.f3{width:22px;height:22px;background:var(--blue);bottom:20%;left:25%;animation-delay:1.2s}
.f4{width:10px;height:10px;background:#E7B86E;bottom:22%;right:22%;animation-delay:1.8s}

.reveal{
  animation:reveal .7s both;
}
.reveal:nth-child(2){animation-delay:.12s}
.reveal:nth-child(3){animation-delay:.24s}
.reveal:nth-child(4){animation-delay:.36s}
@keyframes reveal{
  from{opacity:0;transform:translateY(20px)}
  to{opacity:1;transform:translateY(0)}
}

.atom-scene{
  min-height:240px;
  border-radius:22px;
  background:linear-gradient(140deg,#EEF8F1,#EFF6FC,#F4F0FB);
  display:grid;
  place-items:center;
  position:relative;
  overflow:hidden;
}
.atom-orbit{
  width:170px;height:170px;
  border:2px dashed #A8C9D0;
  border-radius:50%;
  position:absolute;
  animation:orbit 14s linear infinite;
}
.atom-orbit:before{
  content:"";
  width:15px;height:15px;
  background:#EABF70;
  border-radius:50%;
  position:absolute;
  left:25px;top:18px;
}
.atom-nucleus{
  width:65px;height:65px;
  border-radius:50%;
  background:linear-gradient(135deg,var(--green),var(--blue));
  color:white;
  display:grid;place-items:center;
  font-weight:900;
  font-size:19px;
  z-index:1;
  box-shadow:0 8px 22px #A7D6C0;
}

.transfer-scene{
  display:grid;
  grid-template-columns:1fr auto 1fr;
  align-items:center;
  gap:12px;
  background:linear-gradient(120deg,#F0F8F3,#F0F7FC,#F5F1FB);
  padding:20px;
  border-radius:22px;
  min-height:210px;
}
.atom-bubble{
  width:clamp(85px,10vw,130px);
  aspect-ratio:1;
  margin:auto;
  display:grid;
  place-items:center;
  text-align:center;
  border-radius:50%;
  font-family:'Nunito';
  font-size:25px;
  font-weight:900;
  position:relative;
}
.atom-bubble small{display:block;font:700 10px 'Be Vietnam Pro'}
.sodium{background:radial-gradient(circle,#E0F3E7,#9FD2B4)}
.chlorine{background:radial-gradient(circle,#E3EDFC,#AACBE8)}
.transfer-arrow{font-size:32px;color:var(--purpleDark);font-weight:900}
.e-dot{
  width:17px;height:17px;
  background:#EAB85E;
  border:3px solid white;
  border-radius:50%;
  position:absolute;
  top:20%;right:12%;
  box-shadow:0 2px 7px #B7A06C;
}
.transfer-scene.playing .e-dot{
  animation:electronFly 1.4s ease-in-out forwards;
}
@keyframes electronFly{
  0%{transform:translate(0,0);opacity:1}
  50%{transform:translate(90px,-15px) scale(1.3)}
  100%{transform:translate(145px,10px);opacity:0}
}

.action-btn{
  border:0;
  border-radius:12px;
  padding:11px 17px;
  color:white;
  background:linear-gradient(120deg,var(--greenDark),var(--blueDark));
  font-size:11px;
  font-weight:900;
  box-shadow:0 7px 20px rgba(77,132,133,.2);
}
.action-btn:hover{transform:translateY(-2px);filter:brightness(1.04)}
.action-btn.secondary{
  background:#EAEFF8;
  color:var(--purpleDark);
  box-shadow:none;
}

.cube-wrap{
  height:250px;
  display:grid;
  place-items:center;
  perspective:700px;
  background:linear-gradient(135deg,#EFF8F3,#EDF5FC,#F3EFFA);
  border-radius:22px;
  overflow:hidden;
}
.cube{
  width:125px;height:125px;
  position:relative;
  transform-style:preserve-3d;
  animation:cubeSpin 13s linear infinite;
}
.face{
  position:absolute;
  inset:0;
  display:grid;
  grid-template-columns:repeat(3,1fr);
  grid-template-rows:repeat(3,1fr);
  gap:5px;
  padding:7px;
  background:rgba(255,255,255,.65);
  border:1px solid rgba(116,156,183,.35);
  backface-visibility:visible;
}
.face span{
  display:grid;place-items:center;
  border-radius:50%;
  font-size:11px;font-weight:900;
}
.face span:nth-child(odd){background:#B7DCC6;color:#397C5C}
.face span:nth-child(even){background:#C7B8E7;color:#6C559A}
.front{transform:translateZ(62px)}
.back{transform:rotateY(180deg) translateZ(62px)}
.right{transform:rotateY(90deg) translateZ(62px)}
.left{transform:rotateY(-90deg) translateZ(62px)}
.topface{transform:rotateX(90deg) translateZ(62px)}
.bottomface{transform:rotateX(-90deg) translateZ(62px)}
@keyframes cubeSpin{
  from{transform:rotateX(-20deg) rotateY(0)}
  to{transform:rotateX(340deg) rotateY(360deg)}
}

.video-frame{
  position:relative;
  width:100%;
  aspect-ratio:16/9;
  border-radius:20px;
  overflow:hidden;
  background:#DDECF6;
  box-shadow:0 12px 32px rgba(60,105,145,.12);
}
.video-frame iframe{
  width:100%;
  height:100%;
  border:0;
  position:absolute;
  inset:0;
}

.video-placeholder{
  display:none;
  position:absolute;
  inset:0;
  background:linear-gradient(135deg,#EAF6EF,#EAF4FC,#F1ECFA);
  align-items:center;
  justify-content:center;
  flex-direction:column;
  text-align:center;
  padding:20px;
}

.quiz{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:14px;
}
.question{
  background:#F7FAFD;
  border:1px solid #E1EBF2;
  border-radius:17px;
  padding:14px;
}
.question h3{font-size:12px;line-height:1.6}
.answer{
  display:block;
  width:100%;
  border:1px solid #E1EAF0;
  background:white;
  border-radius:10px;
  padding:9px 11px;
  text-align:left;
  color:var(--ink);
  font-size:11px;
  margin-top:6px;
  transition:.2s;
}
.answer:hover{background:#EEF6FC;border-color:var(--blue)}
.answer.selected{background:#F1ECFA;border-color:var(--purple)}
.answer.good{background:#EAF6EF;border-color:var(--green)}
.answer.bad{background:#FFF0F0;border-color:#E3AAAA}
.quiz-feedback{font-size:10px;font-weight:800;margin-top:8px}
.result{
  display:none;
  background:linear-gradient(110deg,#EAF6EF,#EDF5FC,#F2EDFA);
  padding:15px;
  border-radius:15px;
  margin-top:12px;
  font-weight:900;
  color:var(--greenDark);
}

.bottom{
  flex-shrink:0;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:10px;
}
.slide-count{font-size:11px;color:var(--muted);font-weight:900}
.dots{display:flex;gap:5px;align-items:center}
.dot{
  width:6px;height:6px;border-radius:9px;
  background:#D8E5ED;
  border:0;padding:0;
}
.dot.active{width:20px;background:var(--purple)}
.nav{display:flex;gap:7px}
.nav button{
  border:0;border-radius:11px;
  padding:9px 14px;
  font-size:11px;font-weight:900;
  background:#E9F2F8;color:var(--blueDark);
}
.nav .next{
  background:linear-gradient(120deg,var(--greenDark),var(--blueDark));
  color:white;
}
.nav button:disabled{opacity:.35;cursor:not-allowed}

.decor{
  position:absolute;
  border-radius:50%;
  pointer-events:none;
  filter:blur(1px);
  opacity:.55;
}
.decor.a{width:180px;height:180px;background:#DDF3E5;right:-65px;top:-70px}
.decor.b{width:130px;height:130px;background:#E9E1F8;left:-60px;bottom:-65px}

@media(max-width:760px){
  #app{padding:8px;gap:7px}
  .logo{font-size:9px}
  .logo-mark{width:28px;height:28px}
  .top-btn{font-size:9px;padding:7px}
  .slide{padding:16px;border-radius:16px}
  .hero{grid-template-columns:1fr}
  .hero-art{min-height:140px}
  .grid3{gap:7px}
  .panel{padding:10px;border-radius:13px}
  .panel-icon{width:30px;height:30px;font-size:16px}
  .bottom{gap:4px}
  .dots{display:none}
  .nav button{padding:8px 10px;font-size:9px}
  .cube-wrap{height:170px}
  .quiz{gap:7px}
  .question{padding:9px}
  .answer{font-size:9px;padding:7px}
}

@media(max-height:520px){
  #app{padding:6px 12px;gap:5px}
  .top{min-height:24px}
  .logo-mark{width:25px;height:25px}
  .slide{padding:14px 25px}
  .hero-art{min-height:120px}
  .cube-wrap{height:140px}
  .atom-scene{min-height:140px}
  .transfer-scene{min-height:130px;padding:10px}
  h1{font-size:42px}
  h2{font-size:27px;margin-bottom:8px}
  p{line-height:1.5;margin-bottom:6px}
  .panel{padding:10px}
}
</style>
</head>

<body>
<div id="app">

  <header class="top">
    <div class="logo">
      <div class="logo-mark">✦</div>
      <span>ION <span style="color:#91A3B4">/ THE INVISIBLE FORCE</span></span>
    </div>
    <div class="top-right">
      <button class="top-btn" onclick="toggleFullscreen()">⛶ Toàn màn hình</button>
      <button class="top-btn" onclick="go(0)">⌂ Trang đầu</button>
    </div>
  </header>

  <div class="progress"><div class="progress-fill" id="progress"></div></div>

  <main class="viewport" id="viewport">

    <!-- 01 COVER -->
    <section class="slide active">
      <div class="decor a"></div><div class="decor b"></div>
      <div class="inner">
        <div class="hero">
          <div>
            <span class="pill">CHEMISTRY 10 · KẾT NỐI TRI THỨC</span>
            <div class="eyebrow reveal" style="margin-top:24px">THE SCIENCE OF ATTRACTION</div>
            <h1 class="reveal">LIÊN KẾT<br><span class="green-text">ION.</span></h1>
            <div class="accent-line reveal"></div>
            <p class="lead reveal">Một thế giới vô hình được tạo nên bởi những hạt mang điện và lực hút tĩnh điện.</p>
            <div class="reveal" style="margin-top:20px">
              <span class="pill">01 · ATOM</span>
              <span class="pill blue">02 · ION</span>
              <span class="pill purple">03 · CRYSTAL</span>
            </div>
            <p class="mini reveal" style="margin-top:25px">BÀI 11 · HÓA HỌC 10 · NHÓM ...</p>
          </div>
          <div class="hero-art">
            <div class="floating f1"></div><div class="floating f2"></div>
            <div class="floating f3"></div><div class="floating f4"></div>
            <div class="hero-core">Na⁺</div>
          </div>
        </div>
      </div>
    </section>

    <!-- 02 MYSTERY -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">01 / THE MYSTERY</div>
        <h2>Thứ gì đang giữ<br><span class="blue-text">muối ăn lại với nhau?</span></h2>
        <div class="grid2">
          <div>
            <p class="lead">Một hạt muối nhỏ bé chứa hàng tỷ tỷ ion được sắp xếp theo trật tự.</p>
            <div class="callout blue">
              <p>Không có sợi dây nào nối các ion. Vậy điều gì khiến chúng gắn kết?</p>
            </div>
          </div>
          <div class="panel blue" style="text-align:center">
            <div style="font-size:65px;animation:float 3s infinite">🧂</div>
            <h3>NaCl · Sodium chloride</h3>
            <p>Muối ăn quen thuộc, cấu trúc vi mô đầy bất ngờ.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 03 ATOM -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">02 / MEET THE ATOM</div>
        <h2>Trước tiên, hãy nhìn vào <span class="green-text">nguyên tử.</span></h2>
        <div class="grid2">
          <div>
            <p>Nguyên tử trung hòa có số proton bằng số electron. Electron mang điện tích âm và phân bố thành các lớp xung quanh hạt nhân.</p>
            <div class="grid3">
              <div class="panel green"><h3>p⁺</h3><p>Proton<br>Điện tích +1</p></div>
              <div class="panel blue"><h3>e⁻</h3><p>Electron<br>Điện tích −1</p></div>
              <div class="panel purple"><h3>n⁰</h3><p>Neutron<br>Điện tích 0</p></div>
            </div>
          </div>
          <div class="atom-scene">
            <div class="atom-orbit"></div>
            <div class="atom-nucleus">ATOM</div>
          </div>
        </div>
      </div>
    </section>

    <!-- 04 OUTER ELECTRONS -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">03 / THE KEY PLAYERS</div>
        <h2>Nhân vật chính là <span class="purple-text">electron lớp ngoài cùng.</span></h2>
        <p class="lead">Trong quá trình tạo liên kết ion, nguyên tử có thể nhường hoặc nhận electron.</p>
        <div class="grid2">
          <div class="panel green">
            <div class="panel-icon">↗</div>
            <h3>Nhường electron</h3>
            <p>Nguyên tử mất electron và trở thành ion dương.</p>
            <div class="big-equation">M → Mⁿ⁺ + ne⁻</div>
          </div>
          <div class="panel purple">
            <div class="panel-icon">↙</div>
            <h3>Nhận electron</h3>
            <p>Nguyên tử nhận electron và trở thành ion âm.</p>
            <div class="big-equation">X + ne⁻ → Xⁿ⁻</div>
          </div>
        </div>
      </div>
    </section>

    <!-- 05 CATION -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">04 / CATION</div>
        <h2>Na sẵn sàng <span class="green-text">cho đi một electron.</span></h2>
        <div class="grid2">
          <div>
            <p>Nguyên tử sodium có 11 electron, phân bố 2, 8, 1. Electron ngoài cùng có thể được nhường đi.</p>
            <div class="big-equation">Na → Na⁺ + e⁻</div>
            <div class="callout">
              <p>Na có 11 proton và 10 electron sau khi tạo ion Na⁺. Điện tích tổng cộng là +1.</p>
            </div>
          </div>
          <div class="panel green">
            <div class="atom-scene">
              <div class="atom-orbit"></div>
              <div class="atom-nucleus">Na</div>
            </div>
            <div style="text-align:center;margin-top:12px">
              <span class="pill">2 · 8 · 1</span>
              <span class="pill blue">11 electrons</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 06 ANION -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">05 / ANION</div>
        <h2>Cl đang cần thêm <span class="blue-text">một electron.</span></h2>
        <div class="grid2">
          <div class="panel blue">
            <div class="atom-scene">
              <div class="atom-orbit"></div>
              <div class="atom-nucleus">Cl</div>
            </div>
            <div style="text-align:center;margin-top:12px">
              <span class="pill blue">2 · 8 · 7</span>
              <span class="pill purple">17 electrons</span>
            </div>
          </div>
          <div>
            <p>Nguyên tử chlorine có 17 electron. Khi nhận thêm 1 electron, nó tạo thành ion chloride Cl⁻.</p>
            <div class="big-equation">Cl + e⁻ → Cl⁻</div>
            <div class="callout blue">
              <p>Cl⁻ có 17 proton và 18 electron nên mang điện tích −1.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 07 INTERACTIVE TRANSFER -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">06 / ELECTRON TRANSFER</div>
        <h2>Khoảnh khắc <span class="purple-text">chuyển giao.</span></h2>
        <p>Hãy nhấn nút để xem mô phỏng electron chuyển từ sodium sang chlorine.</p>
        <div class="transfer-scene" id="transferScene">
          <div class="atom-bubble sodium">Na<small>2 · 8 · 1</small><span class="e-dot"></span></div>
          <div class="transfer-arrow">→</div>
          <div class="atom-bubble chlorine">Cl<small>2 · 8 · 7</small></div>
        </div>
        <div style="text-align:center;margin-top:16px">
          <button class="action-btn" onclick="playTransfer()">▶ Mô phỏng chuyển electron</button>
          <div class="callout purple" style="text-align:left">
            <p id="transferText">Một electron rời khỏi Na và được Cl tiếp nhận. Kết quả: Na⁺ và Cl⁻.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 08 DEFINITION -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">07 / THE IONIC BOND</div>
        <h2>Hai điện tích trái dấu.<br><span class="green-text">Một lực hút.</span></h2>
        <div class="grid2">
          <div class="panel green" style="text-align:center">
            <div style="font-size:60px;font-weight:900;color:#438B6A">＋</div>
            <h3>Cation · Ion dương</h3>
            <p>Ví dụ: Na⁺, Mg²⁺, Ca²⁺</p>
          </div>
          <div class="panel purple" style="text-align:center">
            <div style="font-size:60px;font-weight:900;color:#8066B3">−</div>
            <h3>Anion · Ion âm</h3>
            <p>Ví dụ: Cl⁻, O²⁻, S²⁻</p>
          </div>
        </div>
        <div class="callout blue">
          <p><b>Liên kết ion</b> là liên kết được hình thành bởi lực hút tĩnh điện giữa các ion mang điện tích trái dấu.</p>
        </div>
      </div>
    </section>

    <!-- 09 FORMATION -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">08 / FORMATION OF NaCl</div>
        <h2>Từ hai nguyên tử đến <span class="blue-text">NaCl.</span></h2>
        <div class="grid3">
          <div class="panel green">
            <div class="panel-icon">01</div>
            <h3>Nhường electron</h3>
            <p>Na → Na⁺ + e⁻</p>
          </div>
          <div class="panel blue">
            <div class="panel-icon">02</div>
            <h3>Nhận electron</h3>
            <p>Cl + e⁻ → Cl⁻</p>
          </div>
          <div class="panel purple">
            <div class="panel-icon">03</div>
            <h3>Hút tĩnh điện</h3>
            <p>Na⁺ + Cl⁻ → NaCl</p>
          </div>
        </div>
        <div style="text-align:center;margin-top:22px">
          <div class="big-equation">2Na + Cl₂ → 2NaCl</div>
          <p class="mini">Phương trình phản ứng tổng quát.</p>
        </div>
      </div>
    </section>

    <!-- 10 FORMULA -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">09 / FORMULA LOGIC</div>
        <h2>Làm sao biết <span class="purple-text">công thức hợp chất ion?</span></h2>
        <p>Nguyên tắc quan trọng: tổng điện tích dương phải bằng tổng độ lớn điện tích âm.</p>
        <div class="grid3">
          <div class="panel green">
            <h3>NaCl</h3>
            <div class="big-equation">+1 − 1 = 0</div>
            <p>1 Na⁺ và 1 Cl⁻</p>
          </div>
          <div class="panel blue">
            <h3>MgO</h3>
            <div class="big-equation">+2 − 2 = 0</div>
            <p>1 Mg²⁺ và 1 O²⁻</p>
          </div>
          <div class="panel purple">
            <h3>CaCl₂</h3>
            <div class="big-equation">+2 − 2 = 0</div>
            <p>1 Ca²⁺ và 2 Cl⁻</p>
          </div>
        </div>
        <div class="callout">
          <p>Hợp chất ion có tổng điện tích bằng 0, vì vậy công thức phản ánh tỉ lệ số ion tối giản trong tinh thể.</p>
        </div>
      </div>
    </section>

    <!-- 11 CRYSTAL -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">10 / CRYSTAL STRUCTURE</div>
        <h2>Không phải từng cặp riêng lẻ.<br><span class="green-text">Đó là cả một mạng lưới.</span></h2>
        <div class="grid2">
          <div>
            <p>Trong tinh thể ion, các cation và anion sắp xếp luân phiên có trật tự trong không gian, tạo thành mạng tinh thể.</p>
            <div class="callout blue">
              <p>Trong cấu trúc NaCl, mỗi Na⁺ có 6 Cl⁻ gần nhất và mỗi Cl⁻ có 6 Na⁺ gần nhất.</p>
            </div>
          </div>
          <div class="cube-wrap">
            <div class="cube">
              <div class="face front"><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span></div>
              <div class="face back"><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span></div>
              <div class="face right"><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span></div>
              <div class="face left"><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span></div>
              <div class="face topface"><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span></div>
              <div class="face bottomface"><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span><span>Na</span><span>Cl</span></div>
            </div>
          </div>
        </div>
        <p class="mini">Mô hình 3D minh họa sự sắp xếp luân phiên, không phải mô hình tinh thể NaCl theo đúng tỉ lệ nguyên tử.</p>
      </div>
    </section>

    <!-- 12 CRYSTAL VIDEO -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">11 / CRYSTAL IN REAL LIFE</div>
        <h2>Nhìn tinh thể <span class="blue-text">lớn lên.</span></h2>
        <div class="grid2">
          <div>
            <p class="lead">Một tinh thể không xuất hiện ngẫu nhiên. Các hạt sắp xếp có trật tự khi chất kết tinh hình thành.</p>
            <div class="callout purple">
              <p><b>Quan sát:</b> Hình dạng tinh thể, sự phát triển theo thời gian và cách các mặt tinh thể xuất hiện.</p>
            </div>
            <p class="mini">Video minh họa quá trình kết tinh muối ăn, không phải video mô phỏng mạng NaCl ở cấp độ ion.</p>
            <a href="https://www.youtube.com/watch?v=0g7qYPZHf0A" target="_blank" rel="noopener" style="font-size:11px;color:#397FA9;font-weight:900">Mở video trực tiếp trên YouTube ↗</a>
          </div>
          <div>
            <div class="video-frame">
              <iframe
                src="[https://www.youtube-nocookie.com/embed/0g7qYPZHf0A?rel=0](https://www.youtube-nocookie.com/embed/cfZ6gTTWKI0?rel=0)"
                title="Salt crystal growth time lapse"
                allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
                allowfullscreen>
              </iframe>
              <div class="video-placeholder" id="videoFallback">
                <div style="font-size:42px">💎</div>
                <h3>Video không thể tải trong khung này</h3>
                <p>Hãy mở video bằng nút bên cạnh để xem trên YouTube.</p>
                <a href="https://www.youtube.com/watch?v=0g7qYPZHf0A" target="_blank" rel="noopener">Mở video ↗</a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 13 PROPERTIES -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">12 / MATERIAL PROPERTIES</div>
        <h2>Vì sao tinh thể ion <span class="green-text">cứng nhưng giòn?</span></h2>
        <div class="grid3">
          <div class="panel green">
            <div class="panel-icon">🌡</div>
            <h3>Nhiệt độ nóng chảy cao</h3>
            <p>Lực hút tĩnh điện trong mạng tinh thể thường mạnh, cần nhiều năng lượng để phá vỡ cấu trúc.</p>
          </div>
          <div class="panel blue">
            <div class="panel-icon">💎</div>
            <h3>Dạng tinh thể</h3>
            <p>Nhiều hợp chất ion tồn tại ở trạng thái rắn, có cấu trúc tinh thể.</p>
          </div>
          <div class="panel purple">
            <div class="panel-icon">✧</div>
            <h3>Tính giòn</h3>
            <p>Khi các lớp ion lệch nhau, các ion cùng dấu có thể nằm cạnh nhau và đẩy nhau.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 14 CONDUCTIVITY -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">13 / ELECTRICAL CONDUCTIVITY</div>
        <h2>Muối có dẫn điện không?</h2>
        <div class="grid2">
          <div class="panel purple">
            <div style="font-size:45px">🧊</div>
            <h3>NaCl rắn</h3>
            <p>Các ion bị giữ tại vị trí xác định trong mạng tinh thể, không thể chuyển động tự do.</p>
            <span class="pill purple">Không dẫn điện</span>
          </div>
          <div class="panel green">
            <div style="font-size:45px">💧</div>
            <h3>NaCl nóng chảy hoặc dung dịch</h3>
            <p>Các ion có thể chuyển động và tải điện tích qua môi trường.</p>
            <span class="pill">Có thể dẫn điện</span>
          </div>
        </div>
        <div class="callout blue">
          <p>Điểm mấu chốt không phải là có ion hay không, mà là ion có thể chuyển động hay không.</p>
        </div>
      </div>
    </section>

    <!-- 15 APPLICATIONS -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">14 / BEYOND THE CLASSROOM</div>
        <h2>Liên kết ion ở <span class="purple-text">khắp quanh ta.</span></h2>
        <div class="grid3">
          <div class="panel green">
            <div style="font-size:38px">🧂</div>
            <h3>NaCl</h3>
            <p>Muối ăn, nguyên liệu quan trọng trong chế biến thực phẩm và công nghiệp.</p>
          </div>
          <div class="panel blue">
            <div style="font-size:38px">🧊</div>
            <h3>CaCl₂</h3>
            <p>Được dùng làm chất hút ẩm và trong một số ứng dụng xử lí băng tuyết.</p>
          </div>
          <div class="panel purple">
            <div style="font-size:38px">🔥</div>
            <h3>MgO</h3>
            <p>Vật liệu chịu lửa nhờ nhiệt độ nóng chảy cao.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 16 RECAP -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">15 / THE BIG PICTURE</div>
        <h2>Ba bước để hiểu <span class="green-text">liên kết ion.</span></h2>
        <div class="grid3">
          <div class="panel green">
            <div class="panel-icon">01</div>
            <h3>Tạo ion</h3>
            <p>Nhường hoặc nhận electron để tạo ion dương và ion âm.</p>
          </div>
          <div class="panel blue">
            <div class="panel-icon">02</div>
            <h3>Hút tĩnh điện</h3>
            <p>Các ion mang điện tích trái dấu hút nhau.</p>
          </div>
          <div class="panel purple">
            <div class="panel-icon">03</div>
            <h3>Tạo tinh thể</h3>
            <p>Các ion sắp xếp có trật tự trong không gian.</p>
          </div>
        </div>
        <div class="callout">
          <p>Ghi nhớ: Liên kết ion không chỉ là một cặp ion hút nhau; trong tinh thể, tương tác tĩnh điện tồn tại trong toàn mạng.</p>
        </div>
      </div>
    </section>

    <!-- 17 QUIZ -->
    <section class="slide">
      <div class="inner">
        <div class="eyebrow">16 / FINAL CHALLENGE</div>
        <h2>Kiểm tra kiến thức.</h2>
        <p>Chọn đáp án đúng. Mỗi câu trả lời đúng được 1 điểm.</p>
        <div class="quiz" id="quiz"></div>
        <div class="result" id="result"></div>
        <div style="margin-top:10px;display:flex;gap:8px">
          <button class="action-btn" onclick="submitQuiz()">Kiểm tra kết quả</button>
          <button class="action-btn secondary" onclick="resetQuiz()">Làm lại</button>
        </div>
      </div>
    </section>

    <!-- 18 END -->
    <section class="slide">
      <div class="decor a"></div><div class="decor b"></div>
      <div class="inner" style="text-align:center;align-items:center">
        <div class="hero-core" style="width:90px;font-size:30px;margin-bottom:22px">✦</div>
        <div class="eyebrow">END OF PRESENTATION</div>
        <h1 style="font-size:clamp(40px,6vw,78px)">THE INVISIBLE<br><span class="purple-text">FORCE.</span></h1>
        <div class="accent-line"></div>
        <p class="lead" style="text-align:center">Từ những hạt vô hình, thế giới vật chất tạo nên những cấu trúc kỳ diệu.</p>
        <div style="margin-top:20px">
          <span class="pill">THANK YOU</span>
          <span class="pill blue">CHEMISTRY 10</span>
          <span class="pill purple">IONIC BOND</span>
        </div>
        <p class="mini" style="margin-top:25px">CẢM ƠN THẦY CÔ VÀ CÁC BẠN ĐÃ LẮNG NGHE</p>
        <button class="action-btn" style="margin-top:15px" onclick="go(0)">↻ Xem lại từ đầu</button>
      </div>
    </section>

  </main>

  <footer class="bottom">
    <div class="slide-count" id="counter">01 / 18</div>
    <div class="dots" id="dots"></div>
    <div class="nav">
      <button id="prev" onclick="move(-1)">← Trước</button>
      <button class="next" id="next" onclick="move(1)">Tiếp theo →</button>
    </div>
  </footer>
</div>

<script>
const slides=[...document.querySelectorAll('.slide')];
let index=0;
const progress=document.getElementById('progress');
const counter=document.getElementById('counter');
const dots=document.getElementById('dots');
const prev=document.getElementById('prev');
const next=document.getElementById('next');

slides.forEach((_,i)=>{
  const b=document.createElement('button');
  b.className='dot'+(i===0?' active':'');
  b.title='Slide '+(i+1);
  b.onclick=()=>go(i);
  dots.appendChild(b);
});

function update(){
  slides.forEach((s,i)=>{
    s.classList.toggle('active',i===index);
  });
  [...dots.children].forEach((d,i)=>{
    d.classList.toggle('active',i===index);
  });
  progress.style.width=((index+1)/slides.length*100)+'%';
  counter.textContent=String(index+1).padStart(2,'0')+' / '+String(slides.length).padStart(2,'0');
  prev.disabled=index===0;
  next.disabled=index===slides.length-1;
}

function go(i){
  index=Math.max(0,Math.min(slides.length-1,i));
  update();
}
function move(n){go(index+n)}

document.addEventListener('keydown',e=>{
  if(e.key==='ArrowRight'||e.key===' '){
    if(e.target.tagName==='BUTTON')return;
    e.preventDefault();move(1);
  }
  if(e.key==='ArrowLeft')move(-1);
  if(e.key==='Home')go(0);
  if(e.key==='End')go(slides.length-1);
});

function toggleFullscreen(){
  if(!document.fullscreenElement){
    document.documentElement.requestFullscreen?.();
  }else{
    document.exitFullscreen?.();
  }
}

function playTransfer(){
  const scene=document.getElementById('transferScene');
  const text=document.getElementById('transferText');
  scene.classList.remove('playing');
  void scene.offsetWidth;
  scene.classList.add('playing');
  text.textContent='Electron đang được chuyển từ Na sang Cl... Sau quá trình này, Na⁺ và Cl⁻ được hình thành.';
  setTimeout(()=>{
    text.textContent='Hoàn tất! Na nhường 1 electron tạo Na⁺; Cl nhận 1 electron tạo Cl⁻. Hai ion trái dấu hút nhau.';
    scene.classList.remove('playing');
  },1500);
}

/* QUIZ */
const quizData=[
 {q:'1. Ion dương được hình thành khi nguyên tử...',a:['Nhận electron','Nhường electron','Nhận proton','Mất neutron'],c:1,e:'Nhường electron làm nguyên tử có số electron ít hơn số proton.'},
 {q:'2. Chlorine nhận thêm 1 electron tạo thành...',a:['Cl⁺','Cl²⁺','Cl⁻','Cl²⁻'],c:2,e:'Cl nhận 1 electron nên mang điện tích −1.'},
 {q:'3. Bản chất liên kết ion là...',a:['Dùng chung electron','Hút tĩnh điện giữa ion trái dấu','Hút giữa nguyên tử trung hòa','Góp chung proton'],c:1,e:'Liên kết ion là lực hút tĩnh điện giữa các ion trái dấu.'},
 {q:'4. Công thức tạo bởi Ca²⁺ và Cl⁻ là...',a:['CaCl','Ca₂Cl','CaCl₂','Ca₂Cl₂'],c:2,e:'Một Ca²⁺ cần hai Cl⁻ để trung hòa điện tích.'},
 {q:'5. NaCl rắn không dẫn điện vì...',a:['Không có ion','Ion không chuyển động tự do','Không có electron','Không có điện tích'],c:1,e:'Các ion nằm ở vị trí xác định trong mạng tinh thể.'},
 {q:'6. Tinh thể ion được duy trì chủ yếu bởi...',a:['Liên kết cộng hóa trị','Liên kết kim loại','Lực hút tĩnh điện','Lực hấp dẫn'],c:2,e:'Lực hút tĩnh điện giữa các ion trái dấu duy trì mạng tinh thể.'}
];

let answers={};
let submitted=false;

function renderQuiz(){
  const root=document.getElementById('quiz');
  root.innerHTML='';
  quizData.forEach((q,i)=>{
    const box=document.createElement('div');
    box.className='question';
    const title=document.createElement('h3');
    title.textContent=q.q;
    box.appendChild(title);
    q.a.forEach((a,j)=>{
      const b=document.createElement('button');
      b.className='answer';
      b.textContent=String.fromCharCode(65+j)+'. '+a;
      if(answers[i]===j)b.classList.add('selected');
      if(submitted){
        b.disabled=true;
        if(j===q.c)b.classList.add('good');
        else if(answers[i]===j)b.classList.add('bad');
      }
      b.onclick=()=>{
        if(submitted)return;
        answers[i]=j;
        renderQuiz();
      };
      box.appendChild(b);
    });
    if(submitted){
      const feedback=document.createElement('div');
      feedback.className='quiz-feedback';
      feedback.style.color=answers[i]===q.c?'#397C5C':'#A75D68';
      feedback.textContent=(answers[i]===q.c?'✓ Chính xác! ':'✗ Chưa đúng. ')+q.e;
      box.appendChild(feedback);
    }
    root.appendChild(box);
  });
}

function submitQuiz(){
  if(submitted)return;
  if(Object.keys(answers).length<quizData.length){
    alert('Bạn hãy trả lời tất cả câu hỏi nhé!');
    return;
  }
  submitted=true;
  const score=quizData.filter((q,i)=>answers[i]===q.c).length;
  renderQuiz();
  const result=document.getElementById('result');
  result.style.display='block';
  result.textContent='Bạn đạt '+score+'/6 điểm! '+(score===6?'Xuất sắc!':score>=4?'Rất tốt! Hãy xem lại các câu chưa đúng nhé.':'Hãy ôn tập thêm và thử lại nhé!');
}

function resetQuiz(){
  answers={};
  submitted=false;
  document.getElementById('result').style.display='none';
  renderQuiz();
}

renderQuiz();
update();
</script>
</body>
</html>
