<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Для Полины</title>
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      background: radial-gradient(circle at top, #273952 0%, #161d2b 70%);
      color: #fffaf2;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      overflow-x: hidden;
    }

    .screen {
      display: none;
      width: 100%;
      max-width: 560px;
      animation: fadeIn 0.35s ease;
    }

    .screen.active {
      display: block;
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(8px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .envelope-card {
      background: #fff8eb;
      color: #232029;
      border-radius: 22px;
      padding: 44px 28px 34px;
      text-align: center;
      cursor: pointer;
      box-shadow: 0 18px 45px rgba(0, 0, 0, 0.45);
      border: 2px solid #e6c588;
      position: relative;
      transition: transform 0.2s ease;
    }

    .envelope-card:hover {
      transform: translateY(-3px);
    }

    .envelope-flap {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 54px;
      background: #f3e2c1;
      border-bottom: 2px solid #e6c588;
      border-radius: 20px 20px 50% 50% / 20px 20px 26px 26px;
    }

    .to-line {
      margin-top: 18px;
      font-size: 1.5rem;
      font-weight: 700;
      line-height: 1.35;
    }

    .tap-hint {
      margin-top: 26px;
      font-size: 0.72rem;
      letter-spacing: 0.04em;
      color: #7c7385;
    }

    .letter-card {
      background: #fffaf0;
      color: #232029;
      border-radius: 22px;
      padding: 28px 24px;
      text-align: center;
      box-shadow: 0 18px 45px rgba(0, 0, 0, 0.45);
      border: 2px solid #e6c588;
    }

    .greeting-text {
      font-size: 1.25rem;
      font-weight: 700;
      line-height: 1.45;
      margin: 0 0 20px;
      white-space: pre-line;
    }

    .letter-photo {
      width: 100%;
      max-height: 360px;
      object-fit: contain;
      border-radius: 14px;
      background: #1b2230;
      margin-bottom: 22px;
    }

    .btn {
      background: #d9534f;
      color: #ffffff;
      border: none;
      border-radius: 999px;
      padding: 13px 24px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 6px 18px rgba(217, 83, 79, 0.35);
      transition: transform 0.15s ease, background 0.2s ease;
    }

    .btn:hover {
      background: #c2433f;
      transform: scale(1.02);
    }

    .tree-screen {
      text-align: center;
    }

    .tree-title {
      margin: 0 0 6px;
      font-size: 1.4rem;
    }

    .tree-subtitle {
      margin: 0 0 18px;
      font-size: 0.92rem;
      color: #d6e0f0;
    }

    .tree-wrapper {
      position: relative;
      width: 320px;
      height: 390px;
      margin: 0 auto 20px;
    }

    .star {
      position: absolute;
      top: 4px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 2rem;
      z-index: 3;
      filter: drop-shadow(0 0 10px rgba(255, 215, 90, 0.8));
    }

    .tier {
      position: absolute;
      left: 50%;
      transform: translateX(-50%);
      width: 0;
      height: 0;
      border-style: solid;
      border-color: transparent;
    }

    .tier-1 {
      top: 34px;
      border-left: 72px solid transparent;
      border-right: 72px solid transparent;
      border-bottom: 105px solid #2e8b57;
      z-index: 2;
    }

    .tier-2 {
      top: 108px;
      border-left: 108px solid transparent;
      border-right: 108px solid transparent;
      border-bottom: 125px solid #257549;
      z-index: 1;
    }

    .tier-3 {
      top: 196px;
      border-left: 145px solid transparent;
      border-right: 145px solid transparent;
      border-bottom: 142px solid #1d5e3a;
      z-index: 0;
    }

    .trunk {
      position: absolute;
      bottom: 8px;
      left: 50%;
      transform: translateX(-50%);
      width: 44px;
      height: 46px;
      background: #6b4226;
      border-radius: 6px;
    }

    .ornament {
      position: absolute;
      width: 34px;
      height: 34px;
      border-radius: 50%;
      border: 2px solid rgba(255, 255, 255, 0.75);
      color: #ffffff;
      font-weight: 700;
      font-size: 0.85rem;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      z-index: 4;
      transform: translate(-50%, -50%);
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.35);
      transition: transform 0.15s ease;
    }

    .ornament:hover {
      transform: translate(-50%, -50%) scale(1.14);
    }

    .ornament.opened {
      box-shadow: 0 0 0 3px #ffd166, 0 4px 10px rgba(0, 0, 0, 0.35);
    }

    .quote-box {
      background: rgba(255, 250, 240, 0.96);
      color: #232029;
      border-radius: 18px;
      padding: 18px 20px;
      text-align: left;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
      min-height: 92px;
    }

    .quote-label {
      font-size: 0.82rem;
      font-weight: 700;
      color: #b8433e;
      margin-bottom: 6px;
    }

    .quote-text {
      margin: 0;
      font-size: 0.98rem;
      line-height: 1.5;
      white-space: pre-line;
    }
  </style>
</head>
<body>
  <div class="screen active" id="closedScreen">
    <div class="envelope-card" id="openEnvelopeBtn" role="button" tabindex="0">
      <div class="envelope-flap"></div>
      <div class="to-line">Адресовано Полине</div>
      <div class="tap-hint">нажми</div>
    </div>
  </div>

  <div class="screen" id="openScreen">
    <div class="letter-card">
      <p class="greeting-text">поля, поздравляю тебя с новым годом!!! я тебя очень люблю</p>
      <img
        class="letter-photo"
        src="IMG_3916.jpeg"
        alt="Картинка внутри открытки"
      />
      <button class="btn" id="toTreeBtn" type="button">Закрыть открытку и перейти к ёлке</button>
    </div>
  </div>

  <div class="screen tree-screen" id="treeScreen">
    <h1 class="tree-title">Новогодняя ёлка</h1>
    <p class="tree-subtitle">Нажимай на игрушки по очереди, чтобы открыть цитаты</p>

    <div class="tree-wrapper" id="treeWrapper">
      <div class="star">⭐</div>
      <div class="tier tier-1"></div>
      <div class="tier tier-2"></div>
      <div class="tier tier-3"></div>
      <div class="trunk"></div>
    </div>

    <div class="quote-box">
      <div class="quote-label" id="quoteLabel">Игрушка не выбрана</div>
      <p class="quote-text" id="quoteText">Нажми на любую игрушку на ёлке, чтобы прочитать сообщение.</p>
    </div>
  </div>

  <script>
    const quotes = [
      "крымский хан и представитель петербургского княжества",
      "петя прости\n\nничего я буду любить тебя даже если у тебя было 100 мужчин до меня",
      "привит полинко це я дашоджо из магiческо бiтвi",
      "мы как гофуши кф и бесто френдо",
      "Слушайте, я понимаю какой у меня типаж персонажей видимо.\n1. Подходит песня \"ред липстик\" овсянкин.\n2. Идентифицирует себя Гофуши.\n3. Похожи на меня.\n4. Умные.",
      "мдааа вот слабачки ваши ао3 не выпускают главы из-за камней в почках и колледжа а вот наша слоняра смогла выложить полностью трудности отношений с сатору годжо несмотря на тяжелую степень аутизма пока ей пытались перегрызть кабель от аппарата жизнеобеспечения фанатики с*тос*г☠💀💀",
      "Лучшая подруга шипперит гофуши. Сегодня срочно вызвали на совещание в гофуши кф. Вернулась поздно и ничего не объяснила. Сказала лишь собирать вещи и бежать в магазин за продуктами на две недели. Сейчас едем куда-то далеко за город. Не знаю что происходит, но мне кажется началось...",
      "хочу сериал наша юность арки: \nлайоши\nпоследняя глава жжк \nфд ивк в январе 2025\nсинева и конфликт с разумовской\nочередь додо\nгофуши",
      "мамо ишьюс",
      "кто нибудь обьяснит почему фаенон не колит оземпик я же дал ему косарь",
      "поiздка в пiтер поiхали пiшли в ростiкс погулялi",
      "это фаенон мидей давай продадим квартиру я хочу танцевать тик ток танцы"
    ];

    const ornamentPositions = [
      { left: "50%", top: "24%", color: "#e63946" },
      { left: "41%", top: "33%", color: "#ffb703" },
      { left: "59%", top: "33%", color: "#3a86ff" },
      { left: "34%", top: "45%", color: "#fb8500" },
      { left: "50%", top: "44%", color: "#e63946" },
      { left: "66%", top: "45%", color: "#8338ec" },
      { left: "27%", top: "59%", color: "#3a86ff" },
      { left: "42%", top: "58%", color: "#ff006e" },
      { left: "58%", top: "58%", color: "#ffb703" },
      { left: "73%", top: "59%", color: "#e63946" },
      { left: "35%", top: "71%", color: "#8338ec" },
      { left: "65%", top: "71%", color: "#fb8500" }
    ];

    const closedScreen = document.getElementById("closedScreen");
    const openScreen = document.getElementById("openScreen");
    const treeScreen = document.getElementById("treeScreen");
    const openEnvelopeBtn = document.getElementById("openEnvelopeBtn");
    const toTreeBtn = document.getElementById("toTreeBtn");
    const treeWrapper = document.getElementById("treeWrapper");
    const quoteLabel = document.getElementById("quoteLabel");
    const quoteText = document.getElementById("quoteText");

    openEnvelopeBtn.addEventListener("click", () => {
      closed
