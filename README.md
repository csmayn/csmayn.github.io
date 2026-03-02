<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Adidas · Funnel Model Allocator</title>
<style>
  html, body, #root { width: 100%; height: 100%; overflow: auto; }
  * { box-sizing: border-box; }
</style>
<base target="_blank">
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Playfair+Display:ital,wght@1,600&family=DM+Mono:wght@400;500&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/prop-types/15.8.1/prop-types.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/recharts/2.1.9/Recharts.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.2/babel.min.js"></script>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --bg: #0d0d0d;
    --surface: #141414;
    --card: #181818;
    --border: #252525;
    --border2: #2e2e2e;
    --text: #f0ede8;
    --muted: #5a5a5a;
    --dim: #3a3a3a;
    --accent: #e8ff3d;
    --green: #68d391;
    --red: #fc8181;
    --purple: #b794f4;
    --blue: #76e4f7;
    --orange: #fbd38d;
  }
  html, body { height: 100%; background: var(--bg); color: var(--text); font-family: 'DM Sans', sans-serif; }
  #root { min-height: 100%; width: 100%; }
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--dim); border-radius: 2px; }
  input[type=number]::-webkit-inner-spin-button,
  input[type=number]::-webkit-outer-spin-button { -webkit-appearance: none; margin: 0; }
  input[type=number] { -moz-appearance: textfield; }

  @keyframes fadeIn  { from { opacity:0; transform:translateY(8px); } to { opacity:1; transform:none; } }
  @keyframes pulse   { 0%,100%{ opacity:.4; } 50%{ opacity:1; } }

  .fade-in   { animation: fadeIn .45s ease both; }
  .fade-in-d1{ animation: fadeIn .45s .08s ease both; }
  .fade-in-d2{ animation: fadeIn .45s .16s ease both; }
  .fade-in-d3{ animation: fadeIn .45s .24s ease both; }

  .ctrl { position: relative; height: 44px; }
  .ctrl-icon {
    position: absolute; left:0; top:0; bottom:0; width:44px;
    display:flex; align-items:center; justify-content:center;
    border-right: 1px solid var(--border2);
    pointer-events: none; z-index: 2; color: var(--muted);
  }
  .ctrl select, .ctrl input {
    width:100%; height:100%;
    padding-left:52px; padding-right:14px;
    background: var(--card);
    border: 1px solid var(--border2);
    border-radius: 6px;
    color: var(--text);
    font-size: 12px; font-family: 'DM Sans', sans-serif; font-weight: 500;
    outline: none; appearance: none; cursor: pointer;
  }

  /* Tooltip */
  .tipwrap { position: relative; }
  .tipwrap .tooltip {
    display: none;
    position: absolute;
    bottom: calc(100% + 8px);
    left: 50%; transform: translateX(-50%);
    background: #232323;
    border: 1px solid var(--border2);
    border-radius: 6px;
    padding: 7px 11px;
    font-size: 11px; color: var(--text); font-family: 'DM Sans', sans-serif;
    white-space: nowrap;
    z-index: 999;
    pointer-events: none;
    box-shadow: 0 4px 20px rgba(0,0,0,.5);
  }
  .tipwrap .tooltip::after {
    content: '';
    position: absolute;
    top: 100%; left: 50%; transform: translateX(-50%);
    border: 5px solid transparent;
    border-top-color: var(--border2);
  }
  .tipwrap:hover .tooltip { display: block; }
  .ctrl select option { background: #1a1a1a; }
  .ctrl input::placeholder { color: var(--muted); }
  .ctrl input { cursor: text; }

  .run-btn {
    height: 44px; border-radius: 6px; border: none;
    background: var(--accent); color: #000;
    font-family: 'Bebas Neue', sans-serif; font-size: 18px; letter-spacing: .08em;
    cursor: pointer; transition: box-shadow .2s;
    box-shadow: 0 0 20px rgba(232,255,61,.18);
  }
  .run-btn:hover { box-shadow: 0 0 36px rgba(232,255,61,.5); }

  .section-label {
    font-size: 10px; font-weight: 600; letter-spacing: .16em;
    text-transform: uppercase; color: var(--muted);
    margin-bottom: 14px;
  }
  .panel {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 24px 28px;
  }
  .chart-box {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 18px 8px 10px;
  }
  .stage-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px;
    overflow: hidden;
  }
  .modal-overlay {
    position: fixed; inset: 0; z-index: 1000;
    background: rgba(0,0,0,.88);
    backdrop-filter: blur(10px);
    display: flex; align-items: center; justify-content: center;
    padding: 24px;
  }
  .modal-box {
    background: var(--surface);
    border: 1px solid var(--border2);
    border-radius: 12px; padding: 28px;
    width: 100%; max-width: 480px; max-height: 82vh;
    display: flex; flex-direction: column; gap: 18px;
  }
</style>
</head>
<body>
<div id="root"></div>

<script type="text/babel">
  // (Your React/Recharts/Babel app code continues exactly as provided...)
</script>
</body>
</html>
