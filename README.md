[index.html](https://github.com/user-attachments/files/36692362/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Рацион юного фигуриста</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Rubik:wght@600;800&family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#eef7ff;--ink:#0b1d3a;--card:#fff;--line:#cfe3f7;--mut:#4a5d7a;--deep:#0b3d91;--pink:#ff3d8b;--yel:#ffd23f;--cy:#29c5f6;--pinkt:#ffe3ee;--chip:#e3f1ff}
:root.dark{color-scheme:dark;--bg:#06162f;--ink:#eaf3ff;--card:#0d2550;--line:#22437a;--mut:#a5bbdc;--deep:#071f4d;--pinkt:#43163a;--chip:#173566}
@media(prefers-color-scheme:dark){:root:not(.light){color-scheme:dark;--bg:#06162f;--ink:#eaf3ff;--card:#0d2550;--line:#22437a;--mut:#a5bbdc;--deep:#071f4d;--pinkt:#43163a;--chip:#173566}}
*{box-sizing:border-box;min-width:0}
html{scroll-padding-top:72px;-webkit-text-size-adjust:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Nunito,-apple-system,Roboto,"Segoe UI",Arial,sans-serif;overflow-x:hidden}
button{-webkit-tap-highlight-color:transparent;touch-action:manipulation}
@media(max-width:600px){#rink{max-height:250px}.kcal{font-size:56px}.when{font-size:26px}}
h1,h2,h3,h4{font-family:Rubik,Nunito,system-ui,sans-serif;line-height:1.05;margin:0}
h1{font-size:clamp(32px,5vw,52px);font-weight:800}
h2{font-size:clamp(26px,3.4vw,38px);font-weight:800}
.band{padding-block:clamp(24px,4vw,56px);padding-left:max(5vw,16px);padding-right:max(5vw,16px)}
.wrap{max-width:1240px;margin:0 auto}
button{font-family:inherit;cursor:pointer}
button:focus-visible{outline:3px solid var(--cy);outline-offset:2px}

.hero{background:var(--deep);color:#fff}
.top{display:flex;flex-wrap:wrap;gap:12px 24px;align-items:end;justify-content:space-between}
.top p{margin:8px 0 0;color:#cfe3ff;max-width:60ch}
.days{display:flex;gap:8px;overflow-x:auto;padding:20px 0 6px}
.days button{flex:none;min-width:66px;min-height:60px;border-radius:16px;border:2px solid rgba(255,255,255,.28);background:transparent;color:#fff;font:800 19px Rubik,sans-serif;display:grid;place-items:center;padding:6px 10px;line-height:1.1}
.days button small{font:700 13px Nunito,sans-serif;opacity:.85}
.days button[aria-pressed=true]{background:var(--yel);color:#0b1d3a;border-color:var(--yel)}
.stage{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.1fr);gap:clamp(16px,3vw,44px);align-items:center;margin-top:12px}
@media(max-width:760px){.stage{grid-template-columns:minmax(0,1fr)}}
#rink{width:100%;height:auto;max-height:400px;display:block}
.ring ellipse{fill:none;stroke:rgba(255,255,255,.18);stroke-width:6}
.ring path{fill:none;stroke:rgba(255,255,255,.3);stroke-width:7;stroke-linecap:round}
.ring text{fill:rgba(255,255,255,.55);font:800 14px Rubik,sans-serif}
.ring.on.c1 ellipse,.ring.on.c1 path{stroke:var(--pink)}
.ring.on.c2 ellipse,.ring.on.c2 path{stroke:var(--yel)}
.ring.on.c3 ellipse,.ring.on.c3 path{stroke:var(--cy)}
.ring.on ellipse{opacity:.5}
.ring.on text{fill:#fff}
.lab1{font:700 15px Nunito,sans-serif;color:#cfe3ff}
.kcal{font:800 clamp(56px,9vw,96px)/1 Rubik,sans-serif;margin-top:4px}
.kcal span{font-size:.28em;font-weight:600;margin-left:8px}
.status{display:inline-block;margin:12px 0 18px;padding:8px 16px;border-radius:999px;font-weight:800;background:var(--yel);color:#0b1d3a}
.status.low{background:#fff;color:#0b3d91}
.status.high{background:var(--pink);color:#fff}
.mac{display:grid;gap:14px}
.mrow{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:4px 12px;align-items:end}
.mrow b{font-size:17px}
.mrow small{display:block;color:#cfe3ff;font-size:13px}
.mrow .v{font:800 20px Rubik,sans-serif;text-align:right}
.mrow .v small{font:700 13px Nunito,sans-serif}
.bar{grid-column:1/-1;height:14px;border-radius:99px;background:rgba(255,255,255,.14);position:relative;overflow:hidden}
.zone{position:absolute;top:0;bottom:0;background:rgba(255,255,255,.3)}
.fill{position:absolute;left:0;top:0;bottom:0;border-radius:99px;transition:width .35s}
.acts{display:flex;flex-wrap:wrap;gap:10px;margin-top:22px;align-items:center}
.big{min-height:48px;padding:0 20px;border-radius:14px;border:0;font-weight:800;font-size:16px;background:var(--pink);color:#fff;box-shadow:0 4px 0 #b8195a}
.big:active{transform:translateY(2px);box-shadow:0 2px 0 #b8195a}
.ghost{min-height:48px;padding:0 16px;border-radius:14px;border:2px solid rgba(255,255,255,.35);background:transparent;color:#fff;font-weight:800;font-size:15px}
.seg{display:inline-flex;background:rgba(255,255,255,.12);border-radius:14px;padding:4px;gap:4px}
.seg button{min-height:44px;padding:0 14px;border:0;border-radius:10px;background:transparent;color:#fff;font-weight:800;font-size:15px}
.seg button[aria-pressed=true]{background:#fff;color:#0b3d91}

.menuhead{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:end;gap:8px 20px;margin-bottom:8px}
.menuhead p{margin:0;color:var(--mut)}
.meal{display:grid;grid-template-columns:170px minmax(0,1fr);gap:14px 28px;padding:26px 0;border-top:2px solid var(--line)}
@media(max-width:720px){.meal{grid-template-columns:minmax(0,1fr)}}
.when{font:800 30px Rubik,sans-serif;color:var(--pink);line-height:1}
.meal h3{font-size:23px;margin-top:6px}
.hint{color:var(--mut);font-size:14px;margin:6px 0 12px}
.eat{min-height:44px;border-radius:12px;border:2px solid var(--line);background:var(--card);color:var(--ink);font-weight:800;font-size:15px;padding:0 14px}
.eat[aria-pressed=true]{background:var(--yel);border-color:var(--yel);color:#0b1d3a}
.opts{display:grid;grid-template-columns:1fr;grid-template-columns:repeat(auto-fill,minmax(min(100%,200px),1fr));grid-gap:10px;gap:10px}
.opt{text-align:left;border:2px solid var(--line);background:var(--card);color:var(--ink);border-radius:16px;padding:12px 14px;font:inherit;display:grid;gap:6px;align-content:start;min-height:100px;transition:transform .15s}
.opt:hover{transform:translateY(-2px)}
.opt b{font-size:16px;line-height:1.25}
.opt .k{font:800 15px Rubik,sans-serif;color:var(--pink)}
.opt[aria-checked=true]{border-color:var(--pink);background:var(--pinkt);box-shadow:0 4px 0 var(--pink)}
.tags{display:flex;flex-wrap:wrap;gap:6px}
.tag{font-size:13px;font-weight:700;padding:2px 9px;border-radius:99px;background:var(--chip)}
.tag.easy{background:var(--yel);color:#0b1d3a}
.rec{margin-top:14px;background:var(--card);border-radius:18px;padding:16px 18px;border:2px dashed var(--line);display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.3fr);gap:16px 24px}
@media(max-width:720px){.rec{grid-template-columns:minmax(0,1fr)}}
.rec h4{margin:0 0 10px;font-size:17px}
.ing{display:flex;flex-wrap:wrap;gap:6px;padding:0;margin:0;list-style:none}
.ing li{padding:4px 10px;border-radius:10px;background:var(--bg);font-size:14px}
.rec ol{margin:0;padding-left:22px}
.rec ol li{margin-bottom:4px}
.mini{display:flex;flex-wrap:wrap;gap:6px 14px;margin-top:12px;font-size:14px;font-weight:700}
.mini i{display:inline-block;width:11px;height:11px;border-radius:3px;margin-right:5px;vertical-align:-1px}

.shop{background:var(--yel);color:#0b1d3a}
.shophead{display:flex;flex-wrap:wrap;gap:12px 20px;justify-content:space-between;align-items:end;margin-bottom:18px}
.shophead p{margin:6px 0 0}
.shop .seg{background:rgba(11,29,58,.1)}
.shop .seg button{color:#0b1d3a}
.shop .seg button[aria-pressed=true]{background:#0b1d3a;color:#fff}
.dark{min-height:48px;padding:0 18px;border-radius:14px;border:0;background:#0b1d3a;color:#fff;font-weight:800;font-size:15px}
.list{columns:3 230px;column-gap:32px;margin:0;padding:0;list-style:none}
.list li{break-inside:avoid;display:flex;justify-content:space-between;gap:10px;padding:8px 0;border-bottom:1px solid rgba(11,29,58,.2);font-weight:600}
.list li span:last-child{font-weight:800;white-space:nowrap}

.rules{display:grid;grid-template-columns:1fr;grid-template-columns:repeat(auto-fit,minmax(min(100%,220px),1fr));grid-gap:14px;gap:14px;margin-top:20px}
.rule{display:block;background:#fff;color:#0b1d3a;border-radius:18px;padding:16px 18px;border:2px solid #cfe3f7;height:auto;overflow:visible}
.rule h3{display:block;font-size:19px;line-height:1.2;margin:0 0 8px;color:#0b1d3a;opacity:1;visibility:visible}
.rule .dot{display:inline-block;width:14px;height:14px;border-radius:50%;margin-right:8px;vertical-align:middle}
.rule p{display:block;margin:0;font-size:16px;line-height:1.45;color:#4a5d7a;opacity:1;visibility:visible}
:root.dark .rule{background:#0d2550;color:#eaf3ff;border-color:#22437a}:root.dark .rule h3{color:#eaf3ff}:root.dark .rule p{color:#a5bbdc}
@media(prefers-color-scheme:dark){:root:not(.light) .rule{background:#0d2550;color:#eaf3ff;border-color:#22437a}:root:not(.light) .rule h3{color:#eaf3ff}:root:not(.light) .rule p{color:#a5bbdc}}
.note{color:var(--mut);font-size:14px;margin-top:22px;max-width:75ch}
.sum{display:flex;align-items:center;gap:16px;margin-bottom:16px;background:var(--card);border:2px solid var(--line);border-radius:18px;padding:12px 16px}
.sum b{font:800 24px Rubik,sans-serif;color:var(--pink)}
.sum p{margin:2px 0 0;font-weight:700}
.sum .gv{display:block;color:var(--mut);font-size:13px;margin-top:2px}
.plate{flex:none;width:80px;height:80px;border-radius:50%;background:conic-gradient(var(--yel) 0 25%,var(--pink) 25% 50%,#3ccf6e 50% 100%);border:7px solid #fff;box-shadow:0 0 0 2px var(--line)}
.part{margin-bottom:14px}
.plab{font:800 16px Rubik,sans-serif;margin-bottom:8px;display:flex;align-items:center;gap:8px}
.plab i{width:13px;height:13px;border-radius:50%;display:inline-block}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{min-height:44px;border:2px solid var(--line);background:var(--card);color:var(--ink);border-radius:14px;padding:6px 12px;font:700 15px Nunito,sans-serif;display:grid;text-align:left;line-height:1.25}
.chip small{font-weight:600;font-size:13px;color:var(--mut)}
.chip[aria-checked=true]{border-color:var(--pink);background:var(--pinkt);box-shadow:0 3px 0 var(--pink)}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>

<header class="band hero">
 <div class="wrap">
  <div class="top">
   <div>
    <h1>Моё меню чемпиона</h1>
    <p>Выбирай блюдо на каждый приём пищи, а обед и ужин собирай из частей: гарнир, основное блюдо и овощи. Если всё собрано правильно, загорятся все три кольца прыжка.</p>
   </div>
  </div>
  <nav class="days" id="days" aria-label="Дни недели"></nav>

  <div class="stage">
   <svg id="rink" viewBox="0 0 360 300" role="img" aria-label="Фигурист в прыжке: каждое горящее кольцо — один оборот">
    <defs>
     <linearGradient id="ice" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#eaf9ff"/><stop offset="1" stop-color="#8fd3ff"/></linearGradient>
     <radialGradient id="glow" cx=".5" cy=".5" r=".5"><stop offset="0" stop-color="#2a6fd6"/><stop offset="1" stop-color="#2a6fd6" stop-opacity="0"/></radialGradient>
     <linearGradient id="suit" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#ff5a9d"/><stop offset="1" stop-color="#d9266e"/></linearGradient>
    </defs>
    <circle cx="180" cy="140" r="135" fill="url(#glow)"/>
    <path d="M28 262 Q180 -20 332 262" fill="none" stroke="#fff" stroke-opacity=".35" stroke-width="2" stroke-dasharray="6 8"/>
    <ellipse cx="180" cy="266" rx="178" ry="32" fill="url(#ice)"/>
    <path d="M40 270 Q120 258 200 272 M150 280 Q230 268 320 276" fill="none" stroke="#fff" stroke-width="2" stroke-opacity=".8"/>
    <ellipse cx="180" cy="262" rx="30" ry="6" fill="#0b3d91" opacity=".3"/>
    <g class="ring c1" id="g1"><ellipse cx="180" cy="186" rx="62" ry="15"/></g>
    <g class="ring c2" id="g2"><ellipse cx="180" cy="152" rx="62" ry="15"/></g>
    <g class="ring c3" id="g3"><ellipse cx="180" cy="118" rx="62" ry="15"/></g>
    <!-- skater -->
    <rect x="175" y="86" width="10" height="10" rx="3" fill="#f2c2a6"/>
    <path d="M165 72 Q166 52 180 53 Q194 52 195 72Z" fill="#4a2a1a"/>
    <circle cx="180" cy="48" r="8" fill="#4a2a1a"/>
    <circle cx="180" cy="74" r="14" fill="#f7cfb6"/>
    <path d="M166 74 Q168 60 180 61 Q192 60 194 74 Q187 66 180 67 Q173 66 166 74Z" fill="#4a2a1a"/>
    <path d="M165 96 Q180 88 195 96 L191 156 Q180 162 169 156Z" fill="url(#suit)"/>
    <path d="M168 104 L196 112 L194 120 L166 112Z" fill="#c21d61"/>
    <path d="M192 104 L164 112 L166 120 L194 112Z" fill="#e8337c"/>
    <circle cx="163" cy="115" r="5" fill="#f2c2a6"/><circle cx="197" cy="115" r="5" fill="#f2c2a6"/>
    <path d="M170 156 L174 226 L181 226 L180 158Z" fill="#f0b9a0"/>
    <path d="M180 158 L182 226 L189 226 L190 156Z" fill="#e6ab92"/>
    <rect x="170" y="222" width="22" height="14" rx="5" fill="#fff" stroke="#c9d6e8"/>
    <path d="M166 241 L198 241" stroke="#a8b6c8" stroke-width="3" stroke-linecap="round"/>
    <path d="M170 236 L170 241 M192 236 L192 241" stroke="#a8b6c8" stroke-width="2"/>
    <!-- front halves of rings -->
    <g class="ring c1" id="f1"><path d="M118 186 A62 15 0 0 0 242 186"/><text x="250" y="191">1 оборот</text></g>
    <g class="ring c2" id="f2"><path d="M118 152 A62 15 0 0 0 242 152"/><text x="250" y="157">2 оборота</text></g>
    <g class="ring c3" id="f3"><path d="M118 118 A62 15 0 0 0 242 118"/><text x="250" y="123">3 оборота</text></g>
    <path d="M70 70 l4 10 10 4 -10 4 -4 10 -4 -10 -10 -4 10 -4z" fill="#ffd23f"/>
    <path d="M296 54 l3 7 7 3 -7 3 -3 7 -3 -7 -7 -3 7 -3z" fill="#fff"/>
    <path d="M52 170 l2 5 5 2 -5 2 -2 5 -2 -5 -5 -2 5 -2z" fill="#fff" opacity=".8"/>
   </svg>

   <div>
    <div class="lab1" id="dlabel">Понедельник · тренировка</div>
    <div class="kcal" id="kc">0<span>ккал</span></div>
    <div class="lab1" id="goal">Цель: 2200–2300 ккал</div>
    <div class="status" id="st">…</div>
    <div class="mac" id="mac"></div>
    <div class="acts">
     <button class="big" id="auto">Собрать день за меня</button>
     <div class="seg" role="group" aria-label="Тип дня">
      <button id="tTrain" data-type="train">Тренировка</button>
      <button id="tRest" data-type="rest">Выходной</button>
     </div>
    </div>
    <div class="lab1" id="eatc" style="margin-top:14px"></div>
   </div>
  </div>
 </div>
</header>

<section class="band" style="padding-bottom:0">
 <div class="wrap">
  <h2>Правила чемпиона</h2>
  <div class="rules">
   <div class="rule"><h3><span class="dot" style="background:#ff3d8b"></span>Перекус перед льдом</h3><p>Без топлива тройной не докрутить, а ноги устают быстрее. Ешь за 60–90 минут до льда.</p></div>
   <div class="rule"><h3><span class="dot" style="background:#29c5f6"></span>Вода глотками</h3><p>400–600 мл за тренировку, понемногу в каждом перерыве.</p></div>
   <div class="rule"><h3><span class="dot" style="background:#ffd23f"></span>После тренировки — сразу</h3><p>В первые 30 минут мышцы восстанавливаются лучше всего.</p></div>
   <div class="rule"><h3><span class="dot" style="background:#29c5f6"></span>Сладкое — утром</h3><p>Одна сладость после завтрака. Днём и вечером — фрукты и вода вместо конфет и сока.</p></div>
   <div class="rule"><h3><span class="dot" style="background:#ff3d8b"></span>Овощей — сколько хочешь</h3><p>Если хочется есть, добавляй огурцы, помидоры, морковку к любому блюду.</p></div>
  </div>
 </div>
</section>

<main class="band">
 <div class="wrap">
  <div class="menuhead">
   <h2 id="mtitle">Меню на понедельник</h2>
   <p>Нажми на блюдо, чтобы выбрать его. Внизу появится рецепт.</p>
  </div>
  <div id="meals"></div>
 </div>
</main>

<section class="band shop">
 <div class="wrap">
  <div class="shophead">
   <div>
    <h2>Список покупок</h2>
    <p id="shopsub">Собирается сам из выбранных блюд. Количества примерные, в сыром виде.</p>
   </div>
   <div class="acts" style="margin:0">
    <div class="seg" role="group" aria-label="Период списка">
     <button id="sWeek" data-shop="week">На неделю</button>
     <button id="sDay" data-shop="day">На этот день</button>
    </div>
    <button class="dark" id="copy">Скопировать список</button>
   </div>
  </div>
  <ul class="list" id="list"></ul>
 </div>
</section>

<section class="band">
 <div class="wrap">
  <p class="note" style="margin-top:0">Калорийность примерная (±10%). Нормы рассчитаны на вес 35 кг: так вес держится на месте, пока ребёнок растёт. Перед тем как менять питание, покажите меню спортивному врачу.</p>
 </div>
</section>

<script>
{
const DAYS=['Понедельник','Вторник','Среда','Четверг','Пятница','Суббота','Воскресенье'];
const SH=['Пн','Вт','Ср','Чт','Пт','Сб','Вс'];
const ACC=['понедельник','вторник','среду','четверг','пятницу','субботу','воскресенье'];
const SLOTS={
 train:[['zav','7:00','Завтрак','Главный завтрак: без него на лёд нельзя'],['sl','7:20','Сладость','Сладость или сухофрукты с орехами после завтрака, 100–150 ккал'],['z2','10:30','Второй завтрак','Перекус в школе'],['ob','13:00','Обед','Собери: суп, гарнир, основное и овощи. За 2 часа до льда'],['pre','14:00','Перед льдом','За 60–90 минут: лёгкое и быстрое'],['brk','16:00','В перерыве','Между льдом и ОФП, запить водой'],['aft','18:15','После тренировки','В первые 30 минут: восстановление'],['uzh','19:30','Ужин','Собери: гарнир, основное и овощи'],['son','21:00','Перед сном','Кисломолочное — для крепких костей']],
 rest:[['zav','9:00','Завтрак','Можно не торопиться'],['sl','9:20','Сладость','Сладость или сухофрукты с орехами после завтрака, 100–150 ккал'],['z2','11:30','Второй завтрак','Небольшой перекус'],['ob','14:00','Обед','Собери: суп, гарнир, основное и овощи'],['pol','16:30','Полдник','Что-то белковое и фрукт'],['uzh','19:00','Ужин','Собери: гарнир, основное и овощи'],['son','21:00','Перед сном','Кисломолочное — для крепких костей']]
};
const T={train:{k:[2200,2300],b:[90,120],z:[60,75],u:[290,330]},rest:{k:[1800,1950],b:[85,115],z:[55,70],u:[220,260]}};
// Конструктор обеда и ужина: [название, порция, ед., ккал, Б, Ж, У, продукты (сырые), как готовить]
const PL={sup:'Суп',gar:'Гарнир',dish:'Основное блюдо',veg:'Овощи и салат'};
const PC={sup:'var(--cy)',gar:'var(--yel)',dish:'var(--pink)',veg:'#3ccf6e'};
const P={
sup:[
 ['Куриный суп с вермишелью',250,'мл',100,5.5,3.5,11.5,'Куриное филе:30:г|Вермишель:15:г|Картофель:50:г|Морковь:20:г','Свари бульон с кусочком курицы, картошкой и морковью, в конце добавь вермишель на 5 минут'],
 ['Борщ со сметаной',250,'мл',122,3.1,6,13.9,'Свёкла:50:г|Капуста:50:г|Картофель:40:г|Морковь:20:г|Сметана 10%:10:г','Свёклу, капусту, картошку и морковь вари в бульоне 40 минут, подавай со сметаной'],
 ['Щи со сметаной',250,'мл',107,2.8,6,10.4,'Капуста:80:г|Картофель:50:г|Морковь:20:г|Сметана 10%:10:г','Капусту и картошку вари в бульоне 30 минут, подавай со сметаной'],
 ['Уха',250,'мл',90,7.5,2.5,9.5,'Рыба (филе):50:г|Картофель:50:г|Морковь:20:г','Рыбу, картошку и морковь вари 20 минут, добавь зелень'],
 ['Без супа',0,'',0,0,0,0,'','']
],
gar:[
 ['Рис',150,'г',207,3.3,4.9,37.4,'Рис:50:г|Масло сливочное:5:г','Промой рис и вари 15–18 минут: 1 часть крупы на 2 части воды, добавь масло'],
 ['Гречка',150,'г',202,6.3,5.8,32,'Гречка:50:г|Масло сливочное:5:г','Вари гречку 15 минут: 1 часть крупы на 2 части воды, добавь масло'],
 ['Булгур',150,'г',170,4.7,4.4,27.9,'Булгур:40:г|Масло сливочное:5:г','Залей булгур кипятком 1:2 и вари 10–12 минут под крышкой, добавь масло'],
 ['Картофель отварной',180,'г',185,3.6,4.8,29.3,'Картофель:190:г|Масло сливочное:5:г','Очисти картошку, вари 20 минут, слей воду и добавь масло'],
 ['Картофельное пюре',200,'г',186,4,6.6,27.6,'Картофель:210:г|Молоко 2,5%:40:мл|Масло сливочное:5:г','Отвари картошку и разомни с горячим молоком и маслом'],
 ['Чечевица',150,'г',211,13.5,4.7,30.2,'Чечевица:60:г|Масло сливочное:5:г','Промой чечевицу: красную вари 15 минут, зелёную 25 минут, добавь масло'],
 ['Макароны',150,'г',203,5.3,4.7,34.8,'Макароны:50:г|Масло сливочное:5:г','Вари макароны в подсоленной воде по времени на пачке, добавь масло']
],
dish:[
 ['Куриное филе запечённое',90,'г',136,27,3.2,0,'Куриное филе:120:г','Посоли куриное филе и запекай в фольге 20–25 минут при 190°'],
 ['Котлета куриная',100,'г',172,18,8,7,'Куриный фарш:90:г|Хлеб ржаной:10:г','Смешай фарш с размоченным хлебом, слепи котлету и запекай 20 минут при 190°'],
 ['Котлета говяжья',100,'г',196,16,12,6,'Говяжий фарш:90:г|Хлеб ржаной:10:г','Смешай фарш с размоченным хлебом, слепи котлету и запекай 25 минут при 190°'],
 ['Белая рыба запечённая',120,'г',120,27.6,1.1,0,'Рыба (филе):160:г','Треску или минтай посоли, сбрызни лимоном и запекай 15–20 минут при 190°'],
 ['Горбуша запечённая',90,'г',152,19.8,8.1,0,'Красная рыба (филе):120:г','Посоли горбушу и запекай в фольге 15–20 минут при 190°'],
 ['Индейка тушёная',100,'г',124,22,4,0,'Индейка:140:г','Нарежь индейку кусочками и туши с водой под крышкой 25 минут'],
 ['Говядина тушёная',70,'г',133,17.5,7,0,'Говядина:100:г','Нарежь говядину кусочками и туши под крышкой 1 час'],
 ['Печень тушёная',80,'г',124,16,5.6,2.4,'Печень говяжья:100:г','Нарежь печень полосками и туши с морковью 15 минут'],
 ['Омлет из 2 яиц',130,'г',190,14.9,13.5,2.2,'Яйца:2:шт|Молоко 2,5%:30:мл','Взбей яйца с молоком и готовь под крышкой на маленьком огне 7 минут']
],
veg:[
 ['Огурец и помидор с маслом',125,'г',63,0.9,5.1,3.5,'Огурцы:60:г|Помидоры:60:г|Масло растительное:5:г','Нарежь огурец и помидор, заправь маслом'],
 ['Салат из капусты',100,'г',71,1.4,5.1,5,'Капуста:80:г|Морковь:15:г|Масло растительное:5:г','Тонко нашинкуй капусту, добавь тёртую морковь и масло'],
 ['Винегрет',100,'г',76,1.6,4.6,7.8,'Свёкла:40:г|Морковь:20:г|Картофель:20:г|Масло растительное:5:г','Нарежь варёные свёклу, морковь и картошку кубиками, заправь маслом'],
 ['Свёкла с маслом',100,'г',93,1.7,5,10.3,'Свёкла:100:г|Масло растительное:5:г','Натри варёную свёклу и заправь маслом'],
 ['Морковь тёртая',100,'г',78,1.2,5.1,6.6,'Морковь:100:г|Масло растительное:5:г','Натри морковь и заправь маслом'],
 ['Тушёные овощи',150,'г',77,1.8,3.8,9,'Кабачки:100:г|Морковь:50:г|Масло растительное:3:г','Нарежь кабачок и морковь, туши под крышкой 10 минут'],
 ['Свежие овощи без масла',150,'г',27,1.2,0.2,5,'Огурцы:80:г|Помидоры:70:г','Нарежь огурец и помидор дольками']
]
};
const COMP={
 ob:{parts:['sup','gar','dish','veg'],f:{gar:0.9},add:['Хлеб ржаной 30 г, вода или чай без сахара',60,2,0.4,12,'Хлеб ржаной:30:г']},
 uzh:{parts:['gar','dish','veg'],f:{gar:0.7},add:['Хлеб ржаной 30 г',60,2,0.4,12,'Хлеб ржаной:30:г']}
};
const DEF={ob:{sup:0,gar:1,dish:0,veg:0},uzh:{gar:0,dish:3,veg:2}};
// [название, ккал, Б, Ж, У, минут, нужен взрослый у плиты, продукты, шаги]
const M={
zav:[
 ['Овсянка с бананом и сыром',447,16.5,17,57.2,10,1,'Овсяные хлопья:50:г|Молоко 2,5%:200:мл|Бананы:80:г|Масло сливочное:5:г|Сыр:15:г','Вскипяти молоко и всыпь хлопья|Вари 5 минут, помешивая|Сверху положи кружочки банана и масло|Сыр — отдельным ломтиком'],
 ['Гречка на молоке с яйцом',460,21.7,17.5,53.9,20,1,'Гречка:50:г|Молоко 2,5%:200:мл|Яйца:1:шт|Масло сливочное:5:г|Хлеб цельнозерновой:30:г','Свари гречку в воде: 1 часть крупы на 2 части воды, 15 минут|Залей горячим молоком, добавь масло|Яйцо вари 8 минут после закипания|Хлеб — к каше'],
 ['Сырники со сметаной и ягодами',411,26.1,16,40.1,30,1,'Творог 5%:120:г|Яйца:1:шт|Мука:20:г|Сметана 10%:20:г|Ягоды:50:г|Хлеб цельнозерновой:30:г|Масло сливочное:5:г','Разомни творог с яйцом и мукой|Слепи 4 сырника|Запекай 20 минут при 180°|Подавай со сметаной и ягодами, хлеб — с маслом'],
 ['Омлет с помидором и тостами',418,21.6,15.7,46.4,15,1,'Яйца:2:шт|Молоко 2,5%:30:мл|Помидоры:100:г|Хлеб цельнозерновой:60:г|Яблоки:150:г','Взбей яйца с молоком вилкой|Готовь под крышкой на маленьком огне 7 минут|Подсуши хлеб, нарежь помидор|Яблоко — на десерт'],
 ['Пшённая каша с тыквой',454,18.5,16,59.2,30,1,'Пшено:50:г|Молоко 2,5%:200:мл|Тыква:80:г|Масло сливочное:5:г|Хлеб цельнозерновой:30:г|Сыр:15:г','Промой пшено горячей водой|Вари в молоке с кубиками тыквы 25 минут|Добавь масло|Бутерброд с сыром — рядом']
],
sl:[
 ['Зефир, 1 штука',114,0.3,0,27.9,0,0,'Зефир:35:г','Съешь после завтрака, а не вместо него|Запей чаем без сахара или водой'],
 ['Пастила, 2 кусочка',129,0.2,0,32,0,0,'Пастила:40:г','Съешь после завтрака, а не вместо него|Запей чаем без сахара или водой'],
 ['Мармелад, 4–5 штук',128,0,0,31.8,0,0,'Мармелад:40:г','Съешь после завтрака, а не вместо него|Запей чаем без сахара или водой'],
 ['Шоколадная конфета, 1 штука',108,1,6.4,11.6,0,0,'Шоколадные конфеты:20:г','Одна конфета весом около 20 г|Съешь после завтрака, а не вместо него'],
 ['Молочный шоколад, 4 дольки',109,1.5,7.1,10.4,0,0,'Молочный шоколад:20:г','4 дольки — это примерно 20 г|Съешь после завтрака, а не вместо него'],
 ['Финики, 4 штуки',113,1,0.2,30,0,0,'Финики:40:г','Вынь косточки|Съешь после завтрака и запей водой'],
 ['Курага с грецкими орехами',112,2.5,6.6,10.9,0,0,'Курага:20:г|Грецкие орехи:10:г','4 кураги и 2 половинки ореха|Курагу можно заранее промыть тёплой водой'],
 ['Чернослив с миндалём',122,2.7,5.1,17.3,0,0,'Чернослив:25:г|Миндаль:10:г','3 черносливины и 7–8 миндалин|Жуй орехи не спеша'],
 ['Изюм с кешью',113,2.4,4.5,16.2,0,0,'Изюм:20:г|Кешью:10:г','Столовая ложка изюма и 5–6 орешков кешью|Можно смешать в маленьком контейнере'],
 ['Конфеты из фиников и орехов, 2 штуки',128,2,6.6,15.7,10,1,'Финики:20:г|Грецкие орехи:10:г','Вынь косточки из фиников|Измельчи финики с орехами в блендере вместе со взрослым|Скатай 2 шарика, можно обвалять в какао|Храни в холодильнике до 5 дней']
],
z2:[
 ['Бутерброд с сыром и яблоко',218,7.5,5.9,31.7,3,0,'Хлеб цельнозерновой:40:г|Сыр:15:г|Яблоки:150:г','Положи сыр на хлеб|Помой яблоко и возьми с собой'],
 ['Йогурт, банан и хлебцы',222,8.7,4.1,37,2,0,'Йогурт натуральный 2,5%:125:г|Бананы:100:г|Хлебцы:20:г','Положи всё в ланч-бокс|Йогурт держи в холодном месте'],
 ['Творог с грушей',228,16.4,5,30.4,3,0,'Творог 5%:80:г|Груши:150:г|Хлебцы:20:г','Нарежь грушу кубиками|Смешай с творогом в контейнере|Хлебцы — рядом'],
 ['Лаваш-ролл с курицей',213,14.3,2.8,31.2,7,0,'Лаваш:40:г|Куриное филе:40:г|Огурцы:30:г|Сметана 10%:10:г|Мандарины:150:г','Смажь лаваш сметаной|Выложи кусочки готовой курицы и огурец|Сверни рулетом|Мандарины — на десерт'],
 ['Яйцо и бутерброд с огурцом',220,11.6,7.1,26.3,10,1,'Яйца:1:шт|Хлеб цельнозерновой:40:г|Огурцы:50:г|Мандарины:100:г','Свари яйцо вкрутую: 9–10 минут после закипания, остуди в холодной воде|Положи кружочки огурца на хлеб|Мандарин — на десерт'],
 ['Яйцо, хлебцы и груша',216,9.8,7,28.4,10,1,'Яйца:1:шт|Хлебцы:20:г|Груши:150:г','Свари яйцо вкрутую заранее, вечером, и убери в холодильник|Утром положи в ланч-бокс с хлебцами и грушей']
],
pre:[
 ['Банан и йогурт',221,5.4,3.7,41,1,0,'Бананы:120:г|Йогурт фруктовый 2,5%:125:г','Положи в сумку — и на тренировку'],
 ['Банан и хлебец с сыром',211,6.3,4.1,36.6,2,0,'Бананы:120:г|Хлебцы:20:г|Сыр:10:г','Положи сыр на хлебец|Банан — вприкуску'],
 ['Сушки, яблоко и кефир',225,6.7,3.5,40,1,0,'Сушки:30:г|Яблоки:150:г|Кефир 2,5%:100:мл','Сушки и яблоко — в контейнер|Маленький кефир — в сумку'],
 ['Рисовые хлебцы с арахисовой пастой и груша',208,4.5,6.1,33.9,2,0,'Рисовые хлебцы:20:г|Арахисовая паста:10:г|Груши:150:г','Тонко намажь пасту на хлебцы|Груша — вприкуску']
],
brk:[
 ['Курага',70,1.6,0.1,15.3,0,0,'Курага:30:г','5–6 штук и пара глотков воды'],
 ['Изюм',66,0.7,0.2,16.5,0,0,'Изюм:25:г','Горсть изюма и пара глотков воды'],
 ['Половинка банана',58,0.9,0.3,12.6,0,0,'Бананы:60:г','Половинка банана и вода'],
 ['Два мандарина',57,1.2,0.3,11.3,0,0,'Мандарины:150:г','Почисти заранее, чтобы съесть быстро']
],
aft:[
 ['Какао и банан',235,8.5,6.3,35.9,5,0,'Молоко 2,5%:200:мл|Какао-порошок:5:г|Сахар:5:г|Бананы:100:г','Подогрей молоко в микроволновке|Размешай какао и 1 чайную ложку сахара|Банан — вприкуску'],
 ['Кефир и бутерброд с сыром',236,11.5,8.9,25,3,0,'Кефир 2,5%:200:мл|Хлеб цельнозерновой:40:г|Сыр:10:г','Возьми с собой на тренировку|Съешь сразу после льда'],
 ['Питьевой йогурт и хлебец',261,9.2,6.8,40.6,1,0,'Йогурт питьевой 2,5%:250:мл|Хлебцы:20:г','Бутылочка йогурта и хлебец — прямо в раздевалке'],
 ['Молоко и хлеб с мёдом',216,9.9,7,28.8,3,0,'Молоко 2,5%:250:мл|Хлеб цельнозерновой:30:г|Мёд:5:г','Тонко намажь мёд на хлеб|Запей молоком'],
 ['Два яйца и банан',262,15.5,12.5,21.8,10,1,'Яйца:2:шт|Бананы:100:г','Свари яйца вкрутую заранее и возьми с собой|Почисти сразу после тренировки|Банан — вприкуску'],
 ['Яйцо, кефир и хлеб',255,15.4,11.7,21.4,10,1,'Яйца:1:шт|Кефир 2,5%:200:мл|Хлеб цельнозерновой:30:г','Свари яйцо вкрутую заранее|После льда: яйцо, хлеб и стакан кефира']
],
son:[
 ['Кефир',106,5.8,5,8,0,0,'Кефир 2,5%:200:мл','Стакан кефира за час до сна'],
 ['Ряженка',108,5.8,5,8.4,0,0,'Ряженка 2,5%:200:мл','Стакан ряженки за час до сна'],
 ['Творог с ягодами',141,17.4,5.2,7,2,0,'Творог 5%:100:г|Ягоды:50:г','Разморозь ягоды заранее|Смешай с творогом'],
 ['Натуральный йогурт',79,6,3.8,5.3,0,0,'Йогурт натуральный 2,5%:150:г','Можно добавить пару ягод']
],
pol:[
 ['Творог с ягодами и хлебцем',201,19.6,5.7,18.6,2,0,'Творог 5%:100:г|Ягоды:50:г|Хлебцы:20:г','Смешай творог с ягодами|Хлебец — вприкуску'],
 ['Печёное яблоко с творогом',157,9.4,3.2,22.8,20,1,'Яблоки:150:г|Творог 5%:50:г|Изюм:10:г','Вырежи у яблока серединку|Начини творогом с изюмом|Запекай 15 минут при 180° или 4 минуты в микроволновке'],
 ['Смузи: кефир, банан и ягоды',222,7.7,5.7,33,5,1,'Кефир 2,5%:200:мл|Бананы:100:г|Ягоды:50:г','Положи всё в блендер|Взбей 30 секунд вместе со взрослым'],
 ['Орехи и апельсин',167,3.7,10.1,13.3,2,0,'Грецкие орехи:15:г|Апельсины:150:г','Горсть орехов|Почисти апельсин дольками'],
 ['Яйцо с помидором и хлебцем',162,10.1,6.7,15.5,10,1,'Яйца:1:шт|Помидоры:100:г|Хлебцы:20:г','Свари яйцо вкрутую: 9–10 минут после закипания|Нарежь яйцо и помидор кружочками|Выложи на хлебец'],
 ['Фаршированное яйцо с творогом',188,14.7,8,14.3,15,1,'Яйца:1:шт|Творог 5%:30:г|Огурцы:50:г|Хлебцы:20:г','Свари яйцо вкрутую и разрежь пополам|Желток разомни с творогом и щепоткой зелени|Наполни половинки белка начинкой|Огурец и хлебец — рядом']
]
};

const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const $=id=>document.getElementById(id);
const rnd=a=>()=>{a|=0;a=a+0x6D2B79F5|0;let t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296};
const off=(v,[a,b])=>v<a?a-v:v>b?v-b:0;
const fmt=n=>(Math.round(n*10)/10).toString().replace('.',',');

function opt(id,sel){const l=M[id];const i=Math.min(Math.max(sel[id]|0,0),l.length-1);return l[i]}
const r5=x=>Math.round(x/5)*5;
const split=s=>s?s.split('|').map(t=>{const [n,q,u]=t.split(':');return[n,+q,u]}):[];
function part(p,i,f){const x=P[p][Math.min(Math.max(i|0,0),P[p].length-1)];
 return{p,n:x[0],g:x[1]?r5(x[1]*f):0,un:x[2],k:x[3]*f,b:x[4]*f,z:x[5]*f,u:x[6]*f,st:x[8],ing:split(x[7]).map(([n,q,u])=>[n,u==='шт'?q:Math.round(q*f),u])}}
function comp(id,s){const C=COMP[id],L=C.parts.map(p=>part(p,s[p],C.f[p]||1)),a=C.add,o={k:a[1],b:a[2],z:a[3],u:a[4]};
 L.forEach(x=>{o.k+=x.k;o.b+=x.b;o.z+=x.z;o.u+=x.u});return{L,o}}
function sv(d,id){if(COMP[id])return comp(id,d.sel[id]).o;const x=opt(id,d.sel);return{k:x[1],b:x[2],z:x[3],u:x[4]}}
function ings(d,id){if(COMP[id]){const r=[];comp(id,d.sel[id]).L.forEach(x=>r.push(...x.ing));return r.concat(split(COMP[id].add[5]))}return split(opt(id,d.sel)[7])}
function tot(d){const o={k:0,b:0,z:0,u:0};for(const [id] of SLOTS[d.t]){const x=sv(d,id);o.k+=x.k;o.b+=x.b;o.z+=x.z;o.u+=x.u}return o}
function autopick(t,r){
 const g=T[t];let best=null,bs=1e9;
 for(let n=0;n<500;n++){
  const sel={};for(const [id] of SLOTS[t])sel[id]=COMP[id]?Object.fromEntries(COMP[id].parts.map(p=>[p,Math.floor(r()*P[p].length)])):Math.floor(r()*M[id].length);
  const o=tot({t,sel});
  const s=off(o.k,g.k)+off(o.b,g.b)*8+off(o.z,g.z)*8+off(o.u,g.u)*3+Math.abs(o.k-(g.k[0]+g.k[1])/2)*.1;
  if(s<bs){bs=s;best=sel}
 }
 return best;
}
function fresh(){
 return{day:(new Date().getDay()+6)%7,shop:'week',days:DAYS.map((_,i)=>{const t=i===6?'rest':'train';return{t,sel:autopick(t,rnd(i*31+7)),eat:{}}})};
}
const ok=d=>d&&Array.isArray(d.days)&&d.days.length===7&&d.days.every(x=>x&&T[x.t]&&x.sel);
function norm(st){st.days.forEach(d=>{d.eat=d.eat||{};for(const id in COMP){let s=d.sel[id];if(!s||typeof s!=='object')s=d.sel[id]={...DEF[id]};for(const p of COMP[id].parts)if(typeof s[p]!=='number')s[p]=DEF[id][p]}});return st}
function load(){try{const d=JSON.parse(localStorage.getItem('skate-menu-v1'));return ok(d)?d:null}catch(e){return null}}
let S;
// Telegram Mini App
const tg=window.Telegram&&window.Telegram.WebApp&&window.Telegram.WebApp.initData!==undefined&&window.Telegram.WebApp.platform!=='unknown'?window.Telegram.WebApp:null;
const ver=v=>!!(tg&&tg.isVersionAtLeast&&tg.isVersionAtLeast(v));
const cloud=ver('6.9')&&tg.CloudStorage?tg.CloudStorage:null;
const hap=(k,a)=>{try{if(ver('6.1'))tg.HapticFeedback[k](a)}catch(e){}};
function theme(){
 if(!tg)return;const dk=tg.colorScheme==='dark',r=document.documentElement;
 r.classList.toggle('dark',dk);r.classList.toggle('light',!dk);
 try{if(ver('6.1')){tg.setHeaderColor(dk?'#071f4d':'#0b3d91');tg.setBackgroundColor(dk?'#06162f':'#eef7ff')}}catch(e){}
}
let cT=0;
function save(){
 try{localStorage.setItem('skate-menu-v1',JSON.stringify(S))}catch(e){}
 if(cloud){clearTimeout(cT);cT=setTimeout(()=>{try{cloud.setItem('skate-menu-v1',JSON.stringify(S))}catch(e){}},500)}
}
let lastLit=-1;

function renderDays(){
 $('days').innerHTML=SH.map((n,i)=>{const d=S.days[i];return`<button data-day="${i}" aria-pressed="${i===S.day}" aria-label="${DAYS[i]}">${n}<small>${d.t==='train'?'лёд':'отдых'}</small></button>`}).join('');
}
function renderHero(){
 const d=S.days[S.day],g=T[d.t],o=tot(d),[lo,hi]=g.k;
 $('dlabel').textContent=DAYS[S.day]+' · '+(d.t==='train'?'тренировка':'выходной');
 $('kc').innerHTML=Math.round(o.k)+'<span>ккал</span>';
 $('goal').textContent=`Цель: ${lo}–${hi} ккал`;
 const st=$('st');let msg,cl='';
 if(o.k<lo*0.95){msg='Мало энергии — выбери блюда посытнее';cl='low'}
 else if(o.k<lo){msg='Чуть-чуть не хватает до нормы';cl='low'}
 else if(o.k>hi*1.04){msg='Многовато — выбери что-то полегче';cl='high'}
 else if(o.k>hi){msg='Чуть больше нормы, но почти идеально'}
 else msg=d.t==='train'?'Энергии хватит на тройной!':'Отличный день отдыха!';
 st.textContent=msg;st.className='status '+cl;
 const lit=o.k>=lo?3:o.k>=lo*0.95?2:o.k>=lo*0.88?1:0;
 if(lit===3&&lastLit>=0&&lastLit<3)hap('notificationOccurred','success');lastLit=lit;
 [1,2,3].forEach(n=>{$('g'+n).classList.toggle('on',n<=lit);$('f'+n).classList.toggle('on',n<=lit)});
 const rows=[['Белки','для мышц и роста','b','var(--pink)'],['Жиры','для гормонов и запаса сил','z','var(--yel)'],['Углеводы','топливо для прыжков','u','var(--cy)']];
 $('mac').innerHTML=rows.map(([n,h,key,c])=>{const [a,b]=g[key],mx=b*1.35,v=o[key];
  return`<div class="mrow"><div><b>${n}</b><small>${h}</small></div><div class="v">${Math.round(v)} г <small>/ ${a}–${b}</small></div><div class="bar"><div class="zone" style="left:${a/mx*100}%;width:${(b-a)/mx*100}%"></div><div class="fill" style="width:${Math.min(v/mx,1)*100}%;background:${c}"></div></div></div>`}).join('');
 $('tTrain').setAttribute('aria-pressed',d.t==='train');$('tRest').setAttribute('aria-pressed',d.t==='rest');
 const slots=SLOTS[d.t],e=slots.filter(([id])=>d.eat[id]).length;
 $('eatc').textContent=`Съедено: ${e} из ${slots.length}`+(e===slots.length?' — день выполнен!':'');
}
function compMeal(d,id,time,name,hint){
 const C=COMP[id],s=d.sel[id],{L,o}=comp(id,s);
 const rows=C.parts.map(p=>{const f=C.f[p]||1,cur=Math.min(s[p]|0,P[p].length-1);
  return`<div class="part"><div class="plab"><i style="background:${PC[p]}"></i>${PL[p]}</div><div class="chips" role="radiogroup" aria-label="${PL[p]}">${P[p].map((x,i)=>`<button class="chip" role="radio" aria-checked="${i===cur}" data-s="${id}" data-p="${p}" data-i="${i}">${esc(x[0])}<small>${x[1]?r5(x[1]*f)+' '+x[2]+' готового · ':''}${Math.round(x[3]*f)} ккал</small></button>`).join('')}</div></div>`}).join('');
 const names=L.filter(x=>x.k>0).map(x=>`${x.n} ${x.g} ${x.un}`).join(' + ');
 const m=new Map();ings(d,id).forEach(([n,q,u])=>{const k=n+'|'+u;m.set(k,(m.get(k)||0)+q)});
 const ing=[...m].map(([k,q])=>{const [n,u]=k.split('|');return`<li>${esc(n)} — ${q} ${u}</li>`}).join('');
 const steps=L.filter(x=>x.st).map(x=>`<li><b>${PL[x.p]}:</b> ${esc(x.st)}</li>`).join('')+`<li><b>Плюс:</b> ${esc(C.add[0].toLowerCase())}</li>`;
 return`<article class="meal"><div><div class="when">${time}</div><h3>${name}</h3><p class="hint">${hint}</p><button class="eat" data-eat="${id}" aria-pressed="${!!d.eat[id]}">${d.eat[id]?'Съедено':'Отметить: съедено'}</button></div>
 <div><div class="sum"><div class="plate" aria-hidden="true"></div><div><b>${Math.round(o.k)} ккал</b><p>${esc(names)}</p><small class="gv">Вес указан в готовом виде — столько класть в тарелку</small></div></div>${rows}
 <div class="rec"><div><h4>Что взять для готовки (сырые продукты)</h4><ul class="ing">${ing}</ul>
 <div class="mini"><span><i style="background:var(--pink)"></i>Б ${fmt(o.b)} г</span><span><i style="background:var(--yel)"></i>Ж ${fmt(o.z)} г</span><span><i style="background:var(--cy)"></i>У ${fmt(o.u)} г</span></div></div>
 <div><h4>Как приготовить</h4><ol>${steps}</ol></div></div></div></article>`;
}
function renderMeals(){
 const d=S.days[S.day];
 $('mtitle').textContent='Меню на '+ACC[S.day];
 $('meals').innerHTML=SLOTS[d.t].map(([id,time,name,hint])=>{
  if(COMP[id])return compMeal(d,id,time,name,hint);
  const cur=Math.min(d.sel[id]|0,M[id].length-1),x=M[id][cur];
  const opts=M[id].map((o,i)=>`<button class="opt" role="radio" aria-checked="${i===cur}" data-s="${id}" data-i="${i}"><b>${esc(o[0])}</b><span class="k">${o[1]} ккал</span><span class="tags">${o[6]?'<span class="tag">у плиты со взрослым</span>':'<span class="tag easy">без плиты</span>'}${o[5]?`<span class="tag">${o[5]} мин</span>`:''}</span></button>`).join('');
  const ing=x[7].split('|').map(s=>{const [n,q,u]=s.split(':');return`<li>${esc(n)} — ${q} ${u}</li>`}).join('');
  const steps=x[8].split('|').map(s=>`<li>${esc(s)}</li>`).join('');
  return`<article class="meal"><div><div class="when">${time}</div><h3>${name}</h3><p class="hint">${hint}</p><button class="eat" data-eat="${id}" aria-pressed="${!!d.eat[id]}">${d.eat[id]?'Съедено':'Отметить: съедено'}</button></div>
  <div><div class="opts" role="radiogroup" aria-label="${name}">${opts}</div>
  <div class="rec"><div><h4>Что взять</h4><ul class="ing">${ing}</ul>
  <div class="mini"><span><i style="background:var(--pink)"></i>Б ${fmt(x[2])} г</span><span><i style="background:var(--yel)"></i>Ж ${fmt(x[3])} г</span><span><i style="background:var(--cy)"></i>У ${fmt(x[4])} г</span></div></div>
  <div><h4>Как приготовить: ${esc(x[0].toLowerCase())}</h4><ol>${steps}</ol></div></div></div></article>`}).join('');
}
function shopItems(){
 const days=S.shop==='week'?S.days:[S.days[S.day]],m=new Map();
 for(const d of days)for(const [id] of SLOTS[d.t]){for(const [n,q,u] of ings(d,id)){const k=n+'|'+u;m.set(k,(m.get(k)||0)+q)}}
 return[...m].map(([k,q])=>{const [n,u]=k.split('|');let t;
  if(u==='шт')t=q+' шт';else if(q>=1000)t=fmt(q/1000)+(u==='г'?' кг':' л');else t=(Math.round(q/5)*5)+' '+u;
  return[n,t]}).sort((a,b)=>a[0].localeCompare(b[0],'ru'));
}
function renderShop(){
 const it=shopItems();
 $('list').innerHTML=it.map(([n,t])=>`<li><span>${esc(n)}</span><span>${t}</span></li>`).join('');
 $('sWeek').setAttribute('aria-pressed',S.shop==='week');$('sDay').setAttribute('aria-pressed',S.shop==='day');
 $('shopsub').textContent=(S.shop==='week'?'На всю неделю':'На '+ACC[S.day])+'. Собирается сам из выбранных блюд, количества примерные, в сыром виде.';
}
function render(){renderDays();renderHero();renderMeals();renderShop();save()}

document.addEventListener('click',e=>{
 const b=e.target.closest('button');if(!b||!S)return;const d=S.days[S.day];
 if(b.dataset.day!==undefined){S.day=+b.dataset.day;lastLit=-1;hap('selectionChanged');render();return}
 if(b.dataset.eat&&!d.eat[b.dataset.eat])hap('impactOccurred','light');
 if(b.dataset.p){hap('selectionChanged');const {s,p,i}=b.dataset;d.sel[s][p]=+i;render();document.querySelector(`.chip[data-s="${s}"][data-p="${p}"][data-i="${i}"]`)?.focus();return}
 if(b.dataset.s){hap('selectionChanged');d.sel[b.dataset.s]=+b.dataset.i;const s=b.dataset.s,i=b.dataset.i;render();document.querySelector(`.opt[data-s="${s}"][data-i="${i}"]`)?.focus();return}
 if(b.dataset.eat){const k=b.dataset.eat;d.eat[k]=!d.eat[k];render();document.querySelector(`.eat[data-eat="${k}"]`)?.focus();return}
 if(b.dataset.type){if(d.t!==b.dataset.type){d.t=b.dataset.type;d.sel=autopick(d.t,Math.random);d.eat={};render()}return}
 if(b.id==='auto'){d.sel=autopick(d.t,Math.random);render();return}
 if(b.dataset.shop){S.shop=b.dataset.shop;renderShop();save();return}
 if(b.id==='copy'){
  const txt=(S.shop==='week'?'Покупки на неделю':'Покупки на '+ACC[S.day])+':\n'+shopItems().map(([n,t])=>`- ${n}: ${t}`).join('\n');
  const done=()=>{b.textContent='Скопировано!';setTimeout(()=>b.textContent='Скопировать список',1600)};
  const old=()=>{const t=document.createElement('textarea');t.value=txt;t.setAttribute('readonly','');t.style.position='fixed';t.style.opacity='0';document.body.appendChild(t);t.select();t.setSelectionRange(0,txt.length);let r=false;try{r=document.execCommand('copy')}catch(x){}t.remove();r?done():b.textContent='Не получилось скопировать'};
  if(navigator.clipboard&&window.isSecureContext)navigator.clipboard.writeText(txt).then(done,old);else old();
 }
});

function start(data){S=norm(ok(data)?data:(load()||fresh()));render()}
if(tg){
 tg.ready();tg.expand();theme();
 try{tg.onEvent('themeChanged',theme)}catch(e){}
 try{if(ver('7.7'))tg.disableVerticalSwipes()}catch(e){}
}
if(cloud){
 let done=false;const go=d=>{if(!done){done=true;start(d)}};
 setTimeout(()=>go(null),2500);
 try{cloud.getItem('skate-menu-v1',(err,v)=>{let d=null;try{d=v?JSON.parse(v):null}catch(e){}go(err?null:d)})}catch(e){go(null)}
}else start(null);
}
</script>
</body>
</html>
