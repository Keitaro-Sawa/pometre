[pometore-optin-lp.html](https://github.com/user-attachments/files/27143736/pometore-optin-lp.html)
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ポメトレ｜元野村の眼が読み解く、次の一手</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@400;700;900&family=Noto+Sans+JP:wght@300;400;500&family=Share+Tech+Mono&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #c9a84c;
    --gold-light: #e8c97a;
    --gold-dim: #7a6230;
    --bg: #080a0f;
    --bg2: #0d1018;
    --bg3: #121620;
    --text: #e8e4d8;
    --text-dim: #8a8070;
    --red: #c0392b;
    --green: #27ae60;
    --border: rgba(201,168,76,0.18);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Noto Sans JP', sans-serif;
    font-weight: 300;
    overflow-x: hidden;
  }

  /* ── TICKER BAR ── */
  .ticker-bar {
    background: #000;
    border-bottom: 1px solid var(--border);
    overflow: hidden;
    white-space: nowrap;
    padding: 7px 0;
  }
  .ticker-inner {
    display: inline-block;
    animation: ticker 28s linear infinite;
    font-family: 'Share Tech Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.06em;
    color: var(--text-dim);
  }
  .ticker-inner span.up   { color: var(--green); }
  .ticker-inner span.dn   { color: var(--red); }
  .ticker-inner span.sep  { margin: 0 24px; opacity: 0.3; }
  @keyframes ticker {
    from { transform: translateX(0); }
    to   { transform: translateX(-50%); }
  }

  /* ── HERO ── */
  .hero {
    position: relative;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 80px 24px 100px;
    text-align: center;
    overflow: hidden;
  }

  .hero::before {
    content: '';
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 70% 55% at 50% 0%, rgba(201,168,76,0.08) 0%, transparent 65%),
      radial-gradient(ellipse 40% 30% at 80% 80%, rgba(201,168,76,0.05) 0%, transparent 60%);
    pointer-events: none;
  }

  /* chart line decoration */
  .hero-chart {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 220px;
    opacity: 0.07;
  }

  .grid-lines {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(201,168,76,0.06) 1px, transparent 1px),
      linear-gradient(90deg, rgba(201,168,76,0.06) 1px, transparent 1px);
    background-size: 60px 60px;
    pointer-events: none;
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    border: 1px solid var(--gold-dim);
    border-radius: 2px;
    padding: 5px 14px;
    font-family: 'Share Tech Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.15em;
    color: var(--gold);
    margin-bottom: 32px;
    animation: fadeDown 0.8s ease both;
  }
  .badge::before {
    content: '';
    width: 6px; height: 6px;
    background: var(--gold);
    border-radius: 50%;
    animation: pulse 1.8s ease infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50%       { opacity: 0.4; transform: scale(0.7); }
  }

  h1 {
    font-family: 'Noto Serif JP', serif;
    font-weight: 900;
    font-size: clamp(2.4rem, 6vw, 4.4rem);
    line-height: 1.25;
    letter-spacing: -0.01em;
    color: #fff;
    margin-bottom: 20px;
    animation: fadeDown 0.9s 0.1s ease both;
  }
  h1 em {
    font-style: normal;
    color: var(--gold);
  }

  .hero-sub {
    font-size: clamp(1rem, 2.2vw, 1.2rem);
    color: var(--text-dim);
    max-width: 560px;
    line-height: 1.85;
    margin-bottom: 48px;
    animation: fadeDown 0.9s 0.2s ease both;
  }

  .cta-wrap {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 14px;
    animation: fadeDown 0.9s 0.35s ease both;
  }

  .btn-main {
    display: inline-flex;
    align-items: center;
    gap: 12px;
    background: var(--gold);
    color: #000;
    font-family: 'Noto Serif JP', serif;
    font-weight: 700;
    font-size: 1.05rem;
    padding: 18px 44px;
    border: none;
    cursor: pointer;
    text-decoration: none;
    letter-spacing: 0.04em;
    transition: background 0.2s, transform 0.15s, box-shadow 0.2s;
    box-shadow: 0 0 40px rgba(201,168,76,0.25);
    clip-path: polygon(10px 0%, 100% 0%, calc(100% - 10px) 100%, 0% 100%);
  }
  .btn-main:hover {
    background: var(--gold-light);
    transform: translateY(-2px);
    box-shadow: 0 0 60px rgba(201,168,76,0.4);
  }
  .btn-main svg { width: 20px; height: 20px; flex-shrink: 0; }

  .cta-note {
    font-family: 'Share Tech Mono', monospace;
    font-size: 11px;
    color: var(--text-dim);
    letter-spacing: 0.08em;
  }

  /* ── SCROLL INDICATOR ── */
  .scroll-hint {
    position: absolute;
    bottom: 32px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    opacity: 0.35;
    animation: fadeDown 1.2s 0.8s ease both;
  }
  .scroll-hint span { font-size: 10px; letter-spacing: 0.2em; color: var(--gold); font-family: 'Share Tech Mono', monospace; }
  .scroll-hint::after {
    content: '';
    width: 1px; height: 40px;
    background: linear-gradient(to bottom, var(--gold), transparent);
    animation: scrollLine 1.8s ease infinite;
  }
  @keyframes scrollLine {
    0%   { transform: scaleY(0); transform-origin: top; }
    50%  { transform: scaleY(1); transform-origin: top; }
    51%  { transform: scaleY(1); transform-origin: bottom; }
    100% { transform: scaleY(0); transform-origin: bottom; }
  }

  @keyframes fadeDown {
    from { opacity: 0; transform: translateY(-18px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* ── PROOF BAR ── */
  .proof-bar {
    background: var(--bg2);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    padding: 36px 24px;
  }
  .proof-inner {
    max-width: 900px;
    margin: 0 auto;
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 40px 60px;
  }
  .proof-item {
    text-align: center;
  }
  .proof-num {
    font-family: 'Share Tech Mono', monospace;
    font-size: 2rem;
    color: var(--gold);
    display: block;
    line-height: 1;
    margin-bottom: 6px;
  }
  .proof-label {
    font-size: 0.72rem;
    color: var(--text-dim);
    letter-spacing: 0.1em;
  }

  /* ── SECTION ── */
  section { padding: 100px 24px; }
  .container { max-width: 960px; margin: 0 auto; }

  .section-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.3em;
    color: var(--gold-dim);
    text-transform: uppercase;
    margin-bottom: 16px;
  }
  .section-title {
    font-family: 'Noto Serif JP', serif;
    font-weight: 900;
    font-size: clamp(1.6rem, 3.5vw, 2.4rem);
    line-height: 1.4;
    margin-bottom: 48px;
    color: #fff;
  }
  .section-title em {
    font-style: normal;
    color: var(--gold);
    border-bottom: 1px solid var(--gold-dim);
  }

  /* ── ABOUT ── */
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
  }
  @media (max-width: 640px) {
    .about-grid { grid-template-columns: 1fr; gap: 40px; }
  }
  .about-card {
    background: var(--bg3);
    border: 1px solid var(--border);
    padding: 36px;
    position: relative;
  }
  .about-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 3px; height: 100%;
    background: linear-gradient(to bottom, var(--gold), transparent);
  }
  .about-name {
    font-family: 'Noto Serif JP', serif;
    font-weight: 700;
    font-size: 1.5rem;
    color: #fff;
    margin-bottom: 8px;
  }
  .about-title {
    font-size: 0.8rem;
    color: var(--gold);
    letter-spacing: 0.08em;
    margin-bottom: 20px;
    font-family: 'Share Tech Mono', monospace;
  }
  .about-desc {
    font-size: 0.88rem;
    line-height: 2;
    color: var(--text-dim);
  }

  /* career timeline */
  .timeline {
    display: flex;
    flex-direction: column;
    gap: 20px;
  }
  .tl-item {
    display: flex;
    gap: 16px;
    align-items: flex-start;
  }
  .tl-dot {
    width: 8px; height: 8px;
    background: var(--gold);
    border-radius: 50%;
    margin-top: 6px;
    flex-shrink: 0;
  }
  .tl-text {
    font-size: 0.85rem;
    line-height: 1.7;
    color: var(--text-dim);
  }
  .tl-text strong { color: var(--text); font-weight: 500; }

  /* ── BENEFITS ── */
  .benefits-section { background: var(--bg2); }
  .benefits-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1px;
    background: var(--border);
    border: 1px solid var(--border);
  }
  .benefit-card {
    background: var(--bg2);
    padding: 36px 32px;
    transition: background 0.2s;
  }
  .benefit-card:hover { background: var(--bg3); }
  .benefit-num {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.75rem;
    color: var(--gold-dim);
    letter-spacing: 0.2em;
    margin-bottom: 16px;
  }
  .benefit-icon {
    font-size: 1.8rem;
    margin-bottom: 12px;
  }
  .benefit-title {
    font-family: 'Noto Serif JP', serif;
    font-weight: 700;
    font-size: 1.05rem;
    color: #fff;
    margin-bottom: 10px;
    line-height: 1.5;
  }
  .benefit-desc {
    font-size: 0.82rem;
    line-height: 1.9;
    color: var(--text-dim);
  }

  /* ── VOICE ── */
  .voice-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 20px;
  }
  .voice-card {
    background: var(--bg2);
    border: 1px solid var(--border);
    padding: 28px;
    position: relative;
  }
  .voice-card::before {
    content: '\201C';
    position: absolute;
    top: 12px; left: 20px;
    font-size: 4rem;
    line-height: 1;
    color: var(--gold-dim);
    font-family: 'Noto Serif JP', serif;
    opacity: 0.4;
  }
  .voice-text {
    font-size: 0.85rem;
    line-height: 1.9;
    color: var(--text);
    margin-bottom: 16px;
    padding-top: 20px;
  }
  .voice-user {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.72rem;
    color: var(--gold-dim);
    letter-spacing: 0.1em;
  }

  /* ── FINAL CTA ── */
  .final-cta {
    text-align: center;
    background: linear-gradient(180deg, var(--bg) 0%, var(--bg2) 100%);
    position: relative;
    overflow: hidden;
  }
  .final-cta::before {
    content: '';
    position: absolute;
    top: 0; left: 50%; transform: translateX(-50%);
    width: 600px; height: 1px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
  }
  .cta-box {
    border: 1px solid var(--border);
    background: var(--bg3);
    max-width: 640px;
    margin: 0 auto;
    padding: 64px 40px;
    position: relative;
  }
  .cta-box::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0;
    width: 100%; height: 2px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
  }
  .cta-box h2 {
    font-family: 'Noto Serif JP', serif;
    font-weight: 900;
    font-size: clamp(1.4rem, 3vw, 2rem);
    color: #fff;
    margin-bottom: 16px;
    line-height: 1.5;
  }
  .cta-box p {
    font-size: 0.88rem;
    color: var(--text-dim);
    line-height: 1.9;
    margin-bottom: 36px;
  }

  /* ── FOOTER ── */
  footer {
    background: #000;
    border-top: 1px solid var(--border);
    padding: 32px 24px;
    text-align: center;
  }
  footer p {
    font-family: 'Share Tech Mono', monospace;
    font-size: 10px;
    color: var(--text-dim);
    letter-spacing: 0.1em;
  }
  footer a { color: var(--gold-dim); text-decoration: none; }

  /* chart SVG */
  .hero-chart path {
    stroke: var(--gold);
    stroke-width: 1.5;
    fill: none;
  }
  .hero-chart polygon {
    fill: url(#grad);
  }
</style>
</head>
<body>

<!-- TICKER -->
<div class="ticker-bar">
  <div class="ticker-inner">
    日経平均 <span class="up">▲ 38,642 +0.82%</span><span class="sep">|</span>
    TOPIX <span class="up">▲ 2,744 +0.61%</span><span class="sep">|</span>
    ドル円 <span class="dn">▼ 153.24 -0.18%</span><span class="sep">|</span>
    ASAHI EITO(5341) <span class="up">▲ 303 +5.2%</span><span class="sep">|</span>
    さくらインターネット(3778) <span class="up">▲ 2,180 +3.8%</span><span class="sep">|</span>
    JDI(6740) <span class="up">▲ 44.2 +6.1%</span><span class="sep">|</span>
    ユニチカ(3103) <span class="up">▲ 218 +4.3%</span><span class="sep">|</span>
    &nbsp;&nbsp;日経平均 <span class="up">▲ 38,642 +0.82%</span><span class="sep">|</span>
    TOPIX <span class="up">▲ 2,744 +0.61%</span><span class="sep">|</span>
    ドル円 <span class="dn">▼ 153.24 -0.18%</span><span class="sep">|</span>
    ASAHI EITO(5341) <span class="up">▲ 303 +5.2%</span><span class="sep">|</span>
    さくらインターネット(3778) <span class="up">▲ 2,180 +3.8%</span><span class="sep">|</span>
    JDI(6740) <span class="up">▲ 44.2 +6.1%</span><span class="sep">|</span>
    ユニチカ(3103) <span class="up">▲ 218 +4.3%</span><span class="sep">|</span>
  </div>
</div>

<!-- HERO -->
<section class="hero">
  <div class="grid-lines"></div>

  <!-- chart bg -->
  <svg class="hero-chart" viewBox="0 0 1200 220" preserveAspectRatio="none">
    <defs>
      <linearGradient id="grad" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="#c9a84c" stop-opacity="0.3"/>
        <stop offset="100%" stop-color="#c9a84c" stop-opacity="0"/>
      </linearGradient>
    </defs>
    <polygon points="0,220 0,180 60,170 120,150 200,155 280,130 360,110 420,120 480,90 540,70 580,80 640,50 700,30 760,55 820,20 880,40 940,15 1000,35 1060,10 1120,25 1200,5 1200,220" />
    <path d="M0,180 60,170 120,150 200,155 280,130 360,110 420,120 480,90 540,70 580,80 640,50 700,30 760,55 820,20 880,40 940,15 1000,35 1060,10 1120,25 1200,5"/>
  </svg>

  <div class="badge">LIVE ANALYSIS</div>

  <h1>
    大口資金の動きを<em>先読み</em>し、<br>
    次の急騰銘柄を掴む。
  </h1>

  <p class="hero-sub">
    元野村證券・国際テクニカルアナリストが、<br>
    チャートの奥に潜む「大口の痕跡」を毎日解読。<br>
    エントリー・利確・損切りまで、<strong style="color:var(--text);font-weight:500;">具体的な数字</strong>でお届けします。
  </p>

  <div class="cta-wrap">
    <a href="https://x.com/uwQ0tlL2g712260" target="_blank" rel="noopener" class="btn-main">
      <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
        <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-4.714-6.231-5.389 6.231H2.759l7.73-8.835L2.25 2.25h6.833l4.258 5.625zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
      </svg>
      Xをフォローして先読み情報を受け取る
    </a>
    <span class="cta-note">無料 · 登録不要 · いつでも解除可能</span>
  </div>

  <div class="scroll-hint"><span>SCROLL</span></div>
</section>

<!-- PROOF BAR -->
<div class="proof-bar">
  <div class="proof-inner">
    <div class="proof-item">
      <span class="proof-num">20+</span>
      <span class="proof-label">年間の市場経験</span>
    </div>
    <div class="proof-item">
      <span class="proof-num">野村証券</span>
      <span class="proof-label">元在籍・国際テクニカルアナリスト</span>
    </div>
    <div class="proof-item">
      <span class="proof-num">毎日</span>
      <span class="proof-label">銘柄分析を無料配信</span>
    </div>
    <div class="proof-item">
      <span class="proof-num">的中</span>
      <span class="proof-label">ASAHI EITO 303円ターゲット達成</span>
    </div>
  </div>
</div>

<!-- ABOUT -->
<section>
  <div class="container">
    <div class="about-grid">
      <div>
        <p class="section-label">ABOUT</p>
        <h2 class="section-title">プロの「眼」が<br><em>あなたの武器</em>になる</h2>
        <p style="font-size:0.88rem;line-height:2;color:var(--text-dim);">
          個人投資家が機関投資家に勝てない理由のひとつは、「大口の動き」が見えないことです。
          ポメトレは、野村証券で培ったテクニカル分析の知見を使い、
          チャートと出来高から大口資金の流れを可視化。
          感情でなく「根拠」に基づいたトレードを広めるため、日々発信を続けています。
        </p>
      </div>
      <div class="about-card">
        <div class="about-name">ポメトレ</div>
        <div class="about-title">INTERNATIONAL TECHNICAL ANALYST</div>
        <div class="about-desc" style="margin-bottom:24px;">
          大口資金の動きとチャートから「次の一手」を可視化。エントリー・利確・損切りまで具体的に解説。実戦ベースで「生き残るためのリアル」を共有。
        </div>
        <div class="timeline">
          <div class="tl-item">
            <div class="tl-dot"></div>
            <div class="tl-text"><strong>元野村證券</strong> 在籍・国内外の機関顧客を対応</div>
          </div>
          <div class="tl-item">
            <div class="tl-dot"></div>
            <div class="tl-text"><strong>国際テクニカルアナリスト</strong> 資格取得</div>
          </div>
          <div class="tl-item">
            <div class="tl-dot"></div>
            <div class="tl-text">note・Xにて<strong>毎日無料分析</strong>を発信中</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- BENEFITS -->
<section class="benefits-section">
  <div class="container">
    <p class="section-label">WHAT YOU GET</p>
    <h2 class="section-title">フォローすると<em>何が届くか</em></h2>
    <div class="benefits-grid">
      <div class="benefit-card">
        <div class="benefit-num">01</div>
        <div class="benefit-icon">📊</div>
        <div class="benefit-title">大口資金の流れを<br>チャートで可視化</div>
        <div class="benefit-desc">出来高と価格動向を組み合わせ、機関投資家の動きをリアルタイムで追跡。「誰が買っているか」が一目でわかる。</div>
      </div>
      <div class="benefit-card">
        <div class="benefit-num">02</div>
        <div class="benefit-icon">🎯</div>
        <div class="benefit-title">具体的な数字で<br>エントリーポイント提示</div>
        <div class="benefit-desc">「何円で買う」「何円で利確」「何円で損切り」を曖昧にせず、プロが根拠をもって提示。感情トレードから卒業できる。</div>
      </div>
      <div class="benefit-card">
        <div class="benefit-num">03</div>
        <div class="benefit-icon">🔍</div>
        <div class="benefit-title">急騰前の銘柄を<br>先回りキャッチ</div>
        <div class="benefit-desc">窓埋め・出来高急増・チャートの節目など、急騰サインを見逃さないための実践的な解説を毎日配信。</div>
      </div>
      <div class="benefit-card">
        <div class="benefit-num">04</div>
        <div class="benefit-icon">💬</div>
        <div class="benefit-title">答え合わせ付きの<br>リアル分析</div>
        <div class="benefit-desc">予測だけでなく「的中・外れ」の検証まで公開。プロが自分のトレードに正直に向き合う姿勢が、あなたの学習を加速させる。</div>
      </div>
    </div>
  </div>
</section>

<!-- VOICE -->
<section>
  <div class="container">
    <p class="section-label">VOICE</p>
    <h2 class="section-title">フォロワーの<em>声</em></h2>
    <div class="voice-grid">
      <div class="voice-card">
        <p class="voice-text">チャートの見方が根本から変わりました。「大口の痕跡を探す」という視点を持つだけで、騙しにハマる回数が減りました。</p>
        <div class="voice-user">@投資初心者 / フォロワー歴6ヶ月</div>
      </div>
      <div class="voice-card">
        <p class="voice-text">ASAHI EITOのターゲット303円達成、本当に驚きました。なんとなくで買っていた自分がどれだけ損をしていたか実感しています。</p>
        <div class="voice-user">@兼業トレーダー / フォロワー歴3ヶ月</div>
      </div>
      <div class="voice-card">
        <p class="voice-text">エントリーから損切りラインまで全部出してくれるので、自分で判断するより遥かに精度が高い。毎朝の投稿が楽しみになりました。</p>
        <div class="voice-user">@主婦投資家 / フォロワー歴1年</div>
      </div>
    </div>
  </div>
</section>

<!-- FINAL CTA -->
<section class="final-cta">
  <div class="container">
    <div class="cta-box">
      <h2>大口の動きを先読みして、<br>次の急騰を逃さない。</h2>
      <p>
        毎朝の分析投稿は無料。Xをフォローするだけで、<br>
        元野村証券アナリストの「眼」があなたの武器になります。
      </p>
      <div class="cta-wrap">
        <a href="https://x.com/uwQ0tlL2g712260" target="_blank" rel="noopener" class="btn-main">
          <svg viewBox="0 0 24 24" fill="currentColor" width="20" height="20" aria-hidden="true">
            <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-4.714-6.231-5.389 6.231H2.759l7.73-8.835L2.25 2.25h6.833l4.258 5.625zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
          </svg>
          今すぐXをフォローする（無料）
        </a>
        <span class="cta-note">登録不要 · フォローだけでOK · いつでも解除可能</span>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p>
    © 2025 ポメトレ ·
    <a href="https://note.com/ok_ring" target="_blank">note</a> ·
    <a href="https://x.com/uwQ0tlL2g712260" target="_blank">X (Twitter)</a>
    <br><br>
    ※本ページの情報は投資判断の参考として提供するものであり、特定の銘柄への投資を勧誘するものではありません。投資はご自身の判断と責任のもとで行ってください。
  </p>
</footer>

</body>
</html>
