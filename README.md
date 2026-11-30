<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#8b1025">
<title>24 días para Rosita ❤️</title>
<style>
/* =========================================================
   CALENDARIO DE ADVIENTO PARA ROSITA
   Archivo único: index.html
   Personaliza los textos y reemplaza los archivos de ejemplo
   por tus propias fotografías, audios y videos.
   ========================================================= */

:root {
  --red: #8b1025;
  --red-dark: #4e0717;
  --red-light: #c92d48;
  --gold: #f5d78e;
  --cream: #fff8ed;
  --white: #ffffff;
  --green: #174b38;
  --shadow: 0 18px 55px rgba(32, 0, 10, .28);
}


* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}


html {
  scroll-behavior: smooth;
}


body {
  min-height: 100vh;
  overflow-x: hidden;
  color: var(--cream);
  font-family: Georgia, "Times New Roman", serif;
  background:
    radial-gradient(circle at 15% 10%, rgba(255,255,255,.12), transparent 25%),
    radial-gradient(circle at 85% 25%, rgba(245,215,142,.12), transparent 22%),
    linear-gradient(145deg, #3e0614, #86132a 48%, #3b0718);
}


button,
input {
  font: inherit;
}


button {
  cursor: pointer;
}


.snow-layer {
  position: fixed;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
  z-index: 20;
}


.snowflake {
  position: absolute;
  top: -30px;
  color: white;
  opacity: .8;
  user-select: none;
  animation: snowfall linear infinite;
  text-shadow: 0 0 8px rgba(255,255,255,.7);
}


@keyframes snowfall {
  to {
    transform: translate3d(70px, 110vh, 0) rotate(360deg);
  }
}

.light-string {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 34px;
  z-index: 25;
  display: flex;
  justify-content: space-around;
  pointer-events: none;
  border-top: 2px solid rgba(245,215,142,.55);
}


.bulb {
  width: 11px;
  height: 17px;
  border-radius: 50% 50% 45% 45%;
  background: #fff4b5;
  box-shadow: 0 0 12px #fff4b5, 0 0 25px #fff4b5;
  animation: blink 1.6s infinite alternate;
}


.bulb:nth-child(3n) {
  background: #ff6c83;
  box-shadow: 0 0 12px #ff6c83, 0 0 25px #ff6c83;
  animation-delay: .5s;
}


.bulb:nth-child(3n + 1) {
  background: #9ff0c3;
  box-shadow: 0 0 12px #9ff0c3, 0 0 25px #9ff0c3;
  animation-delay: 1s;
}


@keyframes blink {
  from { opacity: .45; transform: scale(.85); }
  to { opacity: 1; transform: scale(1.12); }
}

.page {
  width: min(1120px, 92%);
  margin: auto;
  padding: 75px 0 55px;
}


.hero {
  text-align: center;
  padding: 45px 20px 35px;
  animation: appear 1.2s ease both;
}


.eyebrow {
  color: var(--gold);
  letter-spacing: 4px;
  text-transform: uppercase;
  font-size: .78rem;
  margin-bottom: 18px;
}


.hero h1 {
  font-size: clamp(2.5rem, 7vw, 5.4rem);
  line-height: 1.02;
  text-shadow: 0 5px 25px rgba(0,0,0,.35);
}


.hero h1 span {
  color: var(--gold);
  font-style: italic;
}


.hero-text {
  max-width: 680px;
  margin: 22px auto 0;
  color: #ffe9e5;
  line-height: 1.8;
  font-size: 1.08rem;
}


.heart-mark {
  display: inline-block;
  color: #ff8ca0;
  font-size: 2.1rem;
  margin-top: 18px;
  animation: heartbeat 1.2s infinite;
}


@keyframes heartbeat {
  0%, 100% { transform: scale(1); }
  15% { transform: scale(1.22); }
  30% { transform: scale(1); }
  45% { transform: scale(1.15); }
}

.top-controls {
  display: flex;
  justify-content: center;
  gap: 12px;
  flex-wrap: wrap;
  margin: 22px 0 35px;
}


.control-button,
.primary-button,
.secondary-button {
  border: 1px solid rgba(245,215,142,.65);
  border-radius: 999px;
  padding: 12px 19px;
  color: var(--cream);
  background: rgba(255,255,255,.1);
  transition: transform .25s, background .25s, box-shadow .25s;
}


.control-button:hover,
.primary-button:hover,
.secondary-button:hover {
  transform: translateY(-3px);
  background: rgba(255,255,255,.2);
  box-shadow: 0 8px 22px rgba(0,0,0,.2);
}


.primary-button {
  background: linear-gradient(135deg, #e4b95f, #f7e3a8);
  color: #4b1420;
  font-weight: bold;
}


.progress-wrap {
  width: min(500px, 100%);
  margin: 0 auto 36px;
  text-align: center;
}


.progress-label {
  color: #ffe6c1;
  margin-bottom: 9px;
  font-size: .92rem;
}


.progress-track {
  height: 10px;
  border-radius: 20px;
  background: rgba(255,255,255,.18);
  overflow: hidden;
  border: 1px solid rgba(255,255,255,.2);
}


.progress-fill {
  height: 100%;
  width: 0%;
  background: linear-gradient(90deg, #e7b95c, #fff1b9);
  border-radius: inherit;
  transition: width .6s ease;
}


.section-title {
  text-align: center;
  color: var(--gold);
  font-size: clamp(1.7rem, 4vw, 2.5rem);
  margin: 20px 0 10px;
}


.section-subtitle {
  text-align: center;
  color: #f8dedc;
  margin-bottom: 28px;
  line-height: 1.6;
}


.calendar {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 17px;
}


.day-card {
  position: relative;
  min-height: 150px;
  border: 1px solid rgba(245,215,142,.62);
  border-radius: 20px;
  padding: 17px 12px;
  color: var(--cream);
  background:
    linear-gradient(145deg, rgba(255,255,255,.17), rgba(255,255,255,.045)),
    #741126;
  box-shadow: 0 9px 22px rgba(0,0,0,.2);
  overflow: hidden;
  transition: transform .25s, box-shadow .25s, filter .25s;
}


.day-card::before {
  content: "";
  position: absolute;
  inset: 7px;
  border: 1px solid rgba(245,215,142,.28);
  border-radius: 14px;
  pointer-events: none;
}


.day-card:hover:not(:disabled) {
  transform: translateY(-7px) rotate(-1deg);
  box-shadow: 0 16px 30px rgba(0,0,0,.3);
}


.day-card:disabled {
  cursor: not-allowed;
  filter: saturate(.55);
  opacity: .78;
}


.day-card.unlocked {
  background: linear-gradient(145deg, #a51e37, #641026);
}


.day-number {
  display: block;
  font-size: 2.8rem;
  line-height: 1;
  color: var(--gold);
  margin-bottom: 10px;
  text-shadow: 0 3px 10px rgba(0,0,0,.3);
}


.day-icon {
  display: block;
  font-size: 1.5rem;
  margin-bottom: 7px;
}


.day-name {
  display: block;
  font-size: .88rem;
  line-height: 1.35;
}


.lock-note {
  display: block;
  margin-top: 7px;
  font-size: .72rem;
  color: #f5d7d2;
}


footer {
  text-align: center;
  padding: 45px 12px 10px;
  color: #f8dfdc;
  line-height: 1.8;
}


footer strong {
  color: var(--gold);
}


/* Ventana de cada sorpresa */
.modal {
  position: fixed;
  inset: 0;
  z-index: 50;
  display: none;
  align-items: center;
  justify-content: center;
  padding: 18px;
  background: rgba(18,0,7,.82);
  backdrop-filter: blur(9px);
}


.modal.show {
  display: flex;
  animation: fadeIn .35s ease both;
}


.modal-panel {
  position: relative;
  width: min(760px, 100%);
  max-height: 88vh;
  overflow-y: auto;
  padding: 34px 25px;
  border: 1px solid rgba(245,215,142,.7);
  border-radius: 25px;
  background:
    radial-gradient(circle at top right, rgba(245,215,142,.16), transparent 35%),
    linear-gradient(145deg, #fff9ef, #f7e9df);
  color: #572031;
  box-shadow: var(--shadow);
  animation: modalPop .55s cubic-bezier(.2,.8,.2,1) both;
}


.close-modal {
  position: sticky;
  float: right;
  top: 0;
  border: 0;
  width: 38px;
  height: 38px;
  border-radius: 50%;
  color: white;
  background: #8b1025;
  font-size: 1.2rem;
}


.modal-kicker {
  color: #9b5260;
  letter-spacing: 2px;
  text-transform: uppercase;
  font-size: .72rem;
  margin: 8px 0 10px;
}


.modal-title {
  color: #85152c;
  font-size: clamp(1.7rem, 5vw, 2.6rem);
  margin: 0 35px 18px 0;
  line-height: 1.15;
}


.modal-content {
  font-size: 1.04rem;
  line-height: 1.8;
}


.modal-content p {
  margin: 12px 0;
}


.modal-content .gold-text {
  color: #a16a17;
  font-style: italic;
}


.modal-content img,
.modal-content video {
  max-width: 100%;
  border-radius: 16px;
  display: block;
  margin: 18px auto;
  box-shadow: 0 8px 25px rgba(70,20,30,.18);
}


.modal-content audio {
  width: 100%;
  margin: 14px 0;
}


.modal-content input[type="text"] {
  width: 100%;
  border: 1px solid #d8b9a9;
  border-radius: 12px;
  padding: 12px;
  margin: 8px 0;
  color: #572031;
  background: white;
}


.modal-content button {
  margin: 8px 5px 8px 0;
}


.letter-envelope {
  width: 190px;
  height: 125px;
  margin: 25px auto;
  position: relative;
  background: #b82c45;
  border-radius: 8px;
  cursor: pointer;
  box-shadow: 0 12px 25px rgba(100,10,30,.2);
  perspective: 600px;
}


.letter-envelope::before {
  content: "";
  position: absolute;
  inset: 0;
  background: #d64b60;
  clip-path: polygon(0 0, 50% 58%, 100% 0);
  transform-origin: top;
  transition: transform .8s;
  z-index: 2;
}


.letter-envelope.open::before {
  transform: rotateX(180deg);
}


.envelope-paper {
  position: absolute;
  left: 12px;
  right: 12px;
  bottom: 8px;
  height: 85px;
  background: #fff9eb;
  border-radius: 5px;
  transition: transform .8s;
}


.letter-envelope.open .envelope-paper {
  transform: translateY(-55px);
}


.envelope-hint {
  text-align: center;
  color: #8b1025;
  font-size: .9rem;
}


.reason-list {
  list-style: none;
  display: grid;
  gap: 10px;
  margin-top: 18px;
}


.reason-list li {
  padding: 11px 14px;
  border-radius: 12px;
  background: #fff;
  border-left: 4px solid #d7a94f;
  animation: slideUp .5s both;
}


.heart-rain-area {
  position: relative;
  height: 240px;
  border-radius: 18px;
  overflow: hidden;
  background: linear-gradient(#ffe8ed, #fff7ed);
}


.falling-heart {
  position: absolute;
  top: -35px;
  color: #e34a6b;
  animation: heartFall 3.8s linear forwards;
}


@keyframes heartFall {
  to { transform: translateY(290px) rotate(360deg); opacity: 0; }
}

.photo-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}


.photo-slot {
  min-height: 145px;
  border: 2px dashed #d6b6a4;
  border-radius: 14px;
  display: grid;
  place-items: center;
  text-align: center;
  padding: 12px;
  background: rgba(255,255,255,.65);
  color: #98616a;
}


.poem-line {
  opacity: 0;
  transform: translateY(12px);
  animation: poemAppear .8s forwards;
  margin: 12px 0;
  text-align: center;
  color: #7e1a31;
  font-style: italic;
}


@keyframes poemAppear {
  to { opacity: 1; transform: translateY(0); }
}

.quiz-option {
  display: block;
  width: 100%;
  text-align: left;
  border: 1px solid #d8b9a9;
  border-radius: 12px;
  padding: 12px;
  margin: 8px 0;
  background: white;
  color: #572031;
}


.quiz-option:hover {
  background: #fff0e8;
}


.secret-box {
  border: 1px dashed #b77c38;
  border-radius: 16px;
  padding: 18px;
  background: #fff;
  text-align: center;
}


.secret-message {
  display: none;
  margin-top: 16px;
  font-style: italic;
}


.secret-message.visible {
  display: block;
  animation: appear .8s ease both;
}


.puzzle-board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 5px;
  max-width: 330px;
  margin: 18px auto;
}


.puzzle-piece {
  min-height: 90px;
  border: 2px solid #d9b9a6;
  border-radius: 8px;
  background: #f7e6d9;
  color: #7d2638;
  font-size: 1.7rem;
  font-weight: bold;
}


.puzzle-piece.selected {
  background: #f4d79a;
}


.memory-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 9px;
}


.memory-card {
  min-height: 85px;
  border-radius: 12px;
  border: 1px solid #d6b99f;
  background: #8b1025;
  color: #fff;
  font-size: 1.5rem;
}


.memory-card.revealed {
  background: #fff;
  color: #7d1c32;
}


.wheel {
  width: min(260px, 75vw);
  aspect-ratio: 1;
  border-radius: 50%;
  margin: 20px auto;
  border: 8px solid #d7aa52;
  background: conic-gradient(#9d1b35 0 25%, #f3d58e 25% 50%, #174b38 50% 75%, #d34b5f 75%);
  display: grid;
  place-items: center;
  color: white;
  font-size: 2rem;
  box-shadow: 0 10px 25px rgba(0,0,0,.2);
  transition: transform 3s cubic-bezier(.12,.75,.12,1);
}


.gift-box {
  width: 180px;
  height: 130px;
  position: relative;
  margin: 35px auto;
  cursor: pointer;
  animation: giftBounce 2s infinite;
}


.gift-base {
  position: absolute;
  bottom: 0;
  width: 180px;
  height: 100px;
  border-radius: 8px;
  background: #b8203d;
}


.gift-lid {
  position: absolute;
  top: 12px;
  left: -8px;
  width: 196px;
  height: 35px;
  border-radius: 7px;
  background: #e3b657;
  transition: transform .7s;
  transform-origin: left bottom;
}


.gift-ribbon {
  position: absolute;
  top: 12px;
  left: 72px;
  width: 35px;
  height: 118px;
  background: #f9e9b4;
}


.gift-box.open .gift-lid {
  transform: translateY(-55px) rotate(-15deg);
}


.gift-box.open {
  animation: none;
}


@keyframes giftBounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

.final-stars {
  text-align: center;
  font-size: 2rem;
  letter-spacing: 9px;
  color: #d5a447;
  animation: sparkle 1.5s infinite alternate;
}


@keyframes sparkle {
  from { opacity: .55; transform: scale(.96); }
  to { opacity: 1; transform: scale(1.05); }
}

@keyframes appear {
  from { opacity: 0; transform: translateY(18px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes modalPop {
  from { opacity: 0; transform: scale(.88) translateY(20px); }
  to { opacity: 1; transform: scale(1) translateY(0); }
}

@keyframes slideUp {
  from { opacity: 0; transform: translateY(15px); }
  to { opacity: 1; transform: translateY(0); }
}

.countdown {
  text-align: center;
  margin: 25px auto;
  color: #ffe8bd;
  line-height: 1.8;
}


.small-note {
  color: #956b69;
  font-size: .86rem;
  text-align: center;
  margin-top: 15px;
}


@media (max-width: 760px) {
  .calendar {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 11px;
  }

  .day-card {
    min-height: 135px;
    padding: 14px 7px;
  }

  .day-number {
    font-size: 2.25rem;
  }

  .day-name {
    font-size: .78rem;
  }

  .modal-panel {
    padding: 25px 17px;
  }
}

@media (max-width: 430px) {
  .calendar {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .photo-grid {
    grid-template-columns: 1fr;
  }

  .hero {
    padding-top: 35px;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
    transition-duration: .01ms !important;
  }
}
</style>
</head>
<body>
<div class="snow-layer" id="snowLayer" aria-hidden="true"></div>
<div class="light-string" aria-hidden="true">
  <span class="bulb"></span><span class="bulb"></span><span class="bulb"></span>
  <span class="bulb"></span><span class="bulb"></span><span class="bulb"></span>
  <span class="bulb"></span><span class="bulb"></span><span class="bulb"></span>
  <span class="bulb"></span><span class="bulb"></span><span class="bulb"></span>
  <span class="bulb"></span><span class="bulb"></span><span class="bulb"></span>
</div>

<main class="page">
  <header class="hero">
    <p class="eyebrow">Una Navidad llena de pequeños momentos</p>
    <h1>Para mi <span>Rosita</span></h1>
    <p class="hero-text">
      24 días, 24 sorpresas y una sola intención:
      recordarte lo especial que eres para mí.
      Cada ventanita guarda un detalle preparado con mucho cariño.
    </p>
    <div class="heart-mark">♥</div>
  </header>

  <div class="top-controls">
    <button class="control-button" id="musicButton" type="button">♫ Activar música</button>
    <button class="control-button" id="todayButton" type="button">Ver el día de hoy</button>
  </div>

  <div class="progress-wrap">
    <p class="progress-label" id="progressLabel">0 de 24 sorpresas descubiertas</p>
    <div class="progress-track">
      <div class="progress-fill" id="progressFill"></div>
    </div>
  </div>

  <section aria-labelledby="calendarTitle">
    <h2 class="section-title" id="calendarTitle">Tu calendario de adviento</h2>
    <p class="section-subtitle">
      Abre una sorpresa cada día, desde el 1 hasta el 24 de diciembre.
      Las casillas se desbloquean automáticamente según la fecha.
    </p>
    <div class="calendar" id="calendar"></div>
  </section>

  <div class="countdown" id="countdown">
    La magia de diciembre está esperando por ti ❤️
  </div>

  <footer>
    Hecho con cariño, especialmente para <strong>Rosita</strong>.<br>
    <span>Que cada día te regale una razón para sonreír. ❤️</span>
  </footer>
</main>

<div class="modal" id="surpriseModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
  <div class="modal-panel">
    <button class="close-modal" id="closeModal" aria-label="Cerrar">×</button>
    <p class="modal-kicker" id="modalKicker">Una sorpresa para ti</p>
    <h2 class="modal-title" id="modalTitle"></h2>
    <div class="modal-content" id="modalContent"></div>
  </div>
</div>

<audio id="backgroundMusic" loop>
  <!-- Cambia navidad.mp3 por el nombre de tu archivo musical -->
  <source src="navidad.mp3" type="audio/mpeg">
</audio>

<script>
/* =========================================================
   DATOS DE LAS 24 SORPRESAS
   Cambia los textos de ejemplo y los nombres de archivos.
   Para fotos: coloca los archivos junto a index.html.
   ========================================================= */

const surprises = [
  {
    day: 1,
    icon: "💌",
    name: "Una carta navideña",
    type: "letter",
    title: "Una carta para mi Rosita",
    text: "Mi linda Rosita: en esta Navidad quería regalarte algo que no se envuelve con papel, sino que se prepara con cariño. Gracias por formar parte de mis días, por tu sonrisa y por todos esos pequeños momentos que hacen tan bonito lo nuestro. Deseo que esta temporada te encuentre rodeada de alegría y que nunca olvides lo importante que eres para mí. Con mucho cariño, Piero. ❤️"
  },
  {
    day: 2,
    icon: "💗",
    name: "10 razones por las que te amo",
    type: "reasons",
    title: "Diez razones que me recuerdan a ti",
    items: [
      "Por tu sonrisa, que puede mejorar cualquier día.",
      "Por tu mirada, que tiene algo que siempre me encanta.",
      "Por tu forma de ser.",
      "Por las conversaciones que compartimos.",
      "Por hacer especiales los momentos sencillos.",
      "Por tu manera de demostrar cariño.",
      "Por las risas que tenemos juntos.",
      "Por todo lo que aprendo a tu lado.",
      "Por los recuerdos que seguimos construyendo.",
      "Porque eres tú, Rosita, y eso ya es muy especial."
    ]
  },
  {
    day: 3,
    icon: "🎵",
    name: "Una canción dedicada",
    type: "song",
    title: "Esta canción es para ti",
    text: "Hay canciones que, apenas empiezan, nos hacen pensar en alguien especial. Esta es una de ellas. ❤️",
    file: "cancion-dedicada.mp3"
  },
  {
    day: 4,
    icon: "💞",
    name: "Lluvia de corazones",
    type: "hearts",
    title: "Una lluvia de cariño",
    text: "Si pudiera convertir todo el cariño que te tengo en algo visible, probablemente se vería así."
  },
  {
    day: 5,
    icon: "📸",
    name: "Nuestra galería",
    type: "gallery",
    title: "Pequeños instantes, grandes recuerdos",
    photos: [
      { file: "foto1.jpg", caption: "Un recuerdo que guardo con cariño." },
      { file: "foto2.jpg", caption: "Una fotografía, muchas emociones." },
      { file: "foto3.jpg", caption: "Qué bonito es compartir momentos contigo." },
      { file: "foto4.jpg", caption: "Y todavía nos quedan muchos recuerdos por crear." }
    ]
  },
  {
    day: 6,
    icon: "📝",
    name: "Un poema para ti",
    type: "poem",
    title: "Un poema para Rosita",
    lines: [
      "Hay sonrisas que iluminan los días,",
      "miradas que se quedan en la memoria,",
      "y personas que, sin hacer ruido,",
      "se convierten en una parte bonita de nuestra historia.",
      "Tú eres una de esas personas,",
      "y qué bonito es poder decírtelo."
    ]
  },
  {
    day: 7,
    icon: "❓",
    name: "Test sobre nosotros",
    type: "quiz",
    title: "¿Cuánto recuerdas de nosotros?",
    questions: [
      {
        q: "¿Qué detalle tuyo me encanta especialmente?",
        options: ["Tu sonrisa y tu mirada", "Tu color favorito", "Tu forma de c
