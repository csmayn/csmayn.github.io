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
const { useState, useMemo, useCallback } = React;

// Recharts UMD exposes window.Recharts
const {
  LineChart, Line, BarChart, Bar,
  XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer
} = window.Recharts;

// ─── Constants ────────────────────────────────────────────────────────────────
const MARKETS = ['China','France','Germany','Italy','Japan','Mexico','South Korea','Spain','Turkey','United Kingdom','United States'];
const GOAL_KPIS = ['HHP','Customer Life Time Value','Net Sales Growth'];

const FACTOR_DEFS = [
  { key:'majorMoments',    label:'Major Global Moments',      tip:'Number of major tentpole cultural or sporting moments this year that Adidas can activate against (e.g. World Athletics, marathons, fashion weeks).', opts:['0 - 2','3 - 5','6+'] },
  { key:'worldCup',        label:'World Cup / Olympics Year', tip:'Is this a FIFA World Cup or Olympic Games year? These events significantly amplify upper-funnel reach and brand equity opportunity.', opts:['Yes','No'] },
  { key:'seasonality',     label:'Seasonality Weighting',     tip:'Which quarter carries the heaviest planned media investment? This shapes how budget and expected returns are distributed across the year.', opts:['Q1 Heavy','Q2 Heavy','Q3 Heavy','Q4 Heavy','Even'] },
  { key:'growthAudience',  label:'Growth Audience(s)',        tip:'Select the audience segments being prioritised for growth. Each segment has distinct funnel entry points, conversion rates, and revenue potential.', type:'multi', opts:[
    'Non-Adidas Category Buyers (Performance)',
    'Non-Adidas Category Buyers (Sportswear)',
    'Non-Adidas Category Buyers (Originals)',
    'Competitive Buyers (Performance)',
    'Competitive Buyers (Sportswear)',
    'Competitive Buyers (Originals)',
    'Loyalists (Performance)',
    'Loyalists (Sportswear)',
    'Loyalists (Originals)',
  ]},
  { key:'collaboration',   label:'New Collaborations',        tip:'Number of new brand or creator collaborations launching this period. Collabs drive earned media, cultural relevance, and upper-funnel spikes.', opts:['0','1-2','3-5','5+'] },
  { key:'productDrops',    label:'New Product Drops',         tip:'Number of new product launches or limited drops planned. Higher drop cadence increases mid-funnel consideration and conversion velocity.', opts:['0 - 2','3 - 5','6 - 10','11+'] },
  { key:'marketVolatility',label:'Market Volatility',         tip:'Current macroeconomic and consumer sentiment conditions in the selected market. High volatility typically shifts optimal spend toward upper-funnel brand building.', opts:['High','Medium','Low'] },
];

const C = {
  awareness:    '#b794f4',
  consideration:'#68d391',
  conversion:   '#fc8181',
  aud:['#76e4f7','#fbd38d','#e8ff3d','#b794f4','#68d391','#fc8181','#f6ad55','#4fd1c5','#ed64a6'],
};

// ─── Helpers ──────────────────────────────────────────────────────────────────
function fmtEur(v) {
  if (v == null || isNaN(v)) return '—';
  if (v >= 1e6) return `\u20AC${(v/1e6).toFixed(1)}M`;
  if (v >= 1e3) return `\u20AC${(v/1e3).toFixed(0)}K`;
  return `\u20AC${v.toFixed(0)}`;
}
function fmtPct(v) { return `${Number(v).toFixed(0)}%`; }

function factorMultiplier(f) {
  let m = 1.0;
  if (f.majorMoments === '3 - 5') m += 0.2;
  else if (f.majorMoments === '6+') m += 0.4;
  if (f.collaboration === '1-2') m += 0.1;
  else if (f.collaboration === '3-5') m += 0.2;
  else if (f.collaboration === '5+') m += 0.3;
  if (f.productDrops === '3 - 5') m += 0.1;
  else if (f.productDrops === '6 - 10') m += 0.2;
  else if (f.productDrops === '11+') m += 0.3;
  if (f.worldCup === 'Yes') m += 0.5;
  return Math.min(m, 2.67);
}

function computeRevenues(nb, fm) {
  const uR = nb * 1.5 * fm * (1 - Math.exp(-1.5));
  const mR = nb * 1.0 * fm * (1 - Math.exp(-3));
  const lR = nb * 0.5 * fm * (1 - Math.exp(-6));
  const tot = Math.min(uR + mR + lR, nb * 7);
  return { total: tot, aw: tot * 0.10, co: tot * 0.36, cv: tot * 0.54 };
}

// Deterministic jitter instead of Math.random so memos stay stable
function stableJitter(seed, max) {
  let h = 0;
  for (let i = 0; i < seed.length; i++) h = (Math.imul(31, h) + seed.charCodeAt(i)) | 0;
  return ((Math.abs(h) % 1000) / 1000) * max;
}

function shortLabel(name) {
  return name
    .replace('Non-Adidas Category Buyers ', 'Non-Adidas ')
    .replace('Competitive Buyers ', 'Competitive ');
}

// ─── CtrlSelect ───────────────────────────────────────────────────────────────
function CtrlSelect({ value, onChange, placeholder, options }) {
  return (
    <div className="ctrl">
      <div className="ctrl-icon">
        <svg width="10" height="6" viewBox="0 0 10 6" fill="none">
          <path d="M1 1l4 4 4-4" stroke="#666" strokeWidth="1.5" strokeLinecap="round"/>
        </svg>
      </div>
      <select value={value} onChange={e => onChange(e.target.value)}
        style={{ color: value ? 'var(--text)' : 'var(--muted)' }}>
        <option value="" disabled>{placeholder}</option>
        {options.map(o => <option key={o} value={o}>{o}</option>)}
      </select>
    </div>
  );
}

// ─── MultiTrigger ─────────────────────────────────────────────────────────────
function MultiTrigger({ label, value, onClick }) {
  const has = value && value.length > 0;
  return (
    <div className="ctrl">
      <div className="ctrl-icon">
        <svg width="10" height="6" viewBox="0 0 10 6" fill="none">
          <path d="M1 1l4 4 4-4" stroke="#666" strokeWidth="1.5" strokeLinecap="round"/>
        </svg>
      </div>
      <div onClick={onClick} style={{
        display:'flex', alignItems:'center',
        width:'100%', height:'100%',
        paddingLeft:52, paddingRight:12,
        background:'var(--card)',
        border:`1px solid ${has ? 'rgba(232,255,61,.3)' : 'var(--border2)'}`,
        borderRadius:6,
        color: has ? 'var(--text)' : 'var(--muted)',
        fontSize:12, fontWeight:500, cursor:'pointer',
        userSelect:'none', overflow:'hidden',
      }}>
        <span style={{ overflow:'hidden', textOverflow:'ellipsis', whiteSpace:'nowrap' }}>
          {has ? `${value.length} audience${value.length > 1 ? 's' : ''} selected` : label}
        </span>
      </div>
    </div>
  );
}

// ─── MultiModal ───────────────────────────────────────────────────────────────
function MultiModal({ label, options, selected, onClose, onConfirm }) {
  const [temp, setTemp] = useState(selected.slice());
  const toggle = opt => setTemp(p => p.includes(opt) ? p.filter(x => x !== opt) : [...p, opt]);
  return (
    <div className="modal-overlay" onClick={e => { if (e.target === e.currentTarget) onClose(); }}>
      <div className="modal-box fade-in">
        <div style={{ display:'flex', justifyContent:'space-between', alignItems:'center' }}>
          <h3 style={{ fontFamily:'Playfair Display', fontStyle:'italic', fontSize:19, color:'var(--text)' }}>
            {label}
          </h3>
          <button onClick={onClose} style={{
            background:'transparent', border:'1px solid var(--border2)',
            color:'var(--muted)', width:28, height:28, borderRadius:4,
            cursor:'pointer', fontSize:13, lineHeight:1,
          }}>✕</button>
        </div>
        <div style={{ overflowY:'auto', display:'flex', flexDirection:'column', gap:5 }}>
          {options.map(opt => {
            const sel = temp.includes(opt);
            return (
              <label key={opt} style={{
                display:'flex', alignItems:'center', gap:12,
                padding:'9px 11px', borderRadius:6, cursor:'pointer',
                border:`1px solid ${sel ? 'rgba(232,255,61,.3)' : 'transparent'}`,
                background: sel ? 'rgba(232,255,61,.04)' : 'transparent',
                transition:'all .15s',
              }}>
                <div style={{
                  width:16, height:16, borderRadius:3, flexShrink:0,
                  border:`2px solid ${sel ? 'var(--accent)' : 'var(--dim)'}`,
                  background: sel ? 'var(--accent)' : 'transparent',
                  display:'flex', alignItems:'center', justifyContent:'center',
                  transition:'all .15s',
                }}>
                  {sel && (
                    <svg width="8" height="6" viewBox="0 0 8 6" fill="none">
                      <path d="M1 3l2 2 4-4" stroke="#000" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/>
                    </svg>
                  )}
                </div>
                <input type="checkbox" checked={sel} onChange={() => toggle(opt)} style={{ display:'none' }}/>
                <span style={{ fontSize:13, color:'var(--text)', userSelect:'none' }}>{opt}</span>
              </label>
            );
          })}
        </div>
        <div style={{ display:'flex', justifyContent:'flex-end', gap:10, paddingTop:8, borderTop:'1px solid var(--border)' }}>
          <button onClick={onClose} style={{
            padding:'8px 18px', borderRadius:6, border:'1px solid var(--border2)',
            color:'var(--muted)', background:'transparent', cursor:'pointer',
            fontSize:12, fontWeight:500, fontFamily:'DM Sans',
          }}>Cancel</button>
          <button onClick={() => onConfirm(temp)} style={{
            padding:'8px 20px', borderRadius:6, border:'none',
            color:'#000', background:'var(--accent)', cursor:'pointer',
            fontSize:12, fontWeight:600, fontFamily:'DM Sans',
          }}>Confirm</button>
        </div>
      </div>
    </div>
  );
}

// ─── FactorsPanel ─────────────────────────────────────────────────────────────
function FactorsPanel({ factors, onChange, onRun }) {
  const [modal, setModal] = useState(null);
  const set = (key, val) => onChange({ ...factors, [key]: val });
  return (
    <>
      <div style={{
        display:'grid',
        gridTemplateColumns:'repeat(auto-fill, minmax(160px, 1fr))',
        gap:10, alignItems:'end',
      }}>
        {FACTOR_DEFS.map(f => {
          if (f.type === 'multi') {
            return (
              <div key={f.key} className="tipwrap">
                <span className="tooltip">{f.tip}</span>
                <MultiTrigger label={f.label} value={factors[f.key]} onClick={() => setModal(f)}/>
              </div>
            );
          }
          return (
            <div key={f.key} className="tipwrap">
              <span className="tooltip">{f.tip}</span>
              <CtrlSelect value={factors[f.key] || ''} onChange={v => set(f.key, v)}
                placeholder={f.label} options={f.opts}/>
            </div>
          );
        })}
        <button className="run-btn" onClick={onRun}>Run Simulator</button>
      </div>
      {modal && (
        <MultiModal
          label={modal.label} options={modal.opts} selected={factors[modal.key] || []}
          onClose={() => setModal(null)}
          onConfirm={sel => { set(modal.key, sel); setModal(null); }}
        />
      )}
    </>
  );
}

// ─── ModellingPanel ───────────────────────────────────────────────────────────
function ModellingPanel({ budget, factors }) {
  const nb = Number(budget) || 1e6;
  const fm = factorMultiplier(factors);
  const rev = computeRevenues(nb, fm);

  const audiences = factors.growthAudience && factors.growthAudience.length > 0
    ? factors.growthAudience : ['Default Audience'];

  // S-curves
  const curveData = useMemo(() => {
    const pts = [];
    for (let i = 0; i <= 20; i++) {
      const x = (nb * 2 * i) / 20;
      pts.push({
        x,
        Awareness:     (rev.aw / (1 - Math.exp(-1.5))) * (1 - Math.exp(-1.5 * x / nb)),
        Consideration: (rev.co / (1 - Math.exp(-3)))   * (1 - Math.exp(-3   * x / nb)),
        Conversion:    (rev.cv / (1 - Math.exp(-6)))   * (1 - Math.exp(-6   * x / nb)),
      });
    }
    return pts;
  }, [nb, rev.aw, rev.co, rev.cv]);

  // Audience funnel mix (stable jitter, no Math.random)
  const audienceMix = useMemo(() => {
    let upW = 33.3, mfW = 33.3, lfW = 33.3;
    if (factors.majorMoments === '3 - 5') upW += 10;
    else if (factors.majorMoments === '6+') upW += 20;
    if (factors.worldCup === 'Yes') upW += 15;
    if (factors.collaboration === '1-2') upW += 5;
    else if (factors.collaboration === '3-5') upW += 10;
    else if (factors.collaboration === '5+') upW += 15;
    if (factors.marketVolatility === 'High') upW += 15;
    else if (factors.marketVolatility === 'Medium') mfW += 15;
    else if (factors.marketVolatility === 'Low') lfW += 15;
    if (factors.productDrops === '3 - 5') mfW += 5;
    else if (factors.productDrops === '6 - 10') mfW += 10;
    else if (factors.productDrops === '11+') mfW += 15;
    if (factors.seasonality === 'Q2 Heavy' || factors.seasonality === 'Q3 Heavy') mfW += 15;
    else if (factors.seasonality === 'Q4 Heavy') lfW += 15;
    const sel = factors.growthAudience || [];
    let na = 0, co = 0, lo = 0;
    sel.forEach(a => { if(a.includes('Non-Adidas'))na++; else if(a.includes('Competitive'))co++; else if(a.includes('Loyalist'))lo++; });
    if (na > co && na > lo) upW += 20;
    else if (co > na && co > lo) mfW += 20;
    else if (lo > na && lo > co) lfW += 20;
    return audiences.map(aud => {
      let up = upW + stableJitter(aud + 'up', 8);
      let mf = mfW + stableJitter(aud + 'mf', 8);
      let lf = lfW + stableJitter(aud + 'lf', 8);
      if (aud.includes('Non-Adidas')) up += 10;
      if (aud.includes('Competitive')) mf += 10;
      if (aud.includes('Loyalist')) lf += 10;
      const s = up + mf + lf;
      return { name: shortLabel(aud), fullName: aud,
        Awareness: (up/s)*100, Consideration: (mf/s)*100, Conversion: (lf/s)*100 };
    });
  }, [
    audiences.join('||'),
    factors.majorMoments, factors.worldCup, factors.collaboration,
    factors.marketVolatility, factors.productDrops, factors.seasonality,
    (factors.growthAudience||[]).join('||'),
  ]);

  // Revenue by audience
  const audRevData = useMemo(() => {
    const basUP = rev.aw / (1 - Math.exp(-1.5));
    const basMF = rev.co / (1 - Math.exp(-3));
    const basLF = rev.cv / (1 - Math.exp(-6));
    const pts = [];
    for (let i = 0; i <= 20; i++) {
      const x = (nb * 2 * i) / 20;
      const pt = { x };
      audienceMix.forEach(ad => {
        let am = 1, km = 1;
        if (ad.fullName.includes('Loyalist'))    { am *= 1.5; km *= 1.3; }
        else if (ad.fullName.includes('Competitive')) { am *= 0.6; km *= 0.7; }
        if (ad.fullName.includes('(Performance)'))    { am *= 1.3; km *= 0.8; }
        else if (ad.fullName.includes('(Originals)')) { am *= 0.7; km *= 1.4; }
        const yUP = basUP * am * (1 - Math.exp(-1.5 * km * x / nb));
        const yMF = basMF * am * (1 - Math.exp(-3   * km * x / nb));
        const yLF = basLF * am * (1 - Math.exp(-6   * km * x / nb));
        pt[ad.name] = (ad.Awareness * yUP + ad.Consideration * yMF + ad.Conversion * yLF) / 100;
      });
      pts.push(pt);
    }
    return pts;
  }, [nb, audienceMix, rev.aw, rev.co, rev.cv]);

  const tt = {
    contentStyle: { background:'#191919', border:'1px solid #2a2a2a', borderRadius:6, fontSize:11 },
    itemStyle: { color:'#ddd' }, labelStyle: { color:'#888' }, cursor: { stroke:'#333' },
  };
  const axTick = { fontSize:9, fill:'#555' };
  const chartLabel = { fontSize:10, letterSpacing:'.14em', textTransform:'uppercase', color:'var(--muted)', textAlign:'center', marginBottom:10, fontWeight:600 };
  const barH = Math.max(160, audienceMix.length * 44 + 64);

  return (
    <div style={{ display:'flex', flexDirection:'column', gap:24 }} className="fade-in">

      {/* Chart 1: S-curves */}
      <div>
        <p style={chartLabel}>Simulated Expected Revenue by Funnel Stage</p>
        <div className="chart-box" style={{ height:220 }}>
          <ResponsiveContainer width="100%" height="100%">
            <LineChart data={curveData} margin={{ top:4, right:16, bottom:4, left:10 }}>
              <CartesianGrid strokeDasharray="3 3" stroke="#222" vertical={false}/>
              <XAxis dataKey="x" tickFormatter={fmtEur} tick={axTick} tickMargin={5} stroke="#2a2a2a"/>
              <YAxis tickFormatter={fmtEur} tick={axTick} tickMargin={5} stroke="#2a2a2a"/>
              <Tooltip formatter={v => fmtEur(v)} labelFormatter={l => `Budget: ${fmtEur(l)}`} {...tt}/>
              <Legend verticalAlign="top" height={26} iconType="circle" wrapperStyle={{ fontSize:10, color:'#888' }}/>
              <Line type="monotone" dataKey="Awareness"     stroke={C.awareness}     strokeWidth={2} dot={false}/>
              <Line type="monotone" dataKey="Consideration" stroke={C.consideration} strokeWidth={2} dot={false}/>
              <Line type="monotone" dataKey="Conversion"    stroke={C.conversion}    strokeWidth={2} dot={false}/>
            </LineChart>
          </ResponsiveContainer>
        </div>
      </div>

      {/* Chart 2: Audience funnel mix — horizontal stacked bars */}
      <div>
        <p style={chartLabel}>Expected Audience Funnel Mix</p>
        <div className="chart-box" style={{ height: barH }}>
          <ResponsiveContainer width="100%" height="100%">
            <BarChart data={audienceMix} layout="vertical" margin={{ top:4, right:16, bottom:4, left:4 }}>
              <CartesianGrid strokeDasharray="3 3" stroke="#222" horizontal={false}/>
              {/* layout="vertical": XAxis must be type="number", YAxis must be type="category" */}
              <XAxis type="number" tickFormatter={fmtPct} tick={axTick} stroke="#2a2a2a" domain={[0, 100]}/>
              <YAxis type="category" dataKey="name" width={0} tick={false} axisLine={false} tickLine={false} stroke="none"/>
              <Tooltip formatter={v => fmtPct(v)} {...tt}/>
              <Legend verticalAlign="top" height={26} iconType="circle" wrapperStyle={{ fontSize:10, color:'#888' }}/>
              <Bar dataKey="Awareness"     stackId="s" fill={C.awareness}/>
              <Bar dataKey="Consideration" stackId="s" fill={C.consideration}/>
              <Bar dataKey="Conversion"    stackId="s" fill={C.conversion} radius={[0,3,3,0]}/>
            </BarChart>
          </ResponsiveContainer>
        </div>
      </div>

      {/* Chart 3: Revenue by audience */}
      <div>
        <p style={chartLabel}>Simulated Revenue by Audience</p>
        <div className="chart-box" style={{ height:220 }}>
          <ResponsiveContainer width="100%" height="100%">
            <LineChart data={audRevData} margin={{ top:4, right:16, bottom:4, left:10 }}>
              <CartesianGrid strokeDasharray="3 3" stroke="#222" vertical={false}/>
              <XAxis dataKey="x" tickFormatter={fmtEur} tick={axTick} tickMargin={5} stroke="#2a2a2a"/>
              <YAxis tickFormatter={fmtEur} tick={axTick} tickMargin={5} stroke="#2a2a2a"/>
              <Tooltip formatter={v => fmtEur(v)} labelFormatter={l => `Budget: ${fmtEur(l)}`} {...tt}/>
              <Legend verticalAlign="top" height={26} iconType="circle" wrapperStyle={{ fontSize:10, color:'#888' }}/>
              {audienceMix.map((ad, i) => (
                <Line key={ad.name} type="monotone" dataKey={ad.name}
                  stroke={C.aud[i % C.aud.length]} strokeWidth={2} dot={false}/>
              ))}
            </LineChart>
          </ResponsiveContainer>
        </div>
      </div>
    </div>
  );
}

// ─── FunnelOutputs ────────────────────────────────────────────────────────────
function FunnelOutputs({ budget, factors }) {
  const nb = Number(budget) || 0;
  const fm = factorMultiplier(factors);
  const rev = computeRevenues(nb, fm);

  let be = 4.0;
  if (factors.majorMoments === '3 - 5') be += 1; else if (factors.majorMoments === '6+') be += 2;
  if (factors.collaboration === '1-2') be += 1; else if (factors.collaboration === '3-5') be += 2; else if (factors.collaboration === '5+') be += 3;
  if (factors.productDrops === '3 - 5') be += 0.5; else if (factors.productDrops === '6 - 10') be += 1; else if (factors.productDrops === '11+') be += 1.5;
  if (factors.worldCup === 'Yes') be += 2;
  const equity = Math.min(10, be);

  const awPct = 0.28 + ((nb % 1000) / 10000);
  const coPct = 0.37 + ((nb % 700)  / 10000);
  const cvPct = Math.max(0.10, 1 - awPct - coPct);

  const stages = [
    { label:'AWARENESS',     sub:'Upper Funnel', color:C.awareness,     icon:'◉', width:'100%',
      budget: nb * awPct, rev: rev.total * 0.10, equity: equity * 0.45 },
    { label:'CONSIDERATION', sub:'Mid Funnel',   color:C.consideration, icon:'◈', width:'68%',
      budget: nb * coPct, rev: rev.total * 0.36, equity: equity * 0.40 },
    { label:'CONVERSION',    sub:'Lower Funnel', color:C.conversion,    icon:'◆', width:'38%',
      budget: nb * cvPct, rev: rev.total * 0.54, equity: equity * 0.15 },
  ];

  return (
    <div style={{ display:'flex', flexDirection:'column', gap:14 }}>

      {/* KPIs */}
      <div className="fade-in" style={{
        display:'grid', gridTemplateColumns:'1fr 1fr 1fr',
        background:'var(--card)', border:'1px solid var(--border)',
        borderRadius:8, overflow:'hidden',
      }}>
        {[
          { label:'Total Budget',       val: fmtEur(nb),                   color:'var(--blue)' },
          { label:'Attributed Revenue', val: fmtEur(rev.total),            color:'var(--accent)' },
          { label:'Brand Equity',       val: `+${equity.toFixed(1)}ppts`,  color:'var(--green)' },
        ].map((k, i) => (
          <div key={i} style={{
            padding:'16px 10px', textAlign:'center',
            borderRight: i < 2 ? '1px solid var(--border)' : 'none',
          }}>
            <div style={{ fontSize:9, letterSpacing:'.13em', textTransform:'uppercase', color:'var(--muted)', fontWeight:600, marginBottom:6 }}>
              {k.label}
            </div>
            <div style={{ fontFamily:'Bebas Neue', fontSize:22, letterSpacing:'.04em', color:k.color }}>
              {k.val}
            </div>
          </div>
        ))}
      </div>

      {/* Stage cards */}
      {stages.map((s, i) => (
        <div key={s.label} className={['fade-in','fade-in-d1','fade-in-d2'][i]}
          style={{ ...{}, borderLeft:`3px solid ${s.color}` }} className="stage-card">
          <div style={{ height:2, background:`linear-gradient(90deg, ${s.color}55, transparent)`, width:s.width }}/>
          <div style={{ padding:'11px 16px 0', display:'flex', alignItems:'center', gap:9, marginBottom:10 }}>
            <span style={{ color:s.color, fontSize:13 }}>{s.icon}</span>
            <span style={{ fontFamily:'Bebas Neue', fontSize:15, letterSpacing:'.1em', color:s.color }}>{s.label}</span>
            <span style={{ fontSize:9, color:'var(--muted)', marginLeft:'auto', letterSpacing:'.1em', textTransform:'uppercase' }}>{s.sub}</span>
          </div>
          <div style={{ display:'grid', gridTemplateColumns:'1fr 1fr 1fr', padding:'0 16px 13px', gap:8 }}>
            {[
              { label:'Budget', val: fmtEur(s.budget) },
              { label:'Attributed Rev.', val: fmtEur(s.rev) },
              { label:'Brand Equity', val: `+${s.equity.toFixed(1)}ppts` },
            ].map((m, j) => (
              <div key={j}>
                <div style={{ fontSize:9, letterSpacing:'.1em', textTransform:'uppercase', color:'var(--muted)', marginBottom:3, fontWeight:600 }}>{m.label}</div>
                <div style={{ fontFamily:'DM Mono', fontSize:13, color:'var(--text)', fontWeight:500 }}>{m.val}</div>
              </div>
            ))}
          </div>
          <div style={{ height:2, background:'var(--border)', margin:'0 16px 12px' }}>
            <div style={{ height:'100%', width:s.width, background:`linear-gradient(90deg, ${s.color}, ${s.color}50)`, borderRadius:2 }}/>
          </div>
        </div>
      ))}

      {/* ROAS row */}
      {nb > 0 && rev.total > 0 && (
        <div className="fade-in-d3" style={{
          background:'var(--card)', border:'1px solid var(--border)',
          borderRadius:8, padding:'12px 16px',
          display:'flex', alignItems:'center', gap:14,
        }}>
          <div style={{ width:7, height:7, borderRadius:'50%', background:'var(--accent)', flexShrink:0 }}/>
          <div>
            <div style={{ fontSize:9, letterSpacing:'.12em', textTransform:'uppercase', color:'var(--muted)', marginBottom:2, fontWeight:600 }}>Simulated ROAS</div>
            <div style={{ fontFamily:'Bebas Neue', fontSize:22, color:'var(--accent)', letterSpacing:'.04em' }}>{(rev.total/nb).toFixed(2)}x</div>
          </div>
          <div style={{ marginLeft:'auto', textAlign:'right' }}>
            <div style={{ fontSize:9, letterSpacing:'.12em', textTransform:'uppercase', color:'var(--muted)', marginBottom:2, fontWeight:600 }}>Factor Multiplier</div>
            <div style={{ fontFamily:'Bebas Neue', fontSize:22, color:'var(--orange)', letterSpacing:'.04em' }}>{fm.toFixed(2)}x</div>
          </div>
        </div>
      )}
    </div>
  );
}

// ─── App ──────────────────────────────────────────────────────────────────────
function App() {
  const [market,  setMarket]  = useState('');
  const [budget,  setBudget]  = useState('');
  const [goalKpi, setGoalKpi] = useState('');
  const [factors, setFactors] = useState({
    majorMoments:'', worldCup:'', seasonality:'',
    growthAudience:[], collaboration:'', productDrops:'', marketVolatility:'',
  });
  const [hasRun, setHasRun] = useState(false);

  const handleFactors = useCallback(f => {
    setFactors(f);
    // If already run, keep outputs live — no reset
  }, []);

  const handleRun = () => {
    const missing = [];
    if (!market)  missing.push('Market');
    if (!budget)  missing.push('Budget');
    if (!goalKpi) missing.push('Goal KPI');
    FACTOR_DEFS.forEach(f => {
      const v = factors[f.key];
      if (f.type === 'multi' && (!v || v.length === 0)) missing.push(f.label);
      else if (f.type !== 'multi' && !v) missing.push(f.label);
    });
    if (missing.length > 0) { alert(`Please complete: ${missing.join(', ')}`); return; }
    if (!hasRun) {
      setHasRun(false);
      setTimeout(() => setHasRun(true), 30);
    }
  };

  return (
    <div style={{ minHeight:'100%', background:'var(--bg)', paddingBottom:60 }}>
      {/* Header */}
      <header style={{
        padding:'26px 40px 20px', borderBottom:'1px solid var(--border)',
        background:'var(--surface)', display:'flex', alignItems:'flex-end',
        justifyContent:'space-between', gap:24,
      }}>
        <div>
          <div style={{ fontSize:10, letterSpacing:'.22em', textTransform:'uppercase', color:'var(--muted)', marginBottom:8, fontWeight:600 }}>
            Adidas AG · Media Intelligence
          </div>
          <h1 style={{ fontFamily:'Playfair Display', fontStyle:'italic', fontWeight:600, fontSize:'clamp(22px,3.5vw,38px)', color:'var(--text)', lineHeight:1 }}>
            Funnel Model Allocator
          </h1>
        </div>
        <div style={{ textAlign:'right' }}>
          <div style={{ fontSize:10, letterSpacing:'.16em', textTransform:'uppercase', color:'var(--muted)', fontWeight:600 }}>Full-Funnel Simulator</div>
          <div style={{ fontFamily:'DM Mono', fontSize:11, color:'var(--dim)', marginTop:4 }}>v1.0 · 2024</div>
        </div>
      </header>

      <div style={{ maxWidth:1440, margin:'0 auto', padding:'28px 40px 0' }}>

        {/* Growth Objectives */}
        <div style={{ marginBottom:22 }}>
          <p className="section-label">Growth Objectives</p>
          <div style={{ display:'grid', gridTemplateColumns:'repeat(3,1fr)', gap:12 }}>
            <CtrlSelect value={market} onChange={v => setMarket(v)}
              placeholder="Select Market" options={MARKETS}/>
            <div className="ctrl">
              <div className="ctrl-icon" style={{ fontFamily:'DM Mono', fontSize:14 }}>€</div>
              <input type="number" value={budget}
                onChange={e => setBudget(e.target.value)}
                placeholder="Budget (e.g. 1000000)"/>
            </div>
            <CtrlSelect value={goalKpi} onChange={v => setGoalKpi(v)}
              placeholder="Select Goal KPI" options={GOAL_KPIS}/>
          </div>
        </div>

        {/* Factors */}
        <div style={{ marginBottom:30 }}>
          <p className="section-label">Contextual Factors</p>
          <FactorsPanel factors={factors} onChange={handleFactors} onRun={handleRun}/>
        </div>

        {/* Output panels */}
        {!hasRun ? (
          <div style={{ display:'grid', gridTemplateColumns:'1fr 1fr', gap:16 }}>
            {['Modelling','Funnel Outputs'].map(lbl => (
              <div key={lbl} className="panel" style={{
                minHeight:280, display:'flex', flexDirection:'column',
                alignItems:'center', justifyContent:'center', gap:14,
              }}>
                <p className="section-label" style={{ marginBottom:0 }}>{lbl}</p>
                <div style={{
                  width:36, height:36, border:'1px dashed var(--dim)', borderRadius:'50%',
                  display:'flex', alignItems:'center', justifyContent:'center',
                }}>
                  <div style={{ width:7, height:7, borderRadius:'50%', background:'var(--dim)', animation:'pulse 2s infinite' }}/>
                </div>
                <p style={{ fontSize:12, color:'var(--muted)', letterSpacing:'.06em' }}>Awaiting input…</p>
              </div>
            ))}
          </div>
        ) : (
          <div style={{ display:'grid', gridTemplateColumns:'1fr 1fr', gap:16 }}>
            <div className="panel">
              <p className="section-label">Modelling</p>
              <ModellingPanel budget={budget} factors={factors}/>
            </div>
            <div className="panel">
              <p className="section-label">Funnel Outputs</p>
              <FunnelOutputs budget={budget} factors={factors}/>
            </div>
          </div>
        )}

        {/* Footer */}
        <div style={{ marginTop:40, paddingTop:22, borderTop:'1px solid var(--border)' }}>
          <p style={{ fontSize:11, color:'var(--muted)', fontStyle:'italic', lineHeight:1.75 }}>
            Data fueling the allocator includes brand investment data, brand context, actual business, marketing, media, audience, and creative performance, macroeconomic variables, competitive intelligence, deterministic longitudinal 2P and 3P audience data signals (Purchase, Preference, Passion, Culture, Sport, Fandom, contextual, demographic) all fused through Publicis Connected Identity that is enriching Adidas 1P data. The signals are then powering an advanced Causal Attribution Model, Multiplicative MMM, and Always-On Growth Audience Scoring allowing for a smarter look at how to allocate through the funnel to drive outcomes.
          </p>
        </div>
      </div>
    </div>
  );
}

// Mount — single script block, no export default needed
ReactDOM.createRoot(document.getElementById('root')).render(React.createElement(App));
</script>
</body>
</html>
