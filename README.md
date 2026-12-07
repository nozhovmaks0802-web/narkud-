
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#090910">
  <meta name="description" content="Narkud — короткие истории в анимации. Необычные сюжеты, неожиданные повороты и новые миры.">
  <meta property="og:type" content="website">
  <meta property="og:title" content="Narkud — истории в анимации">
  <meta property="og:description" content="Истории, которые оживают.">
  <title>Narkud — истории в анимации</title>

  <style>
    :root {
      color-scheme: dark;
      --bg: #090910;
      --panel: #12121d;
      --text: #f7f6ff;
      --muted: #aaa9bd;
      --purple: #a78bfa;
      --cyan: #5eead4;
      --line: rgba(255,255,255,.1);
    }

    * { box-sizing: border-box; }

    html {
      scroll-behavior: smooth;
      scroll-padding-top: 90px;
    }

    body {
      margin: 0;
      background:
        radial-gradient(ellipse at 78% -10%,rgba(119,83,220,.2),transparent 36%),
        #090910;
      color: var(--text);
      font: 16px/1.65 system-ui, sans-serif;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .wrap {
      width: min(1160px,calc(100% - 42px));
      margin: auto;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(9,9,16,.88);
      backdrop-filter: blur(18px);
      border-bottom: 1px solid var(--line);
    }

    nav {
      height: 76px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .brand {
      font-size: 1.5rem;
      font-weight: 950;
      letter-spacing: .12em;
    }

    .brand span { color: var(--purple); }

    .navlinks {
      display: flex;
      gap: 30px;
      color: var(--muted);
    }

    .navlinks a:hover { color: white; }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 12px 19px;
      border-radius: 12px;
      background: linear-gradient(110deg,var(--purple),#8c78e8);
      color: #100d1b;
      font-weight: 850;
      transition: .2s;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .ghost {
      background: rgba(255,255,255,.03);
      border: 1px solid var(--line);
      color: white;
    }

    .hero {
      min-height: 610px;
      padding: 95px 0 82px;
      display: grid;
      grid-template-columns: 1.08fr .92fr;
      align-items: center;
      gap: 60px;
    }

    .eyebrow {
      color: var(--cyan);
      font-size: .76rem;
      font-weight: 850;
      letter-spacing: .19em;
      text-transform: uppercase;
    }

    h1 {
      font-size: clamp(3.6rem,8vw,7rem);
      line-height: .94;
      letter-spacing: -.075em;
      margin: 20px 0 25px;
    }

    h1 span {
      background: linear-gradient(100deg,#c4b5fd,#67e8d3);
      background-clip: text;
      -webkit-background-clip: text;
      color: transparent;
    }

    .lead {
      color: var(--muted);
      font-size: 1.13rem;
      max-width: 580px;
      margin-bottom: 30px;
    }

    .actions {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
    }

    .hero-art {
      min-height: 390px;
      display: grid;
      place-items: center;
      position: relative;
      overflow: hidden;
      border: 1px solid var(--line);
      border-radius: 30px;
      background: linear-gradient(145deg,rgba(167,139,250,.2),rgba(94,234,212,.08)),var(--panel);
    }

    .hero-art:before,
    .hero-art:after {
      content: "";
      position: absolute;
      width: 310px;
      height: 310px;
      border: 1px solid rgba(255,255,255,.13);
      border-radius: 50%;
    }

    .hero-art:after {
      width: 430px;
      height: 430px;
    }

    .orbit {
      position: absolute;
      width: 480px;
      height: 160px;
      border: 1px solid rgba(94,234,212,.28);
      border-radius: 50%;
      transform: rotate(-32deg);
    }

    .play-mark {
      z-index: 1;
      width: 112px;
      height: 112px;
      display: grid;
      place-items: center;
      border-radius: 34px;
      background: linear-gradient(135deg,#c4b5fd,#5eead4);
      color: #100d1b;
      font-size: 2.4rem;
    }

    section.content-section {
      padding: 58px 0;
    }

    .section-head {
      margin-bottom: 27px;
    }

    h2 {
      font-size: clamp(1.9rem,4vw,2.65rem);
      line-height: 1.1;
      margin: 8px 0 0;
    }

    .sub {
      color: var(--muted);
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(3,1fr);
      gap: 18px;
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: 20px;
      overflow: hidden;
      transition: .22s;
    }

    .card:hover {
      transform: translateY(-5px);
      border-color: var(--purple);
    }

    .thumb {
      aspect-ratio: 16/9;
      display: grid;
      place-items: center;
      background: linear-gradient(135deg,#25203b,#111c29);
      color: #d9ceff;
      font-size: 2.5rem;
    }

    .card-body { padding: 20px; }

    .tag {
      font-size: .7rem;
      color: var(--cyan);
      font-weight: 850;
      letter-spacing: .14em;
      text-transform: uppercase;
    }

    .card h3 {
      font-size: 1.13rem;
      margin: 8px 0;
    }

    .card p {
      color: var(--muted);
      font-size: .92rem;
    }

    .card-link {
      color: #c8b8ff;
      font-weight: 800;
    }

    .about {
      display: grid;
      grid-template-columns: .8fr 1.2fr;
      gap: 36px;
      align-items: center;
      padding: 38px;
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: 26px;
    }

    .about-mark {
      font-size: 4rem;
      font-weight: 950;
      color: var(--purple);
    }

    .about p { color: var(--muted); }

    .social {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      margin-top: 24px;
    }

    .join {
      margin: 58px 0 75px;
      padding: 38px;
      border-radius: 24px;
      text-align: center;
      background: linear-gradient(115deg,rgba(167,139,250,.16),rgba(94,234,212,.08)),var(--panel);
      border: 1px solid var(--line);
    }

    .join p {
      color: var(--muted);
      margin: 10px auto 22px;
      max-width: 560px;
    }

    footer {
      border-top: 1px solid var(--line);
      padding: 27px 0;
      color: #85849a;
      font-size: .86rem;
    }

    .foot {
      display: flex;
      justify-content: space-between;
      gap: 15px;
      flex-wrap: wrap;
    }

    @media(max-width:800px) {
      .hero {
        min-height: auto;
        padding: 75px 0 55px;
        gap: 35px;
      }

      .cards { grid-template-columns: 1fr 1fr; }
      .about { grid-template-columns: 1fr; }
    }

    @media(max-width:620px) {
      .hero {
        grid-template-columns: 1fr;
        padding: 62px 0 35px;
      }

      .hero-art { min-height: 260px; }
      .cards { grid-template-columns: 1fr; }
      .about { padding: 25px; }
      .join { padding: 28px 20px; }
    }
  </style>
</head>

<body>

<header>
  <div class="wrap">
    <nav>
      <a class="brand" href="#top">NAR<span>K</span>UD</a>

      <div class="navlinks">
        <a href="#videos">Истории</a>
        <a href="#about">О канале</a>
        <a href="#social">Соцсети</a>
      </div>

      <a class="btn ghost" href="#videos">Смотреть истории ↗</a>
    </nav>
  </div>
</header>

<main id="top">
<div class="wrap">

<section class="hero">
  <div>
    <div class="eyebrow">Истории, которые оживают</div>

    <h1>Мир <span>Narkud</span></h1>

    <p class="lead">
      Необычные сюжеты, неожиданные повороты
      и короткие истории в анимационном формате.
      Выбирай историю и погружайся в новый мир.
    </p>

    <div class="actions">
      <a class="btn" href="#videos">Смотреть видео ▶</a>
      <a class="btn ghost" href="#about">О проекте</a>
    </div>
  </div>

  <div class="hero-art">
    <div class="orbit"></div>
    <div class="play-mark">▶</div>
  </div>
</section>

<section class="content-section" id="videos">
  <div class="section-head">
    <div class="eyebrow">Свежие выпуски</div>
    <h2>Истории канала</h2>
    <p class="sub">Выбирай выпуск и отправляйся навстречу приключениям.</p>
  </div>

  <div class="cards">

    <article class="card">
      <div class="thumb">⌁</div>
      <div class="card-body">
        <div class="tag">Приключение</div>
        <h3>24 часа на необитаемом острове</h3>
        <p>Герой оказывается вдали от дома. Сможет ли он найти путь обратно?</p>
        <span class="card-link">Скоро на канале →</span>
      </div>
    </article>

    <article class="card">
      <div class="thumb">✧</div>
      <div class="card-body">
        <div class="tag">Фантастика</div>
        <h3>Путешествие в 2126 год</h3>
        <p>Неожиданное путешествие в будущее и встреча с роботом-помощником Рэем.</p>
        <span class="card-link">Скоро на канале →</span>
      </div>
    </article>

    <article class="card">
      <div class="thumb">◈</div>
      <div class="card-body">
        <div class="tag">Новая история</div>
        <h3>Продолжение следует…</h3>
        <p>Впереди новые персонажи, необычные миры и неожиданные повороты.</p>
        <span class="card-link">Следи за обновлениями →</span>
      </div>
    </article>

  </div>
</section>

<section class="content-section" id="about">
  <div class="about">

    <div>
      <div class="eyebrow">Кто мы</div>
      <div class="about-mark">NARKUD.</div>
    </div>

    <div>
      <h2>Добро пожаловать в мой мир!</h2>

      <p>
        Narkud — канал с короткими историями в мультфильмах.
        Здесь фантазия превращается в сюжеты, обычные герои
        попадают в необычные обстоятельства, а каждый выпуск
        открывает новую историю. Подписывайся, чтобы не пропустить продолжение!
      </p>

      <div class="social" id="social">
        <a class="btn ghost" href="https://www.youtube.com/@narkud"
           target="_blank" rel="noopener noreferrer">YouTube ↗</a>

        <a class="btn ghost" href="https://www.tiktok.com/@narkudhistory"
           target="_blank" rel="noopener noreferrer">TikTok ↗</a>

        <a class="btn ghost" href="https://t.me/narkud"
           target="_blank" rel="noopener noreferrer">Telegram ↗</a>
      </div>
    </div>

  </div>
</section>

<section class="join">
  <div class="eyebrow">Оставайся на связи</div>
  <h2>Новая история уже близко</h2>

  <p>
    Заглядывай в Telegram-канал Narkud,
    чтобы узнавать о новых выпусках и обновлениях.
  </p>

  <a class="btn" href="https://t.me/narkud"
     target="_blank" rel="noopener noreferrer">
    Перейти в Telegram ↗
  </a>
</section>

</div>
</main>

<footer>
  <div class="wrap foot">
    <span>© <span id="year"></span> <strong>Narkud</strong>. Все права защищены.</span>
    <span>Создано для историй, которые хочется досмотреть.</span>
  </div>
</footer>

<script>
  document.getElementById('year').textContent =
    new Date().getFullYear();
</script>

</body>
</html>
# narkud-
