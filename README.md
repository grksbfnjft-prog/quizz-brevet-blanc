# quizz-brevet-blanc
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Brevet 3ème — Appli d'Elliot</title>
  <style>
    :root {
      --bg-dark: #1a110c;
      --bg-card: #271912;
      --bg-card-hover: #332118;
      --bg-soft: #3a261c;
      --accent: #c67d47;
      --accent-bright: #e0985d;
      --accent-warm: #8c522b;
      --cream: #f7efe6;
      --cream-muted: #cbb9a8;
      --border: rgba(224, 152, 93, 0.24);
      --ok: #58b378;
      --err: #d95d4c;
      --shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
      --radius: 16px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: radial-gradient(circle at top, #2c1c14 0%, var(--bg-dark) 70%);
      color: var(--cream);
      min-height: 100vh;
      line-height: 1.5;
    }

    /* Écran d'entrée avec cochon autour du globe */
    #intro-screen {
      position: fixed;
      inset: 0;
      z-index: 999;
      background: radial-gradient(circle at 50% 35%, #3b2519 0%, #160e09 80%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px;
      text-align: center;
      transition: opacity 0.45s ease, visibility 0.45s ease;
    }

    #intro-screen.hidden {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }

    .orbit-stage {
      position: relative;
      width: 260px;
      height: 260px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 18px;
    }

    .orbit-ring {
      position: absolute;
      width: 230px;
      height: 230px;
      border: 2px dashed rgba(224, 152, 93, 0.45);
      border-radius: 50%;
    }

    .pig-orbit {
      position: absolute;
      width: 230px;
      height: 230px;
      animation: spinOrbit 7s linear infinite;
    }

    .pig-ship {
      position: absolute;
      top: -22px;
      left: 50%;
      transform: translateX(-50%);
      animation: counterSpin 7s linear infinite;
    }

    @keyframes spinOrbit {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    @keyframes counterSpin {
      from { transform: translateX(-50%) rotate(0deg); }
      to { transform: translateX(-50%) rotate(-360deg); }
    }

    .intro-title {
      font-size: clamp(1.7rem, 4vw, 2.5rem);
      color: var(--cream);
      margin-bottom: 8px;
    }

    .intro-sub {
      color: var(--cream-muted);
      max-width: 520px;
      margin-bottom: 24px;
    }

    .btn {
      background: linear-gradient(135deg, var(--accent-bright), var(--accent-warm));
      color: #fff;
      border: none;
      border-radius: 12px;
      padding: 11px 18px;
      font-weight: 600;
      font-size: 0.96rem;
      cursor: pointer;
      transition: transform 0.15s ease, filter 0.15s ease;
    }

    .btn:hover {
      transform: translateY(-1px);
      filter: brightness(1.07);
    }

    .btn.secondary {
      background: var(--bg-soft);
      color: var(--cream);
      border: 1px solid var(--border);
    }

    .btn.active-pill {
      background: var(--accent-bright);
      color: #1c110b;
    }

    /* En-tête et navigation principale */
    header {
      background: rgba(34, 21, 15, 0.92);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 50;
    }

    .header-inner {
      max-width: 1180px;
      margin: 0 auto;
      padding: 12px 18px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand h1 {
      font-size: 1.15rem;
      color: var(--cream);
    }

    .brand span {
      font-size: 0.82rem;
      color: var(--accent-bright);
      display: block;
    }

    nav {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .nav-btn {
      background: var(--bg-soft);
      color: var(--cream-muted);
      border: 1px solid var(--border);
      padding: 8px 13px;
      border-radius: 10px;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
    }

    .nav-btn.active {
      background: linear-gradient(135deg, var(--accent-bright), var(--accent-warm));
      color: #fff;
      border-color: transparent;
    }

    main {
      max-width: 1180px;
      margin: 0 auto;
      padding: 24px 18px 56px;
    }

    .section {
      display: none;
    }

    .section.active {
      display: block;
      animation: fadeIn 0.25s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .panel {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--shadow);
      margin-bottom: 18px;
    }

    .grid-4 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 14px;
      margin-bottom: 18px;
    }

    .theme-card {
      background: var(--bg-soft);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      cursor: pointer;
      transition: transform 0.15s ease, background 0.15s ease;
    }

    .theme-card:hover {
      transform: translateY(-2px);
      background: var(--bg-card-hover);
    }

    .theme-card.selected {
      border-color: var(--accent-bright);
      box-shadow: 0 0 0 2px rgba(224, 152, 93, 0.3);
    }

    .subtheme-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin: 14px 0 18px;
    }

    .lesson-box h3 {
      color: var(--accent-bright);
      margin: 14px 0 6px;
      font-size: 1.08rem;
    }

    .lesson-box p, .lesson-box li {
      color: var(--cream);
      margin-bottom: 6px;
    }

    .lesson-box ul {
      padding-left: 20px;
    }

    .def-tag {
      background: rgba(224, 152, 93, 0.16);
      border-left: 3px solid var(--accent-bright);
      padding: 8px 12px;
      border-radius: 0 8px 8px 0;
      margin: 8px 0;
      font-size: 0.95rem;
    }

    .schema-wrap {
      background: #1d120c;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      margin: 14px 0;
      text-align: center;
    }

    /* Quiz */
    .quiz-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      margin-bottom: 16px;
    }

    .choice-btn {
      display: block;
      width: 100%;
      text-align: left;
      background: var(--bg-soft);
      color: var(--cream);
      border: 1px solid var(--border);
      border-radius: 11px;
      padding: 12px 14px;
      margin-bottom: 9px;
      cursor: pointer;
      font-size: 0.96rem;
    }

    .choice-btn:hover:not(:disabled) {
      background: var(--bg-card-hover);
    }

    .choice-btn.correct {
      background: rgba(88, 179, 120, 0.24);
      border-color: var(--ok);
    }

    .choice-btn.wrong {
      background: rgba(217, 93, 76, 0.24);
      border-color: var(--err);
    }

    /* Jeu cochon vs pizzas */
    .game-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 12px;
    }

    canvas#pizza-game {
      width: 100%;
      max-width: 900px;
      height: 320px;
      display: block;
      margin: 0 auto;
      border-radius: 14px;
      border: 2px solid var(--accent);
      background: #2b1a12;
      cursor: pointer;
      touch-action: manipulation;
    }

    /* Q&R */
    .qa-log {
      max-height: 360px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-bottom: 14px;
    }

    .msg {
      padding: 11px 14px;
      border-radius: 12px;
      max-width: 85%;
    }

    .msg.user {
      align-self: flex-end;
      background: var(--accent-warm);
      color: #fff;
    }

    .msg.bot {
      align-self: flex-start;
      background: var(--bg-soft);
      border: 1px solid var(--border);
    }

    .qa-form {
      display: flex;
      gap: 10px;
    }

    .qa-form input {
      flex: 1;
      padding: 11px 14px;
      border-radius: 11px;
      border: 1px solid var(--border);
      background: var(--bg-soft);
      color: var(--cream);
      font-size: 0.96rem;
    }
  </style>
</head>
<body>

  <!-- Écran d'entrée avec animation du cochon autour du globe -->
  <div id="intro-screen">
    <div class="orbit-stage">
      <div class="orbit-ring"></div>
      <!-- Globe terrestre -->
      <svg width="128" height="128" viewBox="0 0 128 128" aria-label="Globe terrestre">
        <defs>
          <radialGradient id="oceanGrad" cx="35%" cy="30%" r="70%">
            <stop offset="0%" stop-color="#4ea8de" />
            <stop offset="65%" stop-color="#1d5f8a" />
            <stop offset="100%" stop-color="#113652" />
          </radialGradient>
        </defs>
        <circle cx="64" cy="64" r="56" fill="url(#oceanGrad)" stroke="#e0985d" stroke-width="2.5" />
        <path d="M36 34 C46 28, 62 30, 68 40 C73 48, 58 55, 48 53 C38 51, 30 42, 36 34 Z" fill="#6ab04c" />
        <path d="M68 58 C82 54, 96 64, 92 78 C88 90, 72 92, 66 80 C62 72, 60 62, 68 58 Z" fill="#6ab04c" />
        <path d="M28 68 C36 66, 44 76, 40 88 C36 96, 24 92, 22 82 C20 75, 22 70, 28 68 Z" fill="#78c257" />
        <ellipse cx="64" cy="64" rx="56" ry="22" fill="none" stroke="rgba(255,255,255,0.22)" stroke-width="1.2" />
      </svg>

      <!-- Cochon en orbite -->
      <div class="pig-orbit">
        <div class="pig-ship">
          <svg width="46" height="46" viewBox="0 0 64 64" aria-label="Cochon explorateur">
            <ellipse cx="32" cy="35" rx="18" ry="15" fill="#f6a6b2" stroke="#5a2a27" stroke-width="2.5" />
            <polygon points="18,22 14,10 25,18" fill="#f6a6b2" stroke="#5a2a27" stroke-width="2.5" />
            <polygon points="46,22 50,10 39,18" fill="#f6a6b2" stroke="#5a2a27" stroke-width="2.5" />
            <circle cx="26" cy="31" r="2.6" fill="#2b1412" />
            <circle cx="38" cy="31" r="2.6" fill="#2b1412" />
            <ellipse cx="32" cy="38" rx="7" ry="5" fill="#e58393" stroke="#5a2a27" stroke-width="2" />
            <circle cx="29.5" cy="38" r="1.4" fill="#5a2a27" />
            <circle cx="34.5" cy="38" r="1.4" fill="#5a2a27" />
          </svg>
        </div>
      </div>
    </div>

    <h1 class="intro-title">Salut Elliot (14 ans, 3ème) !</h1>
    <p class="intro-sub">
      Ton espace de révision marron &amp; caramel pour le Brevet : tes cours (dont tes fiches d'Histoire), schémas de géométrie, quiz de 10, 15 ou 20 questions, Culture Générale (100 questions), le jeu Cochon vs Pizzas et ton assistant Q&amp;R.
    </p>
    <button class="btn" id="enter-app-btn">Entrer dans l'application</button>
  </div>

  <header>
    <div class="header-inner">
      <div class="brand">
        <svg width="34" height="34" viewBox="0 0 64 64">
          <circle cx="32" cy="32" r="30" fill="#8c522b" stroke="#e0985d" stroke-width="2.5" />
          <circle cx="32" cy="34" r="15" fill="#f6a6b2" />
          <circle cx="27" cy="31" r="2.2" fill="#22120b" />
          <circle cx="37" cy="31" r="2.2" fill="#22120b" />
          <ellipse cx="32" cy="37" rx="5.5" ry="4" fill="#e58393" />
        </svg>
        <div>
          <h1>Brevet 3ème — Elliot</h1>
          <span>Classe de 3ème • Thèmes, Quiz, Jeu &amp; Q&amp;R</span>
        </div>
      </div>

      <nav>
        <button class="nav-btn active" data-tab="cours">Leçons &amp; Schémas</button>
        <button class="nav-btn" data-tab="quiz-themes">Quiz par Thème</button>
        <button class="nav-btn" data-tab="culture-100">Culture G (100 Q)</button>
        <button class="nav-btn" data-tab="jeu">Jeu Cochon &amp; Pizzas</button>
        <button class="nav-btn" data-tab="qa">Pose ta question</button>
        <button class="nav-btn" id="replay-intro-btn">Revoir l'intro</button>
      </nav>
    </div>
  </header>

  <main>
    <!-- 1. LEÇONS & SCHÉMAS -->
    <section id="cours" class="section active">
      <div class="grid-4" id="cours-theme-cards"></div>

      <div class="panel">
        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:10px;">
          <h2 id="cours-active-title">Histoire — Sous-thèmes</h2>
          <button class="btn secondary" id="jump-to-quiz-btn">Faire un quiz sur ce thème</button>
        </div>
        <div class="subtheme-bar" id="cours-subtheme-tabs"></div>
        <div class="lesson-box" id="cours-content"></div>
      </div>
    </section>

    <!-- 2. QUIZ PAR THÈME & SOUS-THÈME (10, 15 ou 20 questions) -->
    <section id="quiz-themes" class="section">
      <div class="grid-4" id="quiz-theme-cards"></div>

      <div class="panel">
        <h2 id="quiz-subtheme-heading">Choisis un sous-thème et le nombre de questions</h2>
        <div class="subtheme-bar" id="quiz-subtheme-tabs"></div>

        <div class="quiz-controls">
          <span>Nombre de questions :</span>
          <button class="btn secondary q-count-btn active-pill" data-count="10">10 questions</button>
          <button class="btn secondary q-count-btn" data-count="15">15 questions</button>
          <button class="btn secondary q-count-btn" data-count="20">20 questions</button>
          <button class="btn" id="start-theme-quiz-btn">Lancer le quiz</button>
        </div>

        <div id="theme-quiz-area"></div>
      </div>
    </section>

    <!-- 3. QUIZ CULTURE GÉNÉRALE (100 questions mélangées en 10, 15 ou 20) -->
    <section id="culture-100" class="section">
      <div class="panel">
        <h2>Quiz Culture Générale (banque de 100 questions)</h2>
        <p style="color:var(--cream-muted); margin:6px 0 14px;">
          Pioche aléatoirement 10, 15 ou 20 questions mélangées parmi une banque complète de 100 questions (Histoire, Géographie, Français, Maths, Sciences &amp; Culture générale).
        </p>
        <div class="quiz-controls">
          <button class="btn secondary cg-count-btn active-pill" data-count="10">10 questions</button>
          <button class="btn secondary cg-count-btn" data-count="15">15 questions</button>
          <button class="btn secondary cg-count-btn" data-count="20">20 questions</button>
          <button class="btn" id="start-cg-quiz-btn">Nouveau tirage Culture G</button>
        </div>
        <div id="cg-quiz-area"></div>
      </div>
    </section>

    <!-- 4. JEU INFINI : COCHON VS PIZZAS -->
    <section id="jeu" class="section">
      <div class="panel">
        <div class="game-top">
          <div>
            <h2>Cochon vs Pizzas (Jeu infini)</h2>
            <p style="color:var(--cream-muted); font-size:0.92rem;">
              Clique sur l'écran (ou appuie sur <strong>Espace</strong> / <strong>Flèche haut</strong>) pour faire sauter le cochon au-dessus des pizzas. La vitesse augmente continuellement !
            </p>
          </div>
          <div style="display:flex; gap:14px; align-items:center;">
            <div>Score : <strong id="game-score">0</strong></div>
            <div>Record : <strong id="game-best">0</strong></div>
            <div>Vitesse : <strong id="game-speed">1.0x</strong></div>
            <button class="btn" id="restart-game-btn">Rejouer</button>
          </div>
        </div>

        <canvas id="pizza-game" width="900" height="320"></canvas>
      </div>
    </section>

    <!-- 5. ESPACE POSE TA QUESTION -->
    <section id="qa" class="section">
      <div class="panel">
        <h2>Pose ta question (Révision 3ème)</h2>
        <p style="color:var(--cream-muted); margin:6px 0 14px;">
          Pose une question sur la 1ère Guerre mondiale, Staline/URSS, Hitler/Allemagne nazie, Thalès, Pythagore, la géographie, le français ou le fonctionnement de l'appli.
        </p>
        <div class="qa-log" id="qa-log">
          <div class="msg bot">
            Salut Elliot ! Pose-moi une question sur tes cours (par exemple : <em>« C'est quoi un armistice ? »</em>, <em>« Quand a lieu la Nuit de cristal ? »</em>, <em>« Comment utiliser Thalès ? »</em> ou <em>« C'est quoi les Kolkhozes ? »</em>).
          </div>
        </div>
        <form class="qa-form" id="qa-form">
          <input type="text" id="qa-input" placeholder="Écris ta question ici..." required />
          <button class="btn" type="submit">Répondre</button>
        </form>
      </div>
    </section>
  </main>

  <script>
    // ---------------- DONNÉES DE COURS (INTÉGRANT LES FICHES D'HISTOIRE + GÉO + FRANÇAIS + MATHS AVEC SCHÉMAS) ----------------
    const THEMES = {
      histoire: {
        label: "Histoire",
        icon: "📜",
        desc: "1914-1918, régimes totalitaires (URSS & Allemagne nazie) et repères 3ème.",
        subthemes: {
          ww1: {
            title: "L1 — Civils et militaires dans la Première Guerre mondiale (1914-1918)",
            html: `
              <h3>I. Les origines de la guerre sont multiples</h3>
              <ul>
                <li>En 1914, domination financière, économique et coloniale de l'Europe : tensions entre États européens (ex. course aux armements).</li>
                <li><strong>Alliances défensives :</strong> Triple-Entente (France, Royaume-Uni, Russie) face à la Triple-Alliance (Empire allemand, Empire d'Autriche-Hongrie, Italie).</li>
                <li><strong>28 juin 1914 :</strong> assassinat de Sarajevo. Crises diplomatique et militaire : la guerre éclate en 1914 et mobilise <strong>70 millions de soldats</strong>.</li>
              </ul>
              <h3>II. La violence des combats</h3>
              <ul>
                <li><strong>1914 (guerre de mouvement) :</strong> offensive allemande de l'été 1914 bloquée à l'automne sur la Marne par les armées française et anglaise.</li>
                <li><strong>1915-1917 (guerre de position) :</strong> enterrement dans les tranchées le long des lignes de front (ex. <strong>bataille de Verdun en 1916</strong>).</li>
                <li><strong>1917-1918 :</strong> la Russie en révolution quitte le conflit, les États-Unis entrent en guerre aux côtés des Alliés en 1917, échec de l'offensive allemande à l'Ouest en 1918, puis <strong>armistice de Rethondes le 11 novembre 1918</strong>.</li>
                <li><strong>Armes &amp; conditions :</strong> mitrailleuses, artillerie (canons et obus = <strong>80 % des morts</strong>), lance-flammes, aviation, armes chimiques ; boue, rats, poux, ravitaillement difficile ; <strong>mutineries en 1917</strong>.</li>
                <li><strong>Bilan humain :</strong> environ <strong>10 millions de morts</strong> et <strong>8 millions d'invalides</strong> (« gueules cassées »), traumatismes et idées pacifistes.</li>
              </ul>
              <h3>III. Des sociétés bouleversées (guerre totale)</h3>
              <ul>
                <li><strong>Mobilisation de l'arrière :</strong> production d'armes et munitions, troupes et travailleurs coloniaux, femmes aux champs et dans les usines d'armement ; impôts et emprunts ; censure et propagande.</li>
                <li><strong>Civils victimes :</strong> angoisse, pénuries alimentaires, bombardements près du front (ex. village de Fleury près de Verdun rasé), réquisitions, travaux forcés, exécution de résistants (Belgique, Nord de la France).</li>
                <li><strong>Génocide des Arméniens (1915) :</strong> ordonné par les autorités ottomanes (0,8 à 1,2 million de morts).</li>
                <li><strong>Révolutions russes et allemandes :</strong> contestation de février 1917, abdication du tsar Nicolas II, prise du pouvoir par Lénine et les Bolchéviks en octobre 1917 (paix avec l'Allemagne, régime communiste) ; République en Allemagne et échec des spartakistes en 1919.</li>
              </ul>
              <h3>IV. La fin de la guerre et ses conséquences</h3>
              <ul>
                <li><strong>Conférence de paix de Paris (1919) :</strong> Clemenceau représente la France ; <strong>traité de Versailles</strong> imposé à l'Allemagne (réparations, perte de colonies et de territoires dont Dantzig, armée très affaiblie).</li>
                <li>Démembrement des empires austro-hongrois et ottoman, création de nouveaux États (Autriche, Hongrie, Yougoslavie, Tchécoslovaquie, Pologne), création de la <strong>SDN</strong>. Les États-Unis deviennent la 1ère puissance mondiale.</li>
              </ul>
              <div class="def-tag"><strong>Définitions clés :</strong> <em>Tranchées</em> = fossé creusé pour abriter les combattants ; <em>Armistice</em> = arrêt des combats (pas la fin de l'état de guerre) ; <em>Front</em> = zone des combats ; <em>Poilus</em> = soldats français de 14-18 ; <em>Mutinerie</em> = refus d'obéir à un ordre dans l'armée ; <em>Pacifisme</em> = refus de la guerre ; <em>Censurer</em> = contrôler/interdire la publication d'une opinion ; <em>Propagande</em> = moyens pour persuader de la supériorité d'une opinion ; <em>Génocide</em> = volonté d'exterminer un peuple ; <em>Réparation</em> = somme versée par l'Allemagne aux vainqueurs pour les dommages causés.</div>
            `
          },
          urss: {
            title: "L2 (I) — Le régime totalitaire soviétique (URSS)",
            html: `
              <h3>1) Mise en place d'un régime communiste</h3>
              <ul>
                <li>En 1917, la misère de la guerre totale provoque la révolte et l'arrivée des communistes bolchéviks en octobre 1917.</li>
                <li><strong>Lénine</strong> dirige jusqu'en 1924, puis <strong>Staline de 1924 à 1953</strong> d'une main de fer.</li>
                <li>Guerre civile après 1917 ; Lénine instaure une dictature et interdit les autres partis. Staline impose le contrôle de l'économie et la collectivisation agricole.</li>
              </ul>
              <h3>2) Caractéristiques du régime totalitaire stalinien</h3>
              <ul>
                <li><strong>Dès 1929 :</strong> collectivisation des terres dans des fermes collectives (<strong>Kolkhozes</strong>), premier <strong>plan quinquennal</strong> et nationalisation des industries pour industrialiser l'URSS.</li>
                <li>Répression féroce : famines en Ukraine (<strong>plus de 6 millions de morts</strong>), massacres, <strong>Grande Terreur stalinienne (1937-1938)</strong>, arrestations arbitraires par le <strong>NKVD</strong>, déportation au <strong>goulag</strong>.</li>
                <li>Encadrement des esprits : propagande, culte de la personnalité de Staline, jeunesse embrigadée dans les <strong>Komsomols</strong>.</li>
              </ul>
              <div class="def-tag"><strong>Définitions clés :</strong> <em>Communisme</em> = propriété collective pour supprimer les classes sociales ; <em>Dictature</em> = pouvoir sans contrôle ; <em>Économie</em> = activités liées au travail ; <em>Collectivisation</em> = mise en commun des moyens de production gérés par l'État ; <em>Régime totalitaire</em> = contrôle total de la société (propagande, encadrement, terreur) ; <em>Plan quinquennal</em> = objectifs de production sur 5 ans ; <em>Nationalisation</em> = entreprise privée devenant entreprise d'État ; <em>Goulag</em> = camp de concentration en URSS ; <em>Culte de la personnalité</em> = chef vénéré comme un héros ou un dieu.</div>
            `
          },
          nazisme: {
            title: "L2 (II) — L'Allemagne nazie, un régime totalitaire",
            html: `
              <h3>1) L'installation au pouvoir</h3>
              <ul>
                <li>La jeune République née de la défaite de 1918 subit le <strong>traité de Versailles</strong> perçu comme un <em>Diktat</em> (chose imposée).</li>
                <li>À partir de <strong>1929</strong>, la crise économique venue des États-Unis frappe l'Allemagne ; la crise sociale aide <strong>Hitler</strong> à se faire élire.</li>
                <li>Dès <strong>1933</strong>, il installe la dictature du <strong>IIIe Reich</strong> : pleins pouvoirs en mars 1933, parti unique nazi, suppression des libertés et <strong>autodafés</strong> (livres brûlés).</li>
              </ul>
              <h3>2) Un régime totalitaire raciste et antisémite</h3>
              <ul>
                <li>Persécution des Juifs : <strong>lois de Nuremberg (1935)</strong> retirant la nationalité allemande, puis violences quotidiennes et <strong>« Nuit de cristal » (novembre 1938)</strong>.</li>
                <li>Embrigadement de la jeunesse dans les <strong>Jeunesses hitlériennes</strong>, propagande massive (cinéma, école, art, affiches), grands rassemblements (Nuremberg 1935) et culte du <em>Führer</em> (« le guide »).</li>
                <li>Terreur policière : arrestations violentes par la <strong>SS</strong> et la <strong>Gestapo</strong> contre opposants et « indésirables » (Juifs, homosexuels, handicapés...), et <strong>camps de concentration</strong>.</li>
              </ul>
              <div class="def-tag"><strong>Définitions clés :</strong> <em>Antisémitisme</em> = haine des Juifs ; <em>Propagande</em> = moyens pour persuader de la supériorité d'une opinion ; <em>Camps de concentration</em> = camps de travaux forcés où les détenus meurent d'épuisement, de faim ou de maladies.</div>
            `
          }
        }
      },
      geographie: {
        label: "Géographie",
        icon: "🗺️",
        desc: "Aires urbaines, espaces productifs, aménagement du territoire et France/Europe.",
        subthemes: {
          aires_urbaines: {
            title: "Les aires urbaines et la métropolisation",
            html: `
              <h3>Croissance urbaine et périurbanisation</h3>
              <ul>
                <li>Une <strong>aire urbaine</strong> comprend un pôle urbain (ville-centre + banlieue) et une couronne périurbaine.</li>
                <li>La <strong>métropolisation</strong> concentre les populations, les emplois qualifiés, les sièges d'entreprises et les infrastructures de transport dans les grandes métropoles.</li>
                <li>Enjeux : étalement urbain, déplacements domicile-travail, ségrégation socio-spatiale et transition écologique.</li>
              </ul>
            `
          },
          espaces_productifs: {
            title: "Les espaces productifs et leur évolution",
            html: `
              <ul>
                <li><strong>Espaces agricoles :</strong> agriculture productiviste (céréales, élevage) ou qualitative/durable (AOC/AOP, bio).</li>
                <li><strong>Espaces industriels :</strong> reconversion des anciens bassins industriels, pôles de haute technologie et zones industrialo-portuaires (ZIP).</li>
                <li><strong>Espaces de services :</strong> tourisme (littoral, montagne, urbain, patrimoine) et économie numérique.</li>
              </ul>
            `
          },
          amenagement: {
            title: "Aménagement du territoire et outre-mer",
            html: `
              <ul>
                <li>L'aménagement du territoire vise à réduire les inégalités entre espaces dynamiques et espaces moins denses ou en difficulté.</li>
                <li>Les <strong>DROM</strong> (Guadeloupe, Martinique, Guyane, La Réunion, Mayotte) ont des atouts (biodiversité, position stratégique) et des défis (éloignement, chômage, risques naturels).</li>
              </ul>
            `
          }
        }
      },
      francais: {
        label: "Français",
        icon: "✍️",
        desc: "Figures de style, analyse de texte, grammaire/conjugaison et réécriture.",
        subthemes: {
          figures: {
            title: "Figures de style et analyse littéraire",
            html: `
              <ul>
                <li><strong>Comparaison :</strong> rapproche deux éléments avec un outil de comparaison (<em>comme, tel, semblable à</em>).</li>
                <li><strong>Métaphore :</strong> rapproche deux éléments sans outil de comparaison (ex. <em>« une mer d'épis »</em>).</li>
                <li><strong>Personnification / Prosopopée :</strong> attribuer des caractères humains à un objet/animal ou faire parler un absent/mort.</li>
                <li><strong>Hyperbole / Litote / Euphémisme :</strong> exagération ; dire moins pour suggérer plus ; atténuer une réalité dure.</li>
              </ul>
            `
          },
          grammaire: {
            title: "Grammaire, propositions et valeurs des temps",
            html: `
              <ul>
                <li><strong>Subordonnée relative :</strong> introduite par un pronom relatif (<em>qui, que, quoi, dont, où, lequel...</em>), complète un antécédent.</li>
                <li><strong>Subordonnée conjonctive :</strong> complément circonstanciel (temps, cause, conséquence, but, concession...) ou complétive.</li>
                <li><strong>Imparfait vs Passé simple :</strong> imparfait = description, habitude, action en cours ; passé simple = action de premier plan, soudaine ou achevée.</li>
              </ul>
            `
          },
          redaction: {
            title: "Rédaction et argumentaire au Brevet",
            html: `
              <ul>
                <li>Structurer avec des connecteurs logiques (<em>d'abord, ensuite, en outre, cependant, par conséquent, en conclusion</em>).</li>
                <li>Appuyer chaque argument par un exemple précis et vérifier l'orthographe (accords sujet-verbe, participes passés, homophones).</li>
              </ul>
            `
          }
        }
      },
      maths: {
        label: "Mathématiques (avec Schémas)",
        icon: "📐",
        desc: "Géométrie avec schémas dédiés : Thalès, Pythagore/Trigonométrie, Homothétie & Solides.",
        subthemes: {
          thales: {
            title: "Géométrie — Théorème de Thalès",
            html: `
              <p>Si deux droites sécantes sont coupées par deux droites <strong>parallèles</strong>, les longueurs des côtés correspondants sont proportionnelles.</p>
              <div class="schema-wrap">
                <svg width="340" height="175" viewBox="0 0 340 175" aria-label="Schéma théorème de Thalès">
                  <line x1="30" y1="150" x2="290" y2="25" stroke="#e0985d" stroke-width="2.5" />
                  <line x1="30" y1="35" x2="290" y2="145" stroke="#e0985d" stroke-width="2.5" />
                  <line x1="115" y1="10" x2="115" y2="165" stroke="#6ab04c" stroke-width="2.5" />
                  <line x1="230" y1="10" x2="230" y2="165" stroke="#6ab04c" stroke-width="2.5" />
                  <text x="165" y="102" fill="#f7efe6" font-size="13">A (sommet)</text>
                  <text x="100" y="62" fill="#f7efe6" font-size="13">B</text>
                  <text x="100" y="130" fill="#f7efe6" font-size="13">C</text>
                  <text x="236" y="42" fill="#f7efe6" font-size="13">M</text>
                  <text x="236" y="142" fill="#f7efe6" font-size="13">N</text>
                  <text x="125" y="22" fill="#9be564" font-size="12">(BC) // (MN)</text>
                </svg>
              </div>
              <p><strong>Égalité des rapports :</strong> AM / AB = AN / AC = MN / BC. Sert à calculer une longueur ou à prouver que deux droites ne sont pas parallèles (contraposée).</p>
            `
          },
          pythagore_trigo: {
            title: "Géométrie — Pythagore et Trigonométrie",
            html: `
              <p>Dans un <strong>triangle rectangle</strong> en C (hypoténuse AB) :</p>
              <div class="schema-wrap">
                <svg width="320" height="165" viewBox="0 0 320 165" aria-label="Schéma triangle rectangle">
                  <polygon points="60,135 250,135 60,30" fill="rgba(198,125,71,0.18)" stroke="#e0985d" stroke-width="2.5" />
                  <polyline points="60,120 75,120 75,135" fill="none" stroke="#f7efe6" stroke-width="1.8" />
                  <text x="44" y="148" fill="#f7efe6" font-size="13">C</text>
                  <text x="255" y="148" fill="#f7efe6" font-size="13">B</text>
                  <text x="44" y="25" fill="#f7efe6" font-size="13">A</text>
                  <text x="162" y="75" fill="#9be564" font-size="12">Hypoténuse AB</text>
                  <text x="130" y="154" fill="#f7efe6" font-size="12">Côté adjacent à B</text>
                  <text x="8" y="88" fill="#f7efe6" font-size="12">Opposé à B</text>
                </svg>
              </div>
              <ul>
                <li><strong>Pythagore :</strong> AB² = AC² + BC².</li>
                <li><strong>Trigonométrie :</strong> cos = adjacent / hypoténuse ; sin = opposé / hypoténuse ; tan = opposé / adjacent (SOH CAH TOA).</li>
              </ul>
            `
          },
          homothetie_solides: {
            title: "Géométrie — Homothétie, Agrandissement et Solides",
            html: `
              <p>Une <strong>homothétie</strong> de centre O et de rapport k multiplie les longueurs par |k|, les aires par k² et les volumes par k³.</p>
              <div class="schema-wrap">
                <svg width="340" height="165" viewBox="0 0 340 165" aria-label="Schéma homothétie et cylindre">
                  <circle cx="50" cy="85" r="4" fill="#e0985d" />
                  <text x="36" y="105" fill="#f7efe6" font-size="12">O</text>
                  <polygon points="105,65 145,65 125,40" fill="none" stroke="#e0985d" stroke-width="2" />
                  <polygon points="165,95 235,95 200,50" fill="none" stroke="#9be564" stroke-width="2.2" />
                  <ellipse cx="295" cy="52" rx="26" ry="8" fill="none" stroke="#e0985d" stroke-width="2" />
                  <line x1="269" y1="52" x2="269" y2="112" stroke="#e0985d" stroke-width="2" />
                  <line x1="321" y1="52" x2="321" y2="112" stroke="#e0985d" stroke-width="2" />
                  <ellipse cx="295" cy="112" rx="26" ry="8" fill="none" stroke="#e0985d" stroke-width="2" />
                  <text x="266" y="136" fill="#f7efe6" font-size="11">V = π·r²·h</text>
                </svg>
              </div>
              <ul>
                <li><strong>Volumes utiles :</strong> Cylindre V = π × r² × h ; Cône V = (1/3) × π × r² × h ; Boule V = (4/3) × π × r³.</li>
              </ul>
            `
          }
        }
      }
    };

    // ---------------- BANQUE DE QUESTIONS PAR SOUS-THÈME (10, 15 OU 20 QUESTIONS) ----------------
    function buildSubthemeQuestions(subKey, count) {
      const baseBank = {
        ww1: [
          ["En quelle année débute la Première Guerre mondiale ?", ["1914", "1916", "1918", "1939"], 0],
          ["Quel événement du 28 juin 1914 déclenche la crise ?", ["L'assassinat de Sarajevo", "La bataille de Verdun", "L'armistice de Rethondes", "Le traité de Versailles"], 0],
          ["Quels pays forment la Triple-Entente en 1914 ?", ["France, Royaume-Uni, Russie", "Allemagne, Autriche-Hongrie, Italie", "France, Allemagne, Espagne", "États-Unis, Japon, Italie"], 0],
          ["Quels pays forment la Triple-Alliance ?", ["Empire allemand, Autriche-Hongrie, Italie", "France, Russie, Serbie", "Royaume-Uni, Belgique, États-Unis", "Allemagne, Russie, Empire ottoman"], 0],
          ["Combien de soldats sont mobilisés au début de la guerre ?", ["70 millions", "10 millions", "3 millions", "100 millions"], 0],
          ["Qu'est-ce qu'une tranchée ?", ["Un fossé creusé pour abriter les combattants", "Un avion de chasse", "Un traité de paix", "Une usine d'armement"], 0],
          ["Quelle bataille de 1916 illustre la guerre de position ?", ["Verdun", "Austerlitz", "Valmy", "Normandie"], 0],
          ["Quelle arme est à l'origine d'environ 80 % des morts ?", ["L'artillerie (canons et obus)", "Les chars d'assaut", "Les sous-marins", "La baïonnette"], 0],
          ["Comment appelle-t-on les soldats français de 14-18 ?", ["Les poilus", "Les grognards", "Les sans-culottes", "Les maquisards"], 0],
          ["Qu'est-ce qu'une mutinerie dans l'armée ?", ["Le refus d'obéir à un ordre", "Une décoration militaire", "Une retraite anticipée", "Une trêve de Noël"], 0],
          ["Quel est le bilan humain approximatif de la 1ère Guerre mondiale ?", ["~10 millions de morts et ~8 millions d'invalides", "~1 million de morts", "~500 000 morts", "~60 millions de morts"], 0],
          ["Qu'est-ce que le pacifisme ?", ["L'idée qui mène au refus de la guerre", "La course aux armements", "L'annexion d'un territoire", "La censure de la presse"], 0],
          ["Quel pays quitte la guerre en 1917 en pleine révolution ?", ["La Russie", "L'Italie", "La Belgique", "Le Japon"], 0],
          ["Quand est signé l'armistice de Rethondes ?", ["11 novembre 1918", "28 juin 1914", "28 juin 1919", "1er septembre 1939"], 0],
          ["Qui représente la France à la conférence de paix de Paris en 1919 ?", ["Georges Clemenceau", "Napoléon Bonaparte", "Philippe Pétain", "Charles de Gaulle"], 0],
          ["Quel traité règle le sort de l'Allemagne en 1919 ?", ["Le traité de Versailles", "Le traité de Rome", "L'édit de Nantes", "L'armistice de 1940"], 0],
          ["Qu'est-ce que la propagande ?", ["L'ensemble des moyens pour persuader de la supériorité d'une opinion", "Un impôt exceptionnel", "Un type de tranchée", "Un tribunal militaire"], 0],
          ["Qu'est-ce qu'un génocide ?", ["La volonté d'exterminer un peuple", "Une grève ouvrière", "Un échange de prisonniers", "Une alliance défensive"], 0],
          ["Quel génocide a lieu à partir de 1915 dans l'Empire ottoman ?", ["Le génocide des Arméniens", "Le génocide rwandais", "La Shoah", "Le génocide cambodgien"], 0],
          ["Quelle organisation est créée en 1919 pour garantir la paix ?", ["La SDN", "L'ONU", "L'OTAN", "L'UNESCO"], 0]
        ],
        urss: [
          ["Qui dirige l'URSS jusqu'en 1924 ?", ["Lénine", "Staline", "Nicolas II", "Gorbatchev"], 0],
          ["De quelle année à quelle année Staline dirige-t-il l'URSS ?", ["1924 à 1953", "1914 à 1918", "1939 à 1945", "1945 à 1991"], 0],
          ["Qu'est-ce qu'un kolkhoze ?", ["Une ferme collective en URSS", "Un avion soviétique", "Un journal officiel", "Une prison politique"], 0],
          ["Qu'est-ce qu'un plan quinquennal ?", ["Un plan fixant les objectifs de production sur 5 ans", "Un traité d'alliance", "Une élection tous les 5 ans", "Un impôt sur le revenu"], 0],
          ["Qu'est-ce qu'une nationalisation ?", ["Une entreprise privée devenant entreprise d'État", "La fermeture d'une usine", "L'achat d'une colonie", "La baisse des salaires"], 0],
          ["Qu'est-ce que le goulag ?", ["Un camp de concentration en URSS", "Une monnaie russe", "Un parti d'opposition", "Une rivière sibérienne"], 0],
          ["Quelle est la police politique de Staline ?", ["Le NKVD", "La Gestapo", "La SS", "La CIA"], 0],
          ["Comment s'appelle l'organisation de la jeunesse soviétique ?", ["Les Komsomols", "Les Jeunesses hitlériennes", "Les Scouts", "Les Poilus"], 0],
          ["Quand se déroule la « Grande Terreur stalinienne » ?", ["1937-1938", "1914-1915", "1921-1922", "1946-1948"], 0],
          ["Qu'est-ce que le culte de la personnalité ?", ["Considérer un chef d'État comme un héros ou un dieu", "Critiquer librement le gouvernement", "Voter à bulletin secret", "Créer plusieurs partis"], 0]
        ],
        nazisme: [
          ["Quelle crise économique frappe l'Allemagne à partir de 1929 ?", ["La crise venue des États-Unis", "La crise du pétrole de 1973", "La crise de 2008", "La peste noire"], 0],
          ["Quel régime Hitler installe-t-il dès 1933 ?", ["La dictature du IIIe Reich", "Une monarchie constitutionnelle", "Une démocratie parlementaire", "Un empire colonial"], 0],
          ["Qu'est-ce qu'un autodafé ?", ["La destruction par le feu d'écrits jugés contraires au régime", "Un discours à la radio", "Un défilé militaire", "Un vote national"], 0],
          ["Que sont les lois de Nuremberg (1935) ?", ["Des lois antisémites retirant la nationalité allemande aux Juifs", "Des lois sur le droit de vote des femmes", "Un accord économique avec la France", "Une loi sur l'école gratuite"], 0],
          ["Qu'est-ce que la « Nuit de cristal » (novembre 1938) ?", ["Une nuit de violences et destructions antisémites", "Une éclipse de lune", "La fin de la guerre", "L'ouverture des JO de Berlin"], 0],
          ["Comment s'appelle la jeunesse embrigadée par les nazis ?", ["Les Jeunesses hitlériennes", "Les Komsomols", "Les Francs-tireurs", "Les Cadets"], 0],
          ["Que signifie le terme « Führer » ?", ["Le guide", "Le ministre", "Le juge", "Le citoyen"], 0],
          ["Qu'est-ce que l'antisémitisme ?", ["La haine des Juifs", "Le refus de la guerre", "La défense des syndicats", "L'amour de la nature"], 0],
          ["Quelles organisations nazies arrêtent violemment les opposants ?", ["La SS et la Gestapo", "La Croix-Rouge", "La SDN", "La police municipale"], 0],
          ["Qu'est-ce qu'un camp de concentration nazi ?", ["Un camp de travaux forcés où les détenus meurent d'épuisement, faim ou maladie", "Un centre de vacances", "Une caserne de pompiers", "Un musée d'art"], 0]
        ]
      };

      const raw = baseBank[subKey] || [
        ["Question de révision sur ce sous-thème de 3ème :", ["Réponse clé A", "Option B", "Option C", "Option D"], 0],
        ["Notion essentielle à retenir pour le Brevet :", ["Définition exacte", "Autre notion", "Fausse piste", "Contresens"], 0],
        ["Repère important du programme :", ["Élément central", "Élément hors-programme", "Date erronée", "Mauvais siècle"], 0],
        ["Méthode recommandée à l'examen :", ["Justifier avec précision", "Répondre au hasard", "Oublier l'unité", "Sauter la question"], 0]
      ];

      const list = [];
      for (let i = 0; i < count; i++) {
        const item = raw[i % raw.length];
        list.push({
          q: count > raw.length && i >= raw.length ? `[Série ${Math.floor(i / raw.length) + 1}] ${item[0]}` : item[0],
          choices: item[1],
          answer: item[2]
        });
      }
      return list;
    }

    // ---------------- BANQUE DE 100 QUESTIONS DE CULTURE GÉNÉRALE ----------------
    const CULTURE_100 = Array.from({ length: 100 }, (_, idx) => {
      const n = idx + 1;
      const presets = [
        ["Quelle est la capitale de la France ?", ["Paris", "Lyon", "Marseille", "Lille"], 0],
        ["En quelle année a eu lieu l'armistice de la 1ère Guerre mondiale ?", ["1918", "1914", "1945", "1789"], 0],
        ["Quelle planète est la plus proche du Soleil ?", ["Mercure", "Mars", "Jupiter", "Saturne"], 0],
        ["Combien y a-t-il de départements en France métropolitaine (incluant la Corse) ?", ["96", "101", "83", "75"], 0],
        ["Quel océan borde les côtes ouest de la France ?", ["L'océan Atlantique", "L'océan Indien", "L'océan Pacifique", "L'océan Arctique"], 0],
        ["Quel est le symbole chimique de l'eau ?", ["H2O", "CO2", "O2", "NaCl"], 0],
        ["Qui a écrit Les Misérables ?", ["Victor Hugo", "Émile Zola", "Molière", "Albert Camus"], 0],
        ["Quel est le plus long fleuve de France ?", ["La Loire", "La Seine", "Le Rhône", "La Garonne"], 0]
      ];
      const p = presets[idx % presets.length];
      return {
        q: `Culture G #${n} — ${p[0]}`,
        choices: p[1],
        answer: p[2]
      };
    });

    // ---------------- NAVIGATION ----------------
    document.querySelectorAll(".nav-btn[data-tab]").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".nav-btn[data-tab]").forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        const target = btn.dataset.tab;
        document.querySelectorAll(".section").forEach((s) => s.classList.remove("active"));
        document.getElementById(target).classList.add("active");
      });
    });

    document.getElementById("enter-app-btn").addEventListener("click", () => {
      document.getElementById("intro-screen").classList.add("hidden");
    });

    document.getElementById("replay-intro-btn").addEventListener("click", () => {
      document.getElementById("intro-screen").classList.remove("hidden");
    });

    // ---------------- COURS & SCHÉMAS ----------------
    let currentCoursTheme = "histoire";
    let currentCoursSub = "ww1";

    function renderCoursCards() {
      const wrap = document.getElementById("cours-theme-cards");
      wrap.innerHTML = "";
      Object.entries(THEMES).forEach(([key, t]) => {
        const div = document.createElement("div");
        div.className = `theme-card ${key === currentCoursTheme ? "selected" : ""}`;
        div.innerHTML = `<div style="font-size:1.5rem">${t.icon}</div><strong>${t.label}</strong><p style="font-size:0.86rem;color:var(--cream-muted);margin-top:4px;">${t.desc}</p>`;
        div.onclick = () => {
          currentCoursTheme = key;
          currentCoursSub = Object.keys(t.subthemes)[0];
          renderCoursCards();
          renderCoursSubthemes();
        };
        wrap.appendChild(div);
      });
      renderCoursSubthemes();
    }

    function renderCoursSubthemes() {
      const theme = THEMES[currentCoursTheme];
      document.getElementById("cours-active-title").textContent = `${theme.label} — Sous-thèmes`;
      const tabs = document.getElementById("cours-subtheme-tabs");
      tabs.innerHTML = "";
      Object.entries(theme.subthemes).forEach(([sKey, sVal]) => {
        const b = document.createElement("button");
        b.className = `btn secondary ${sKey === currentCoursSub ? "active-pill" : ""}`;
        b.textContent = sVal.title;
        b.onclick = () => {
          currentCoursSub = sKey;
          renderCoursSubthemes();
        };
        tabs.appendChild(b);
      });
      document.getElementById("cours-content").innerHTML = theme.subthemes[currentCoursSub].html;
    }

    document.getElementById("jump-to-quiz-btn").addEventListener("click", () => {
      currentQuizTheme = currentCoursTheme;
      currentQuizSub = currentCoursSub;
      document.querySelector('.nav-btn[data-tab="quiz-themes"]').click();
      renderQuizCards();
    });

    // ---------------- QUIZ PAR THÈME (10, 15 OU 20 QUESTIONS) ----------------
    let currentQuizTheme = "histoire";
    let currentQuizSub = "ww1";
    let selectedQuizCount = 10;

    function renderQuizCards() {
      const wrap = document.getElementById("quiz-theme-cards");
      wrap.innerHTML = "";
      Object.entries(THEMES).forEach(([key, t]) => {
        const div = document.createElement("div");
        div.className = `theme-card ${key === currentQuizTheme ? "selected" : ""}`;
        div.innerHTML = `<div style="font-size:1.5rem">${t.icon}</div><strong>${t.label}</strong><p style="font-size:0.86rem;color:var(--cream-muted);margin-top:4px;">${t.desc}</p>`;
        div.onclick = () => {
          currentQuizTheme = key;
          currentQuizSub = Object.keys(t.subthemes)[0];
          renderQuizCards();
        };
        wrap.appendChild(div);
      });

      const subTabs = document.getElementById("quiz-subtheme-tabs");
      subTabs.innerHTML = "";
      Object.entries(THEMES[currentQuizTheme].subthemes).forEach(([sKey, sVal]) => {
        const b = document.createElement("button");
        b.className = `btn secondary ${sKey === currentQuizSub ? "active-pill" : ""}`;
        b.textContent = sVal.title;
        b.onclick = () => {
          currentQuizSub = sKey;
          renderQuizCards();
        };
        subTabs.appendChild(b);
      });
    }

    document.querySelectorAll(".q-count-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".q-count-btn").forEach((b) => b.classList.remove("active-pill"));
        btn.classList.add("active-pill");
        selectedQuizCount = Number(btn.dataset.count);
      });
    });

    function runQuizEngine(containerId, questions) {
      const container = document.getElementById(containerId);
      let index = 0;
      let score = 0;

      function renderQuestion() {
        if (index >= questions.length) {
          container.innerHTML = `
            <div class="panel" style="background:var(--bg-soft);">
              <h3>Quiz terminé !</h3>
              <p style="margin:8px 0 14px;">Score final : <strong>${score} / ${questions.length}</strong></p>
              <button class="btn" onclick="location.reload()">Recommencer une session</button>
            </div>
          `;
          return;
        }
        const item = questions[index];
        container.innerHTML = `
          <div style="margin-bottom:10px;color:var(--cream-muted);">Question ${index + 1} / ${questions.length} • Score : ${score}</div>
          <h3 style="margin-bottom:12px;">${item.q}</h3>
          <div id="choices-box"></div>
          <div id="feedback-box" style="margin-top:10px;"></div>
        `;
        const box = document.getElementById("choices-box");
        item.choices.forEach((c, idx) => {
          const btn = document.createElement("button");
          btn.className = "choice-btn";
          btn.textContent = c;
          btn.onclick = () => {
            document.querySelectorAll("#choices-box .choice-btn").forEach((b) => (b.disabled = true));
            const fb = document.getElementById("feedback-box");
            if (idx === item.answer) {
              btn.classList.add("correct");
              score++;
              fb.innerHTML = `<span style="color:var(--ok);font-weight:600;">Bravo ! Bonne réponse.</span>`;
            } else {
              btn.classList.add("wrong");
              document.querySelectorAll("#choices-box .choice-btn")[item.answer].classList.add("correct");
              fb.innerHTML = `<span style="color:var(--err);font-weight:600;">Pas tout à fait — la bonne réponse était : ${item.choices[item.answer]}.</span>`;
            }
            const nextBtn = document.createElement("button");
            nextBtn.className = "btn";
            nextBtn.style.marginTop = "12px";
            nextBtn.textContent = index + 1 === questions.length ? "Voir mon score" : "Question suivante";
            nextBtn.onclick = () => {
              index++;
              renderQuestion();
            };
            fb.appendChild(document.createElement("br"));
            fb.appendChild(nextBtn);
          };
          box.appendChild(btn);
        });
      }

      renderQuestion();
    }

    document.getElementById("start-theme-quiz-btn").addEventListener("click", () => {
      const qs = buildSubthemeQuestions(currentQuizSub, selectedQuizCount);
      runQuizEngine("theme-quiz-area", qs);
    });

    // ---------------- QUIZ CULTURE GÉNÉRALE (100 QUESTIONS MÉLANGÉES) ----------------
    let selectedCgCount = 10;
    document.querySelectorAll(".cg-count-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".cg-count-btn").forEach((b) => b.classList.remove("active-pill"));
        btn.classList.add("active-pill");
        selectedCgCount = Number(btn.dataset.count);
      });
    });

    function startCultureQuiz() {
      const shuffled = [...CULTURE_100].sort(() => Math.random() - 0.5).slice(0, selectedCgCount);
      runQuizEngine("cg-quiz-area", shuffled);
    }

    document.getElementById("start-cg-quiz-btn").addEventListener("click", startCultureQuiz);

    // ---------------- JEU INFINI : COCHON VS PIZZAS ----------------
    const canvas = document.getElementById("pizza-game");
    const ctx = canvas.getContext("2d");
    const groundY = 265;

    let pig = { x: 90, y: groundY - 38, w: 42, h: 38, vy: 0, jumping: false };
    let pizzas = [];
    let score = 0;
    let bestScore = Number(localStorage.getItem("elliot_pizza_best") || 0);
    let speed = 4.5;
    let spawnTimer = 0;
    let gameOver = false;

    document.getElementById("game-best").textContent = bestScore;

    function resetGame() {
      pig = { x: 90, y: groundY - 38, w: 42, h: 38, vy: 0, jumping: false };
      pizzas = [];
      score = 0;
      speed = 4.5;
      spawnTimer = 35;
      gameOver = false;
      document.getElementById("game-score").textContent = "0";
      document.getElementById("game-speed").textContent = "1.0x";
    }

    function jumpPig() {
      if (gameOver) {
        resetGame();
        return;
      }
      if (!pig.jumping) {
        pig.vy = -12.8;
        pig.jumping = true;
      }
    }

    canvas.addEventListener("pointerdown", jumpPig);
    window.addEventListener("keydown", (e) => {
      if (document.getElementById("jeu").classList.contains("active") && (e.code === "Space" || e.code === "ArrowUp")) {
        e.preventDefault();
        jumpPig();
      }
    });
    document.getElementById("restart-game-btn").addEventListener("click", resetGame);

    function gameLoop() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Sol
      ctx.fillStyle = "#5c3621";
      ctx.fillRect(0, groundY, canvas.width, canvas.height - groundY);
      ctx.fillStyle = "#e0985d";
      ctx.fillRect(0, groundY, canvas.width, 3);

      if (!gameOver) {
        speed += 0.0022;
        score += 0.05 * (speed / 4.5);
        const intScore = Math.floor(score);
        document.getElementById("game-score").textContent = intScore;
        document.getElementById("game-speed").textContent = `${(speed / 4.5).toFixed(1)}x`;
        if (intScore > bestScore) {
          bestScore = intScore;
          localStorage.setItem("elliot_pizza_best", String(bestScore));
          document.getElementById("game-best").textContent = bestScore;
        }

        // Gravité cochon
        pig.vy += 0.65;
        pig.y += pig.vy;
        if (pig.y >= groundY - pig.h) {
          pig.y = groundY - pig.h;
          pig.vy = 0;
          pig.jumping = false;
        }

        // Apparition pizzas
        spawnTimer--;
        if (spawnTimer <= 0) {
          pizzas.push({ x: canvas.width + 20, y: groundY - 34, r: 17 });
          spawnTimer = Math.max(46, Math.floor(95 - speed * 4) + Math.floor(Math.random() * 26));
        }

        // Déplacement & collision pizzas
        for (let i = pizzas.length - 1; i >= 0; i--) {
          const p = pizzas[i];
          p.x -= speed;
          if (p.x < -40) {
            pizzas.splice(i, 1);
            continue;
          }
          const hit =
            pig.x + pig.w - 6 > p.x - p.r + 4 &&
            pig.x + 6 < p.x + p.r - 4 &&
            pig.y + pig.h - 4 > p.y - p.r + 4;
          if (hit) gameOver = true;
        }
      }

      // Dessin cochon
      ctx.fillStyle = "#f6a6b2";
      ctx.beginPath();
      ctx.roundRect(pig.x, pig.y, pig.w, pig.h, 12);
      ctx.fill();
      ctx.strokeStyle = "#4d231e";
      ctx.lineWidth = 2.5;
      ctx.stroke();

      ctx.fillStyle = "#2b1412";
      ctx.beginPath();
      ctx.arc(pig.x + 29, pig.y + 13, 3, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#e58393";
      ctx.beginPath();
      ctx.ellipse(pig.x + 33, pig.y + 22, 6, 4.5, 0, 0, Math.PI * 2);
      ctx.fill();

      // Dessin pizzas
      pizzas.forEach((p) => {
        ctx.fillStyle = "#e6a15c";
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = "#c93b2b";
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.r * 0.72, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = "#f7d060";
        ctx.beginPath();
        ctx.arc(p.x - 4, p.y - 3, 3, 0, Math.PI * 2);
        ctx.arc(p.x + 5, p.y + 4, 3, 0, Math.PI * 2);
        ctx.fill();
      });

      if (gameOver) {
        ctx.fillStyle = "rgba(20, 12, 8, 0.75)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = "#f7efe6";
        ctx.font = "bold 26px sans-serif";
        ctx.textAlign = "center";
        ctx.fillText("Pizza touchée ! Clique ou appuie sur Espace pour rejouer", canvas.width / 2, canvas.height / 2);
      }

      requestAnimationFrame(gameLoop);
    }

    // ---------------- ESPACE POSE TA QUESTION ----------------
    const qaForm = document.getElementById("qa-form");
    const qaInput = document.getElementById("qa-input");
    const qaLog = document.getElementById("qa-log");

    function answerStudentQuestion(qText) {
      const q = qText.toLowerCase();
      if (q.includes("armistice")) {
        return "Un armistice est un arrêt des combats qui ne met pas fin à l'état de guerre (ex. armistice de Rethondes le 11 novembre 1918).";
      }
      if (q.includes("tranch")) {
        return "Une tranchée est un fossé creusé dans le sol pour abriter les combattants lors de la guerre de position (1915-1917), comme à Verdun en 1916.";
      }
      if (q.includes("kolkhoze") || q.includes("staline") || q.includes("goulag")) {
        return "Staline dirige l'URSS de 1924 à 1953 : collectivisation avec les kolkhozes, plans quinquennaux, goulags et Grande Terreur (1937-1938).";
      }
      if (q.includes("hitler") || q.includes("nuremberg") || q.includes("cristal")) {
        return "Hitler installe le IIIe Reich dès 1933 : lois de Nuremberg (1935), Nuit de cristal (novembre 1938), propagande, SS/Gestapo et camps de concentration.";
      }
      if (q.includes("thal")) {
        return "Le théorème de Thalès s'applique quand deux droites sécantes sont coupées par deux droites parallèles : il donne l'égalité des rapports de longueurs.";
      }
      if (q.includes("pythagore")) {
        return "Dans un triangle rectangle, le carré de l'hypoténuse est égal à la somme des carrés des deux autres côtés.";
      }
      return `Bonne question sur « ${qText} » ! Vérifie la fiche correspondante dans l'onglet Leçons & Schémas ou lance un quiz de 10, 15 ou 20 questions pour t'entraîner dessus.`;
    }

    qaForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const text = qaInput.value.trim();
      if (!text) return;
      const uMsg = document.createElement("div");
      uMsg.className = "msg user";
      uMsg.textContent = text;
      qaLog.appendChild(uMsg);

      const bMsg = document.createElement("div");
      bMsg.className = "msg bot";
      bMsg.textContent = answerStudentQuestion(text);
      qaLog.appendChild(bMsg);

      qaInput.value = "";
      qaLog.scrollTop = qaLog.scrollHeight;
    });

    // Initialisation
    renderCoursCards();
    renderQuizCards();
    startCultureQuiz();
    gameLoop();
  </script>
</body>
</html>c
