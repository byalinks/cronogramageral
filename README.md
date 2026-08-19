
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cronograma Geral de Postagens — Agosto 2026 · by.agency</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0e0e14;
    --panel: #16161f;
    --panel-2: #1c1c28;
    --line: #2a2a38;
    --text: #f2f2f6;
    --muted: #8d8da0;
    --accent: #7c5cfc;

    /* client colors, in priority order */
    --c-etb: #ff6b6b;
    --c-ctv: #4ecdc4;
    --c-bc:  #ffd93d;
    --c-vc:  #a78bfa;
    --c-rs:  #6bcb77;
    --c-tnd: #ff8fab;
    --c-mx:  #4d96ff;
    --c-cr:  #ff9f45;
    --c-hr:  #c9a9ff;

    /* platform colors */
    --p-ig: #e1306c;
    --p-fb: #a9662f;
    --p-tt: #21e6d6;
    --p-yt: #ff3b3b;
    --p-li: #9b6bd1;
    --lime: #c6ff3d;
  }

  *{box-sizing:border-box; margin:0; padding:0;}
  html,body{background:var(--bg); color:var(--text); font-family:'Inter',sans-serif;}
  body{padding: 48px 24px 80px; display:flex; justify-content:center;}

  .wrap{width:100%; max-width:1180px;}

  /* ---------- HEADER ---------- */
  header{
    display:flex; justify-content:space-between; align-items:flex-end;
    flex-wrap:wrap; gap:20px;
    padding-bottom:28px; margin-bottom:32px;
    border-bottom:1px solid var(--line);
  }
  .brand{font-family:'JetBrains Mono',monospace; font-size:13px; letter-spacing:.14em; color:var(--accent); text-transform:uppercase; margin-bottom:10px;}
  h1{font-family:'Space Grotesk',sans-serif; font-weight:700; font-size:clamp(28px,4vw,42px); line-height:1.05; letter-spacing:-0.01em;}
  h1 span{color:var(--accent);}
  .sub{color:var(--muted); font-size:14.5px; margin-top:10px; max-width:520px;}
  .month-badge{
    font-family:'Space Grotesk',sans-serif; font-weight:600; font-size:15px;
    background:var(--panel-2); border:1px solid var(--line); border-radius:100px;
    padding:10px 20px; color:var(--text); white-space:nowrap;
  }
  .month-badge b{color:var(--accent);}

  /* ---------- LEGEND ---------- */
  .legends{display:grid; grid-template-columns: 1.1fr .9fr; gap:20px; margin-bottom:36px;}
  @media (max-width:820px){ .legends{grid-template-columns:1fr;} }

  .card{
    background:var(--panel); border:1px solid var(--line); border-radius:16px;
    padding:22px 24px;
  }
  .card h2{
    font-family:'Space Grotesk',sans-serif; font-size:13px; letter-spacing:.1em; text-transform:uppercase;
    color:var(--muted); margin-bottom:16px; display:flex; align-items:center; gap:8px;
  }
  .card h2::before{content:''; width:6px; height:6px; border-radius:50%; background:var(--accent);}

  .client-list{display:flex; flex-direction:column; gap:10px;}
  .client-row{display:flex; align-items:center; gap:12px;}
  .rank{
    font-family:'JetBrains Mono',monospace; font-size:11px; color:var(--muted);
    width:20px; text-align:right; flex-shrink:0;
  }
  .swatch{width:14px; height:14px; border-radius:4px; flex-shrink:0;}
  .client-name{font-size:14px; font-weight:500;}
  .client-name b{font-family:'JetBrains Mono',monospace; font-weight:600; color:var(--text); background:rgba(255,255,255,.06); padding:1px 7px; border-radius:5px; margin-right:8px; font-size:12px;}
  .client-name em{font-style:normal; color:var(--muted);}

  .platform-list{display:flex; flex-direction:column; gap:12px;}
  .plat-row{display:flex; align-items:center; gap:10px;}
  .plat-dot{width:10px; height:10px; border-radius:50%; flex-shrink:0; border:1px solid rgba(0,0,0,.25);}
  .plat-icon{
    width:28px; height:28px; border-radius:8px; flex-shrink:0;
    display:flex; align-items:center; justify-content:center;
  }
  .plat-icon svg{width:15px; height:15px;}
  .plat-name{font-size:14px; font-weight:500;}
  .plat-hint{color:var(--muted); font-size:12px; margin-top:2px;}

  .legend-note{
    grid-column: 1 / -1;
    font-size:12.5px; color:var(--muted); line-height:1.6;
    background:var(--panel-2); border:1px dashed var(--line); border-radius:12px;
    padding:14px 18px;
  }

  /* ---------- CALENDAR ---------- */
  .cal{
    background:var(--panel); border:1px solid var(--line); border-radius:16px;
    overflow:hidden;
  }
  .cal-head{
    display:grid; grid-template-columns: repeat(7,1fr);
    background:var(--panel-2); border-bottom:1px solid var(--line);
  }
  .cal-head div{
    padding:12px 0; text-align:center; font-family:'JetBrains Mono',monospace;
    font-size:11px; letter-spacing:.08em; text-transform:uppercase; color:var(--muted);
  }
  .cal-grid{display:grid; grid-template-columns:repeat(7,1fr);}
  .day{
    min-height:118px; border-right:1px solid var(--line); border-bottom:1px solid var(--line);
    padding:10px 10px 12px; position:relative; display:flex; flex-direction:column; gap:8px;
  }
  .cal-grid .day:nth-child(7n){border-right:none;}
  .day.empty{background:repeating-linear-gradient(135deg, transparent, transparent 8px, rgba(255,255,255,.012) 8px, rgba(255,255,255,.012) 16px);}
  .daynum{font-family:'Space Grotesk',sans-serif; font-weight:600; font-size:14px; color:var(--text);}
  .day.empty .daynum{color:#3a3a48;}
  .day.weekend .daynum{color:#c9a9ff;}
  .badges{display:flex; flex-direction:column; gap:5px;}
  .post{display:flex; align-items:center; gap:5px; flex-wrap:wrap;}
  .badge{
    font-family:'JetBrains Mono',monospace; font-size:10.5px; font-weight:600;
    padding:3px 7px; border-radius:6px; color:#0e0e14; letter-spacing:.02em;
  }
  .dots{display:inline-flex; align-items:center; gap:3px;}
  .dot{
    width:9px; height:9px; border-radius:50%; flex-shrink:0;
    border:1px solid rgba(0,0,0,.25);
  }
  .day.filming{background:rgba(198,255,61,.07); box-shadow: inset 0 0 0 1.5px var(--lime);}
  .day.filming .daynum{color:var(--lime);}
  .film-tag{
    display:inline-flex; align-items:center; gap:4px;
    font-family:'JetBrains Mono',monospace; font-size:9.5px; font-weight:700;
    padding:2px 7px; border-radius:5px; letter-spacing:.04em; text-transform:uppercase;
    background:var(--lime); color:#0e0e14; width:fit-content;
  }
  .today-tag{
    position:absolute; top:8px; right:10px; font-size:9px; font-family:'JetBrains Mono',monospace;
    color:var(--accent); letter-spacing:.08em;
  }

  footer{margin-top:28px; text-align:center; color:var(--muted); font-size:12px; font-family:'JetBrains Mono',monospace; letter-spacing:.04em;}
</style>
</head>
<body>
<div class="wrap">

  <header>
    <div>
      <div class="brand">by.agency // social ops</div>
      <h1>Cronograma geral de <span>postagens</span></h1>
      <div class="sub">Visão consolidada das publicações de todos os clientes, organizadas por prioridade de conta e plataforma.</div>
    </div>
    <div class="month-badge">Agosto <b>2026</b></div>
  </header>

  <div class="legends">
    <div class="card">
      <h2>Clientes · ordem de prioridade</h2>
      <div class="client-list">
        <div class="client-row"><span class="rank">01</span><span class="swatch" style="background:var(--c-etb)"></span><span class="client-name"><b>ETB</b>Escape Time Brasil</span></div>
        <div class="client-row"><span class="rank">02</span><span class="swatch" style="background:var(--c-ctv)"></span><span class="client-name"><b>CTV</b>Ct Vicentino</span></div>
        <div class="client-row"><span class="rank">03</span><span class="swatch" style="background:var(--c-bc)"></span><span class="client-name"><b>BC</b>Beach Champs</span></div>
        <div class="client-row"><span class="rank">04</span><span class="swatch" style="background:var(--c-vc)"></span><span class="client-name"><b>VC</b>Via Crux</span></div>
        <div class="client-row"><span class="rank">05</span><span class="swatch" style="background:var(--c-rs)"></span><span class="client-name"><b>RS</b>Roda SP</span></div>
        <div class="client-row"><span class="rank">06</span><span class="swatch" style="background:var(--c-tnd)"></span><span class="client-name"><b>TND</b>Thamires Nail Designer</span></div>
        <div class="client-row"><span class="rank">07</span><span class="swatch" style="background:var(--c-mx)"></span><span class="client-name"><b>MX</b>Matrix</span></div>
        <div class="client-row"><span class="rank">08</span><span class="swatch" style="background:var(--c-cr)"></span><span class="client-name"><b>CR</b>Caio Ruiz</span></div>
        <div class="client-row"><span class="rank">09</span><span class="swatch" style="background:var(--c-hr)"></span><span class="client-name"><b>HR</b>Dra. Heloisa Ribeiro</span></div>
      </div>
    </div>

    <div class="card">
      <h2>Plataformas</h2>
      <div class="platform-list">
        <div class="plat-row">
          <span class="plat-dot" style="background:var(--p-ig)"></span>
          <span class="plat-icon" style="background:var(--p-ig)">
            <svg viewBox="0 0 24 24" fill="none" stroke="#0e0e14" stroke-width="2.2"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.2" cy="6.8" r="1.1" fill="#0e0e14" stroke="none"/></svg>
          </span>
          <span class="plat-name">Instagram</span>
        </div>
        <div class="plat-row">
          <span class="plat-dot" style="background:var(--p-fb)"></span>
          <span class="plat-icon" style="background:var(--p-fb)">
            <svg viewBox="0 0 24 24" fill="#0e0e14"><path d="M14 8.5h2.5V5.2C16 5.1 14.9 5 13.6 5 10.9 5 9 6.6 9 9.6v2.4H6v3.7h3V22h3.8v-6.3h3l0.5-3.7h-3.5V9.9c0-1 .3-1.4 1.2-1.4Z"/></svg>
          </span>
          <span class="plat-name">Facebook</span>
        </div>
        <div class="plat-row">
          <span class="plat-dot" style="background:var(--p-tt)"></span>
          <span class="plat-icon" style="background:var(--p-tt)">
            <svg viewBox="0 0 24 24" fill="#0e0e14"><path d="M14.5 3h2.6c.2 1.7 1.4 3.1 3.1 3.5v2.7c-1.4 0-2.7-.4-3.8-1.2v6.6c0 3-2.4 5.4-5.4 5.4S5.6 17.6 5.6 14.6c0-2.9 2.3-5.3 5.2-5.4v2.8a2.6 2.6 0 1 0 2.6 2.6V3Z"/></svg>
          </span>
          <span class="plat-name">TikTok</span>
        </div>
        <div class="plat-row">
          <span class="plat-dot" style="background:var(--p-yt)"></span>
          <span class="plat-icon" style="background:var(--p-yt)">
            <svg viewBox="0 0 24 24" fill="#0e0e14"><rect x="2.5" y="6" width="19" height="12" rx="3" fill="none" stroke="#0e0e14" stroke-width="0"/><path d="M2 8.6C2 6.6 3.6 5 5.6 5h12.8C20.4 5 22 6.6 22 8.6v6.8c0 2-1.6 3.6-3.6 3.6H5.6C3.6 19 2 17.4 2 15.4V8.6Z" fill="#0e0e14"/><path d="M10 8.8v6.4l5.6-3.2z" fill="var(--p-yt)"/></svg>
          </span>
          <span class="plat-name">YouTube</span>
        </div>
        <div class="plat-row">
          <span class="plat-dot" style="background:var(--p-li)"></span>
          <span class="plat-icon" style="background:var(--p-li)">
            <svg viewBox="0 0 24 24" fill="#0e0e14"><path d="M6.9 8.6H3.9V20h3zM5.4 4c-1 0-1.8.8-1.8 1.8S4.4 7.6 5.4 7.6s1.8-.8 1.8-1.8S6.4 4 5.4 4zM20.1 20h-3v-5.8c0-1.4-.5-2.3-1.7-2.3-.9 0-1.5.6-1.7 1.2-.1.2-.1.5-.1.9V20h-3s.1-9.7 0-10.7h3v1.6c.4-.6 1.1-1.5 2.8-1.5 2 0 3.6 1.3 3.6 4.2V20z"/></svg>
          </span>
          <span class="plat-name">LinkedIn</span>
        </div>
      </div>
    </div>

    <div class="legend-note">
      Cada postagem no calendário mostra a etiqueta colorida do cliente e, ao lado, um ou mais pontinhos com a cor da plataforma (ver legenda "Plataformas" acima). Quando um cliente publica em mais de uma rede no mesmo dia, os pontinhos aparecem lado a lado — como no caso da <b style="color:#ff6b6b;">ETB</b>, que além do Instagram também está programada para TikTok e YouTube nas mesmas datas. Dias com <b style="color:#c6ff3d;">borda verde-limão</b> indicam filmagem agendada — a etiqueta "FILMAGEM" aparece junto ao cliente correspondente.
    </div>
  </div>

  <!-- ---------- CALENDAR ---------- -->
  <div class="cal">
    <div class="cal-head">
      <div>Dom</div><div>Seg</div><div>Ter</div><div>Qua</div><div>Qui</div><div>Sex</div><div>Sáb</div>
    </div>
    <div class="cal-grid">
      <!-- week 0 -->
      <div class="day empty"></div><div class="day empty"></div><div class="day empty"></div>
      <div class="day empty"></div><div class="day empty"></div><div class="day empty"></div>
      <div class="day weekend"><div class="daynum">1</div></div>

      <!-- week 1 -->
      <div class="day weekend"><div class="daynum">2</div></div>
      <div class="day"><div class="daynum">3</div></div>
      <div class="day"><div class="daynum">4</div></div>
      <div class="day"><div class="daynum">5</div></div>
      <div class="day"><div class="daynum">6</div></div>
      <div class="day"><div class="daynum">7</div></div>
      <div class="day weekend"><div class="daynum">8</div></div>

      <!-- week 2 -->
      <div class="day weekend"><div class="daynum">9</div></div>
      <div class="day"><div class="daynum">10</div></div>
      <div class="day"><div class="daynum">11</div></div>
      <div class="day"><div class="daynum">12</div></div>
      <div class="day"><div class="daynum">13</div></div>
      <div class="day"><div class="daynum">14</div></div>
      <div class="day weekend"><div class="daynum">15</div></div>

      <!-- week 3 -->
      <div class="day weekend"><div class="daynum">16</div></div>
      <div class="day"><div class="daynum">17</div></div>
      <div class="day"><div class="daynum">18</div></div>
      <div class="day">
        <div class="daynum">19</div>
        <div class="badges">
          <div class="post"><span class="badge" style="background:var(--c-etb)">ETB</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i><i class="dot" style="background:var(--p-tt)" title="TikTok"></i><i class="dot" style="background:var(--p-yt)" title="YouTube"></i></span></div>
          <div class="post"><span class="badge" style="background:var(--c-ctv)">CTV</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
          <div class="post"><span class="badge" style="background:var(--c-mx)">MX</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
          <div class="post"><span class="badge" style="background:var(--c-vc)">VC</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
          <div class="post"><span class="badge" style="background:var(--c-rs)">RS</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
        </div>
      </div>
      <div class="day"><div class="daynum">20</div></div>
      <div class="day filming">
        <div class="daynum">21</div>
        <div class="badges">
          <div class="post"><span class="badge" style="background:var(--c-etb)">ETB</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i><i class="dot" style="background:var(--p-tt)" title="TikTok"></i><i class="dot" style="background:var(--p-yt)" title="YouTube"></i></span></div>
          <div class="post"><span class="badge" style="background:var(--c-ctv)">CTV</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
          <div class="post"><span class="badge" style="background:var(--c-mx)">MX</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
          <div class="post"><span class="badge" style="background:var(--c-vc)">VC</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
          <div class="post"><span class="badge" style="background:var(--c-rs)">RS</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
        </div>
        <span class="film-tag">🎬 RS · Filmagem</span>
      </div>
      <div class="day weekend">
        <div class="daynum">22</div>
        <div class="badges">
          <div class="post"><span class="badge" style="background:var(--c-etb)">ETB</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
        </div>
      </div>

      <!-- week 4 -->
      <div class="day weekend">
        <div class="daynum">23</div>
        <div class="badges">
          <div class="post"><span class="badge" style="background:var(--c-etb)">ETB</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
        </div>
      </div>
      <div class="day">
        <div class="daynum">24</div>
        <div class="badges">
          <div class="post"><span class="badge" style="background:var(--c-rs)">RS</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
          <div class="post"><span class="badge" style="background:var(--c-etb)">ETB</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i><i class="dot" style="background:var(--p-tt)" title="TikTok"></i><i class="dot" style="background:var(--p-yt)" title="YouTube"></i></span></div>
        </div>
      </div>
      <div class="day">
        <div class="daynum">25</div>
        <div class="badges">
          <div class="post"><span class="badge" style="background:var(--c-etb)">ETB</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
        </div>
      </div>
      <div class="day">
        <div class="daynum">26</div>
        <div class="badges">
          <div class="post"><span class="badge" style="background:var(--c-rs)">RS</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
          <div class="post"><span class="badge" style="background:var(--c-etb)">ETB</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i><i class="dot" style="background:var(--p-tt)" title="TikTok"></i><i class="dot" style="background:var(--p-yt)" title="YouTube"></i></span></div>
        </div>
      </div>
      <div class="day">
        <div class="daynum">27</div>
        <div class="badges">
          <div class="post"><span class="badge" style="background:var(--c-etb)">ETB</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
        </div>
      </div>
      <div class="day">
        <div class="daynum">28</div>
        <div class="badges">
          <div class="post"><span class="badge" style="background:var(--c-rs)">RS</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i></span></div>
          <div class="post"><span class="badge" style="background:var(--c-etb)">ETB</span><span class="dots"><i class="dot" style="background:var(--p-ig)" title="Instagram"></i><i class="dot" style="background:var(--p-tt)" title="TikTok"></i><i class="dot" style="background:var(--p-yt)" title="YouTube"></i></span></div>
        </div>
      </div>
      <div class="day weekend"><div class="daynum">29</div></div>

      <!-- week 5 -->
      <div class="day weekend"><div class="daynum">30</div></div>
      <div class="day filming">
        <div class="daynum">31</div>
        <div class="badges">
          <div class="post"><span class="badge" style="background:var(--c-etb)">ETB</span></div>
        </div>
        <span class="film-tag">🎬 ETB · Filmagem</span>
      </div>
      <div class="day empty"></div><div class="day empty"></div><div class="day empty"></div>
      <div class="day empty"></div><div class="day empty"></div>
    </div>
  </div>

  <footer>by.agency — cronograma gerado para uso interno · agosto 2026</footer>
</div>
</body>
</html>
