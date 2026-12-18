[index.html](https://github.com/user-attachments/files/36543243/index.html)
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
.opts{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,200px),1fr));gap:10px}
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

.rules{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,220px),1fr));gap:14px;margin-top:20px}
.rule{background:var(--card);border-radius:18px;padding:18px;border:2px solid var(--line)}
.rule h3{font-size:19px;margin-bottom:8px;display:flex;gap:10px;align-items:center}
.rule h3::before{content:"";flex:none;width:16px;height:16px;border-radius:50%;background:var(--c)}
.rule p{margin:0;color:var(--mut)}
.note{color:var(--mut);font-size:14px;margin-top:22px;max-width:75ch}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>

<header class="band hero">
 <div class="wrap">
  <div class="top">
   <div>
    <h1>Моё меню чемпиона</h1>
    <p>Выбирай блюдо на каждый приём пищи. Если всё собрано правильно, загорятся все три кольца прыжка.</p>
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
  <h2>Правила чемпиона</h2>
  <div class="rules">
   <div class="rule" style="--c:var(--pink)"><h3>Перекус перед льдом</h3><p>Без топлива тройной не докрутить, а ноги устают быстрее. Ешь за 60–90 минут до льда.</p></div>
   <div class="rule" style="--c:var(--cy)"><h3>Вода глотками</h3><p>400–600 мл за тренировку, понемногу в каждом перерыве.</p></div>
   <div class="rule" style="--c:var(--yel)"><h3>После тренировки — сразу</h3><p>В первые 30 минут мышцы восстанавливаются лучше всего.</p></div>
   <div class="rule" style="--c:var(--pink)"><h3>Овощей — сколько хочешь</h3><p>Если хочется есть, добавляй огурцы, помидоры, морковку к любому блюду.</p></div>
  </div>
  <p class="note">Калорийность примерная (±10%). Нормы рассчитаны на вес 35 кг: так вес держится на месте, пока ребёнок растёт. Перед тем как менять питание, покажите меню спортивному врачу.</p>
 </div>
</section>

<script>
{
const DAYS=['Понедельник','Вторник','Среда','Четверг','Пятница','Суббота','Воскресенье'];
const SH=['Пн','Вт','Ср','Чт','Пт','Сб','Вс'];
const ACC=['понедельник','вторник','среду','четверг','пятницу','субботу','воскресенье'];
const SLOTS={
 train:[['zav','7:00','Завтрак','Главный завтрак: без него на лёд нельзя'],['z2','10:30','Второй завтрак','Перекус в школе'],['ob','13:00','Обед','Плотно, но за 2 часа до льда'],['pre','14:00','Перед льдом','За 60–90 минут: лёгкое и быстрое'],['brk','16:00','В перерыве','Между льдом и ОФП, запить водой'],['aft','18:15','После тренировки','В первые 30 минут: восстановление'],['uzh','19:30','Ужин','Белок и гарнир для роста мышц'],['son','21:00','Перед сном','Кисломолочное — для крепких костей']],
 rest:[['zav','9:00','Завтрак','Можно не торопиться'],['z2','11:30','Второй завтрак','Небольшой перекус'],['ob','14:00','Обед','Суп и горячее'],['pol','16:30','Полдник','Что-то белковое и фрукт'],['uzh','19:00','Ужин','Лёгкий, но сытный'],['son','21:00','Перед сном','Кисломолочное — для крепких костей']]
};
const T={train:{k:[2200,2300],b:[90,115],z:[60,75],u:[290,330]},rest:{k:[1800,1950],b:[85,110],z:[55,70],u:[220,260]}};
// [название, ккал, Б, Ж, У, минут, нужен взрослый у плиты, продукты, шаги]
const M={
zav:[
 ['Овсянка с бананом и сыром',447,16.5,17,57.2,10,1,'Овсяные хлопья:50:г|Молоко 2,5%:200:мл|Бананы:80:г|Масло сливочное:5:г|Сыр:15:г','Вскипяти молоко и всыпь хлопья|Вари 5 минут, помешивая|Сверху положи кружочки банана и масло|Сыр — отдельным ломтиком'],
 ['Гречка на молоке с яйцом',460,21.7,17.5,53.9,20,1,'Гречка:50:г|Молоко 2,5%:200:мл|Яйца:1:шт|Масло сливочное:5:г|Хлеб цельнозерновой:30:г','Свари гречку в воде: 1 часть крупы на 2 части воды, 15 минут|Залей горячим молоком, добавь масло|Яйцо вари 8 минут после закипания|Хлеб — к каше'],
 ['Сырники со сметаной и ягодами',411,26.1,16,40.1,30,1,'Творог 5%:120:г|Яйца:1:шт|Мука:20:г|Сметана 10%:20:г|Ягоды:50:г|Хлеб цельнозерновой:30:г|Масло сливочное:5:г','Разомни творог с яйцом и мукой|Слепи 4 сырника|Запекай 20 минут при 180°|Подавай со сметаной и ягодами, хлеб — с маслом'],
 ['Омлет с помидором и тостами',418,21.6,15.7,46.4,15,1,'Яйца:2:шт|Молоко 2,5%:30:мл|Помидоры:100:г|Хлеб цельнозерновой:60:г|Яблоки:150:г','Взбей яйца с молоком вилкой|Готовь под крышкой на маленьком огне 7 минут|Подсуши хлеб, нарежь помидор|Яблоко — на десерт'],
 ['Пшённая каша с тыквой',454,18.5,16,59.2,30,1,'Пшено:50:г|Молоко 2,5%:200:мл|Тыква:80:г|Масло сливочное:5:г|Хлеб цельнозерновой:30:г|Сыр:15:г','Промой пшено горячей водой|Вари в молоке с кубиками тыквы 25 минут|Добавь масло|Бутерброд с сыром — рядом']
],
z2:[
 ['Бутерброд с сыром и яблоко',218,7.5,5.9,31.7,3,0,'Хлеб цельнозерновой:40:г|Сыр:15:г|Яблоки:150:г','Положи сыр на хлеб|Помой яблоко и возьми с собой'],
 ['Йогурт, банан и хлебцы',222,8.7,4.1,37,2,0,'Йогурт натуральный 2,5%:125:г|Бананы:100:г|Хлебцы:20:г','Положи всё в ланч-бокс|Йогурт держи в холодном месте'],
 ['Творог с грушей',228,16.4,5,30.4,3,0,'Творог 5%:80:г|Груши:150:г|Хлебцы:20:г','Нарежь грушу кубиками|Смешай с творогом в контейнере|Хлебцы — рядом'],
 ['Лаваш-ролл с курицей',213,14.3,2.8,31.2,7,0,'Лаваш:40:г|Куриное филе:40:г|Огурцы:30:г|Сметана 10%:10:г|Мандарины:150:г','Смажь лаваш сметаной|Выложи кусочки готовой курицы и огурец|Сверни рулетом|Мандарины — на десерт']
],
ob:[
 ['Куриный суп, гречка и курица',567,37,13.5,75.3,40,1,'Куриное филе:120:г|Вермишель:15:г|Картофель:50:г|Морковь:30:г|Гречка:60:г|Огурцы:60:г|Помидоры:60:г|Масло растительное:5:г|Хлеб ржаной:30:г|Сухофрукты:20:г','Свари бульон с курицей, картошкой и морковью, в конце добавь вермишель|Свари гречку|Запеки куриное филе 20 минут при 190°|Салат из огурца и помидора с маслом|Компот из сухофруктов — без сахара'],
 ['Борщ, пюре и курица',585,31.5,20.6,68.5,60,1,'Свёкла:50:г|Капуста:140:г|Картофель:250:г|Морковь:20:г|Молоко 2,5%:40:мл|Масло сливочное:5:г|Сметана 10%:10:г|Куриное филе:100:г|Масло растительное:5:г|Хлеб ржаной:30:г|Сухофрукты:20:г','Борщ: свёкла, капуста, картошка и морковь в бульоне 40 минут|Пюре: картошку отварить и размять с молоком и маслом|Курицу запечь 20 минут|Салат из капусты с маслом, компот без сахара'],
 ['Уха, рис и куриная котлета',573,30,10.6,89.3,40,1,'Рыба (филе):80:г|Картофель:50:г|Рис:50:г|Куриный фарш:80:г|Огурцы:100:г|Хлеб ржаной:60:г|Сухофрукты:20:г','Уха: рыба и картошка в воде 20 минут|Свари рис|Слепи котлету и запеки 20 минут при 190°|Огурец, хлеб и компот без сахара'],
 ['Щи, гречка и печень',591,27.6,18.4,79.4,45,1,'Капуста:80:г|Картофель:50:г|Сметана 10%:10:г|Гречка:60:г|Печень говяжья:100:г|Морковь:100:г|Масло растительное:5:г|Хлеб ржаной:30:г|Сухофрукты:20:г','Щи: капуста и картошка в бульоне 30 минут, со сметаной|Свари гречку|Печень потуши с морковью 15 минут|Салат из тёртой моркови с маслом'],
 ['Суп и плов с курицей',553,21.4,18.6,75,50,1,'Вермишель:15:г|Рис:60:г|Куриное филе:90:г|Морковь:40:г|Огурцы:60:г|Помидоры:60:г|Масло растительное:10:г|Сухофрукты:20:г','Лёгкий суп с вермишелью|Плов: курицу и морковь обжарь, добавь рис и воду, туши 25 минут|Салат из огурца и помидора|Компот без сахара'],
 ['Борщ, макароны и говядина',592,29.3,19.1,75.7,90,1,'Свёкла:50:г|Капуста:140:г|Макароны:60:г|Говядина:100:г|Морковь:30:г|Сметана 10%:10:г|Масло растительное:5:г|Хлеб ржаной:30:г|Сухофрукты:20:г','Говядину туши 1 час|Борщ со сметаной|Свари макароны|Салат из капусты с маслом']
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
 ['Молоко и хлеб с мёдом',216,9.9,7,28.8,3,0,'Молоко 2,5%:250:мл|Хлеб цельнозерновой:30:г|Мёд:5:г','Тонко намажь мёд на хлеб|Запей молоком']
],
uzh:[
 ['Рыба, пюре и винегрет',424,30.6,12.5,47.4,40,1,'Рыба (филе):130:г|Картофель:270:г|Молоко 2,5%:40:мл|Масло сливочное:5:г|Свёкла:40:г|Морковь:20:г|Масло растительное:5:г|Хлеб ржаной:30:г','Запеки рыбу 20 минут при 190°|Пюре: картошку отварить, размять с молоком и маслом|Винегрет: варёные свёкла, морковь и картошка кубиками с маслом'],
 ['Индейка, картошка и свекольный салат',396,25.5,13.5,42.9,40,1,'Индейка:130:г|Картофель:200:г|Масло сливочное:5:г|Свёкла:100:г|Масло растительное:5:г','Потуши индейку с водой под крышкой 25 минут|Отвари картошку, добавь масло|Натри варёную свёклу и заправь маслом'],
 ['Рыба с овощами и рис',410,29.8,7.8,55.9,30,1,'Рыба (филе):130:г|Морковь:30:г|Лук:20:г|Рис:50:г|Масло сливочное:5:г|Огурцы:50:г|Помидоры:50:г|Хлеб ржаной:30:г','Потуши рыбу с морковью и луком 15 минут|Свари рис, добавь масло|Нарежь огурец и помидор'],
 ['Тефтели и макароны',344,18.1,10.3,44.8,40,1,'Говяжий фарш:80:г|Рис:10:г|Томатная паста:10:г|Макароны:60:г|Огурцы:100:г','Смешай фарш с варёным рисом и слепи шарики|Туши в томатном соусе 25 минут|Свари макароны|Огурец — рядом'],
 ['Омлет, рис и овощи',380,18.9,17.8,36.1,25,1,'Яйца:2:шт|Молоко 2,5%:30:мл|Рис:35:г|Кабачки:100:г|Морковь:50:г','Свари рис|Потуши кабачок и морковь 10 минут|Залей яйцами с молоком и готовь под крышкой 7 минут'],
 ['Курица, гречка и тушёные овощи',363,32.1,8.3,41,30,1,'Куриное филе:110:г|Гречка:50:г|Кабачки:100:г|Морковь:50:г|Масло растительное:3:г','Запеки куриное филе 20 минут при 190°|Свари гречку|Потуши кабачок и морковь 10 минут']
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
 ['Орехи и апельсин',167,3.7,10.1,13.3,2,0,'Грецкие орехи:15:г|Апельсины:150:г','Горсть орехов|Почисти апельсин дольками']
]
};

const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const $=id=>document.getElementById(id);
const rnd=a=>()=>{a|=0;a=a+0x6D2B79F5|0;let t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296};
const off=(v,[a,b])=>v<a?a-v:v>b?v-b:0;
const fmt=n=>(Math.round(n*10)/10).toString().replace('.',',');

function opt(id,sel){const l=M[id];const i=Math.min(Math.max(sel[id]|0,0),l.length-1);return l[i]}
function tot(d){const o={k:0,b:0,z:0,u:0};for(const [id] of SLOTS[d.t]){const x=opt(id,d.sel);o.k+=x[1];o.b+=x[2];o.z+=x[3];o.u+=x[4]}return o}
function autopick(t,r){
 const g=T[t];let best=null,bs=1e9;
 for(let n=0;n<500;n++){
  const sel={};for(const [id] of SLOTS[t])sel[id]=Math.floor(r()*M[id].length);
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
function renderMeals(){
 const d=S.days[S.day];
 $('mtitle').textContent='Меню на '+ACC[S.day];
 $('meals').innerHTML=SLOTS[d.t].map(([id,time,name,hint])=>{
  const cur=Math.min(d.sel[id]|0,M[id].length-1),x=M[id][cur];
  const opts=M[id].map((o,i)=>`<button class="opt" role="radio" aria-checked="${i===cur}" data-s="${id}" data-i="${i}"><b>${esc(o[0])}</b><span class="k">${o[1]} ккал</span><span class="tags">${o[6]?'<span class="tag">у плиты со взрослым</span>':'<span class="tag easy">без плиты</span>'}${o[5]?`<span class="tag">${o[5]} мин</span>`:''}</span></button>`).join('');
  const ing=x[7].split('|').map(s=>{const [n,q,u]=s.split(':');return`<li>${esc(n)} — ${q} ${u}</li>`}).join('');
  const steps=x[8].split('|').map(s=>`<li>${esc(s)}</li>`).join('');
  return`<article class="meal"><div><div class="when">${time}</div><h3>${name}</h3><p class="hint">${hint}</p><button class="eat" data-eat="${id}" aria-pressed="${!!d.eat[id]}">${d.eat[id]?'Съедено':'Отметить: съедено'}</button></div>
  <div><div class="opts" role="radiogroup" aria-label="${name}">${opts}</div>
  <div class="rec"><div><h4>Что нужно</h4><ul class="ing">${ing}</ul>
  <div class="mini"><span><i style="background:var(--pink)"></i>Б ${fmt(x[2])} г</span><span><i style="background:var(--yel)"></i>Ж ${fmt(x[3])} г</span><span><i style="background:var(--cy)"></i>У ${fmt(x[4])} г</span></div></div>
  <div><h4>Как приготовить: ${esc(x[0].toLowerCase())}</h4><ol>${steps}</ol></div></div></div></article>`}).join('');
}
function shopItems(){
 const days=S.shop==='week'?S.days:[S.days[S.day]],m=new Map();
 for(const d of days)for(const [id] of SLOTS[d.t]){for(const s of opt(id,d.sel)[7].split('|')){const [n,q,u]=s.split(':'),k=n+'|'+u;m.set(k,(m.get(k)||0)+ +q)}}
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

function start(data){S=ok(data)?data:(load()||fresh());render()}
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
