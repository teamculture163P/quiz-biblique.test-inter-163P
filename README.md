# quiz-biblique.test-inter-163P
<!DOCTYPE html>

<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Parole de Vie — Quiz Biblique</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700;900&family=Crimson+Pro:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">
<style>
:root {
  --gold: #c9a84c;
  --gold-light: #f0d080;
  --gold-dark: #7a5f1a;
  --deep: #0d0a05;
  --panel: #1a1408;
  --panel2: #231c0a;
  --text: #f5e8c0;
  --red: #c0392b;
  --green: #1a7a4a;
  --blue: #1a4a7a;
  --purple: #5a1a7a;
}

- { margin:0; padding:0; box-sizing:border-box; }

body {
font-family: ‘Crimson Pro’, Georgia, serif;
background: var(–deep);
color: var(–text);
min-height: 100vh;
overflow-x: hidden;
}

/* ── ANIMATED BACKGROUND ── */
body::before {
content:’’;
position:fixed; inset:0;
background:
radial-gradient(ellipse 80% 60% at 50% 0%, rgba(201,168,76,0.08) 0%, transparent 70%),
radial-gradient(ellipse 60% 80% at 100% 100%, rgba(90,26,122,0.12) 0%, transparent 60%),
radial-gradient(ellipse 50% 50% at 0% 50%, rgba(26,74,122,0.08) 0%, transparent 60%);
pointer-events:none; z-index:0;
}

.stars {
position:fixed; inset:0; z-index:0; pointer-events:none;
background-image:
radial-gradient(1px 1px at 10% 15%, rgba(240,208,128,0.6) 0%, transparent 100%),
radial-gradient(1px 1px at 25% 40%, rgba(240,208,128,0.4) 0%, transparent 100%),
radial-gradient(1px 1px at 40% 8%,  rgba(240,208,128,0.5) 0%, transparent 100%),
radial-gradient(1px 1px at 60% 25%, rgba(240,208,128,0.3) 0%, transparent 100%),
radial-gradient(1px 1px at 75% 55%, rgba(240,208,128,0.5) 0%, transparent 100%),
radial-gradient(1px 1px at 85% 10%, rgba(240,208,128,0.4) 0%, transparent 100%),
radial-gradient(1px 1px at 92% 70%, rgba(240,208,128,0.3) 0%, transparent 100%),
radial-gradient(1px 1px at 15% 80%, rgba(240,208,128,0.4) 0%, transparent 100%),
radial-gradient(1px 1px at 50% 90%, rgba(240,208,128,0.3) 0%, transparent 100%),
radial-gradient(2px 2px at 35% 65%, rgba(240,208,128,0.2) 0%, transparent 100%);
}

/* ── SCREENS ── */
.screen { display:none; position:relative; z-index:1; min-height:100vh; padding:20px; }
.screen.active { display:flex; flex-direction:column; align-items:center; justify-content:center; }

/* ── DIVIDER ── */
.divider {
display:flex; align-items:center; gap:12px; width:100%; max-width:500px; margin:16px 0;
}
.divider::before, .divider::after {
content:’’; flex:1; height:1px;
background:linear-gradient(90deg, transparent, var(–gold-dark), transparent);
}
.divider span { color:var(–gold); font-size:1.2em; }

/* ── LOGO / TITLE ── */
.logo-wrap { text-align:center; margin-bottom:30px; }
.logo-cross {
font-size:3em; color:var(–gold); text-shadow:0 0 30px rgba(201,168,76,0.5);
animation: glow 3s ease-in-out infinite;
}
@keyframes glow {
0%,100%{text-shadow:0 0 20px rgba(201,168,76,0.4);}
50%{text-shadow:0 0 50px rgba(201,168,76,0.9), 0 0 80px rgba(201,168,76,0.3);}
}
.game-title {
font-family:‘Cinzel Decorative’, serif;
font-size:clamp(1.8em,5vw,3em);
color:var(–gold-light);
letter-spacing:3px;
text-shadow:0 2px 20px rgba(201,168,76,0.4);
line-height:1.2;
}
.game-sub { font-style:italic; color:rgba(240,208,128,0.6); font-size:1.1em; margin-top:6px; }

/* ── CARD ── */
.card {
background:linear-gradient(135deg, var(–panel) 0%, var(–panel2) 100%);
border:1px solid rgba(201,168,76,0.3);
border-radius:16px;
padding:32px;
width:100%; max-width:620px;
box-shadow:0 8px 40px rgba(0,0,0,0.6), inset 0 1px 0 rgba(201,168,76,0.1);
position:relative;
}
.card::before {
content:’’;
position:absolute; inset:0;
border-radius:16px;
background:linear-gradient(135deg,rgba(201,168,76,0.04) 0%,transparent 100%);
pointer-events:none;
}

/* ── PLAYERS SETUP ── */
.player-count-btns { display:flex; gap:12px; justify-content:center; margin:20px 0; }
.count-btn {
width:60px; height:60px;
border-radius:50%;
border:2px solid var(–gold-dark);
background:transparent;
color:var(–gold);
font-family:‘Cinzel Decorative’,serif;
font-size:1.4em;
cursor:pointer;
transition:all .3s;
}
.count-btn:hover, .count-btn.selected {
background:var(–gold);
color:var(–deep);
border-color:var(–gold);
box-shadow:0 0 20px rgba(201,168,76,0.5);
transform:scale(1.1);
}

.player-inputs { display:flex; flex-direction:column; gap:12px; margin:20px 0; }
.player-input-row {
display:flex; align-items:center; gap:12px;
}
.player-color-dot {
width:18px; height:18px; border-radius:50%; flex-shrink:0;
}
.player-name-input {
flex:1; padding:12px 16px;
background:rgba(255,255,255,0.05);
border:1px solid rgba(201,168,76,0.25);
border-radius:8px;
color:var(–text);
font-family:‘Crimson Pro’,serif;
font-size:1.1em;
transition:border-color .3s;
}
.player-name-input:focus { outline:none; border-color:var(–gold); }

/* ── BUTTON ── */
.btn {
display:inline-block; padding:14px 36px;
border:none; border-radius:30px; cursor:pointer;
font-family:‘Cinzel Decorative’,serif;
font-size:1em; letter-spacing:1px;
transition:all .3s;
}
.btn-gold {
background:linear-gradient(135deg, var(–gold-dark) 0%, var(–gold) 50%, var(–gold-dark) 100%);
background-size:200% auto;
color:var(–deep);
box-shadow:0 4px 20px rgba(201,168,76,0.3);
}
.btn-gold:hover {
background-position:right center;
box-shadow:0 6px 30px rgba(201,168,76,0.5);
transform:translateY(-2px);
}
.btn-outline {
background:transparent;
border:1px solid var(–gold-dark);
color:var(–gold);
}
.btn-outline:hover { border-color:var(–gold); background:rgba(201,168,76,0.1); }
.btn-sm { padding:8px 20px; font-size:0.75em; }

/* ── SCOREBOARD ── */
.scoreboard {
display:flex; gap:8px; flex-wrap:wrap; justify-content:center;
margin-bottom:20px;
}
.score-chip {
display:flex; flex-direction:column; align-items:center;
padding:10px 16px; border-radius:12px;
border:2px solid;
min-width:90px;
transition:all .3s;
}
.score-chip.active-player { transform:scale(1.1); box-shadow:0 0 20px currentColor; }
.score-chip .chip-name { font-size:0.85em; font-weight:600; }
.score-chip .chip-score { font-family:‘Cinzel Decorative’,serif; font-size:1.6em; }
.score-chip .chip-streak { font-size:0.75em; opacity:.7; }

/* ── QUESTION CARD ── */
.q-header {
display:flex; justify-content:space-between; align-items:center; margin-bottom:16px;
}
.q-label {
font-family:‘Cinzel Decorative’,serif;
font-size:0.8em; color:var(–gold); letter-spacing:2px;
}
.q-timer-ring {
position:relative; width:60px; height:60px;
}
.q-timer-ring svg { transform:rotate(-90deg); }
.q-timer-ring circle {
fill:none; stroke-width:4;
stroke-dasharray:163; stroke-dashoffset:0;
transition:stroke-dashoffset 1s linear, stroke .5s;
}
.timer-bg { stroke:rgba(201,168,76,0.15); }
.timer-fg { stroke:var(–gold); }
.timer-num {
position:absolute; inset:0;
display:flex; align-items:center; justify-content:center;
font-family:‘Cinzel Decorative’,serif;
font-size:1.1em; color:var(–gold-light);
}

.q-text {
font-size:clamp(1em,2.5vw,1.3em);
line-height:1.7;
color:var(–text);
margin-bottom:24px;
min-height:80px;
}

/* ── ANSWER OPTIONS ── */
.options-grid {
display:grid; grid-template-columns:1fr 1fr;
gap:10px; margin-bottom:20px;
}
.opt-btn {
padding:16px 12px;
background:rgba(255,255,255,0.04);
border:1px solid rgba(201,168,76,0.2);
border-radius:10px;
color:var(–text);
font-family:‘Crimson Pro’,serif;
font-size:1em; line-height:1.4;
cursor:pointer;
transition:all .25s;
text-align:left;
position:relative; overflow:hidden;
}
.opt-btn::before {
content:’’; position:absolute; inset:0;
background:linear-gradient(135deg,rgba(201,168,76,0.1) 0%,transparent 100%);
opacity:0; transition:opacity .3s;
}
.opt-btn:hover:not(:disabled)::before { opacity:1; }
.opt-btn:hover:not(:disabled) {
border-color:rgba(201,168,76,0.5);
transform:translateY(-1px);
}
.opt-btn:disabled { cursor:default; }
.opt-btn.correct {
background:rgba(26,122,74,0.3);
border-color:#1a7a4a;
box-shadow:0 0 15px rgba(26,122,74,0.3);
}
.opt-btn.wrong {
background:rgba(192,57,43,0.3);
border-color:#c0392b;
}
.opt-btn.reveal {
background:rgba(26,74,122,0.3);
border-color:#1a4a7a;
}
.opt-letter {
display:inline-block; width:24px; height:24px;
border-radius:50%;
background:rgba(201,168,76,0.15);
border:1px solid rgba(201,168,76,0.3);
text-align:center; line-height:24px;
font-family:‘Cinzel Decorative’,serif;
font-size:0.7em; color:var(–gold);
margin-right:8px; flex-shrink:0;
float:left;
}

/* ── CURRENT PLAYER BANNER ── */
.current-player-banner {
display:flex; align-items:center; gap:10px; justify-content:center;
padding:10px 20px; border-radius:30px;
border:1px solid; margin-bottom:16px;
font-size:1.1em; font-weight:600;
animation:pulse-in .5s ease;
}
@keyframes pulse-in {
from{transform:scale(0.9);opacity:0;}
to{transform:scale(1);opacity:1;}
}

/* ── FEEDBACK OVERLAY ── */
.feedback-overlay {
position:fixed; inset:0; z-index:100;
display:flex; align-items:center; justify-content:center;
background:rgba(0,0,0,0.7);
backdrop-filter:blur(4px);
opacity:0; pointer-events:none;
transition:opacity .3s;
}
.feedback-overlay.show { opacity:1; pointer-events:all; }
.feedback-box {
background:linear-gradient(135deg,var(–panel) 0%,var(–panel2) 100%);
border:2px solid;
border-radius:20px;
padding:40px;
text-align:center;
max-width:420px; width:90%;
transform:scale(0.8);
transition:transform .3s;
}
.feedback-overlay.show .feedback-box { transform:scale(1); }
.feedback-icon { font-size:4em; margin-bottom:12px; }
.feedback-title { font-family:‘Cinzel Decorative’,serif; font-size:1.6em; margin-bottom:8px; }
.feedback-sub { font-style:italic; opacity:0.8; font-size:1.1em; }
.feedback-points {
font-family:‘Cinzel Decorative’,serif; font-size:2em;
margin:16px 0;
}

/* ── PODIUM ── */
.podium-wrap {
display:flex; align-items:flex-end; justify-content:center;
gap:16px; margin:30px 0;
}
.podium-col { display:flex; flex-direction:column; align-items:center; gap:8px; }
.podium-name { font-size:0.95em; font-weight:600; text-align:center; }
.podium-score { font-family:‘Cinzel Decorative’,serif; font-size:1.4em; }
.podium-block {
width:80px; border-radius:8px 8px 0 0;
display:flex; align-items:center; justify-content:center;
font-family:‘Cinzel Decorative’,serif; font-size:1.4em; color:var(–deep);
}
.podium-1 { height:140px; background:linear-gradient(180deg,#f0d080,#c9a84c); }
.podium-2 { height:100px; background:linear-gradient(180deg,#d0d0d0,#999); }
.podium-3 { height:70px; background:linear-gradient(180deg,#e08060,#a05030); }

/* ── PROGRESS ── */
.q-progress {
display:flex; gap:4px; margin-bottom:16px;
}
.q-dot {
flex:1; height:4px; border-radius:2px;
background:rgba(201,168,76,0.15);
transition:background .5s;
}
.q-dot.done { background:var(–gold); }
.q-dot.current { background:var(–gold-light); animation:blink .8s ease-in-out infinite; }
@keyframes blink{0%,100%{opacity:1;}50%{opacity:0.4;}}

/* ── COMBO BADGE ── */
.combo-badge {
display:inline-block; padding:4px 12px; border-radius:20px;
font-family:‘Cinzel Decorative’,serif; font-size:0.75em;
background:linear-gradient(135deg,rgba(201,168,76,0.2),rgba(201,168,76,0.05));
border:1px solid rgba(201,168,76,0.3);
color:var(–gold-light);
opacity:0; transition:opacity .3s;
margin-left:8px;
}
.combo-badge.show { opacity:1; }

/* ── RESPONSIVE ── */
@media(max-width:500px){
.options-grid { grid-template-columns:1fr; }
.podium-block { width:60px; }
.card { padding:20px; }
}

/* ── CONFETTI ── */
.confetti-piece {
position:fixed; width:8px; height:8px; z-index:200;
border-radius:2px; pointer-events:none;
animation:confetti-fall 3s ease-in forwards;
}
@keyframes confetti-fall {
0%{transform:translateY(-20px) rotate(0deg);opacity:1;}
100%{transform:translateY(100vh) rotate(720deg);opacity:0;}
}

/* ── CATEGORY BADGE ── */
.cat-badge {
display:inline-block; padding:3px 12px; border-radius:12px;
font-size:0.75em; letter-spacing:1px;
background:rgba(201,168,76,0.1);
border:1px solid rgba(201,168,76,0.25);
color:var(–gold);
margin-bottom:12px;
}
</style>

</head>
<body>
<div class="stars"></div>

<!-- ══════════════ SCREEN 1 : ACCUEIL ══════════════ -->

<div id="screen-home" class="screen active">
  <div class="logo-wrap">
    <div class="logo-cross">✦</div>
    <div class="game-title">Parole de Vie</div>
    <div class="game-sub">Quiz Biblique Multijoueur</div>
  </div>
  <div class="card" style="text-align:center">
    <p style="color:rgba(240,208,128,0.7);margin-bottom:24px;font-style:italic;font-size:1.1em;">
      « Ta parole est une lampe à mes pieds, et une lumière sur mon sentier »<br>
      <span style="font-size:0.85em">— Psaumes 119:105</span>
    </p>
    <div class="divider"><span>✦</span></div>
    <div style="display:flex;flex-direction:column;gap:12px;align-items:center;margin-top:20px;">
      <button class="btn btn-gold" onclick="showSetup()">🎮 Nouvelle Partie</button>
      <button class="btn btn-outline btn-sm" onclick="showHowToPlay()">📖 Comment jouer</button>
    </div>
  </div>
</div>

<!-- ══════════════ SCREEN 2 : SETUP ══════════════ -->

<div id="screen-setup" class="screen">
  <div class="logo-wrap">
    <div class="game-title" style="font-size:1.8em;">Configuration</div>
  </div>
  <div class="card">
    <p style="text-align:center;color:var(--gold);font-family:'Cinzel Decorative',serif;font-size:0.85em;letter-spacing:2px;margin-bottom:12px;">NOMBRE DE JOUEURS</p>
    <div class="player-count-btns">
      <button class="count-btn" onclick="selectCount(2)">2</button>
      <button class="count-btn" onclick="selectCount(3)">3</button>
      <button class="count-btn" onclick="selectCount(4)">4</button>
      <button class="count-btn" onclick="selectCount(5)">5</button>
      <button class="count-btn" onclick="selectCount(6)">6</button>
    </div>
    <div class="divider"><span>✦</span></div>
    <div id="player-inputs" class="player-inputs"></div>
    <div class="divider"><span>✦</span></div>
    <p style="text-align:center;color:var(--gold);font-family:'Cinzel Decorative',serif;font-size:0.85em;letter-spacing:2px;margin-bottom:12px;">QUESTIONS PAR JOUEUR</p>
    <div style="display:flex;gap:10px;justify-content:center;margin-bottom:20px;">
      <button class="count-btn" id="qpj-5" onclick="selectQpJ(5)">5</button>
      <button class="count-btn" id="qpj-10" onclick="selectQpJ(10)">10</button>
      <button class="count-btn" id="qpj-15" onclick="selectQpJ(15)">15</button>
    </div>
    <div style="text-align:center;margin-top:10px;">
      <button class="btn btn-gold" onclick="startGame()">Commencer ✦</button>
      <button class="btn btn-outline btn-sm" style="margin-left:10px;" onclick="goHome()">← Retour</button>
    </div>
  </div>
</div>

<!-- ══════════════ SCREEN 3 : JEU ══════════════ -->

<div id="screen-game" class="screen" style="justify-content:flex-start;padding-top:20px;">
  <div style="width:100%;max-width:700px;">
    <div id="scoreboard" class="scoreboard"></div>
    <div class="card">
      <div id="current-banner" class="current-player-banner"></div>
      <div id="q-progress" class="q-progress"></div>
      <div class="q-header">
        <div>
          <div class="q-label" id="q-label">QUESTION 1/15</div>
          <div id="q-cat" class="cat-badge">Temps d'Activité</div>
        </div>
        <div class="q-timer-ring">
          <svg width="60" height="60" viewBox="0 0 60 60">
            <circle class="timer-bg" cx="30" cy="30" r="26"/>
            <circle class="timer-fg" id="timer-circle" cx="30" cy="30" r="26"/>
          </svg>
          <div class="timer-num" id="timer-num">25</div>
        </div>
      </div>
      <div id="q-text" class="q-text"></div>
      <div id="options-grid" class="options-grid"></div>
    </div>
  </div>
</div>

<!-- ══════════════ SCREEN 4 : FIN ══════════════ -->

<div id="screen-end" class="screen">
  <div class="logo-wrap">
    <div class="logo-cross">✦</div>
    <div class="game-title" style="font-size:1.8em;">Résultats</div>
  </div>
  <div class="card" style="max-width:700px;">
    <div id="podium-wrap" class="podium-wrap"></div>
    <div class="divider"><span>✦</span></div>
    <div id="full-results" style="margin:20px 0;display:flex;flex-direction:column;gap:8px;"></div>
    <div class="divider"><span>✦</span></div>
    <p id="winner-verse" style="text-align:center;font-style:italic;color:rgba(240,208,128,0.7);margin:16px 0;font-size:1.05em;"></p>
    <div style="text-align:center;display:flex;gap:12px;justify-content:center;flex-wrap:wrap;">
      <button class="btn btn-gold" onclick="showSetup()">🔄 Rejouer</button>
      <button class="btn btn-outline btn-sm" onclick="goHome()">🏠 Accueil</button>
    </div>
  </div>
</div>

<!-- ══════════════ FEEDBACK OVERLAY ══════════════ -->

<div class="feedback-overlay" id="feedback-overlay">
  <div class="feedback-box" id="feedback-box">
    <div class="feedback-icon" id="fb-icon"></div>
    <div class="feedback-title" id="fb-title"></div>
    <div class="feedback-points" id="fb-points"></div>
    <div class="feedback-sub" id="fb-sub"></div>
    <button class="btn btn-gold" style="margin-top:20px;" id="fb-next-btn" onclick="nextTurn()">Suivant →</button>
  </div>
</div>

<script>
/* ══════════════ DATA ══════════════ */
const QUESTIONS = [
  {
    q: "Quelles sont les deux alliances que Dieu a établies avec le peuple d'Israël qui a quitté l'Égypte ?",
    opts: ["Alliance du Sinaï et alliance sacerdotale","Alliance d'Abraham et alliance de Noé","Alliance de David et alliance du désert","Alliance d'Ésaïe et alliance du Temple"],
    correct: 0, cat: "Alliances", points: 100
  },
  {
    q: "Quel est le but de Dieu en créant le monde physique ?",
    opts: ["Restaurer les hommes et la terre, et régner","Punir les pécheurs et récompenser les justes","Créer un paradis pour les anges","Tester la foi de l'humanité uniquement"],
    correct: 0, cat: "Création", points: 100
  },
  {
    q: "Qui est le pasteur qui a vu les choses du ciel et les a accomplies sur terre au temps de Moïse ?",
    opts: ["Moïse (Ex 25:8-9)","Aaron (Ex 28:1)","Josué (Jos 1:1)","Samuel (1 Sam 3:1)"],
    correct: 0, cat: "Pasteurs", points: 100
  },
  {
    q: "Dans Ésaïe 1:1–2:4, quel sera l'accomplissement de la paix ?",
    opts: ["Transformer les lances en faucilles","Détruire tous les ennemis d'Israël","Construire un nouveau Temple","Envoyer un ange de guerre"],
    correct: 0, cat: "Prophéties", points: 100
  },
  {
    q: "Pourquoi la révélation est-elle importante selon Mt 11:27 et Jn 17:3 ?",
    opts: ["Pour obtenir la vie éternelle en connaissant le vrai Dieu","Pour accomplir toutes les lois de l'Ancien Testament","Pour recevoir des dons spirituels miraculeux","Pour comprendre toute la théologie"],
    correct: 0, cat: "Révélation", points: 100
  },
  {
    q: "Pourquoi le peuple élu du tabernacle a-t-il été vaincu par le groupe du dragon (Apocalypse) ?",
    opts: ["Parce qu'il a transgressive l'alliance et trahi comme Adam","Parce qu'il manquait de foi","Parce qu'il était trop peu nombreux","Parce que Dieu l'avait abandonné définitivement"],
    correct: 0, cat: "Apocalypse", points: 150
  },
  {
    q: "Qui est le pasteur promis dans le Nouveau Testament mentionné dans l'Apocalypse ?",
    opts: ["Le Vainqueur / Nouveau Jean","L'apôtre Paul","L'évêque de Rome","L'ange Michaël"],
    correct: 0, cat: "Pasteurs", points: 150
  },
  {
    q: "Qu'est-ce que la Ville Sainte, la Nouvelle Jérusalem au second avènement ?",
    opts: ["Le royaume du monde spirituel de Dieu qui descend","La ville de Jérusalem reconstruite en pierre","Un pays politique indépendant","Le paradis céleste uniquement"],
    correct: 0, cat: "Nouveau Royaume", points: 150
  },
  {
    q: "Dans Matthieu 13, qui sont les 'fils du royaume' qui n'ont PAS été moissonnés ?",
    opts: ["Les fils du malin (diable)","Les disciples fidèles de Jésus","Les prophètes de l'Ancien Testament","Les soldats de l'empire romain"],
    correct: 0, cat: "Paraboles", points: 100
  },
  {
    q: "Que préfigure la 'chose nouvelle' prophétisée par Jérémie au temps de l'accomplissement de l'Apocalypse ?",
    opts: ["La création des 12 tribus de Shincheonji (Ap 21)","La reconstruction du Temple de Salomon","L'envoi d'un nouveau prophète en Israël","La conversion de toutes les nations"],
    correct: 0, cat: "Prophéties", points: 150
  },
  {
    q: "Où se trouve le lieu du salut vers lequel il faut fuir au second avènement selon Mt 24 ?",
    opts: ["La montagne de Sion où est descendu le trône de Dieu","Le désert de Judée","La ville de Bethléem","Le mont des Oliviers uniquement"],
    correct: 0, cat: "Second Avènement", points: 150
  },
  {
    q: "Après quel événement aura lieu le festin de noces de l'Agneau au second avènement ?",
    opts: ["Après le jugement de Babylone (Ap 18)","Après la reconstruction du Temple","Après la victoire de l'armée d'Israël","Après la mort de tous les pécheurs"],
    correct: 0, cat: "Festin de l'Agneau", points: 150
  },
  {
    q: "Qu'est-ce qui se trouve à l'endroit où Dieu et Jésus se trouvent selon Jn 1:1 et 1Jn 1:1-2 ?",
    opts: ["La Parole (Logos) au commencement","Le Temple céleste d'or","Les anges gardiens","Les âmes des prophètes"],
    correct: 0, cat: "La Parole", points: 100
  },
  {
    q: "Quel est le dessein de Dieu en trois points principaux ?",
    opts: [
      "Créer les 12 tribus, saisir le dragon, mariage de l'esprit avec la chair",
      "Détruire Satan, reconstruire le Temple, créer un nouveau paradis",
      "Sauver Israël, punir les nations, retourner à l'Eden",
      "Établir un roi, libérer les captifs, instaurer la loi"
    ],
    correct: 0, cat: "Dessein de Dieu", points: 200
  },
  {
    q: "Qu'est-ce que la 'nourriture de la vie éternelle' selon Ap 2:17, et à travers qui la reçoit-on ?",
    opts: ["La manne cachée — à travers le pasteur promis (Nouveau Jean, Ap 10)","Le pain de communion — à travers les prêtres","La parole des apôtres — à travers l'Église","L'eau vive — à travers le baptême"],
    correct: 0, cat: "Vie Éternelle", points: 200
  }
];

const PLAYER_COLORS = [
  {bg:'rgba(201,168,76,0.15)',border:'#c9a84c',text:'#f0d080'},
  {bg:'rgba(90,26,122,0.15)',border:'#7a3a9a',text:'#c080f0'},
  {bg:'rgba(26,74,122,0.15)',border:'#2a6aaa',text:'#70b0f0'},
  {bg:'rgba(26,122,74,0.15)',border:'#2a9a6a',text:'#70e0b0'},
  {bg:'rgba(192,57,43,0.15)',border:'#c0392b',text:'#f08070'},
  {bg:'rgba(26,122,122,0.15)',border:'#2a9a9a',text:'#70e0e0'},
];

const WINNER_VERSES = [
  "« Tout ce que vous faites, faites-le de bon cœur, comme pour le Seigneur » — Col 3:23",
  "« Je puis tout par celui qui me fortifie » — Ph 4:13",
  "« Heureux ceux qui ont faim et soif de la justice, car ils seront rassasiés » — Mt 5:6",
  "« Cherchez premièrement le royaume et la justice de Dieu » — Mt 6:33"
];

/* ══════════════ ÉTAT DU JEU ══════════════ */
let players = [];
let numPlayers = 2;
let questionsPerPlayer = 10;
let gameQueue = []; // [{playerId, questionIdx}]
let currentTurnIdx = 0;
let currentTimer = null;
let timeLeft = 25;
let usedQuestions = [];

/* ══════════════ NAVIGATION ══════════════ */
function showScreen(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}
function goHome(){ showScreen('screen-home'); }

function showHowToPlay(){
  alert(
    "📖 COMMENT JOUER\n\n" +
    "1️⃣  Choisissez le nombre de joueurs (2 à 6)\n" +
    "2️⃣  Entrez le nom de chaque joueur\n" +
    "3️⃣  Chaque joueur répond à son tour\n" +
    "4️⃣  Répondez vite : +bonus de temps !\n" +
    "5️⃣  Réponse correcte = 100–200 points\n" +
    "6️⃣  Combo × multiplier le score !\n\n" +
    "Le meilleur score remporte la gloire ✦"
  );
}

/* ══════════════ SETUP ══════════════ */
function showSetup(){
  usedQuestions = [];
  showScreen('screen-setup');
  selectCount(2);
  selectQpJ(10);
}

function selectCount(n){
  numPlayers = n;
  document.querySelectorAll('.count-btn').forEach(b=>{
    if(parseInt(b.textContent)===n && b.closest('.player-count-btns')) b.classList.add('selected');
    else if(b.closest('.player-count-btns')) b.classList.remove('selected');
  });
  renderPlayerInputs();
}

function selectQpJ(n){
  questionsPerPlayer = n;
  document.querySelectorAll('[id^="qpj-"]').forEach(b=>{
    b.classList.toggle('selected', parseInt(b.id.split('-')[1])===n);
  });
}

const DEFAULT_NAMES = ['✝ Guerrier','⚔ Prophète','🌟 Disciple','🕊 Serviteur','📖 Scribe','🙏 Fidèle'];

function renderPlayerInputs(){
  const wrap = document.getElementById('player-inputs');
  wrap.innerHTML = '';
  for(let i=0;i<numPlayers;i++){
    const c = PLAYER_COLORS[i];
    const row = document.createElement('div');
    row.className = 'player-input-row';
    row.innerHTML = `
      <div class="player-color-dot" style="background:${c.border}"></div>
      <input class="player-name-input" id="pname-${i}" 
             placeholder="${DEFAULT_NAMES[i]}" 
             style="border-color:rgba(${hexToRgb(c.border)},0.4)"
             value="">
    `;
    wrap.appendChild(row);
  }
}

function hexToRgb(hex){
  const r=parseInt(hex.slice(1,3),16),g=parseInt(hex.slice(3,5),16),b=parseInt(hex.slice(5,7),16);
  return `${r},${g},${b}`;
}

function startGame(){
  players = [];
  for(let i=0;i<numPlayers;i++){
    const inp = document.getElementById('pname-'+i);
    players.push({
      id: i,
      name: inp.value.trim() || DEFAULT_NAMES[i],
      score: 0,
      combo: 0,
      color: PLAYER_COLORS[i]
    });
  }

  // Build queue: interleaved turns
  gameQueue = [];
  const shuffled = shuffleArray([...Array(QUESTIONS.length).keys()]);
  const totalQ = Math.min(questionsPerPlayer * numPlayers, QUESTIONS.length);
  const qPerP = Math.min(questionsPerPlayer, Math.floor(QUESTIONS.length / numPlayers));
  
  for(let q=0;q<qPerP;q++){
    for(let p=0;p<numPlayers;p++){
      const qIdx = shuffled[q*numPlayers+p] ?? shuffled[(q*numPlayers+p) % shuffled.length];
      gameQueue.push({playerId:p, questionIdx:qIdx});
    }
  }

  currentTurnIdx = 0;
  showScreen('screen-game');
  renderScoreboard();
  renderTurn();
}

/* ══════════════ SCOREBOARD ══════════════ */
function renderScoreboard(){
  const sb = document.getElementById('scoreboard');
  sb.innerHTML = '';
  players.forEach(p=>{
    const c = p.color;
    const chip = document.createElement('div');
    chip.className = 'score-chip';
    chip.id = 'chip-'+p.id;
    chip.style.cssText = `background:${c.bg};border-color:${c.border};color:${c.text}`;
    chip.innerHTML = `
      <span class="chip-name">${p.name.substring(0,10)}</span>
      <span class="chip-score" id="chip-score-${p.id}">${p.score}</span>
      <span class="chip-streak" id="chip-streak-${p.id}"></span>
    `;
    sb.appendChild(chip);
  });
}

function updateScoreboard(){
  players.forEach(p=>{
    document.getElementById('chip-score-'+p.id).textContent = p.score;
    const streak = p.combo > 1 ? `🔥×${p.combo}` : '';
    document.getElementById('chip-streak-'+p.id).textContent = streak;
    document.getElementById('chip-'+p.id).classList.toggle(
      'active-player',
      gameQueue[currentTurnIdx]?.playerId === p.id
    );
  });
}

/* ══════════════ TURN ══════════════ */
function renderTurn(){
  if(currentTurnIdx >= gameQueue.length){ endGame(); return; }
  
  const {playerId, questionIdx} = gameQueue[currentTurnIdx];
  const player = players[playerId];
  const q = QUESTIONS[questionIdx];
  const c = player.color;

  // Banner
  const banner = document.getElementById('current-banner');
  banner.style.cssText = `background:${c.bg};border-color:${c.border};color:${c.text}`;
  banner.innerHTML = `<span>Tour de</span><strong style="font-family:'Cinzel Decorative',serif;margin-left:6px;">${player.name}</strong>`;

  // Progress dots
  const prog = document.getElementById('q-progress');
  prog.innerHTML = '';
  gameQueue.forEach((_,i)=>{
    const dot = document.createElement('div');
    dot.className = 'q-dot' + (i<currentTurnIdx?' done':i===currentTurnIdx?' current':'');
    prog.appendChild(dot);
  });

  // Question label & category
  document.getElementById('q-label').textContent = `QUESTION ${currentTurnIdx+1}/${gameQueue.length}`;
  document.getElementById('q-cat').textContent = q.cat;

  // Question text
  document.getElementById('q-text').textContent = q.q;

  // Options
  const letters = ['A','B','C','D'];
  const optGrid = document.getElementById('options-grid');
  optGrid.innerHTML = '';
  const shuffledOpts = shuffleWithIndex(q.opts);
  let correctNewIdx = 0;
  shuffledOpts.forEach(({val,origIdx},i)=>{
    if(origIdx===q.correct) correctNewIdx = i;
  });

  shuffledOpts.forEach(({val},i)=>{
    const btn = document.createElement('button');
    btn.className = 'opt-btn';
    btn.innerHTML = `<span class="opt-letter">${letters[i]}</span>${val}`;
    btn.onclick = () => selectAnswer(i, correctNewIdx, q.points, player);
    optGrid.appendChild(btn);
  });

  // Timer
  startTimer(25);
  updateScoreboard();
}

function selectAnswer(chosen, correct, basePoints, player){
  clearInterval(currentTimer);
  const btns = document.querySelectorAll('.opt-btn');
  btns.forEach(b=>b.disabled=true);

  const isCorrect = chosen === correct;
  btns[correct].classList.add('correct');
  if(!isCorrect) btns[chosen].classList.add('wrong');

  let earned = 0;
  if(isCorrect){
    const timeBonus = Math.floor(timeLeft / 25 * 50);
    player.combo++;
    const comboMult = Math.min(player.combo, 4);
    earned = (basePoints + timeBonus) * (comboMult > 1 ? comboMult * 0.5 + 0.5 : 1);
    earned = Math.round(earned);
    player.score += earned;
  } else {
    player.combo = 0;
  }

  showFeedback(isCorrect, earned, player);
}

function timeUp(player){
  clearInterval(currentTimer);
  const btns = document.querySelectorAll('.opt-btn');
  btns.forEach(b=>b.disabled=true);
  
  const q = QUESTIONS[gameQueue[currentTurnIdx].questionIdx];
  // Just show correct (index 0 in original = opts[correct], but we shuffled)
  // Find correct btn by re-checking (simple: no points)
  player.combo = 0;
  showFeedback(false, 0, player, true);
}

/* ══════════════ TIMER ══════════════ */
function startTimer(seconds){
  timeLeft = seconds;
  const circle = document.getElementById('timer-circle');
  const numEl = document.getElementById('timer-num');
  const circumference = 163;

  function update(){
    const pct = timeLeft/seconds;
    circle.style.strokeDashoffset = circumference*(1-pct);
    circle.style.stroke = pct>0.5 ? 'var(--gold)' : pct>0.25 ? '#e08040' : '#c0392b';
    numEl.textContent = timeLeft;
    numEl.style.color = pct>0.25 ? 'var(--gold-light)' : '#f08070';
  }

  update();
  currentTimer = setInterval(()=>{
    timeLeft--;
    update();
    if(timeLeft<=0){
      clearInterval(currentTimer);
      const {playerId} = gameQueue[currentTurnIdx];
      timeUp(players[playerId]);
    }
  },1000);
}

/* ══════════════ FEEDBACK ══════════════ */
function showFeedback(correct, points, player, timeout=false){
  const overlay = document.getElementById('feedback-overlay');
  const box = document.getElementById('feedback-box');
  
  if(correct){
    box.style.borderColor = '#1a7a4a';
    document.getElementById('fb-icon').textContent = ['🌟','✝','🙏','💫','⚡','🔥'][Math.floor(Math.random()*6)];
    document.getElementById('fb-title').textContent = ['Excellent !','Béni soit !','Gloire à Dieu !','Parfait !'][Math.floor(Math.random()*4)];
    document.getElementById('fb-title').style.color = '#70e0b0';
    document.getElementById('fb-points').textContent = `+${points} pts`;
    document.getElementById('fb-points').style.color = '#f0d080';
    document.getElementById('fb-sub').textContent = player.combo>1 ? `Combo ×${Math.min(player.combo,4)} 🔥` : `Score de ${player.name} : ${player.score}`;
  } else if(timeout){
    box.style.borderColor = '#c0392b';
    document.getElementById('fb-icon').textContent = '⏳';
    document.getElementById('fb-title').textContent = 'Temps écoulé !';
    document.getElementById('fb-title').style.color = '#f08070';
    document.getElementById('fb-points').textContent = '+0 pts';
    document.getElementById('fb-points').style.color = '#888';
    document.getElementById('fb-sub').textContent = 'Courage, tu réussiras la prochaine !';
  } else {
    box.style.borderColor = '#c0392b';
    document.getElementById('fb-icon').textContent = ['😔','✝','🙏'][Math.floor(Math.random()*3)];
    document.getElementById('fb-title').textContent = 'Pas cette fois...';
    document.getElementById('fb-title').style.color = '#f08070';
    document.getElementById('fb-points').textContent = '+0 pts';
    document.getElementById('fb-points').style.color = '#888';
    document.getElementById('fb-sub').textContent = 'La bonne réponse est mise en évidence';
  }

  overlay.classList.add('show');
}

function nextTurn(){
  document.getElementById('feedback-overlay').classList.remove('show');
  currentTurnIdx++;
  updateScoreboard();
  if(currentTurnIdx >= gameQueue.length) endGame();
  else renderTurn();
}

/* ══════════════ END GAME ══════════════ */
function endGame(){
  clearInterval(currentTimer);
  launchConfetti();
  
  const sorted = [...players].sort((a,b)=>b.score-a.score);
  
  // Podium
  const podium = document.getElementById('podium-wrap');
  podium.innerHTML = '';
  const order = sorted.length>=3 ? [sorted[1],sorted[0],sorted[2]] : [sorted[0]];
  const classes = ['podium-2','podium-1','podium-3'];
  const labels = ['🥈','🏆','🥉'];

  order.forEach((p,i)=>{
    const rank = sorted.indexOf(p)+1;
    const col = document.createElement('div');
    col.className = 'podium-col';
    col.innerHTML = `
      <div class="podium-name" style="color:${p.color.text}">${p.name}</div>
      <div class="podium-score" style="color:${p.color.text}">${p.score}</div>
      <div class="podium-block ${classes[i]}">${labels[i]}</div>
    `;
    podium.appendChild(col);
  });

  // Full results
  const fr = document.getElementById('full-results');
  fr.innerHTML = '';
  sorted.forEach((p,i)=>{
    const row = document.createElement('div');
    row.style.cssText = `display:flex;justify-content:space-between;align-items:center;padding:10px 16px;border-radius:8px;background:${p.color.bg};border:1px solid ${p.color.border}`;
    row.innerHTML = `
      <span style="color:${p.color.text};font-family:'Cinzel Decorative',serif;font-size:0.85em">#${i+1} ${p.name}</span>
      <span style="color:${p.color.text};font-family:'Cinzel Decorative',serif;font-size:1.3em">${p.score} pts</span>
    `;
    fr.appendChild(row);
  });

  document.getElementById('winner-verse').textContent = WINNER_VERSES[Math.floor(Math.random()*WINNER_VERSES.length)];
  showScreen('screen-end');
}

/* ══════════════ CONFETTI ══════════════ */
function launchConfetti(){
  const colors = ['#f0d080','#c9a84c','#70e0b0','#c080f0','#f08070','#70b0f0'];
  for(let i=0;i<80;i++){
    const piece = document.createElement('div');
    piece.className = 'confetti-piece';
    piece.style.cssText = `
      left:${Math.random()*100}vw;
      top:-10px;
      background:${colors[Math.floor(Math.random()*colors.length)]};
      transform:rotate(${Math.random()*360}deg);
      animation-delay:${Math.random()*2}s;
      animation-duration:${2+Math.random()*2}s;
    `;
    document.body.appendChild(piece);
    setTimeout(()=>piece.remove(), 5000);
  }
}

/* ══════════════ UTILS ══════════════ */
function shuffleArray(arr){
  for(let i=arr.length-1;i>0;i--){
    const j=Math.floor(Math.random()*(i+1));
    [arr[i],arr[j]]=[arr[j],arr[i]];
  }
  return arr;
}

function shuffleWithIndex(arr){
  const indexed = arr.map((val,i)=>({val,origIdx:i}));
  for(let i=indexed.length-1;i>0;i--){
    const j=Math.floor(Math.random()*(i+1));
    [indexed[i],indexed[j]]=[indexed[j],indexed[i]];
  }
  return indexed;
}
</script>

</body>
</html>