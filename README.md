<html lang="uk">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">
<title>Горнятко: кавʼярня</title>
<meta name="description" content="Невелика кавʼярня: кава, сніданки, десерти. Забронюйте столик у чаті за хвилину.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Comfortaa:wght@600;700&family=Nunito:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#F6F7F2; --surface:#FFFFFF; --ink:#2A1F1A; --muted:#6B605A; --line:#DDE0D6; --sage:#DCE8D4;
  --accent:#C8431D; --accent-hover:#A93616; --focus:#1B5FB8;
}
@media (prefers-color-scheme:dark){
  :root{--bg:#16120E; --surface:#201A15; --ink:#F2EDE6; --muted:#B3A79D; --line:#352D26; --sage:#26301F; --focus:#8FB3F0}
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font:400 1.0625rem/1.6 Nunito,system-ui,sans-serif}
h1,h2,h3,.logo{font-family:Comfortaa,Nunito,sans-serif}
a{color:inherit}
:focus-visible{outline:3px solid var(--focus);outline-offset:3px}
.wrap{max-width:1040px;margin:0 auto;padding:0 20px}

header{border-bottom:1px solid var(--line)}
.bar{display:flex;align-items:center;justify-content:space-between;gap:16px;min-height:66px}
.logo{display:flex;align-items:center;gap:10px;font-size:1.4rem;font-weight:700;text-decoration:none}
nav{display:flex;gap:24px}
nav a{text-decoration:none;color:var(--muted);font-weight:600}
nav a:hover{color:var(--ink)}
.btn{
  display:inline-block;padding:12px 24px;background:var(--accent);color:#fff;border:0;border-radius:999px;
  font:700 1rem Nunito,sans-serif;text-decoration:none;cursor:pointer;
}
.btn:hover{background:var(--accent-hover)}
.btn.ghost{background:transparent;color:var(--ink);box-shadow:inset 0 0 0 2px var(--ink)}
.btn.ghost:hover{background:var(--sage)}

.hero{padding:56px 0 64px}
.hero-grid{display:grid;grid-template-columns:1.3fr .7fr;gap:30px;align-items:center}
h1{font-size:clamp(2.2rem,6vw,3.8rem);line-height:1.1;margin:0 0 18px;font-weight:700}
.lead{max-width:32rem;color:var(--muted);font-size:1.15rem;margin:0 0 26px}
.actions{display:flex;flex-wrap:wrap;gap:12px}
.cup{justify-self:center;width:min(100%,240px);color:var(--ink)}

.sec{padding:60px 0}
.sec.alt{background:var(--surface);border-top:1px solid var(--line);border-bottom:1px solid var(--line)}
h2{font-size:clamp(1.6rem,4vw,2.2rem);margin:0 0 22px;font-weight:700}

.tabs{display:flex;gap:8px;margin-bottom:18px;flex-wrap:wrap}
.tab{padding:8px 18px;border:2px solid var(--ink);border-radius:999px;background:transparent;color:var(--ink);font:700 .98rem Nunito,sans-serif;cursor:pointer}
.tab[aria-selected="true"]{background:var(--ink);color:var(--bg)}
.menu{list-style:none;margin:0;padding:0;max-width:620px}
.menu li{display:flex;align-items:baseline;gap:10px;padding:11px 0;border-bottom:1px solid var(--line)}
.menu .name{font-weight:600}
.menu .desc{display:block;color:var(--muted);font-size:.92rem;font-weight:400}
.menu .dots{flex:1;border-bottom:2px dotted var(--line);transform:translateY(-4px)}
.menu .price{font-weight:700;white-space:nowrap}

.info{display:grid;grid-template-columns:1fr 1.3fr;gap:36px;align-items:start}
table{width:100%;border-collapse:collapse;margin-bottom:18px}
td{padding:9px 0;border-bottom:1px solid var(--line)}
td:last-child{text-align:right}
tr.today td{font-weight:700}
.addr{margin:0 0 6px}
.map{width:100%;height:340px;border:0;border-radius:14px;background:var(--sage)}

.book-grid{display:grid;grid-template-columns:.8fr 1.2fr;gap:36px;align-items:start}
.note{margin:0;padding:12px 14px;border-left:4px solid var(--accent);background:var(--sage);border-radius:0 10px 10px 0;font-size:.95rem}
.chat{
  display:flex;flex-direction:column;height:540px;max-height:82vh;background:var(--surface);
  border:2px solid var(--ink);border-radius:18px;overflow:hidden;
}
.chat-head{padding:12px 16px;border-bottom:1px solid var(--line);font-weight:700}
.log{flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:10px}
.msg{max-width:84%;padding:10px 14px;border-radius:16px;white-space:pre-wrap;overflow-wrap:anywhere}
.msg.bot{align-self:flex-start;background:var(--sage);border-bottom-left-radius:4px}
.msg.me{align-self:flex-end;background:var(--ink);color:var(--bg);border-bottom-right-radius:4px}
.chips{display:flex;flex-wrap:wrap;gap:8px;padding:0 16px 12px}
.chips:empty{display:none}
.chips button{padding:7px 14px;border:2px solid var(--accent);border-radius:999px;background:transparent;color:var(--ink);font:600 .95rem Nunito,sans-serif;cursor:pointer}
.chips button:hover{background:var(--accent);color:#fff}
.send{display:flex;gap:8px;padding:12px;border-top:1px solid var(--line)}
.send input{flex:1;min-width:0;padding:11px 14px;border:2px solid var(--line);border-radius:999px;background:var(--bg);color:var(--ink);font:inherit}
.send .btn{padding:11px 20px}
.outbox{margin-top:18px}
.outbox h3{font-size:1rem;margin:0 0 6px}
.outbox p{margin:0 0 8px;color:var(--muted);font-size:.92rem}
.outbox pre{margin:0;padding:12px 14px;background:var(--ink);color:var(--bg);border-radius:12px;overflow-x:auto;font-size:.85rem;line-height:1.5}

footer{padding:26px 0 40px;color:var(--muted);font-size:.95rem}

@media (max-width:820px){
  nav{display:none}
  .hero-grid,.info,.book-grid{grid-template-columns:1fr}
  .cup{width:150px;justify-self:start}
  .sec{padding:44px 0}
  .map{height:280px}
}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>

<header>
  <div class="wrap bar">
    <a class="logo" href="#top">
      <svg width="30" height="30" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M6 12h17v8a7 7 0 0 1-7 7h-3a7 7 0 0 1-7-7z"/><path d="M23 14h2.5a3 3 0 0 1 0 6H23"/><path d="M12 4c-1 2 1 3 0 5M17 4c-1 2 1 3 0 5"/></svg>
      Горнятко
    </a>
    <nav aria-label="Розділи сторінки">
      <a href="#menu">Меню</a>
      <a href="#info">Години і карта</a>
      <a href="#book">Бронювання</a>
    </nav>
    <a class="btn" href="#book">Забронювати</a>
  </div>
</header>

<main id="top">
  <section class="hero">
    <div class="wrap hero-grid">
      <div>
        <h1>Кава, яку не хочеться допивати поспіхом</h1>
        <p class="lead">Невелика кавʼярня біля дому. Свіжообсмажена кава, сніданки до 14:00 і столик, який можна забронювати за хвилину.</p>
        <div class="actions">
          <a class="btn" href="#book">Забронювати столик</a>
          <a class="btn ghost" href="#menu">Дивитись меню</a>
        </div>
      </div>
      <svg class="cup" viewBox="0 0 240 240" fill="none" stroke="currentColor" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M50 90h120v50a50 50 0 0 1-50 50h-20a50 50 0 0 1-50-50z"/>
        <path d="M170 105h14a24 24 0 0 1 0 48h-14"/>
        <path d="M30 208h160"/>
        <path d="M85 30c-8 14 8 22 0 38M120 24c-8 14 8 22 0 38M155 30c-8 14 8 22 0 38"/>
      </svg>
    </div>
  </section>

  <section class="sec alt" id="menu">
    <div class="wrap">
      <h2>Меню</h2>
      <div class="tabs" role="tablist" id="tabs"></div>
      <ul class="menu" id="menuList"></ul>
    </div>
  </section>

  <section class="sec" id="info">
    <div class="wrap info">
      <div>
        <h2>Години роботи</h2>
        <table>
          <tr id="rowWeek"><td>Пн–Пт</td><td>08:00–21:00</td></tr>
          <tr id="rowWeekend"><td>Сб–Нд</td><td>09:00–22:00</td></tr>
        </table>
        <p class="addr"><strong>Київ, вул. Прикладна, 1</strong></p>
        <p class="addr"><a href="https://www.google.com/maps/search/?api=1&amp;query=50.4501,30.5234">Відкрити в Google Maps</a></p>
      </div>
      <iframe class="map" title="Карта: розташування кавʼярні" loading="lazy"
        src="https://www.openstreetmap.org/export/embed.html?bbox=30.5134%2C50.4451%2C30.5334%2C50.4551&amp;layer=mapnik&amp;marker=50.4501%2C30.5234"></iframe>
    </div>
  </section>

  <section class="sec alt" id="book">
    <div class="wrap book-grid">
      <div>
        <h2>Бронювання столика</h2>
        <p>Напишіть у чат, коли й на скільки людей хочете прийти. Чат перевірить вільні столики й підтвердить бронь.</p>
        <p class="note">Демо-версія: чат тут працює за сценарієм. У фінальній версії відповіді формує AI-модель, а заявки надходять власнику.</p>
        <div class="outbox">
          <h3>Що отримує кавʼярня</h3>
          <p id="outNote">Поки жодної заявки. Забронюйте столик у чаті, і тут зʼявиться запис.</p>
          <pre id="outPre" hidden></pre>
        </div>
      </div>
      <div class="chat">
        <div class="chat-head">Чат бронювання</div>
        <div class="log" id="log" aria-live="polite"></div>
        <div class="chips" id="chips"></div>
        <form class="send" id="chatForm" autocomplete="off">
          <input id="chatInput" type="text" aria-label="Ваше повідомлення" placeholder="Напишіть повідомлення">
          <button class="btn" type="submit">Надіслати</button>
        </form>
      </div>
    </div>
  </section>
</main>

<footer>
  <div class="wrap">© 2026 Горнятко. Київ, вул. Прикладна, 1. +38 000 000 00 00</div>
</footer>

<script>
const MENU = {
  'Кава': [
    ['Еспресо', 'подвійний', 55], ['Американо', '', 60], ['Капучино', '', 75],
    ['Флет вайт', '', 85], ['Раф', 'ванільний', 95], ['Фільтр-кава', 'на вибір', 65]
  ],
  'Сніданки': [
    ['Яєчня з томатами', 'з хлібом на заквасці', 130], ['Гранола з йогуртом', 'сезонні ягоди', 120],
    ['Тост з авокадо', 'зі зливочним сиром', 150], ['Сендвіч з індичкою', '', 145]
  ],
  'Десерти': [
    ['Круасан', 'масляний', 70], ['Чізкейк', 'щодня свіжий', 110],
    ['Брауні', 'з горіхами', 85], ['Сирники', 'зі сметаною', 120]
  ]
};
const HOURS = { 0: [9, 22], 1: [8, 21], 2: [8, 21], 3: [8, 21], 4: [8, 21], 5: [8, 21], 6: [9, 22] };
const $ = id => document.getElementById(id);

function renderMenu(cat) {
  $('menuList').replaceChildren(...MENU[cat].map(([n, d, p]) => {
    const li = document.createElement('li');
    const left = document.createElement('span');
    left.className = 'name';
    left.textContent = n;
    if (d) {
      const sub = document.createElement('span');
      sub.className = 'desc';
      sub.textContent = d;
      left.append(sub);
    }
    const dots = document.createElement('span');
    dots.className = 'dots';
    const price = document.createElement('span');
    price.className = 'price';
    price.textContent = p + ' грн';
    li.append(left, dots, price);
    return li;
  }));
  document.querySelectorAll('.tab').forEach(b => b.setAttribute('aria-selected', String(b.textContent === cat)));
}
Object.keys(MENU).forEach(cat => {
  const b = document.createElement('button');
  b.type = 'button';
  b.className = 'tab';
  b.setAttribute('role', 'tab');
  b.textContent = cat;
  b.addEventListener('click', () => renderMenu(cat));
  $('tabs').append(b);
});
renderMenu('Кава');

const dow = new Date().getDay();
$(dow === 0 || dow === 6 ? 'rowWeekend' : 'rowWeek').className = 'today';

const dateKey = d => d.getFullYear() + '-' + (d.getMonth() + 1) + '-' + d.getDate();
const pad2 = n => String(n).padStart(2, '0');
const hhmm = m => pad2(Math.floor(m / 60)) + ':' + pad2(m % 60);
const dayLabel = d => d.toLocaleDateString('uk-UA', { weekday: 'long', day: 'numeric', month: 'long' });
function hash(s) {
  let h = 2166136261;
  for (const ch of s) { h ^= ch.charCodeAt(0); h = Math.imul(h, 16777619); }
  return (h >>> 0) % 100;
}
function freeSlots(date, guests) {
  const [o, c] = HOURS[date.getDay()];
  const now = new Date();
  const isToday = date.toDateString() === now.toDateString();
  const nowMin = now.getHours() * 60 + now.getMinutes();
  const out = [];
  for (let m = o * 60; m <= (c - 1) * 60; m += 30) {
    if (isToday && m < nowMin + 30) continue;
    if (hash(dateKey(date) + m) < (guests > 4 ? 55 : 35)) continue;
    out.push(m);
  }
  return out;
}

function parseGuests(text) {
  const m = text.match(/\d+/);
  if (m) return +m[0];
  const words = [['один', 1], ['одн', 1], ['дво', 2], ['трьох', 3], ['троє', 3], ['чотир', 4], ['четвер', 4], ['шість', 6], ['шестер', 6], ['п’ят', 5], ['пʼят', 5], ['п\'ят', 5], ['шіст', 6]];
  const low = text.toLowerCase();
  for (const [w, n] of words) if (low.includes(w)) return n;
  return null;
}
function parseDate(text) {
  const low = text.toLowerCase();
  const base = new Date();
  base.setHours(0, 0, 0, 0);
  const plus = n => { const d = new Date(base); d.setDate(d.getDate() + n); return d; };
  if (low.includes('післязавтра')) return plus(2);
  if (low.includes('завтра')) return plus(1);
  if (low.includes('сьогодн')) return plus(0);
  const dm = low.match(/(\d{1,2})[./](\d{1,2})/);
  if (dm) {
    let d = new Date(base.getFullYear(), +dm[2] - 1, +dm[1]);
    if (d < base) d = new Date(base.getFullYear() + 1, +dm[2] - 1, +dm[1]);
    return d.getDate() === +dm[1] ? d : null;
  }
  const days = [[/неділ/, 0], [/понеділ/, 1], [/вівтор/, 2], [/серед/, 3], [/четвер/, 4], [/п.?ятн/, 5], [/субот/, 6]];
  for (const [re, n] of days) {
    if (re.test(low)) {
      const diff = (n - base.getDay() + 7) % 7;
      return plus(diff);
    }
  }
  return null;
}
function parseTime(text) {
  const low = text.toLowerCase();
  const m = low.match(/(\d{1,2})(?:[:.](\d{2}))?/);
  if (!m) return null;
  let h = +m[1];
  const min = m[2] ? +m[2] : 0;
  if (h < 12 && /вечор|по обід/.test(low)) h += 12;
  if (h > 23 || min > 59) return null;
  return h * 60 + min;
}

const b = { guests: null, date: null, time: null, name: '', phone: '' };
let step = 'guests';
const bookings = [];

function addMsg(who, text) {
  const d = document.createElement('div');
  d.className = 'msg ' + who;
  d.textContent = text;
  $('log').append(d);
  $('log').scrollTop = $('log').scrollHeight;
}
function setChips(list) {
  $('chips').replaceChildren(...list.map(label => {
    const btn = document.createElement('button');
    btn.type = 'button';
    btn.textContent = label;
    btn.addEventListener('click', () => handle(label));
    return btn;
  }));
}
function bot(text, chips) {
  setChips([]);
  setTimeout(() => { addMsg('bot', text); setChips(chips || []); }, 350);
}
function reset() {
  Object.assign(b, { guests: null, date: null, time: null, name: '', phone: '' });
  step = 'guests';
}
const askGuests = () => bot('Привіт! Допоможу забронювати столик. На скільки гостей?', ['1', '2', '3', '4', '5', '6']);

function handle(raw) {
  const text = raw.trim();
  if (!text) return;
  addMsg('me', text);
  if (/спочатку|скасув|заново|нове бронювання/i.test(text)) {
    reset();
    return askGuests();
  }

  if (step === 'guests') {
    const n = parseGuests(text);
    if (!n || n < 1) return bot('Напишіть, будь ласка, кількість гостей числом, наприклад 2.', ['1', '2', '3', '4', '5', '6']);
    if (n > 8) return bot('Для компанії понад 8 осіб краще зателефонувати: +38 000 000 00 00. Або вкажіть меншу кількість.');
    b.guests = n;
    step = 'date';
    return bot('Гостей: ' + n + '. На який день?', ['Сьогодні', 'Завтра', 'Післязавтра']);
  }

  if (step === 'date') {
    const d = parseDate(text);
    const today = new Date();
    today.setHours(0, 0, 0, 0);
    if (!d) return bot('Не вдалося розпізнати дату. Напишіть, наприклад: завтра, пʼятниця або 25.11.', ['Сьогодні', 'Завтра', 'Післязавтра']);
    if (d < today || d - today > 30 * 86400000) return bot('Бронюємо на місяць наперед. Оберіть іншу дату.', ['Сьогодні', 'Завтра', 'Післязавтра']);
    const slots = freeSlots(d, b.guests);
    if (!slots.length) return bot('На ' + dayLabel(d) + ' вільних столиків немає. Оберіть інший день.', ['Завтра', 'Післязавтра']);
    b.date = d;
    step = 'time';
    const show = slots.filter((_, i) => i % 2 === 0).slice(0, 8).map(hhmm);
    return bot('На ' + dayLabel(d) + ' є вільні столики. Оберіть час або напишіть свій.', show);
  }

  if (step === 'time') {
    const m = parseTime(text);
    const slots = freeSlots(b.date, b.guests);
    if (m === null) return bot('Не вдалося розпізнати час. Напишіть, наприклад: 19:00.', slots.slice(0, 8).map(hhmm));
    if (m % 30 !== 0) return bot('Бронюємо на початок години або пів години, наприклад 19:00 чи 19:30.', slots.slice(0, 8).map(hhmm));
    if (!slots.includes(m)) {
      const [o, c] = HOURS[b.date.getDay()];
      const why = (m < o * 60 || m > (c - 1) * 60)
        ? 'У цей день ми працюємо з ' + pad2(o) + ':00 до ' + pad2(c) + ':00, останнє бронювання за годину до закриття.'
        : 'На ' + hhmm(m) + ' вільного столика немає.';
      return bot(why + ' Вільно: ' + slots.slice(0, 8).map(hhmm).join(', ') + '.', slots.slice(0, 8).map(hhmm));
    }
    b.time = m;
    step = 'name';
    return bot('Добре, ' + hhmm(m) + '. Як вас звати?');
  }

  if (step === 'name') {
    if (text.length > 40) return bot('Напишіть коротше, достатньо імені.');
    b.name = text;
    step = 'phone';
    return bot(b.name + ', залиште номер телефону на випадок, якщо доведеться уточнити бронь.');
  }

  if (step === 'phone') {
    if (text.replace(/\D/g, '').length < 10) return bot('Схоже, номер неповний. Напишіть його повністю, наприклад 050 123 45 67.');
    b.phone = text;
    step = 'confirm';
    return bot('Перевірте, будь ласка:\n' + dayLabel(b.date) + ', ' + hhmm(b.time) + '\nГостей: ' + b.guests + '\nІмʼя: ' + b.name + '\nТелефон: ' + b.phone + '\n\nПідтверджуємо?', ['Підтверджую', 'Почати спочатку']);
  }

  if (step === 'confirm') {
    if (/так|підтвер|ок|добре|гаразд|да/i.test(text)) {
      const id = 1000 + Math.floor(Math.random() * 9000);
      const rec = {
        id: '#' + id,
        date: b.date.getFullYear() + '-' + pad2(b.date.getMonth() + 1) + '-' + pad2(b.date.getDate()),
        time: hhmm(b.time),
        guests: b.guests,
        name: b.name,
        phone: b.phone,
        status: 'confirmed'
      };
      bookings.push(rec);
      renderOutbox();
      step = 'done';
      return bot('Готово, столик заброньовано. Номер заявки: ' + rec.id + '. Чекаємо вас: ' + dayLabel(b.date) + ', ' + hhmm(b.time) + '.', ['Нове бронювання']);
    }
    return bot('Напишіть «підтверджую» або почніть спочатку.', ['Підтверджую', 'Почати спочатку']);
  }

  reset();
  askGuests();
}

function renderOutbox() {
  $('outNote').textContent = 'Так заявка зʼявляється у власника (у фінальній версії: Telegram і таблиця):';
  const pre = $('outPre');
  pre.hidden = false;
  pre.textContent = JSON.stringify(bookings[bookings.length - 1], null, 2);
}

$('chatForm').addEventListener('submit', e => {
  e.preventDefault();
  const v = $('chatInput').value;
  $('chatInput').value = '';
  handle(v);
});

askGuests();
</script>
</body>
</html>
