<!DOCTYPE html>
<html lang="kk">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ARAI — Қаржылық және заңгерлік көмек</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Manrope:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#faf5ec;--paper:#fffdf8;--ink:#1d1b18;--mute:#625a4d;--gold:#c18f35;--light:#f2d58f;--line:#e6d2a8}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:76px}
body{font:400 16px/1.65 Manrope,system-ui,sans-serif;background:var(--bg);color:var(--ink);overflow-x:hidden}
h1,h2,h3,.logo{font-family:'Cormorant Garamond',Georgia,serif;line-height:1.1}
h1{font-size:clamp(2.6rem,7vw,5rem)}h2{font-size:clamp(2rem,5vw,3rem);text-align:center;margin-bottom:26px}h3{font-size:1.55rem}
a{color:inherit}
.wrap{max-width:1120px;margin:auto;padding:0 18px}
section{padding:64px 0}
header{position:sticky;top:0;z-index:5;background:#faf5ecee;backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
header .wrap{display:flex;justify-content:space-between;align-items:center;min-height:66px}
.logo{font-size:2rem;font-weight:700;letter-spacing:.14em;text-decoration:none;background:linear-gradient(100deg,#8a611c,#d9ab4e,#8a611c) 0/200%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 5s linear infinite}
nav{display:flex;gap:20px}nav a{text-decoration:none;font-size:.92rem;font-weight:500}nav a:hover{color:var(--gold)}
#menu{display:none;background:none;border:0;font-size:1.7rem;color:var(--ink)}
.btn{display:inline-flex;justify-content:center;align-items:center;gap:8px;border:1px solid var(--gold);border-radius:40px;padding:11px 22px;font:700 .92rem Manrope,sans-serif;text-decoration:none;cursor:pointer;background:linear-gradient(110deg,#d6a548 30%,#ffe8ab 48%,#d6a548 66%) 100%/250%;color:var(--ink);transition:background-position .7s,transform .25s,box-shadow .25s}
.btn:hover{background-position:0;transform:translateY(-3px);box-shadow:0 12px 24px #b5842c55}
.btn.ghost{background:var(--paper)}
:focus-visible{outline:3px solid #7a5310;outline-offset:2px}
.hero{position:relative;padding:56px 0 70px;background:radial-gradient(circle at 82% 35%,#f6e2b3,transparent 45%)}
.hero .wrap{display:grid;grid-template-columns:1.15fr .85fr;gap:30px;align-items:center;position:relative}
.hero p{margin:20px 0 28px;color:var(--mute);max-width:54ch}
.acts{display:flex;flex-wrap:wrap;gap:12px}
.ribbon{position:absolute;inset:0;width:100%;height:100%;fill:none;stroke:var(--gold);pointer-events:none;opacity:.55}
.ribbon path{stroke-dasharray:1800;stroke-dashoffset:1800;animation:draw 3s ease forwards}
.scales{width:100%;max-width:380px;margin:auto;display:block;filter:drop-shadow(0 18px 18px #9d711f44)}
.beam{transform-origin:160px 62px;animation:tilt 6s ease-in-out infinite}
.p1{transform-origin:60px 62px;animation:untilt 6s ease-in-out infinite}.p2{transform-origin:260px 62px;animation:untilt 6s ease-in-out infinite}
@keyframes tilt{50%{transform:rotate(7deg)}0%,100%{transform:rotate(-7deg)}}
@keyframes untilt{50%{transform:rotate(-7deg)}0%,100%{transform:rotate(7deg)}}
@keyframes draw{to{stroke-dashoffset:0}}@keyframes shine{to{background-position:200%}}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(270px,1fr));gap:18px}
.problems{display:flex;flex-direction:column;gap:12px;max-width:760px;margin:auto}
.problems button{display:flex;justify-content:space-between;gap:12px;text-align:left;font:500 1rem Manrope,sans-serif;color:var(--ink);background:var(--paper);border:1px solid var(--line);border-radius:18px;padding:18px 22px;cursor:pointer;transition:.3s}
.problems button:hover{background:var(--ink);color:var(--light);transform:translateX(8px)}
.about{background:var(--ink);color:#f8efdd;text-align:center}.about p{max-width:64ch;margin:0 auto 12px}.about b{color:var(--light)}
.tools{display:grid;grid-template-columns:2fr 1fr 1fr;gap:12px;margin-bottom:14px}
input,select{width:100%;padding:14px 18px;border:1px solid var(--line);border-radius:40px;background:var(--paper);font:500 1rem Manrope,sans-serif;color:var(--ink)}
#count{text-align:center;color:var(--mute)}
.group h2{margin:44px 0 24px;font-size:clamp(1.7rem,4vw,2.4rem)}
.card{display:flex;flex-direction:column;gap:12px;background:var(--paper);border:1px solid var(--line);border-radius:24px 6px 24px 6px;padding:22px;box-shadow:0 8px 24px #a57a2a14;transition:transform .35s,box-shadow .35s,border-color .35s,opacity .5s;animation:rise .6s both}
.card:hover{transform:translateY(-7px);border-color:var(--gold);box-shadow:0 20px 34px #a57a2a33}
@keyframes rise{from{opacity:0;transform:translateY(24px) scale(.97)}}
.ico{width:52px;height:52px;border-radius:50%;background:linear-gradient(135deg,#fff3cf,#e5bd65);display:grid;place-items:center;font:700 1.1rem Manrope}
.ico svg{width:28px;fill:none;stroke:#704c0e;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.meta{margin-top:auto;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;border-top:1px solid var(--line);padding-top:12px}
.price{font:700 1.7rem 'Cormorant Garamond',Georgia,serif;color:#805812}
small{color:var(--mute);font-size:.85rem}
.card .btn{width:100%}
details{max-width:780px;margin:0 auto 12px;background:var(--paper);border:1px solid var(--line);border-radius:16px;padding:16px 20px}
summary{font-weight:700;cursor:pointer}details p{margin-top:10px;color:var(--mute)}
dialog{margin:auto;width:min(580px,94vw);max-height:90vh;border:1px solid var(--gold);border-radius:26px;background:var(--paper);color:var(--ink);padding:28px}
dialog[open]{animation:rise .4s}dialog::backdrop{background:#1d1b18aa;backdrop-filter:blur(4px)}
dialog ul{margin:8px 0 14px 20px}dialog p{margin:12px 0}
.x{float:right;border:0;background:none;color:var(--ink);font-size:2rem;line-height:1;cursor:pointer}
footer{background:var(--ink);color:#f8efdd;padding:52px 0 96px;text-align:center}footer .acts{justify-content:center;margin:20px 0}
.fab{position:fixed;right:18px;bottom:18px;z-index:6;width:60px;height:60px;border-radius:50%;background:#1f9d55;display:grid;place-items:center;box-shadow:0 8px 22px #0005;animation:pulse 2.2s infinite}
.fab svg{width:30px;fill:#fff}
@keyframes pulse{0%{box-shadow:0 0 0 0 #1f9d5588}70%,100%{box-shadow:0 0 0 18px #1f9d5500}}
@media(max-width:1140px){#menu{display:block}nav{display:none;position:absolute;top:100%;left:0;right:0;background:#0f131a;flex-direction:column;padding:18px}nav.open{display:flex}}
@media(max-width:800px){
.hero .wrap,.tools{grid-template-columns:1fr}.scales{max-width:270px}section{padding:48px 0}.acts .btn{flex:1 1 100%}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important;scroll-behavior:auto!important}.ribbon path{stroke-dashoffset:0}}

:root{--bg:#f6f1e7;--paper:#fff;--ink:#14171d;--mute:#5b5e66;--gold:#c9a256;--line:#ded0ac}
h1,h2,h3,.price{font-family:Manrope,system-ui,sans-serif;font-weight:800;letter-spacing:-.025em}
h1{font-size:clamp(2.3rem,5.6vw,4.2rem)}h2{font-size:clamp(1.7rem,3.6vw,2.5rem)}h3{font-size:1.2rem}
header{background:#0f131af5;color:#f4ead3;border-color:#c9a25655}header .wrap{gap:12px}
.brand{display:flex;flex-direction:column;text-decoration:none;line-height:1.1;margin-right:auto}
.brand small{color:#cfc7b6;font-size:.62rem}
.logo{background-image:linear-gradient(100deg,#c9a256,#fff0c2,#c9a256)}
nav{gap:14px}nav a{font-size:.83rem;white-space:nowrap}
#menu{color:#f4ead3}.cta{padding:8px 15px;font-size:.82rem}
.btn,input,select,.problems button,details,dialog{border-radius:6px}
.hero{color:#fff;padding:76px 0 120px;background:linear-gradient(#ffffff08 1px,transparent 1px) 0 0/100% 64px,linear-gradient(90deg,#ffffff08 1px,transparent 1px) 0 0/64px 100%,radial-gradient(circle at 80% 30%,#303849,#0f131a 65%)}
.hero p{color:#cfc7b6}.ribbon{display:none}
.hero .btn.ghost,footer .btn.ghost{background:transparent;color:#f4ead3}
.hero .btn.ghost:hover,footer .btn.ghost:hover{background:#c9a25626}
.scales{border:1px solid #c9a25677;border-radius:220px 220px 8px 8px;padding:48px 26px 28px;background:linear-gradient(#ffffff12,#ffffff03);stroke:#d9b366}
.stats{display:grid;grid-template-columns:repeat(4,1fr);position:relative;z-index:2;margin-top:-54px;background:#fff;border-top:4px solid var(--gold);border-radius:6px;box-shadow:0 24px 50px #0f131a33}
.stats div{padding:20px 22px;border-right:1px solid var(--line);color:var(--mute);font-size:.9rem}
.stats b{display:block;font-size:2.5rem;line-height:1.2;color:var(--ink)}
.problems{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(320px,100%),1fr));max-width:none}
.problems button{border-left:4px solid var(--gold)}.problems button:hover{transform:translateY(-4px);box-shadow:0 14px 28px #0f131a33}
.about,footer{background:#0f131a}
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:18px;list-style:none;counter-reset:s}
.steps li{counter-increment:s;background:#fff;border-top:3px solid var(--gold);padding:22px;border-radius:6px}
.steps li::before{content:counter(s);font-size:2.6rem;font-weight:800;color:var(--gold)}
.steps p{color:var(--mute);font-size:.92rem;margin-top:8px}
.group h2{text-align:left;border-left:5px solid var(--gold);padding-left:16px}
.card{border-radius:6px;border-top:3px solid var(--gold)}
.ico{border-radius:8px;background:#14171d}.ico svg{stroke:#f2d58f}
#mfo .grid{display:block;background:#fff;border:1px solid var(--line);border-radius:8px;overflow:hidden;box-shadow:0 16px 36px #0f131a14}
.row{display:grid;grid-template-columns:40px 1.5fr 1fr 1fr 310px;gap:10px;align-items:center;padding:11px 18px;border-bottom:1px solid #eee4cc;animation:rise .5s both;transition:background .25s,box-shadow .25s}
.row:hover{background:#fbf4e1;box-shadow:inset 5px 0 var(--gold)}
.row.th{background:#14171d;color:#f2d58f;font-weight:700;box-shadow:none;padding-block:15px;animation:none}
.row .price{font-size:1.05rem;color:#805812}
.row .acts{gap:8px;flex-wrap:nowrap}.row .btn{padding:8px 12px;font-size:.78rem}
@media(max-width:800px){
.stats,.steps{grid-template-columns:1fr 1fr}.stats div{border-bottom:1px solid var(--line)}
.row.th{display:none}.row{grid-template-columns:28px 1fr auto;padding:14px 12px}
.row .term{grid-column:2;grid-row:2}.row .price{grid-column:3;grid-row:1/3}
.row .acts{grid-column:1/-1}.row .acts .btn{flex:1 1 auto;text-align:center}.cta{padding:7px 11px}}
@media(max-width:480px){.steps{grid-template-columns:1fr}.brand small{display:none}}
</style>
</head>
<body>
<header><div class="wrap">
<a class="brand" href="#home"><span class="logo">ARAI</span><small>Қаржылық және заңгерлік көмек</small></a>
<button id="menu" aria-label="Мәзір">☰</button>
<nav id="nav">
<a href="#home">Басты бет</a><a href="#about">Біз туралы</a><a href="#catalog">Барлық қызметтер</a><a href="#legal">Заңгерлік көмек</a><a href="#mfo">Графикке қою</a><a href="#faq">Сұрақтар</a><a href="#contact">Байланыс</a>
</nav>
<a class="btn cta wa" href="https://wa.me/77716574345">Кеңес алу</a>
</div></header>

<main>
<div class="hero" id="home">
<svg class="ribbon" viewBox="0 0 1200 500" preserveAspectRatio="none" aria-hidden="true"><path stroke-width="5" d="M-20 430C250 520 420 380 700 450S1100 420 1220 260"/><path stroke-width="1.5" d="M-20 465C260 540 450 410 720 478S1120 450 1220 300"/></svg>
<div class="wrap">
<div>
<h1>Сіздің мәселеңізге тиімді шешім!</h1>
<p><b>ARAI — Қаржылық және заңгерлік көмек.</b> Арест, банкроттық, МҚҰ қарызын графикке қою және жәрдемақы рәсімдеу бойынша кеңес пен құжаттарға көмек.</p>
<div class="acts">
<a class="btn" href="#catalog">Қызметті таңдау</a>
<a class="btn ghost wa" href="https://wa.me/77716574345">WhatsApp-қа жазу</a>
<a class="btn ghost" href="https://instagram.com/arai_aueskhanovna" target="_blank" rel="noopener">Instagram</a>
</div>
</div>
<svg class="scales" viewBox="0 0 320 300" role="img" aria-label="Алтын таразы" fill="none" stroke="#b07f26" stroke-linecap="round">
<path d="M160 45V260M115 275H205M135 260H185" stroke-width="10"/>
<g class="beam">
<path d="M60 62Q160 40 260 62" stroke-width="7"/>
<g class="p1"><path d="M60 62L25 160H95Z" stroke-width="2"/><path d="M20 160Q60 208 100 160Z" fill="#e2b65c" stroke-width="3"/></g>
<g class="p2"><path d="M260 62L225 160H295Z" stroke-width="2"/><path d="M220 160Q260 208 300 160Z" fill="#e2b65c" stroke-width="3"/></g>
</g>
<circle cx="160" cy="45" r="13" fill="#e2b65c" stroke-width="4"/>
</svg>
</div>
</div>

<div class="wrap"><div class="stats">
<div><b data-n="43">43</b>қызмет түрі</div>
<div><b data-n="36">36</b>МҚҰ / КА бойынша график</div>
<div><b data-n="7">7</b>заңгерлік және қаржылық қызмет</div>
<div><b data-n="1">1</b>батырмамен WhatsApp өтініші</div>
</div></div>

<section><div class="wrap">
<h2>Біз қандай көмектесе аламыз?</h2>
<div class="problems" id="problems"></div>
</div></section>

<section class="about" id="about"><div class="wrap">
<h2>Біз туралы</h2>
<p>ARAI қаржылық қиындыққа тап болған адамдарға жағдайын түсінуге және заң аясындағы жолдарды қарастыруға көмектеседі.</p>
<p><b>Заңдық көмек, қаржылық шешімдер, сенімді қолдау.</b> Жылдам қызмет, жеке кеңес және құжаттар бойынша көмек.</p>
<p>Сенің құқықтарың — біздің қолдауымыз!</p>
</div></section>

<section id="catalog"><div class="wrap">
<h2>Барлық қызметтер</h2>
<div class="tools">
<input id="q" type="search" placeholder="Іздеу: арест, банкроттық, Займер…" aria-label="Қызмет іздеу">
<select id="cat" aria-label="Санат"><option value="all">Барлық санат</option><option value="legal">Заңгерлік және қаржылық</option><option value="mfo">МҚҰ / КА графикке қою</option></select>
<select id="sort" aria-label="Сұрыптау"><option value="0">Прайс реті бойынша</option><option value="1">Алдымен арзаны</option><option value="-1">Алдымен қымбаты</option></select>
</div>
<p id="count" aria-live="polite"></p>
<div class="group" id="legal"><h2>Заңгерлік және қаржылық көмек</h2><div class="grid"></div></div>
<div class="group" id="mfo"><h2>МҚҰ / Коллекторлық агенттіктерге графикке қою</h2><div class="grid"></div></div>
<p style="text-align:center;margin-top:24px"><small>Шарттар мен мерзімдер алдын ала нақтыланады. Қызмет нәтижесіне кепілдік берілмейді.</small></p>
</div></section>

<section><div class="wrap">
<h2>Жұмыс қалай жүреді</h2>
<ol class="steps">
<li><h3>Қызметті таңдау</h3><p>Мәселеңізге сәйкес қызметті тауып, сипаттамасын оқисыз.</p></li>
<li><h3>Өтініш жіберу</h3><p>WhatsApp-та дайын тұрған хабарламаны жібересіз.</p></li>
<li><h3>Жағдайды талдау</h3><p>Қажетті құжаттар, баға мен мерзім алдын ала нақтыланады.</p></li>
<li><h3>Құжаттармен жұмыс</h3><p>Келісілген қызмет бойынша заң аясында көмек көрсетіледі.</p></li>
</ol>
</div></section>

<section id="faq"><div class="wrap">
<h2>Жиі қойылатын сұрақтар</h2>
<details><summary>Өтінішті қалай беремін?</summary><p>Қызметті таңдап, «WhatsApp арқылы өтініш беру» батырмасын басыңыз. Дайын хабарлама ашылады, сізге тек «Жіберу» батырмасын басу қалады.</p></details>
<details><summary>Арест міндетті түрде алына ма?</summary><p>Кепілдік берілмейді. Нәтиже аресттің негізіне, құжаттарға және уәкілетті тұлғалардың шешіміне байланысты.</p></details>
<details><summary>Банкроттық немесе төлем кестесі міндетті түрде бекітіле ме?</summary><p>Жоқ. Банкроттық заң талаптарына сай қаралады, ал төлем кестесі туралы шешімді ұйым қабылдайды.</p></details>
<details><summary>Қандай құжаттар қажет?</summary><p>Қызметке байланысты. Әдетте жеке куәлік, қарыз шарты немесе арест туралы хабарлама сұралуы мүмкін. Нақты тізім WhatsApp арқылы айтылады. Құпия сөздер мен SMS кодтарын ешкімге жібермеңіз.</p></details>
<details><summary>Мемлекеттік өтініштерді өзім бере аламын ба?</summary><p>Иә. eGov және enbek.kz арқылы өтініштерді өзіңіз де бере аласыз. Сайттағы баға — біздің кеңес пен құжаттар бойынша көмегіміз үшін.</p></details>
</div></section>
</main>

<footer id="contact"><div class="wrap">
<h2>Байланыс</h2>
<p>Сұрақтарыңыз болса — хабарласыңыз!</p>
<div class="acts">
<a class="btn wa" href="https://wa.me/77716574345">WhatsApp: +7 771 657 4345</a>
<a class="btn ghost" href="tel:+77716574345">Қоңырау шалу</a>
<a class="btn ghost" href="https://instagram.com/arai_aueskhanovna" target="_blank" rel="noopener">@arai_aueskhanovna</a>
</div>
<p>ARAI — Қаржылық және заңгерлік көмек</p>
</div></footer>

<a class="fab wa" href="https://wa.me/77716574345" aria-label="WhatsApp-қа жазу"><svg viewBox="0 0 24 24"><path d="M12 2a10 10 0 0 0-8.600 15L2 22l5.200-1.400A10 10 0 1 0 12 2zm5 14c-.3.8-1.500 1.500-2.300 1.500-2.700.200-7.500-3.800-7.700-7 0-1 .6-2.300 1.400-2.600h.9l1.200 2.800-.8 1.200c.9 1.800 2.300 3.100 4.200 3.900l1-1.200 2.300 1.100z"/></svg></a>
<dialog id="dlg" aria-labelledby="dt"></dialog>

<script>
const $=s=>document.querySelector(s);
const wa=m=>'https://wa.me/77716574345?text='+encodeURIComponent(m);
const hi='Сәлеметсіз бе! ';
const I={
gavel:'M14 4l6 6M11 7l6 6M15 5l-5 5m9-1l-5 5M11 11l-7 7 2 2 7-7M12 21h9',
doc:'M6 3h9l4 4v14H6zM9 9h6M9 13h7M9 17h4',
shield:'M12 3l8 3v5c0 5-4 8-8 10-4-2-8-5-8-10V6zM8 12l3 3 5-6',
bank:'M3 9l9-6 9 6zM5 9v9m5-9v9m4-9v9m5-9v9M3 21h18',
cycle:'M4 9a8 8 0 0 1 14-3l2 2m0-5v5h-5M20 15a8 8 0 0 1-14 3l-2-2m0 5v-5h5M8 10h8M8 13h8M12 13v4',
case:'M3 8h18v12H3zM9 8V4h6v4M3 13h18',
gear:'M12 8a4 4 0 1 0 0 8 4 4 0 0 0 0-8zM12 2v4m0 12v4M2 12h4m12 0h4M5 5l3 3m8 8l3 3M5 19l3-3m8-8l3-3'};
const L=(id,icon,t,ru,p,v,d,who,msg,k)=>({id,cat:'legal',icon,t,ru,p,v,d,who,msg:hi+msg,k});
const S=[
L('court','gavel','Сотқа өткен аресттер','Судебные аресты','20 000 ₸',20000,'Банк шоттарыңызға, карталарыңызға немесе мүлкіңізге сот орындаушысы арест қойса, жағдайыңызды қарастырып, аресттің себебін анықтауға және оны заң аясында шешу жолдары бойынша құжаттармен жұмыс істеуге көмектесеміз.',['Банк картасы бұғатталған адамдарға','Шотындағы ақшасын пайдалана алмай жүргендерге','Сот орындаушысының шектеуіне тап болғандарға'],'Мен сотқа өткен аресттерді шешу қызметі бойынша хабарласып тұрмын. Банк шоттарымда арест бар. Осы мәселе бойынша көмектесе аласыз ба? Қандай құжаттар қажет?','арест карта шот бұғат'),
L('notary','doc','Нотариалдық арест','Нотариальный арест','5 000 ₸',5000,'Нотариустың атқарушылық жазбасы негізінде шектеу қойылса, оны заң аясында даулау немесе шешу жолдары мен тәртібін түсіндіреміз. Даулау мерзімі шектеулі болуы мүмкін, сондықтан кешіктірмей хабарласыңыз.',['Атқарушылық жазба туралы хабарлама алғандарға','Нотариус жазбасы бойынша шоты бұғатталғандарға'],'Мен нотариалдық арест қызметі бойынша хабарласып тұрмын. Нотариустың атқарушылық жазбасына байланысты маған шектеу қойылған. Не істеуге болады?','арест карта шот нотариус'),
L('out','shield','Соттан тыс банкроттық','Внесудебное банкротство','15 000–20 000 ₸',15000,'Бірнеше қарызды өтеуге мүмкіндігіңіз жетпесе, рәсімге қойылатын талаптарды түсіндіріп, жағдайыңызды алдын ала бағалап, қажетті құжаттарды дайындауға көмектесеміз.',['Қарызын ұзақ уақыт төлей алмай жүргендерге','Банкроттық талаптарын білгісі келетіндерге'],'Мен соттан тыс банкроттық қызметіне қызығушылық танытып отырмын. Қызмет бағасы мен рәсімдеу тәртібі туралы толық ақпарат берсеңіз.','банкрот қарыз төлей алмаймын'),
L('in','bank','Сот арқылы банкроттық','Судебное банкротство','50 000 ₸-ден бастап',50000,'Банкроттықты сот тәртібімен қарастыру қажет болса, құжаттарды дайындауға және рәсімнің кезеңдері бойынша көмектесеміз.',['Соттан тыс рәсім талаптарына сай келмейтіндерге','Сот арқылы банкроттықты қарастырып жүргендерге'],'Мен сот арқылы банкроттық қызметі бойынша хабарласып тұрмын. Жағдайымды қарап, қажетті құжаттар мен рәсім кезеңдерін түсіндіріп бере аласыз ба?','банкрот сот қарыз төлей алмаймын'),
L('restore','cycle','Төлем қабілеттілігін қалпына келтіру','Восстановление платежеспособности','100+ ₸',null,'Қарызды бірден өтеу қиын болса, төлем қабілеттілігін қалпына келтіру рәсімін қарастыруға болады. Қаржылық жағдайыңызды талдап, заңнамадағы талаптар мен мүмкіндіктерді түсіндіреміз. Прайстағы баға «100+ ₸», нақты сомасын алдын ала нақтылаңыз.',['Тұрақты табысы бар, бірақ қарызын бірден жаба алмайтындарға'],'Мен төлем қабілеттілігін қалпына келтіру қызметі бойынша хабарласып тұрмын. Нақты бағасы мен шарттарын түсіндіріп берсеңіз.','қарыз төлей алмаймын'),
L('job','case','Жұмыссыздық жәрдемақысы','Пособия безработного','10 000 ₸',10000,'Жұмыссыз ретінде тіркелу және жұмысынан айырылуға байланысты әлеуметтік төлемді алу тәртібі бойынша кеңес беріп, құжаттарды рәсімдеуге көмектесеміз. Төлем алу құқығы әлеуметтік аударымдар мен заң талаптарына байланысты.',['Жұмысынан айырылған адамдарға','Жұмыссыз ретінде тіркелгісі келетіндерге'],'Мен жұмыссыздық жәрдемақысын рәсімдеуге көмек бойынша хабарласып тұрмын. Маған қандай құжаттар қажет?','жәрдемақы жұмыс'),
L('opt','gear','Оптимизация','Оптимизация','8 000 ₸',8000,'Қаржылық міндеттемелеріңізді талдап, төлем жүктемесін реттеу және қолжетімді заңды шешімдерді қарастыру бойынша көмектесеміз.',['Бірнеше төлемі қатар келіп, жүктемесі ауырлағандарға'],'Мен оптимизация қызметі бойынша хабарласып тұрмын. Төлем жүктемемді реттеуге қандай жолдар бар?','қарыз төлем')];
'Акредит,1–3,15;Финдом,1–3,15;Кешби,1–3,15;Вивус,1–2,15;Займер,1–4,10;Ел қазына,1–2,15;Монейплюс,1–2,15;Тенгеда,1–2,15;Жимоней,1–2,15;Быстрый займ,1–2,15;Тенго Коке,1–2,13;Турбомоней,1–2,15;Quick Money,2–3,13;Максмоней,2–4,20;Деньги маркет,8–10,12;Кредит плюс,2–4,20;Финскредит,2–4,20;Займби,2–4,20;365 МФО,2–3,20;Тенгебай,6–8,12;Селфи кредит,3–5,18;Уан кредит,2–3,20;Неокредит,3–5,18;Экспресс займ,10–15,15;Қарыззайм,6–8,12;Тачзайм,6–8,12;Комекфинанс,1–2,15;Мегакредит,6–8,12;Каз труст,8–10,12;Квику,8–10,13;Би кредит,1–2,20;Экомоней,1–3,20;Эксперт плюс,,10;Монейман,3–5,13;Кенго,3–5,13;Дом кредитов,2–3,12'
.split(';').forEach((r,i)=>{
const[n,d,c]=r.split(',');
S.push({id:'m'+i,cat:'mfo',n:i+1,t:n,ru:'Графикке қою',p:c+' 000 ₸'+(d?'':'-ден'),v:c*1000,term:d?d+' күн':'Мерзімі нақтыланады',
d:`Егер ${n} ұйымында өтелмеген қарызыңыз болса және оны бірден төлеу қиын болса, төлем кестесін жасау немесе қарызды қайта құрылымдау мүмкіндігін қарастыруға көмектесеміз. Кестені бекіту туралы шешімді ұйым қабылдайды.`,
who:[`${n} алдындағы қарызын бөліп төлегісі келетіндерге`,'Төлем мерзімі өтіп кеткендерге'],
msg:`${hi}Мен ${n} ұйымындағы қарызымды графикке қою қызметі бойынша хабарласып тұрмын. Қызметті қалай рәсімдей аламын?`,
k:'график мқұ мфо коллектор қарыз бөліп'+(n==='Экомоней'?' экономей':'')})});

const link=s=>`<a class="btn" href="${wa(s.msg)}" target="_blank" rel="noopener">WhatsApp арқылы өтініш беру</a>`;
const th='<div class="row th"><span>№</span><span>МФО атауы</span><span>Графикке шығу мерзімі</span><span>Бағасы</span><span>Өтініш</span></div>';
const row=s=>`<div class="row"><span>${s.n}</span><b>${s.t}</b><small class="term">${s.term}</small><span class="price">${s.p}</span><div class="acts"><button class="btn ghost" data-id="${s.id}">Толық</button>${link(s)}</div></div>`;
const card=(s,i)=>s.cat==='mfo'?row(s):`<article class="card" style="animation-delay:${Math.min(i,8)*60}ms">
<div class="ico">${s.icon?`<svg viewBox="0 0 24 24"><path d="${I[s.icon]}"/></svg>`:s.n}</div>
<h3>${s.t}</h3><small>${s.ru}</small>
<div class="meta"><span class="price">${s.p}</span>${s.term?`<small>${s.term}</small>`:''}${s.v===null?'<small>нақтылау қажет</small>':''}</div>
<button class="btn ghost" data-id="${s.id}">Толық ақпарат</button>${link(s)}</article>`;

let pick=null;
function render(){
const q=$('#q').value.trim().toLowerCase(),c=$('#cat').value,o=+$('#sort').value;
const list=S.filter(s=>(c==='all'||s.cat===c)&&(!pick||pick.includes(s.id))&&`${s.t} ${s.ru} ${s.k}`.toLowerCase().includes(q));
if(o)list.sort((a,b)=>a.v===null?1:b.v===null?-1:(a.v-b.v)*o);
['legal','mfo'].forEach(g=>{const x=list.filter(s=>s.cat===g);$('#'+g).hidden=!x.length;$(`#${g} .grid`).innerHTML=(g==='mfo'?th:'')+x.map(card).join('')});
$('#count').innerHTML=list.length?`Көрсетілген қызмет саны: ${list.length} / ${S.length}`:'Ештеңе табылмады. Басқа сөзбен іздеп көріңіз.';
if(list.length<S.length)$('#count').innerHTML+=' <button class="btn ghost" id="reset">Барлығын көрсету</button>';
}
const clear=()=>{pick=null;$('#q').value='';$('#cat').value='all'};
$('#q').oninput=$('#cat').onchange=()=>{pick=null;render()};
$('#sort').onchange=render;

const P=[['Банк картама немесе шотыма арест қойылды',['court','notary']],
['МҚҰ қарызын төлеуге мүмкіндігім жоқ',['out','in','restore','opt']],
['Қарызымды бөліп төлеу графигіне қойғым келеді','mfo'],
['Банкроттық рәсімі туралы білгім келеді',['out','in']],
['Жұмыссыздық жәрдемақысын рәсімдегім келеді',['job']]];
$('#problems').innerHTML=P.map((p,i)=>`<button data-p="${i}"><span>${p[0]}</span><span aria-hidden="true">›</span></button>`).join('');

document.addEventListener('click',e=>{
const b=e.target.closest('button,a,dialog');
if(e.target.closest('nav a'))$('#nav').classList.remove('open');
if(!b)return;
if(b.id==='menu')$('#nav').classList.toggle('open');
if(b.id==='reset'){clear();render()}
if(b.dataset.p){clear();const v=P[b.dataset.p][1];if(v==='mfo')$('#cat').value='mfo';else pick=v;render();$('#catalog').scrollIntoView()}
if(b.matches('a[href^="#legal"],a[href^="#mfo"],a[href="#catalog"]')){clear();render()}
if(b.dataset.id){const s=S.find(x=>x.id===b.dataset.id);
$('#dlg').innerHTML=`<button class="x" aria-label="Жабу">×</button><h3 id="dt">${s.t}${s.cat==='mfo'?' — графикке қою':''}</h3><p>${s.d}</p><b>Кімдерге арналған:</b><ul>${s.who.map(w=>`<li>${w}</li>`).join('')}</ul><p>Қызмет бағасы: <span class="price">${s.p}</span></p>${s.term?`<p>Мерзімі: ${s.term}</p>`:''}<p><small>Нәтижеге кепілдік берілмейді. Шарттар алдын ала нақтыланады.</small></p>${link(s)}`;
$('#dlg').showModal()}
if(b.matches('.x')||e.target===$('#dlg'))$('#dlg').close();
});
document.querySelectorAll('.wa').forEach(a=>{a.href=wa(hi+'ARAI сайты арқылы хабарласып тұрмын. Қызметтеріңіз бойынша кеңес алғым келеді.');a.target='_blank';a.rel='noopener'});
render();
const up=new IntersectionObserver(es=>es.forEach(e=>{if(!e.isIntersecting)return;up.unobserve(e.target);
const el=e.target,n=+el.dataset.n,t0=performance.now(),f=t=>{const k=Math.max(0,Math.min(1,(t-t0)/1200));el.textContent=Math.round(n*k);if(k<1)requestAnimationFrame(f)};requestAnimationFrame(f)}));
document.querySelectorAll('[data-n]').forEach(e=>up.observe(e));
</script>
</body>
</html>
