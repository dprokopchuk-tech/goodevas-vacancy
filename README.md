[index.html](https://github.com/user-attachments/files/26746278/index.html)
<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Вакансії — Goodevas</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Jost:ital,wght@0,300;0,400;0,500;1,300;1,400&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --g:#4B7054;--gm:#606D55;--gl:#879D84;--gp:#AFC0A8;
  --cr:#FAF8F3;--cr2:#EDE8DC;--cr3:#E5D9C7;
  --br:#2C221A;--bm:#655247;--bl:#8a7060;
  --gold:#BA9453;--goldp:#F3DA9A;--white:#fff;
}
html,body{font-family:'Jost',sans-serif;background:var(--cr);color:var(--br);overflow-x:hidden}

/* NAV */
.nav{background:var(--white);border-bottom:1px solid var(--cr2);padding:0 52px;display:flex;align-items:center;justify-content:space-between;height:62px;position:sticky;top:0;z-index:100}
.nav-logo img{height:36px;filter:invert(28%) sepia(20%) saturate(600%) hue-rotate(88deg) brightness(55%)}
.nav-links{display:flex;gap:28px}
.nav-links a{font-size:13px;color:var(--bl);text-decoration:none;letter-spacing:.3px;transition:color .2s}
.nav-links a:hover,.nav-links a.act{color:var(--g)}
.nav-btn{background:var(--g);color:var(--white);border:none;padding:10px 24px;font-family:'Jost',sans-serif;font-size:13px;font-weight:500;cursor:pointer;letter-spacing:.5px;transition:background .2s}
.nav-btn:hover{background:var(--gm)}

/* HERO */
.hero{position:relative;min-height:92vh;display:flex;flex-direction:column;align-items:center;justify-content:center;overflow:hidden;background:var(--cr)}
.hero-bg{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.blob{position:absolute;border-radius:50%;opacity:.07;animation:float 8s ease-in-out infinite}
.blob1{width:380px;height:480px;background:var(--g);top:-60px;right:-80px;animation-delay:0s}
.blob2{width:260px;height:320px;background:var(--gold);bottom:40px;left:-60px;animation-delay:3s}
.blob3{width:180px;height:240px;background:var(--g);bottom:120px;right:120px;animation-delay:1.5s}
@keyframes float{0%,100%{transform:translateY(0) rotate(0deg)}50%{transform:translateY(-18px) rotate(4deg)}}
.hero-inner{position:relative;z-index:2;text-align:center;padding:80px 40px 60px;max-width:800px}
.hero-logo{width:140px;height:140px;margin:0 auto 36px;animation:fadeUp .9s ease both}
@keyframes fadeUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:translateY(0)}}
.h-tag{font-size:10px;letter-spacing:3px;text-transform:uppercase;color:var(--gl);margin-bottom:20px;animation:fadeUp .9s .1s ease both;opacity:0;animation-fill-mode:both}
.hero-h1{font-size:52px;font-weight:300;line-height:1.12;color:var(--br);animation:fadeUp .9s .2s ease both;opacity:0;animation-fill-mode:both}
.hero-h1 em{font-style:italic;color:var(--g);display:block}
.hero-div{width:60px;height:1px;background:var(--gold);margin:32px auto;animation:fadeUp .9s .3s ease both;opacity:0;animation-fill-mode:both}
.hero-sub{font-size:15px;color:var(--bm);line-height:1.75;font-weight:300;max-width:500px;margin:0 auto 44px;animation:fadeUp .9s .4s ease both;opacity:0;animation-fill-mode:both}
.hero-cta{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;animation:fadeUp .9s .5s ease both;opacity:0;animation-fill-mode:both}
.btn-main{background:var(--g);color:var(--white);border:none;padding:14px 32px;font-family:'Jost',sans-serif;font-size:14px;font-weight:500;cursor:pointer;letter-spacing:.5px;transition:background .2s}
.btn-main:hover{background:var(--gm)}
.btn-out{background:transparent;color:var(--g);border:1px solid var(--g);padding:14px 28px;font-family:'Jost',sans-serif;font-size:14px;cursor:pointer;letter-spacing:.5px;transition:all .2s}
.btn-out:hover{background:var(--g);color:var(--white)}
.scroll-hint{position:absolute;bottom:28px;left:50%;transform:translateX(-50%);display:flex;flex-direction:column;align-items:center;gap:6px;z-index:2;animation:fadeUp 1s .8s ease both;opacity:0;animation-fill-mode:both}
.scroll-hint span{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--gl)}
.scroll-line{width:1px;height:36px;background:var(--cr3);position:relative;overflow:hidden}
.scroll-line::after{content:'';position:absolute;top:-100%;left:0;width:100%;height:100%;background:var(--g);animation:scrollDrop 1.8s ease infinite}
@keyframes scrollDrop{0%{top:-100%}100%{top:100%}}
.ctry-strip{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-top:28px;animation:fadeUp .9s .6s ease both;opacity:0;animation-fill-mode:both}
.ctry{font-size:11px;padding:4px 12px;border:1px solid var(--cr3);color:var(--bm);letter-spacing:.5px}
.ctry.hi{background:var(--g);color:var(--white);border-color:var(--g)}

/* DIVIDER */
.div-line{height:1px;background:var(--cr2)}

/* SHARED */
.s-inner{max-width:980px;margin:0 auto}
.sec-lbl{font-size:10px;letter-spacing:3.5px;text-transform:uppercase;color:var(--g);margin-bottom:12px}
.sec-h{font-size:34px;font-weight:300;color:var(--br);line-height:1.2;margin-bottom:14px}
.sec-h em{font-style:italic;color:var(--g)}
.sec-p{font-size:14px;color:var(--bm);line-height:1.75;font-weight:300}
.stk{display:inline-block;background:var(--goldp);color:var(--br);font-size:11px;font-weight:500;padding:5px 12px;letter-spacing:.3px}
.stk-g{display:inline-block;background:var(--g);color:var(--white);font-size:11px;font-weight:500;padding:5px 12px;letter-spacing:.3px}

/* SLIDE 2 — PRODUCT */
.slide2{padding:80px 52px;background:var(--white)}
.hrow{display:grid;grid-template-columns:1fr 1fr;gap:64px;align-items:end;margin-bottom:52px}
.sp2{display:grid;grid-template-columns:1fr 1fr;gap:1px;background:var(--cr3)}
.sp-i{padding:28px 24px;background:var(--cr)}
.sp-n{font-size:44px;font-weight:300;color:var(--gold);line-height:1;margin-bottom:6px}
.sp-l{font-size:12px;color:var(--bl)}
.prod-lbl{font-size:10px;letter-spacing:3px;text-transform:uppercase;color:var(--g);margin-bottom:20px}
.prod-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}
.pc{background:var(--cr);border:1px solid var(--cr2);overflow:hidden;transition:border-color .2s;cursor:pointer}
.pc:hover{border-color:var(--gl)}
.pi{width:100%;aspect-ratio:1;background:var(--cr2);position:relative;overflow:hidden;display:flex;align-items:center;justify-content:center}
.pi img{width:100%;height:100%;object-fit:cover;position:absolute;inset:0}
.pi svg{width:55%;height:55%;opacity:.18;position:relative;z-index:1}
.pb{padding:14px 12px}
.pt{font-size:10px;letter-spacing:1px;text-transform:uppercase;color:var(--g);font-weight:500;margin-bottom:4px}
.pn{font-size:13px;font-weight:500;color:var(--br);line-height:1.4;margin-bottom:6px}
.pp{font-size:14px;color:var(--gold);font-weight:500}
.pp s{font-size:12px;color:var(--bl);font-weight:300;margin-left:4px}
.bot-strip{background:var(--cr2);border-top:1px solid var(--cr3);padding:24px 52px}
.bot-in{max-width:980px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px}
.bot-q{font-size:14px;color:var(--bm);font-style:italic;font-weight:300}
.bot-a{font-size:13px;color:var(--g);text-decoration:none;border-bottom:1px solid var(--gp);padding-bottom:2px}

/* SLIDE 3 — CONDITIONS */
.s3{position:relative;padding:80px 52px;overflow:hidden;background:var(--cr)}
.s3bg{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.s3head{position:relative;z-index:2;margin-bottom:40px;display:flex;align-items:flex-end;justify-content:space-between;flex-wrap:wrap;gap:16px;max-width:980px;margin-left:auto;margin-right:auto}
.tabs{position:relative;z-index:2;max-width:980px;margin:0 auto}
.tab-nav{display:grid;grid-template-columns:repeat(4,1fr);background:var(--cr3);border:1px solid var(--cr3)}
.tab-btn{padding:16px 20px;background:var(--cr2);border:none;border-right:1px solid var(--cr3);font-family:'Jost',sans-serif;font-size:12px;color:var(--bl);cursor:pointer;text-align:left;transition:all .25s;position:relative}
.tab-btn:last-child{border-right:none}
.tb-num{font-size:10px;letter-spacing:2px;color:var(--gp);display:block;margin-bottom:4px}
.tb-name{font-size:13px;font-weight:500;color:var(--bm);display:block}
.tab-btn::after{content:'';position:absolute;bottom:0;left:0;width:0;height:2px;background:var(--g);transition:width .3s}
.tab-btn.active{background:var(--white)}
.tab-btn.active .tb-num{color:var(--g)}
.tab-btn.active .tb-name{color:var(--br)}
.tab-btn.active::after{width:100%}
.tab-btn:hover:not(.active){background:var(--cr)}
.tab-panels{background:var(--white);border:1px solid var(--cr2);border-top:none}
.panel{display:none;padding:48px;animation:panelIn .3s ease}
.panel.active{display:grid;grid-template-columns:1fr 1fr;gap:48px;align-items:start}
@keyframes panelIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
.p-icon{width:56px;height:56px;border-radius:50%;display:flex;align-items:center;justify-content:center;margin-bottom:20px}
.p-icon svg{width:26px;height:26px}
.p-title{font-size:22px;font-weight:300;color:var(--br);margin-bottom:8px}
.p-title em{font-style:italic;color:var(--g)}
.p-desc{font-size:13px;color:var(--bl);line-height:1.7;margin-bottom:24px;font-weight:300}
.p-list{display:flex;flex-direction:column;border:1px solid var(--cr2)}
.p-item{display:flex;align-items:flex-start;gap:14px;padding:16px 18px;border-bottom:1px solid var(--cr2);transition:background .2s}
.p-item:last-child{border-bottom:none}
.p-item:hover{background:var(--cr)}
.p-dot{width:6px;height:6px;border-radius:50%;background:var(--g);flex-shrink:0;margin-top:6px}
.p-text{font-size:14px;color:var(--bm);line-height:1.5}
.p-text strong{font-weight:500;color:var(--br)}
.a-pill{display:inline-flex;align-items:center;gap:6px;background:var(--cr2);padding:6px 14px;font-size:12px;color:var(--bm);margin-top:16px}
.a-pill span{color:var(--g);font-weight:500}

/* LOCATION */
.loc-hero{position:relative;height:420px;overflow:hidden}
.loc-hero-img{width:100%;height:100%;object-fit:cover;object-position:center 60%;display:block;background:var(--cr2)}
.loc-overlay{position:absolute;inset:0;background:linear-gradient(to right,rgba(44,34,26,.82) 40%,rgba(44,34,26,.2) 100%)}
.loc-content{position:absolute;inset:0;display:flex;align-items:center;padding:0 52px}
.loc-text{max-width:480px}
.loc-h{font-size:36px;font-weight:300;color:var(--white);line-height:1.2;margin-bottom:12px}
.loc-h em{font-style:italic;color:var(--goldp)}
.loc-sub{font-size:14px;color:rgba(255,255,255,.55);font-weight:300;line-height:1.7;margin-bottom:24px}
.metro-row{display:flex;align-items:center;gap:10px}
.m-dot{width:10px;height:10px;border-radius:50%;background:var(--g)}
.m-txt{font-size:13px;color:rgba(255,255,255,.7)}
.m-txt strong{color:var(--gp)}
.loc-stk{display:inline-block;background:var(--goldp);color:var(--br);font-size:11px;font-weight:500;padding:6px 14px;margin-top:20px;transform:rotate(-1.5deg)}
.arrow-strip{background:var(--br);padding:14px 52px}
.as-in{max-width:980px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:8px}
.as-l{font-size:12px;color:rgba(255,255,255,.45)}
.as-r{display:flex;gap:8px;flex-wrap:wrap}
.as-tag{font-size:11px;color:rgba(255,255,255,.5);padding:3px 10px;border:1px solid rgba(255,255,255,.12)}
.cards-row{background:var(--white);padding:0 52px}
.cards-in{max-width:980px;margin:0 auto;display:grid;grid-template-columns:repeat(4,1fr);gap:0;background:var(--cr3);border-left:1px solid var(--cr3);border-right:1px solid var(--cr3)}
.lc{background:var(--white);padding:28px 22px;border-right:1px solid var(--cr3);transition:background .2s}
.lc:last-child{border-right:none}
.lc:hover{background:var(--cr)}
.lc-ico{width:38px;height:38px;border-radius:50%;background:var(--g);display:flex;align-items:center;justify-content:center;margin-bottom:14px}
.lc-ico svg{width:17px;height:17px;stroke:var(--white);fill:none;stroke-width:1.5;stroke-linecap:round;stroke-linejoin:round}
.lc-t{font-size:14px;font-weight:500;color:var(--br);margin-bottom:6px}
.lc-d{font-size:12px;color:var(--bl);line-height:1.6}
.nearby{background:var(--cr2);border-top:1px solid var(--cr3);padding:18px 52px}
.nearby-in{max-width:980px;margin:0 auto;display:flex;align-items:center;gap:20px;flex-wrap:wrap}
.nb-lbl{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--gl);flex-shrink:0}
.nb-tags{display:flex;gap:8px;flex-wrap:wrap}
.nb-tag{font-size:12px;color:var(--bm);padding:4px 12px;border:1px solid var(--cr3);background:var(--white)}

/* EXHIBITIONS */
.exhib{background:var(--br);padding:80px 52px;position:relative;overflow:hidden}
.exhib-bg{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.exhib-in{max-width:980px;margin:0 auto;position:relative;z-index:2}
.e-lbl{font-size:10px;letter-spacing:3.5px;text-transform:uppercase;color:var(--gp);margin-bottom:12px}
.e-h{font-size:36px;font-weight:300;color:var(--white);line-height:1.2;margin-bottom:40px}
.e-h em{font-style:italic;color:var(--goldp)}
.e-grid{display:grid;grid-template-columns:1fr 1fr;gap:52px;align-items:start}
.e-photo-wrap{position:relative}
.e-photo{width:100%;aspect-ratio:3/4;object-fit:cover;object-position:center top;display:block}
.e-photo-lbl{position:absolute;bottom:0;left:0;right:0;background:rgba(44,34,26,.75);padding:10px 16px;font-size:11px;letter-spacing:1.5px;text-transform:uppercase;color:rgba(255,255,255,.6)}
.e-photo-stk{position:absolute;top:20px;left:-14px;background:var(--goldp);color:var(--br);font-size:11px;font-weight:500;padding:6px 14px;transform:rotate(-2deg);z-index:3}
.e-right{display:flex;flex-direction:column;gap:28px}
.e-intro{font-size:15px;color:rgba(250,248,243,.7);line-height:1.8;font-weight:300}
.theses{display:flex;flex-direction:column;gap:1px;background:rgba(255,255,255,.06)}
.thesis{background:rgba(255,255,255,.04);padding:20px 22px;display:flex;align-items:flex-start;gap:16px;transition:background .2s;border-left:2px solid transparent}
.thesis:hover{background:rgba(255,255,255,.08);border-left-color:var(--gp)}
.th-num{font-size:11px;letter-spacing:2px;color:var(--gp);flex-shrink:0;margin-top:2px;font-weight:500}
.th-title{font-size:14px;font-weight:500;color:var(--white);margin-bottom:4px}
.th-desc{font-size:13px;color:rgba(250,248,243,.5);line-height:1.6}
.e-bottom{margin-top:8px;padding-top:28px;border-top:1px solid rgba(255,255,255,.1);display:flex;align-items:center;gap:16px;flex-wrap:wrap}
.e-quote{font-size:14px;font-style:italic;color:rgba(250,248,243,.5);font-weight:300;line-height:1.6;flex:1}
.e-badge{background:var(--g);color:var(--white);font-size:11px;font-weight:500;padding:8px 18px;flex-shrink:0}

/* MOTIVATION */
.smotiv{background:var(--white);padding:80px 52px;position:relative;overflow:hidden}
.motiv-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:0;border:1px solid var(--cr3)}
.mc{padding:36px 28px;border-right:1px solid var(--cr3);position:relative;transition:background .2s}
.mc:last-child{border-right:none}
.mc:hover{background:var(--cr)}
.mc::before{content:'';position:absolute;top:0;left:0;width:0;height:2px;background:var(--g);transition:width .3s}
.mc:hover::before{width:100%}
.mc-num{font-size:42px;font-weight:300;color:var(--cr3);line-height:1;margin-bottom:20px}
.mc-ico{width:44px;height:44px;border-radius:50%;display:flex;align-items:center;justify-content:center;margin-bottom:16px}
.mc-ico svg{width:20px;height:20px;stroke-width:1.5;stroke-linecap:round;stroke-linejoin:round;fill:none}
.mc-t{font-size:16px;font-weight:500;color:var(--br);margin-bottom:10px}
.mc-d{font-size:13px;color:var(--bm);line-height:1.7;font-weight:300}
.mc-tag{display:inline-block;font-size:10px;letter-spacing:1px;text-transform:uppercase;padding:4px 10px;margin-top:16px;font-weight:500}
.mc-tag.green{background:#EAF3DE;color:var(--g)}
.mc-tag.gold{background:#FAEEDA;color:var(--gold)}
.motiv-bot{background:var(--br);padding:28px 52px}
.motiv-bot-in{max-width:980px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:16px}
.mb-l{font-size:14px;font-style:italic;color:rgba(255,255,255,.45);font-weight:300}
.mb-r{display:flex;gap:10px;flex-wrap:wrap}
.mb-tag{font-size:11px;color:var(--gp);padding:5px 14px;border:1px solid rgba(175,192,168,.25)}

/* SOCIAL */
.soc-bar{background:var(--g);padding:36px 52px}
.soc-in{max-width:980px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:16px}
.soc-left .sl{font-size:10px;letter-spacing:2px;color:rgba(255,255,255,.6);margin-bottom:4px}
.soc-left .sh{font-size:20px;font-weight:300;color:var(--white)}
.soc-links{display:flex;gap:10px;flex-wrap:wrap}
.slink{background:rgba(255,255,255,.12);color:var(--white);text-decoration:none;padding:8px 16px;font-size:12px;font-weight:500;letter-spacing:.5px;border:1px solid rgba(255,255,255,.2);transition:background .2s}
.slink:hover{background:rgba(255,255,255,.22)}

/* FORM */
.form-sec{background:var(--cr);padding:80px 52px}
.form-in{max-width:620px;margin:0 auto}
.fg2{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px}
.fl{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--bl);margin-bottom:5px;display:block}
input,textarea{font-family:'Jost',sans-serif;font-size:14px;padding:12px 14px;border:1px solid var(--cr3);background:var(--white);color:var(--br);width:100%;transition:border-color .2s}
input:focus,textarea:focus{border-color:var(--g);outline:none}
textarea{height:90px;resize:none}
.fbtn{background:var(--g);color:var(--white);border:none;padding:14px;font-family:'Jost',sans-serif;font-size:14px;font-weight:500;cursor:pointer;width:100%;letter-spacing:.5px;margin-top:16px;transition:background .2s}
.fbtn:hover{background:var(--gm)}
.fnote{font-size:12px;color:var(--bl);text-align:center;margin-top:10px}

/* FOOTER */
.footer{background:var(--br);padding:32px 52px}
.foot-in{max-width:980px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px}
.fc{font-size:12px;color:rgba(250,248,243,.35)}
.flinks{display:flex;gap:16px}
.flinks a{font-size:12px;color:rgba(250,248,243,.35);text-decoration:none;transition:color .2s}
.flinks a:hover{color:var(--gp)}

/* RESPONSIVE */
@media(max-width:768px){
  .nav{padding:0 20px}.nav-links{display:none}
  .hero-h1{font-size:32px}
  .slide2,.s3,.smotiv,.form-sec,.exhib{padding:48px 20px}
  .hrow,.e-grid,.panel.active{grid-template-columns:1fr;gap:32px}
  .prod-grid{grid-template-columns:repeat(2,1fr)}
  .motiv-grid{grid-template-columns:1fr}
  .mc{border-right:none;border-bottom:1px solid var(--cr3)}
  .cards-in{grid-template-columns:repeat(2,1fr)}
  .lc{border-right:none;border-bottom:1px solid var(--cr3)}
  .tab-nav{grid-template-columns:repeat(2,1fr)}
  .loc-content{padding:0 24px}
  .cards-row{padding:0 20px}
  .arrow-strip,.nearby,.soc-bar,.motiv-bot,.bot-strip{padding-left:20px;padding-right:20px}
  .soc-in{flex-direction:column;align-items:flex-start}
  .motiv-bot-in{flex-direction:column}
}
</style>
</head>
<body>

<!-- NAV -->
<nav class="nav">
  <div class="nav-logo">
    <!-- Замініть src на шлях до вашого лого -->
    <img src="logo.png" alt="Goodevas">
  </div>
  <div class="nav-links">
    <a href="#">Про нас</a>
    <a href="#">Продукти</a>
    <a href="#" class="act">Вакансії</a>
    <a href="#form">Контакти</a>
  </div>
  <button class="nav-btn" onclick="document.getElementById('form').scrollIntoView({behavior:'smooth'})">Надіслати резюме ↗</button>
</nav>

<!-- HERO -->
<section class="hero">
  <svg class="hero-bg" viewBox="0 0 1200 700" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
    <g fill="none" stroke="#4B7054" stroke-width="0.6" opacity="0.18">
      <ellipse cx="80" cy="80" rx="34" ry="54" transform="rotate(-20 80 80)"/><line x1="80" y1="26" x2="80" y2="134"/>
      <ellipse cx="420" cy="60" rx="32" ry="52" transform="rotate(-30 420 60)"/><line x1="420" y1="8" x2="420" y2="112"/>
      <ellipse cx="620" cy="120" rx="30" ry="48" transform="rotate(10 620 120)"/><line x1="620" y1="72" x2="620" y2="168"/>
      <ellipse cx="820" cy="50" rx="36" ry="56" transform="rotate(-15 820 50)"/>
      <ellipse cx="140" cy="380" rx="30" ry="50" transform="rotate(8 140 380)"/>
      <ellipse cx="560" cy="420" rx="34" ry="52" transform="rotate(25 560 420)"/>
      <ellipse cx="960" cy="450" rx="36" ry="56" transform="rotate(12 960 450)"/>
    </g>
    <g fill="#4B7054" opacity="0.04">
      <ellipse cx="100" cy="100" rx="60" ry="90" transform="rotate(-20 100 100)"/>
      <ellipse cx="1100" cy="600" rx="70" ry="100" transform="rotate(15 1100 600)"/>
    </g>
  </svg>
  <div class="blob blob1"></div>
  <div class="blob blob2"></div>
  <div class="blob blob3"></div>
  <div class="hero-inner">
    <div class="hero-logo">
      <!-- Замініть src на шлях до вашого лого -->
      <img src="logo.png" alt="Goodevas" style="width:140px;height:140px;object-fit:contain;filter:invert(28%) sepia(20%) saturate(600%) hue-rotate(88deg) brightness(55%)">
    </div>
    <div class="h-tag">Команда Goodevas · Київ, Україна</div>
    <h1 class="hero-h1">Чому в Goodevas<br><em>хочеться працювати?</em></h1>
    <div class="hero-div"></div>
    <p class="hero-sub">Ми виробляємо в Україні — продаємо у світ. Приєднуйтесь до команди, яка щодня створює продукт, яким пишається.</p>
    <div class="hero-cta">
      <button class="btn-main" onclick="document.getElementById('form').scrollIntoView({behavior:'smooth'})">Переглянути вакансії ↓</button>
      <button class="btn-out" onclick="document.getElementById('form').scrollIntoView({behavior:'smooth'})">Надіслати резюме →</button>
    </div>
    <div class="ctry-strip">
      <span class="ctry hi">США</span><span class="ctry hi">Канада</span><span class="ctry hi">Японія</span>
      <span class="ctry hi">Швейцарія</span><span class="ctry hi">Італія</span><span class="ctry hi">Германія</span>
      <span class="ctry hi">Франція</span><span class="ctry">+ 63 країни</span>
    </div>
  </div>
  <div class="scroll-hint"><span>Гортай</span><div class="scroll-line"></div></div>
</section>

<div class="div-line"></div>

<!-- PRODUCT -->
<div class="slide2">
  <div class="s-inner">
    <div class="hrow">
      <div>
        <div class="sec-lbl">Наш продукт</div>
        <h2 class="sec-h">Ми створюємо продукт,<br><em>яким пишаємося</em></h2>
        <p class="sec-p">Goodevas — це щоденна робота сотень людей над тим, щоб кожна дитина мала доступ до безпечного, розвивального середовища. Наш клієнт обирає нас свідомо — і ми щодня виправдовуємо цей вибір.</p>
      </div>
      <div class="sp2">
        <div class="sp-i"><div class="sp-n">100к+</div><div class="sp-l">відправлених замовлень</div></div>
        <div class="sp-i" style="background:var(--white)"><div class="sp-n">70+</div><div class="sp-l">країн продажу</div></div>
      </div>
    </div>
    <div class="prod-lbl">Наші бестселери</div>
    <div class="prod-grid">
      <div class="pc"><div class="pi"><svg viewBox="0 0 100 80" fill="none" stroke="#4B7054" stroke-width="2"><polygon points="50,5 90,75 10,75"/><line x1="30" y1="40" x2="70" y2="40"/><line x1="20" y1="58" x2="80" y2="58"/></svg></div><div class="pb"><div class="pt">Bestseller</div><div class="pn">Pikler Triangle Ladder</div><div class="pp">$99 <s>$129</s></div></div></div>
      <div class="pc"><div class="pi"><svg viewBox="0 0 100 80" fill="none" stroke="#4B7054" stroke-width="2"><polygon points="50,5 90,75 10,75"/><path d="M20 70 Q50 30 80 70"/></svg></div><div class="pb"><div class="pt">Топ продаж</div><div class="pn">4in1 Climbing Set</div><div class="pp">$129 <s>$169</s></div></div></div>
      <div class="pc"><div class="pi"><svg viewBox="0 0 100 80" fill="none" stroke="#4B7054" stroke-width="2"><polygon points="50,5 85,72 15,72"/><path d="M25 65 Q50 35 75 65"/><rect x="35" y="55" width="30" height="10" rx="1"/></svg></div><div class="pb"><div class="pt">Хіт</div><div class="pn">5in1 Montessori Set</div><div class="pp">$169 <s>$259</s></div></div></div>
      <div class="pc"><div class="pi"><svg viewBox="0 0 100 80" fill="none" stroke="#4B7054" stroke-width="2"><polygon points="50,5 88,74 12,74"/><path d="M22 68 Q50 28 78 68"/><line x1="50" y1="5" x2="50" y2="74"/></svg></div><div class="pb"><div class="pt">Преміум</div><div class="pn">6in1 Climbing Set</div><div class="pp">$259 <s>$329</s></div></div></div>
    </div>
  </div>
</div>
<div class="bot-strip"><div class="bot-in"><span class="bot-q">"Зроблено в Україні — обрано батьками у 70+ країнах"</span><a href="https://goodevas.com" class="bot-a">Переглянути всі товари →</a></div></div>

<div class="div-line"></div>

<!-- CONDITIONS -->
<div class="s3">
  <svg class="s3bg" viewBox="0 0 1200 600" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
    <g fill="none" stroke="#4B7054" stroke-width="0.5" opacity="0.12">
      <ellipse cx="60" cy="60" rx="28" ry="46" transform="rotate(-20 60 60)"/><line x1="60" y1="14" x2="60" y2="106"/>
      <ellipse cx="1140" cy="80" rx="26" ry="42" transform="rotate(15 1140 80)"/><line x1="1140" y1="38" x2="1140" y2="122"/>
    </g>
    <g fill="#4B7054" opacity="0.04">
      <ellipse cx="40" cy="40" rx="50" ry="80" transform="rotate(-20 40 40)"/>
      <ellipse cx="1160" cy="560" rx="55" ry="85" transform="rotate(15 1160 560)"/>
    </g>
  </svg>
  <div class="s3head">
    <div><div class="sec-lbl">Умови роботи</div><h2 class="sec-h">Як ми <em>насправді</em> працюємо</h2></div>
    <span class="stk">Оберіть розділ →</span>
  </div>
  <div class="tabs">
    <div class="tab-nav">
      <button class="tab-btn active" onclick="switchTab(0)"><span class="tb-num">01</span><span class="tb-name">Графік і баланс</span></button>
      <button class="tab-btn" onclick="switchTab(1)"><span class="tb-num">02</span><span class="tb-name">Розвиток</span></button>
      <button class="tab-btn" onclick="switchTab(2)"><span class="tb-num">03</span><span class="tb-name">Офіс і простір</span></button>
      <button class="tab-btn" onclick="switchTab(3)"><span class="tb-num">04</span><span class="tb-name">Перерви</span></button>
    </div>
    <div class="tab-panels">
      <div class="panel active" id="panel-0">
        <div><div class="p-icon" style="background:#EAF3DE"><svg viewBox="0 0 26 26" fill="none" stroke="#4B7054" stroke-width="1.5" stroke-linecap="round"><circle cx="13" cy="13" r="10"/><path d="M13 7v6l4 2"/></svg></div><div class="p-title">Комфортний ритм<br><em>без вигорання</em></div><p class="p-desc">У Goodevas ми будуємо процеси так, щоб люди могли працювати ефективно — без постійного стресу. Ми поважаємо особистий час кожного.</p><span class="stk-g">Work smart, not hard</span><div class="a-pill"><span>→</span>Середній термін у команді — понад 3 роки</div></div>
        <div class="p-list"><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Стабільний графік</strong> без авралів та несподіваних дедлайнів</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Максимально flexible</strong> — ми довіряємо людям і цінуємо результат, а не години</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Гібридний формат</strong> роботи — офіс + можливість remote</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Remote day</strong> за погодженням — баланс між роботою та особистим життям</div></div></div>
      </div>
      <div class="panel" id="panel-1">
        <div><div class="p-icon" style="background:#FAEEDA"><svg viewBox="0 0 26 26" fill="none" stroke="#BA9453" stroke-width="1.5" stroke-linecap="round"><path d="M13 3v10M8 8l5-5 5 5"/><path d="M5 17c0 3 3.5 6 8 6s8-3 8-6"/><line x1="9" y1="20" x2="17" y2="20"/></svg></div><div class="p-title">Інвестиція<br><em>у ваш ріст</em></div><p class="p-desc">У Goodevas ми підтримуємо людей, які хочуть розвиватися. Коли ростуть люди — росте компанія.</p><span class="stk-g">50% компенсація навчання</span><div class="a-pill"><span>→</span>Ваш ріст — наша спільна перемога</div></div>
        <div class="p-list"><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>50% компенсація</strong> вартості навчання — курси, книги, тренінги</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Корпоративна англійська</strong> — заняття з викладачем за рахунок компанії</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Профільні конференції</strong> — беремо участь у галузевих подіях разом</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Ріст всередині компанії</strong> — відкриті можливості для переходу між відділами</div></div></div>
      </div>
      <div class="panel" id="panel-2">
        <div><div class="p-icon" style="background:#EAF3DE"><svg viewBox="0 0 26 26" fill="none" stroke="#4B7054" stroke-width="1.5" stroke-linecap="round"><rect x="3" y="10" width="20" height="13" rx="1"/><path d="M8 10V7a5 5 0 0 1 10 0v3"/><line x1="13" y1="15" x2="13" y2="19"/></svg></div><div class="p-title">Місце,<br><em>де хочеться бути</em></div><p class="p-desc">Loft-офіс із панорамними вікнами та зеленню у ЖК San Francisco біля метро Нивки.</p><span class="stk-g">ЖК San Francisco · Нивки</span><div class="a-pill"><span>→</span>3 хвилини від метро Нивки</div></div>
        <div class="p-list"><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Зручне робоче місце</strong> — ергономіка, техніка, монітори</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Якісна техніка</strong> та доступ до всіх потрібних інструментів</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Переговорні кімнати</strong> для зустрічей та дзвінків</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Зона відпочинку</strong> з пуфами, зеленню та панорамними вікнами</div></div></div>
      </div>
      <div class="panel" id="panel-3">
        <div><div class="p-icon" style="background:#FAEEDA"><svg viewBox="0 0 26 26" fill="none" stroke="#BA9453" stroke-width="1.5" stroke-linecap="round"><path d="M6 12h14M6 12c0 4 3 8 7 8s7-4 7-8"/><path d="M20 12c1-1 2-3 0-5"/><line x1="9" y1="4" x2="9" y2="8"/><line x1="13" y1="3" x2="13" y2="7"/><line x1="17" y1="4" x2="17" y2="8"/></svg></div><div class="p-title">Дбаємо про<br><em>якісний відпочинок</em></div><p class="p-desc">В офісі є повноцінна кухня. Щотижня закупаємо смаколики та свіжі фрукти — приємний бонус кожного тижня.</p><span class="stk-g">Перезарядка — це теж робота</span><div class="a-pill"><span>→</span>Проактивна команда — навіть відпочинок цікавий</div></div>
        <div class="p-list"><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Сучасна кухня</strong> з усім необхідним для комфортного дня</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Свіжі фрукти та снеки</strong> щотижня за рахунок компанії</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Затишні зони</strong> для неформального спілкування з командою</div></div><div class="p-item"><div class="p-dot"></div><div class="p-text"><strong>Тімбілдинги та активності</strong> — спільний відпочинок як частина культури</div></div></div>
      </div>
    </div>
  </div>
</div>

<div class="div-line"></div>

<!-- LOCATION -->
<div>
  <div class="loc-hero">
    <!-- Замініть src на фото ЖК -->
    <img class="loc-hero-img" src="https://lun.ua/m/photos/newbuildings/0/0/37/3700/1680x1260_watermark_3700_1700477076_1.webp" alt="ЖК San Francisco" onerror="this.style.background='#EDE8DC'">
    <div class="loc-overlay"></div>
    <div class="loc-content">
      <div class="loc-text">
        <div class="sec-lbl" style="color:var(--gp)">Наш офіс · Київ</div>
        <h2 class="loc-h">Простір, у якому<br><em>приємно бути</em></h2>
        <p class="loc-sub">Loft-офіс з панорамними вікнами та зеленню у самому серці Київського Заходу</p>
        <div class="metro-row"><div class="m-dot"></div><div class="m-txt">метро <strong>Нивки</strong> — 3 хвилини пішки</div></div>
        <div class="loc-stk">ЖК San Francisco · Київ →</div>
      </div>
    </div>
  </div>
  <div class="arrow-strip"><div class="as-in"><span class="as-l">просп. Берестейський, 67 · ЖК San Francisco Creative House</span><div class="as-r"><span class="as-tag">Open space</span><span class="as-tag">Loft-дизайн</span><span class="as-tag">Панорамні вікна</span><span class="as-tag">Багато зелені</span></div></div></div>
  <div class="cards-row">
    <div class="cards-in">
      <div class="lc"><div class="lc-ico"><svg viewBox="0 0 17 17"><circle cx="8.5" cy="7" r="3.5"/><path d="M8.5 16.5S2 11 2 7a6.5 6.5 0 0 1 13 0c0 4-6.5 9.5-6.5 9.5z"/></svg></div><div class="lc-t">Метро Нивки</div><div class="lc-d">3 хвилини пішки — зручно з будь-якого району Києва</div></div>
      <div class="lc"><div class="lc-ico"><svg viewBox="0 0 17 17"><rect x="2" y="5" width="13" height="10" rx="1.5"/><path d="M5.5 5V3.5a3 3 0 0 1 6 0V5"/><line x1="8.5" y1="9" x2="8.5" y2="11.5"/></svg></div><div class="lc-t">Loft-простір</div><div class="lc-d">Переговорні кімнати, open space та зони для відпочинку</div></div>
      <div class="lc"><div class="lc-ico"><svg viewBox="0 0 17 17"><path d="M3 7h11M3 7c0 4.5 2.5 8 5.5 8S14 11.5 14 7"/><path d="M14 7c1-1 2-3 0-5"/><line x1="6" y1="2" x2="6" y2="6"/><line x1="8.5" y1="1" x2="8.5" y2="5"/><line x1="11" y1="2" x2="11" y2="6"/></svg></div><div class="lc-t">Кухня та перерви</div><div class="lc-d">Повноцінна кухня, фрукти та снеки щотижня від компанії</div></div>
      <div class="lc"><div class="lc-ico" style="background:var(--gold)"><svg viewBox="0 0 17 17"><rect x="2" y="4" width="13" height="11" rx="1.5"/><path d="M6 4V2.5a2.5 2.5 0 0 1 5 0V4"/><line x1="2" y1="8" x2="15" y2="8"/><line x1="8.5" y1="8" x2="8.5" y2="15"/></svg></div><div class="lc-t">Інструменти</div><div class="lc-d">Забезпечуємо доступ до всіх необхідних інструментів у роботі</div></div>
    </div>
  </div>
  <div class="nearby"><div class="nearby-in"><span class="nb-lbl">Поруч з офісом</span><div class="nb-tags"><span class="nb-tag">Ultramarket</span><span class="nb-tag">McDonald's</span><span class="nb-tag">Євразія</span><span class="nb-tag">Львівські круасани</span></div></div></div>
</div>

<div class="div-line"></div>

<!-- EXHIBITIONS -->
<div class="exhib">
  <svg class="exhib-bg" viewBox="0 0 1200 700" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
    <g fill="none" stroke="#AFC0A8" stroke-width="0.5" opacity="0.08">
      <ellipse cx="1100" cy="80" rx="32" ry="52" transform="rotate(15 1100 80)"/><line x1="1100" y1="28" x2="1100" y2="132"/>
      <ellipse cx="60" cy="600" rx="26" ry="42" transform="rotate(8 60 600)"/>
    </g>
  </svg>
  <div class="exhib-in">
    <div class="e-lbl">Міжнародна присутність</div>
    <h2 class="e-h">Goodevas виходить<br><em>за межі України</em></h2>
    <div class="e-grid">
      <div class="e-photo-wrap">
        <span class="e-photo-stk">Команда на виставці →</span>
        <!-- Замініть src на ваше фото з виставки -->
        <img class="e-photo" src="exhibition.jpg" alt="Goodevas на виставці">
        <div class="e-photo-lbl">Міжнародна виставка · Команда Goodevas</div>
      </div>
      <div class="e-right">
        <p class="e-intro">Ми активно виходимо на міжнародну арену — беремо участь у провідних галузевих виставках, де зустрічаємо партнерів, байєрів та медіа з усього світу.</p>
        <div class="theses">
          <div class="thesis"><span class="th-num">01</span><div><div class="th-title">Власний стенд на міжнародних виставках</div><div class="th-desc">Goodevas представляє бренд на найбільших дитячих виставках світу з власним кастомним стендом</div></div></div>
          <div class="thesis"><span class="th-num">02</span><div><div class="th-title">Команда їде разом</div><div class="th-desc">Це не поїздка одного менеджера — це виїзд усієї команди. Кожен відчуває себе частиною чогось більшого</div></div></div>
          <div class="thesis"><span class="th-num">03</span><div><div class="th-title">Живі зустрічі з партнерами</div><div class="th-desc">Дистриб'ютори, байєри, інвестори — ми будуємо відносини офлайн там, де це має найбільше значення</div></div></div>
          <div class="thesis"><span class="th-num">04</span><div><div class="th-title">Ми тільки починаємо</div><div class="th-desc">Виставки — стратегічний напрям, який ми активно розвиваємо. Попереду більше ринків і більше присутності</div></div></div>
        </div>
        <div class="e-bottom">
          <p class="e-quote">"Бути присутнім там, де ухвалюються рішення — це і є наша стратегія зростання"</p>
          <span class="e-badge">Активно зростаємо ↗</span>
        </div>
      </div>
    </div>
  </div>
</div>

<div class="div-line"></div>

<!-- MOTIVATION -->
<div class="smotiv">
  <svg style="position:absolute;inset:0;width:100%;height:100%;pointer-events:none" viewBox="0 0 1200 600" preserveAspectRatio="xMidYMid slice">
    <g fill="none" stroke="#4B7054" stroke-width="0.5" opacity="0.07">
      <ellipse cx="1140" cy="60" rx="30" ry="50" transform="rotate(12 1140 60)"/><line x1="1140" y1="10" x2="1140" y2="110"/>
      <ellipse cx="60" cy="540" rx="26" ry="44" transform="rotate(-8 60 540)"/>
    </g>
  </svg>
  <div class="s-inner" style="position:relative;z-index:2">
    <div class="sec-lbl">Мотивація</div>
    <h2 class="sec-h">Прозоро <em>і по-чесному</em></h2>
    <p style="font-size:14px;color:var(--bl);margin-bottom:44px;font-weight:300">Ось що ви отримаєте, прийшовши до Goodevas</p>
    <div class="motiv-grid">
      <div class="mc"><div class="mc-num">01</div><div class="mc-ico" style="background:#EAF3DE"><svg viewBox="0 0 20 20" stroke="#4B7054"><path d="M10 2v4M10 14v4M4.93 4.93l2.83 2.83M12.24 12.24l2.83 2.83M2 10h4M14 10h4M4.93 15.07l2.83-2.83M12.24 7.76l2.83-2.83"/></svg></div><div class="mc-t">50% компенсація навчання</div><div class="mc-d">Курси, конференції, профільне навчання — компанія покриває половину вартості. Ваш ріст — наша спільна перемога.</div><span class="mc-tag green">Інвестиція у вас</span></div>
      <div class="mc"><div class="mc-num">02</div><div class="mc-ico" style="background:#EAF3DE"><svg viewBox="0 0 20 20" stroke="#4B7054"><rect x="2" y="4" width="16" height="14" rx="1.5"/><path d="M6 4V2.5a4 4 0 0 1 8 0V4"/><line x1="2" y1="9" x2="18" y2="9"/></svg></div><div class="mc-t">Відпустка 24 дні</div><div class="mc-d">Повна відпустка за КЗпП. Ми поважаємо ваш відпочинок — це не бонус, це норма.</div><span class="mc-tag green">За КЗпП</span></div>
      <div class="mc"><div class="mc-num">03</div><div class="mc-ico" style="background:#FAEEDA"><svg viewBox="0 0 20 20" stroke="#BA9453"><circle cx="10" cy="10" r="8"/><path d="M10 6v4l3 2"/></svg></div><div class="mc-t">Міжнародний досвід</div><div class="mc-d">Amazon США, Shopify, Meta Ads — реальні бюджети та реальні результати прямо з Києва.</div><span class="mc-tag gold">Global markets</span></div>
    </div>
  </div>
</div>
<div class="motiv-bot"><div class="motiv-bot-in"><span class="mb-l">"Ми не ховаємо умови за красивими словами — все чесно і прозоро"</span><div class="mb-r"><span class="mb-tag">Оплачуваний випробувальний термін</span><span class="mb-tag">Прозора система мотивації</span><span class="mb-tag">Середній термін у команді — 3+ роки</span></div></div></div>

<div class="div-line"></div>

<!-- SOCIAL -->
<div class="soc-bar">
  <div class="soc-in">
    <div class="soc-left"><div class="sl">Ми в соціальних мережах</div><div class="sh">Слідкуйте за Goodevas</div></div>
    <div class="soc-links">
      <a href="https://www.instagram.com/goodevas" class="slink">Instagram ↗</a>
      <a href="https://www.youtube.com/@goodevas" class="slink">YouTube ↗</a>
      <a href="https://www.facebook.com/goodevas" class="slink">Facebook ↗</a>
      <a href="https://ua.linkedin.com/company/goodevas" class="slink">LinkedIn ↗</a>
      <a href="https://goodevas.com" class="slink">goodevas.com ↗</a>
    </div>
  </div>
</div>

<!-- FORM -->
<div class="form-sec" id="form">
  <div class="form-in">
    <div style="text-align:center;margin-bottom:40px">
      <div class="sec-lbl" style="text-align:center">Готові поговорити</div>
      <h2 class="sec-h" style="text-align:center">Надішліть своє <em>резюме</em></h2>
      <p style="font-size:13px;color:var(--bl);margin-top:8px">Розглянемо вашу анкету і, якщо побачимо відповідність, обов'язково зв'яжемося</p>
    </div>
    <div class="fg2">
      <div><label class="fl">Ім'я та прізвище</label><input type="text" placeholder="Іван Петренко"></div>
      <div><label class="fl">Email</label><input type="email" placeholder="ivan@email.com"></div>
    </div>
    <div class="fg2">
      <div><label class="fl">Бажана посада</label><input type="text" placeholder="E-commerce менеджер"></div>
      <div><label class="fl">LinkedIn / Резюме</label><input type="text" placeholder="https://linkedin.com/in/..."></div>
    </div>
    <div><label class="fl">Про себе</label><textarea placeholder="Розкажіть про свій досвід та чому хочете у Goodevas..."></textarea></div>
    <button class="fbtn">Надіслати заявку ↗</button>
    <div class="fnote">Відповідаємо протягом 3–5 робочих днів · info@goodevas.com</div>
  </div>
</div>

<!-- FOOTER -->
<footer class="footer">
  <div class="foot-in">
    <div class="fc">© Goodevas 2017–2026 · Виробляємо в Україні, продаємо у світ</div>
    <div class="flinks">
      <a href="https://www.instagram.com/goodevas">Instagram</a>
      <a href="https://www.youtube.com/@goodevas">YouTube</a>
      <a href="https://www.facebook.com/goodevas">Facebook</a>
      <a href="https://ua.linkedin.com/company/goodevas">LinkedIn</a>
      <a href="https://goodevas.com">goodevas.com</a>
    </div>
  </div>
</footer>

<script>
function switchTab(i){
  document.querySelectorAll('.tab-btn').forEach((b,idx)=>b.classList.toggle('active',idx===i));
  document.querySelectorAll('.panel').forEach((p,idx)=>p.classList.toggle('active',idx===i));
}
</script>
</body>
</html>
