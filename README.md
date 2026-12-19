<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#10131d">
<title>Nova — Calculator</title>
<style>
:root{color-scheme:dark;--bg:#0b0e16;--panel:#171c2a;--muted:#8e98ad;--text:#f4f6fb;--accent:#8b7cff;--accent2:#5ce1c1;--key:#252b3c;--key-hover:#343d54}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;display:grid;place-items:center;padding:22px;font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif;color:var(--text);background:radial-gradient(ellipse at 15% 15%,#25204b 0,transparent 36%),radial-gradient(ellipse at 90% 85%,#123b3b 0,transparent 32%),var(--bg)}
.app{width:min(100%,390px);padding:22px;border:1px solid #ffffff18;border-radius:28px;background:linear-gradient(145deg,#1b2131f2,#111522f5);box-shadow:0 28px 80px #0009;backdrop-filter:blur(18px)}
.top{display:flex;align-items:center;justify-content:space-between;margin-bottom:22px}
.brand{display:flex;align-items:center;gap:10px;font-weight:750;letter-spacing:.4px}
.logo{width:34px;height:34px;border-radius:11px;display:grid;place-items:center;background:linear-gradient(135deg,var(--accent),#5a9cff);font-size:19px}
.tag{font-size:11px;color:var(--accent2);letter-spacing:1.5px;font-weight:700}
.screen{min-height:130px;padding:18px 16px 16px;margin-bottom:18px;border-radius:18px;background:#090d18a8;border:1px solid #ffffff0b;display:flex;flex-direction:column;justify-content:flex-end;align-items:flex-end;overflow:hidden}
.previous{height:24px;color:var(--muted);font-size:15px;max-width:100%;overflow:hidden;white-space:nowrap}
.current{width:100%;text-align:right;font-size:clamp(34px,9vw,46px);font-weight:650;letter-spacing:-1.8px;overflow:hidden;white-space:nowrap}
.keys{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
button{border:0;min-height:64px;border-radius:16px;background:var(--key);color:var(--text);font:600 19px inherit;font-size:19px;cursor:pointer;transition:transform .12s,background .12s,filter .12s;user-select:none}
button:hover{background:var(--key-hover)}
button:active{transform:scale(.96)}
button.utility{color:var(--accent2);background:#1b3440}
button.operator{color:#c5bdff;background:#302b4e}
button.equals{background:linear-gradient(135deg,var(--accent),#5c8dff);color:white;box-shadow:0 8px 22px #7868ff45}
button.zero{grid-column:span 2}
.footer{text-align:center;color:#657087;font-size:11px;margin-top:18px;letter-spacing:.7px}
@media(max-width:360px){.app{padding:16px}.keys{gap:8px}button{min-height:58px}}
</style>
</head>
<body>
<main class="app" aria-label="Nova calculator">
  <header class="top">
    <div class="brand"><span class="logo">✳</span><span>NOVA <span style="font-weight:400;color:#9aa4b9">CALCULATOR</span></span></div>
    <span class="tag">SMART • SIMPLE</span>
  </header>
  <section class="screen" aria-live="polite">
    <div class="previous" id="previous"></div>
    <div class="current" id="display">0</div>
  </section>
  <section class="keys">
    <button class="utility" data-action="clear">AC</button>
    <button class="utility" data-action="delete">⌫</button>
    <button class="utility" data-action="percent">%</button>
    <button class="operator" data-value="÷">÷</button>
    <button data-value="7">7</button><button data-value="8">8</button><button data-value="9">9</button><button class="operator" data-value="×">×</button>
    <button data-value="4">4</button><button data-value="5">5</button><button data-value="6">6</button><button class="operator" data-value="−">−</button>
    <button data-value="1">1</button><button data-value="2">2</button><button data-value="3">3</button><button class="operator" data-value="+">+</button>
    <button class="zero" data-value="0">0</button><button data-value=".">.</button><button class="equals" data-action="equals">=</button>
  </section>
  <div class="footer">DESIGNED FOR EVERYDAY CALCULATIONS</div>
</main>
<script>
(() => {
  const display = document.getElementById('display');
  const previous = document.getElementById('previous');
  let expression = '';
  let justCalculated = false;
  const operators = ['+', '−', '×', '÷'];

  function paint() {
    display.textContent = expression || '0';
    display.title = expression;
  }
  function append(value) {
    if (justCalculated && !operators.includes(value) && value !== '%') expression = '';
    justCalculated = false;
    if (operators.includes(value)) {
      if (!expression) { if (value === '−') expression = '−'; }
      else if (operators.includes(expression.slice(-1))) expression = expression.slice(0,-1) + value;
      else expression += value;
    } else if (value === '.') {
      const part = expression.split(/[+−×÷]/).pop();
      if (!part.includes('.')) expression += part ? '.' : '0.';
    } else expression += value;
    paint();
  }
  function calculate() {
    if (!expression) return;
    const safe = expression.replace(/×/g,'*').replace(/÷/g,'/').replace(/−/g,'-');
    if (!/^[0-9+\-*/.() ]+$/.test(safe)) return;
    try {
      const result = Function('"use strict";return (' + safe + ')')();
      if (!Number.isFinite(result)) throw new Error('Invalid');
      previous.textContent = expression + ' =';
      expression = String(Number(result.toPrecision(12)));
      justCalculated = true;
      paint();
    } catch {
      previous.textContent = 'Check your calculation';
      expression = '';
      paint();
    }
  }
  function act(action) {
    if (action === 'clear') { expression = ''; previous.textContent = ''; justCalculated = false; }
    if (action === 'delete') { expression = expression.slice(0,-1); justCalculated = false; }
    if (action === 'equals') calculate();
    if (action === 'percent' && expression) {
      const match = expression.match(/(\d*\.?\d+)$/);
      if (match) expression = expression.slice(0,-match[0].length) + String(Number(match[0])/100);
      justCalculated = false;
    }
    paint();
  }
  document.querySelector('.keys').addEventListener('click', e => {
    const button = e.target.closest('button');
    if (!button) return;
    if (button.dataset.action) act(button.dataset.action);
    else append(button.dataset.value);
  });
  document.addEventListener('keydown', e => {
    if (/^[0-9.]$/.test(e.key)) append(e.key);
    else if (e.key === '+') append('+');
    else if (e.key === '-') append('−');
    else if (e.key === '*') append('×');
    else if (e.key === '/') { e.preventDefault(); append('÷'); }
    else if (e.key === 'Enter' || e.key === '=') { e.preventDefault(); calculate(); }
    else if (e.key === 'Backspace') act('delete');
    else if (e.key === 'Escape') act('clear');
    else if (e.key === '%') act('percent');
  });
})();
</script>
</body>
</html>
