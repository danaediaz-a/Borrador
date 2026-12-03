# Borradorfrom pathlib import Path
import json, csv, io, math, re, html as html_lib
rows_json = json.dumps(rows_raw, ensure_ascii=False)
law_json = json.dumps({
    "01":{"name":"Subsecretaría de Agricultura","miles":80750146,"pdf":"653–660","printed":"641–648"},
    "02":{"name":"ODEPA","miles":8708059,"pdf":"661–662","printed":"649–650"},
    "03":{"name":"INDAP","miles":411316153,"pdf":"663–667","printed":"651–655"},
    "04":{"name":"SAG","miles":182621697,"pdf":"668–679","printed":"656–667"},
    "05":{"name":"CONAF","miles":217232045,"pdf":"680–687","printed":"668–675"},
    "06":{"name":"CNR","miles":125997568,"pdf":"688–689","printed":"676–677"}
}, ensure_ascii=False)
html_doc = r'''<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#123b2b">
<title>Presupuesto 2026 | Ministerio de Agricultura</title>
<style>
:root{--ink:#17251f;--muted:#64736b;--green:#176b45;--green2:#2f9864;--lime:#d9efb2;--gold:#d8a83e;--cream:#f5f7ef;--paper:#fff;--line:#e2e9df;--blue:#245b83;--orange:#c66b35;--red:#a84436;--shadow:0 12px 35px rgba(22,54,37,.08)}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--cream);color:var(--ink);font:15px/1.55 Inter,system-ui,-apple-system,"Segoe UI",sans-serif}
button,input,select{font:inherit}button:focus-visible,input:focus-visible,select:focus-visible,a:focus-visible{outline:3px solid var(--gold);outline-offset:3px}
.hero{background:radial-gradient(circle at 85% 10%,#367e5b 0,transparent 32%),linear-gradient(120deg,#103b2a,#1a6745 65%,#255c40);color:white;padding:42px 22px 34px}
.wrap{max-width:1180px;margin:auto;padding:0 20px}.hero-inner{max-width:1180px;margin:auto;display:grid;grid-template-columns:1.5fr .8fr;gap:30px;align-items:center}.eyebrow{font-size:.76rem;letter-spacing:.14em;text-transform:uppercase;color:#d8efcf;font-weight:800}.hero h1{font-size:clamp(2rem,4.5vw,3.5rem);line-height:1.03;letter-spacing:-.04em;margin:12px 0}.hero h1 span{color:#d6ed9d}.hero p{max-width:700px;color:#e2eee4;margin:12px 0 0}.hero-art{border:1px solid #ffffff35;background:#ffffff12;border-radius:24px;padding:22px;min-height:190px;display:flex;flex-direction:column;justify-content:space-between}.hero-art .leaf{font-size:3.8rem}.hero-art strong{font-size:1.25rem}.hero-art small{color:#d7e9dc}
.nav{position:sticky;top:0;z-index:20;background:#ffffffed;backdrop-filter:blur(12px);border-bottom:1px solid var(--line)}.nav-inner{max-width:1180px;margin:auto;padding:10px 20px;display:flex;align-items:center;justify-content:space-between;gap:12px}.brand{font-weight:900;color:var(--green);white-space:nowrap}.tabs{display:flex;gap:6px;overflow:auto}.tab{border:0;background:transparent;color:var(--muted);padding:9px 12px;border-radius:999px;white-space:nowrap;font-size:.86rem;font-weight:750;cursor:pointer}.tab:hover{background:#edf4e9}.tab.active{background:var(--green);color:white}
main{max-width:1180px;margin:24px auto 70px;padding:0 20px}.panel{display:none;animation:appear .22s ease}.panel.active{display:block}@keyframes appear{from{opacity:.3;transform:translateY(5px)}to{opacity:1;transform:none}}
.section-head{display:flex;justify-content:space-between;align-items:flex-end;gap:18px;margin:0 0 18px}.section-head h2{font-size:clamp(1.5rem,3vw,2.1rem);letter-spacing:-.03em;margin:0;color:#174a34}.section-head p{margin:5px 0 0;color:var(--muted);max-width:750px}.eyebrow-dark{color:var(--green);font-weight:850;letter-spacing:.12em;font-size:.72rem;text-transform:uppercase}
.grid{display:grid;gap:14px}.kpis{grid-template-columns:repeat(4,minmax(0,1fr));margin:20px 0}.card{background:var(--paper);border:1px solid var(--line);border-radius:18px;padding:19px;box-shadow:var(--shadow)}.kpi{position:relative;overflow:hidden}.kpi:after{content:"";position:absolute;width:90px;height:90px;border-radius:50%;background:#e8f3df;right:-25px;top:-28px}.kpi .label{font-size:.72rem;text-transform:uppercase;letter-spacing:.08em;color:var(--muted);font-weight:850;position:relative;z-index:1}.kpi .value{font-size:clamp(1.3rem,2.4vw,2rem);font-weight:900;letter-spacing:-.04em;margin:7px 0 2px;position:relative;z-index:1}.kpi .sub{font-size:.8rem;color:var(--muted);position:relative;z-index:1}
.callout{border-radius:16px;padding:18px 20px;background:#e9f4e7;border-left:5px solid var(--green);margin:16px 0}.callout.warn{background:#fff4e8;border-left-color:var(--orange)}.callout strong{color:#174a34}
.two{grid-template-columns:1.1fr .9fr}.three{grid-template-columns:repeat(3,minmax(0,1fr))}.card h3{margin:0 0 12px;color:#174a34;font-size:1.08rem}.muted{color:var(--muted)}.small{font-size:.82rem}.big-number{font-size:2rem;font-weight:900;letter-spacing:-.04em}.tag{display:inline-flex;align-items:center;padding:4px 9px;border-radius:999px;background:#edf5e9;color:#216444;font-size:.74rem;font-weight:800}.tag.gold{background:#fff3d6;color:#8a6114}.tag.orange{background:#fff0e6;color:#9c4d25}
.bar-list{display:grid;gap:12px}.bar-item{display:grid;grid-template-columns:minmax(130px,210px) 1fr 110px;gap:12px;align-items:center;font-size:.86rem}.bar-track{height:13px;border-radius:999px;background:#edf1eb;overflow:hidden}.bar-fill{height:100%;border-radius:999px;background:linear-gradient(90deg,#176b45,#83b95e);transition:width .35s}.bar-item.selected .bar-fill{background:linear-gradient(90deg,#c27c2c,#e4b64f)}.bar-value{text-align:right;font-weight:850;font-variant-numeric:tabular-nums}
.controls{display:flex;flex-wrap:wrap;gap:10px;align-items:end;margin:14px 0}.field{display:grid;gap:5px}.field label{font-size:.78rem;color:var(--muted);font-weight:800}.field input,.field select{border:1px solid #ccd8cb;border-radius:10px;padding:9px 11px;background:white;color:var(--ink);min-width:150px}.btn{border:1px solid var(--green);background:var(--green);color:white;padding:9px 14px;border-radius:10px;font-weight:800;cursor:pointer}.btn:hover{background:#0f5234}.btn.secondary{background:white;color:var(--green)}.btn.secondary:hover{background:#edf5e9}
.table-wrap{overflow:auto;border:1px solid var(--line);border-radius:14px;background:white}table{width:100%;border-collapse:collapse;min-width:720px;font-size:.84rem}th,td{padding:11px 12px;border-bottom:1px solid #edf0ea;text-align:left;white-space:nowrap}th{background:#f1f5ee;color:#345b43;position:sticky;top:0;font-size:.75rem;text-transform:uppercase;letter-spacing:.04em}td.num,th.num{text-align:right;font-variant-numeric:tabular-nums}tbody tr{cursor:pointer}tbody tr:hover{background:#f6faf3}tbody tr.selected{background:#fff4dc;font-weight:800}.empty{display:none;padding:20px;text-align:center;color:var(--muted)}
.pie-wrap{display:grid;grid-template-columns:180px 1fr;gap:20px;align-items:center}.donut{width:170px;height:170px;border-radius:50%;position:relative;background:conic-gradient(#176b45 0 33.53%,#2f9864 33.53% 60.39%,#d8a83e 60.39% 90.64%,#6f9cb6 90.64% 97.36%,#b7c9a9 97.36% 100%)}.donut:after{content:"$593,05\A mil MM";white-space:pre;position:absolute;inset:30px;border-radius:50%;background:white;display:grid;place-content:center;text-align:center;font-weight:900;font-size:1rem;line-height:1.2;color:#174a34}.legend{display:grid;gap:7px;font-size:.82rem}.legend span{display:flex;justify-content:space-between;gap:12px}.dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:7px}
.metric-row{display:flex;justify-content:space-between;gap:12px;border-bottom:1px solid var(--line);padding:9px 0}.metric-row:last-child{border:0}.metric-row strong{font-variant-numeric:tabular-nums}
.slider-row{display:grid;grid-template-columns:1fr auto;gap:12px;align-items:center}.slider-row input{width:100%;accent-color:var(--green)}.slider-val{font-size:1.4rem;font-weight:900;color:var(--green);min-width:85px;text-align:right}.scenario-grid{grid-template-columns:repeat(4,minmax(0,1fr));margin-top:15px}
details{border:1px solid var(--line);border-radius:12px;background:white;padding:13px 15px;margin:9px 0}summary{font-weight:850;color:#24543a;cursor:pointer}.footer{background:#123b2b;color:#dce9df;padding:24px 20px;font-size:.82rem}.footer-inner{max-width:1180px;margin:auto;display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap}.source{font-size:.82rem;color:var(--muted)}.formula{font-family:ui-monospace,SFMono-Regular,Consolas,monospace;background:#f3f6f1;padding:12px;border-radius:10px;overflow:auto}
@media(max-width:850px){.hero-inner{grid-template-columns:1fr}.hero-art{display:none}.kpis{grid-template-columns:repeat(2,minmax(0,1fr))}.two{grid-template-columns:1fr}.scenario-grid{grid-template-columns:repeat(2,minmax(0,1fr))}.nav-inner{align-items:flex-start;flex-direction:column}.tabs{width:100%}}
@media(max-width:560px){.wrap,main{padding-left:14px;padding-right:14px}.hero{padding:30px 0}.kpis,.three,.scenario-grid{grid-template-columns:1fr 1fr}.card{padding:15px}.bar-item{grid-template-columns:1fr 82px;gap:5px}.bar-item .bar-track{grid-column:1/-1;grid-row:2}.bar-value{grid-column:2;grid-row:1}.pie-wrap{grid-template-columns:1fr;justify-items:center}.section-head{display:block}.field input,.field select{min-width:0;width:100%}.field{flex:1 1 145px}}
@media print{.nav,.controls,.btn{display:none!important}.panel{display:block!important;break-inside:avoid}.hero{print-color-adjust:exact}.card{box-shadow:none}}
</style>
</head>
<body>
<header class="hero">
 <div class="hero-inner wrap">
  <div><div class="eyebrow">Macroeconomía I · Desafío Presupuesto Fiscal 2026</div>
   <h1>Ministerio de <span>Agricultura</span></h1>
   <p>Una lectura interactiva de los pagos efectivos de la Partida 13, su comparación con la Ley de Presupuestos 2026 y los posibles canales de transmisión hacia la economía.</p>
   <p class="small">Corte de pagos informado en el HTML recibido: 30 de septiembre de 2026 · Descarga declarada: 30 de noviembre de 2026.</p>
  </div>
  <div class="hero-art"><div class="leaf">🌱 🌾</div><div><strong>Partida 13</strong><br><small>Fomento silvoagropecuario · sanidad · gestión forestal · riego</small></div></div>
 </div>
</header>
<nav class="nav"><div class="nav-inner"><div class="brand">🌿 MINAGRI 2026</div><div class="tabs" role="tablist" aria-label="Secciones del análisis">
 <button class="tab active" data-tab="inicio">Resumen</button><button class="tab" data-tab="ministerio">Capítulos</button><button class="tab" data-tab="indap">INDAP</button><button class="tab" data-tab="ley">Ley y pagos</button><button class="tab" data-tab="macro">Macroeconomía</button><button class="tab" data-tab="hallazgos">Hallazgos</button><button class="tab" data-tab="datos">Datos y método</button>
 </div></div></nav>
<main>
<section class="panel active" id="inicio">
 <div class="section-head"><div><div class="eyebrow-dark">01 · Inicio y síntesis</div><h2>¿Qué muestran los pagos de Agricultura?</h2><p>La Partida 13 reúne seis capítulos. Los pagos observados se concentran principalmente en INDAP, SAG y CONAF.</p></div><span class="tag">Partida 13 · Chile</span></div>
 <div class="grid kpis" id="kpis"></div>
 <div class="grid two">
  <article class="card"><h3>Distribución de pagos por capítulo</h3><div class="pie-wrap"><div class="donut" aria-label="Gráfico circular de participación de pagos"></div><div class="legend" id="legend"></div></div><p class="source">Participación calculada sobre el total de pagos de los seis capítulos incluidos en la base.</p></article>
  <article class="card"><h3>Conclusión principal</h3><p>Al 30/09/2026, <strong>INDAP, SAG y CONAF concentran el 90,64%</strong> de los pagos registrados. INDAP presenta el mayor monto pagado, mientras que SAG y CONAF muestran tasas de pagos superiores al referente metodológico del 75%.</p><p>Esto describe la distribución y el ritmo de pagos de caja; <strong>no permite concluir por sí solo que un servicio sea más eficiente</strong> ni que exista atraso presupuestario.</p><div class="callout"><strong>Idea clave:</strong> el presupuesto agrícola combina servicios operativos, transferencias, préstamos y apoyo a la inversión. Por eso, sus efectos macroeconómicos no son iguales.</div></article>
 </div>
 <div class="callout warn"><strong>Alcance:</strong> el archivo HTML original declara pagos al 30/09/2026 y una descarga realizada el 30/11/2026. La base de 106 filas está incrustada en ese código. El CSV original descargado desde Presupuesto Abierto no venía entre los archivos adjuntos, por lo que todavía debe cotejarse antes de la entrega.</div>
</section>

<section class="panel" id="ministerio">
 <div class="section-head"><div><div class="eyebrow-dark">02 · Explorador del ministerio</div><h2>Los seis capítulos de Agricultura</h2><p>Busca, ordena y selecciona un capítulo. La selección destaca su participación en el gráfico y en la tabla.</p></div><span class="tag">Nivel 1 · 6 capítulos</span></div>
 <div class="grid two">
  <article class="card"><h3>Pagos por capítulo</h3><div id="chapterBars" class="bar-list"></div><p class="source">Escala proporcional al capítulo con mayores pagos. Selecciona una fila de la tabla para resaltarla.</p></article>
  <article class="card"><h3>Concentración de pagos</h3><div class="big-number" id="topThree">90,64%</div><p class="muted">Los tres capítulos con mayor pago reúnen esta proporción del total.</p><div class="metric-row"><span>Top 2 capítulos</span><strong id="topTwo">63,78%</strong></div><div class="metric-row"><span>Capítulos para superar 80%</span><strong id="min80">3</strong></div><div class="metric-row"><span>Capítulo con más áreas</span><strong>CONAF · 53</strong></div></article>
 </div>
 <div class="card" style="margin-top:14px"><div class="controls">
  <div class="field"><label for="capSearch">Buscar capítulo</label><input id="capSearch" type="search" placeholder="Nombre o código"></div>
  <div class="field"><label for="capSort">Ordenar por</label><select id="capSort"><option value="payments">Pagos: mayor a menor</option><option value="paymentsAsc">Pagos: menor a mayor</option><option value="transactions">Transacciones: mayor a menor</option><option value="code">Código</option></select></div>
  <button class="btn secondary" id="resetCaps">Restablecer</button>
 </div><div class="table-wrap"><table><thead><tr><th>Código</th><th>Capítulo</th><th class="num">Áreas</th><th class="num">Transacciones</th><th class="num">Pagos</th><th class="num">% del total</th><th class="num">Acumulado</th></tr></thead><tbody id="chapterTable"></tbody></table></div><div class="empty" id="capEmpty">No hay capítulos que coincidan con la búsqueda.</div><p class="source">Universo: todos los registros de la Partida 13 presentes en la base incrustada. Denominador de participación: $593,05 mil millones.</p></div>
</section>

<section class="panel" id="indap">
 <div class="section-head"><div><div class="eyebrow-dark">03 · Institución A · Nivel 2</div><h2>INDAP: distribución territorial</h2><p>INDAP es la Institución A porque, entre los capítulos con al menos cinco áreas, es el que registra mayores pagos. Se analizan sus 17 áreas.</p></div><span class="tag">Capítulo 03</span></div>
 <div class="grid three" id="indapKpis"></div>
 <div class="card" style="margin-top:14px"><h3>Pagos por área de INDAP</h3><div id="indapBars" class="bar-list"></div><div class="controls">
  <div class="field"><label for="areaSearch">Buscar área</label><input id="areaSearch" type="search" placeholder="Ej. Araucanía, Maule..."></div>
  <div class="field"><label for="areaSort">Ordenar por</label><select id="areaSort"><option value="payments">Pagos: mayor a menor</option><option value="paymentsAsc">Pagos: menor a mayor</option><option value="average">Promedio por transacción</option><option value="transactions">Transacciones</option></select></div>
  <button class="btn secondary" id="resetAreas">Restablecer</button>
 </div><div class="table-wrap"><table><thead><tr><th>Código</th><th>Área</th><th class="num">Transacciones</th><th class="num">Pagos</th><th class="num">% INDAP</th><th class="num">Promedio / transacción</th></tr></thead><tbody id="areaTable"></tbody></table></div><div class="empty" id="areaEmpty">No se encontraron áreas para ese filtro.</div><p class="source">El pago promedio se calcula como pagos totales del área / transacciones del área. No representa necesariamente el monto recibido por cada beneficiario.</p></div>
 <div class="callout"><strong>Lectura territorial:</strong> La Araucanía (22,88%), Maule (11,87%) y Los Lagos (10,28%) concentran en conjunto el 45,03% de los pagos de INDAP. El registro identifica el área pagadora, no necesariamente la ubicación ni la identidad del beneficiario final.</div>
</section>

<section class="panel" id="ley">
 <div class="section-head"><div><div class="eyebrow-dark">04 · Pagos y Ley N° 21.796</div><h2>Presupuesto inicial frente a pagos</h2><p>La comparación utiliza el total de GASTOS de cada capítulo, sumando sus programas. El 75% es un referente del ejercicio, no una meta fijada por ley.</p></div><span class="tag gold">Referente: 75,00%</span></div>
 <div class="grid two">
  <article class="card"><h3>Tasa de pagos por capítulo</h3><div id="legalBars" class="bar-list"></div><p class="source">Tasa = pagos en pesos / presupuesto legal en miles de pesos × 1.000.</p></article>
  <article class="card"><h3>Lectura del presupuesto</h3><div class="big-number">$433,58</div><p class="muted">mil millones de diferencia entre el presupuesto inicial bruto y los pagos registrados al corte.</p><div class="metric-row"><span>Presupuesto inicial bruto</span><strong>$1.026,63 mil MM</strong></div><div class="metric-row"><span>Pagos registrados</span><strong>$593,05 mil MM</strong></div><div class="metric-row"><span>Tasa global de pagos</span><strong>57,77%</strong></div><p class="source">La diferencia no equivale automáticamente a saldo disponible definitivo ni a gasto devengado pendiente.</p></article>
 </div>
 <div class="card" style="margin-top:14px"><h3>Comparación legal por capítulo</h3><div class="table-wrap"><table><thead><tr><th>Cód.</th><th>Capítulo</th><th class="num">Ley (mil MM$)</th><th class="num">Pagos (mil MM$)</th><th class="num">Tasa</th><th class="num">Dif. vs. 75%</th><th>Referencia Ley</th></tr></thead><tbody id="legalTable"></tbody></table></div><p class="source">Fuente legal principal: cuadro resumen de la Partida 13, PDF p. 651 (página impresa 639). El detalle de programas está en las páginas indicadas para cada capítulo.</p></div>
 <div class="grid two" style="margin-top:14px">
  <article class="card"><h3>¿De dónde se financia la Partida 13?</h3><div id="funding"></div><p class="source">Fuentes del cuadro de INGRESOS de la Ley, expresadas como proporción del total bruto ($1.026,63 mil MM).</p></article>
  <article class="card"><h3>¿Qué significa el 75%?</h3><p>Es un punto de comparación elegido para el análisis, equivalente a tres cuartas partes del presupuesto inicial. No es una obligación legal de ejecución a septiembre.</p><p>Una tasa alta puede reflejar gastos operativos continuos; una tasa baja puede relacionarse con transferencias, concursos, licitaciones o etapas de obras. Para explicar las causas se necesita información adicional.</p></article>
 </div>
</section>

<section class="panel" id="macro">
 <div class="section-head"><div><div class="eyebrow-dark">05 · Escenario y análisis macro</div><h2>¿Cómo podrían transmitirse estos pagos a la economía?</h2><p>El escenario calcula cuánto falta o sobra para alcanzar una meta seleccionada. No convierte automáticamente esa diferencia en gasto público ni en PIB.</p></div><span class="tag">Escenario interactivo</span></div>
 <div class="card">
  <div class="controls">
   <div class="field"><label for="simChapter">Capítulo</label><select id="simChapter"></select></div>
   <div class="field"><label for="simTarget">Meta simulada (%)</label><input id="simTarget" type="number" min="0" max="150" step=".5" value="75"></div>
   <button class="btn secondary" id="resetSim">Volver a 75%</button>
  </div>
  <div class="slider-row"><input id="simSlider" type="range" min="0" max="150" step=".5" value="75" aria-label="Meta porcentual"><div class="slider-val" id="simLabel">75,0%</div></div>
  <div class="grid scenario-grid" id="simResults"></div>
  <div class="callout warn"><strong>Importante:</strong> la brecha es una diferencia hipotética entre una meta porcentual y los pagos registrados. No demuestra que ese monto vaya a pagarse ni que todo corresponda a compras públicas.</div>
 </div>
 <div class="grid two" style="margin-top:14px">
  <article class="card"><h3>Instrumentos y demanda agregada</h3>
   <p><strong>1. Compras y funcionamiento (G):</strong> remuneraciones y compras de bienes y servicios (subtítulos 21 y 22) financian el funcionamiento de SAG, CONAF, INDAP y otros servicios. En la identidad de demanda agregada, las compras públicas de bienes y servicios se relacionan con G.</p>
   <p><strong>2. Inversión pública (I):</strong> la CNR registra $3,08 mil millones en iniciativas de inversión (subtítulo 31). La inversión pública contribuye a la formación de capital, por ejemplo mediante estudios y proyectos de riego.</p>
   <p><strong>3. Transferencias y bonificaciones:</strong> INDAP registra transferencias corrientes y de capital; la CNR contempla $108,69 mil millones para bonificaciones de riego de la Ley 18.450. No son compras públicas directas: pueden apoyar consumo o inversión privada, según su uso y diseño.</p>
   <p><strong>4. Préstamos:</strong> INDAP considera $135,54 mil millones en préstamos (subtítulo 32). Son operaciones financieras; pueden facilitar inversión y liquidez, pero no se contabilizan automáticamente como producción o G.</p>
   <div class="formula">DA = C + I + G + XN</div>
   <p class="source">Fuente: cuadro de GASTOS de la Ley, PDF pp. 651, 663–664 y 688 (páginas impresas 639, 651–652 y 676).</p>
  </article>
  <article class="card"><h3>Multiplicador: mecanismo y supuestos</h3>
   <p>Un aumento inicial de demanda puede generar rondas adicionales de consumo e ingreso. El efecto final depende de cuánto se consume, cuánto se recauda en impuestos y cuánto se filtra hacia importaciones.</p>
   <div class="formula">αG = 1 / [1 − c(1 − t) + m]<br>αTR = c / [1 − c(1 − t) + m]</div>
   <p><strong>c:</strong> propensión marginal a consumir. <strong>t:</strong> tasa impositiva efectiva. <strong>m:</strong> propensión marginal a importar.</p>
   <p>Como la guía no entrega valores para estos parámetros, no se presenta un multiplicador numérico como si fuera un dato observado. La diferencia de pagos tampoco equivale automáticamente a ΔG o ΔPIB.</p>
   <details><summary>Ver cómo se interpretaría un escenario</summary><p>Si una parte de la brecha se tradujera efectivamente en compras públicas, podría analizarse con αG. Si correspondiera a transferencias a hogares o productores, el canal inicial dependería de la fracción que se destine a consumo o inversión, por lo que se utilizaría αTR bajo los supuestos del modelo.</p></details>
  </article>
 </div>
</section>

<section class="panel" id="hallazgos">
 <div class="section-head"><div><div class="eyebrow-dark">06 · Hallazgos y conclusiones</div><h2>Tres resultados para defender el análisis</h2><p>Cada hallazgo distingue evidencia numérica, interpretación económica y límite de lo que permiten afirmar los datos.</p></div></div>
 <div class="grid three">
  <article class="card"><span class="tag">Hallazgo 1</span><h3>Alta concentración institucional</h3><div class="big-number">90,64%</div><p>INDAP ($198,86 mil MM), SAG ($159,30 mil MM) y CONAF ($179,37 mil MM) reúnen el 90,64% de los pagos.</p><p class="muted small"><strong>Interpretación:</strong> el flujo de pagos se concentra en tres servicios con funciones y estructuras distintas.</p><p class="muted small"><strong>Límite:</strong> la concentración no mide eficiencia; también refleja el tamaño y la composición de sus presupuestos.</p></article>
  <article class="card"><span class="tag gold">Hallazgo 2</span><h3>Diferencias en las tasas de pagos</h3><div class="big-number">8,41%</div><p>La CNR registra la tasa más baja; SAG alcanza 87,23% y CONAF 82,57%, por encima del referente del 75%.</p><p class="muted small"><strong>Interpretación:</strong> la composición del gasto y los tiempos de ejecución pueden influir en el ritmo de pagos.</p><p class="muted small"><strong>Límite:</strong> los datos de caja no prueban atraso, eficiencia ni causa estacional. Se requiere evidencia adicional sobre obras, concursos y compromisos.</p></article>
  <article class="card"><span class="tag">Hallazgo 3</span><h3>Focalización territorial de INDAP</h3><div class="big-number">45,03%</div><p>La Araucanía (22,88%), Maule (11,87%) y Los Lagos (10,28%) concentran este porcentaje de los pagos de INDAP.</p><p class="muted small"><strong>Interpretación:</strong> el reparto territorial muestra una concentración de pagos en esas áreas regionales.</p><p class="muted small"><strong>Límite:</strong> el área pagadora no identifica necesariamente dónde se encuentra el beneficiario final ni el destino productivo del recurso.</p></article>
 </div>
 <div class="callout"><strong>Tesis del grupo:</strong> el presupuesto del Ministerio de Agricultura combina servicios operativos de alta ejecución con instrumentos de fomento, crédito y riego cuyo efecto económico depende de cómo y cuándo llegan a productores y proyectos. Por eso, para evaluar su impacto no basta con observar el porcentaje pagado: también hay que distinguir la naturaleza del instrumento, el destino de los recursos y los límites de los datos disponibles.</div>
</section>

<section class="panel" id="datos">
 <div class="section-head"><div><div class="eyebrow-dark">07 · Datos y método</div><h2>Fuentes, cálculos y validaciones</h2><p>Esta sección deja visibles las unidades, los criterios de agrupación y las comprobaciones que deben acompañar el recurso.</p></div><button class="btn" id="downloadCsv">Descargar CSV limpio</button></div>
 <div class="grid two">
  <article class="card"><h3>Base utilizada</h3><div class="metric-row"><span>Partida</span><strong>13 · Agricultura</strong></div><div class="metric-row"><span>Registros</span><strong>106 filas</strong></div><div class="metric-row"><span>Columnas</span><strong>8</strong></div><div class="metric-row"><span>Capítulos</span><strong>6</strong></div><div class="metric-row"><span>Áreas</span><strong>106</strong></div><div class="metric-row"><span>Transacciones</span><strong>55.178</strong></div><p class="source">La base se reconstruyó desde los registros incrustados en el HTML que ustedes adjuntaron. No se recibió el CSV original de Presupuesto Abierto.</p></article>
  <article class="card"><h3>Unidades y fórmulas</h3><p><strong>Pagos del CSV:</strong> pesos chilenos ($).</p><p><strong>Ley de Presupuestos:</strong> miles de pesos. Para comparar, se multiplica por 1.000.</p><div class="formula">Tasa de pagos = Pagos ($) / [Ley (miles de $) × 1.000] × 100<br>Participación = Pagos del capítulo / Pagos totales × 100<br>Promedio por transacción = Pagos / count</div><p class="source">Los montos se presentan de forma compacta en millones o miles de millones de pesos, sin cambiar los valores usados en los cálculos.</p></article>
 </div>
 <div class="card" style="margin-top:14px"><h3>Validaciones que se pueden comprobar con esta base</h3>
  <div class="metric-row"><span>V1 · Suma de las 17 áreas INDAP</span><strong>$198,86 mil MM</strong></div>
  <div class="metric-row"><span>V2 · Filas por capítulo</span><strong>01:17 · 02:1 · 03:17 · 04:17 · 05:53 · 06:1</strong></div>
  <div class="metric-row"><span>V3 · Claves duplicadas / vacíos</span><strong>Revisar con CSV original</strong></div>
  <div class="metric-row"><span>V4 · Conversión de unidades</span><strong>× 1.000 para pasar de miles a pesos</strong></div>
  <div class="metric-row"><span>V5 · Participaciones</span><strong>100,00% antes del redondeo visual</strong></div>
  <p class="source">V1, V2 y V4 se recalculan a partir de los registros incorporados. V3 requiere cotejar el CSV original y documentar los ajustes de limpieza. Las participaciones pueden sumar 99,99% o 100,01% al mostrarse redondeadas.</p>
 </div>
 <div class="callout warn"><strong>Pendiente antes de entregar:</strong> descargar el CSV oficial desde Presupuesto Abierto (sin usar API), confirmar que el corte sea 30/09/2026, cotejarlo fila por fila con esta base, conservar el archivo original y documentar cualquier limpieza. El CSV que descarga este HTML corresponde a los 106 registros incrustados, no reemplaza la descarga original.</div>
 <details><summary>Fuentes utilizadas</summary>
  <p>1. Dirección de Presupuestos, Ley de Presupuestos del Sector Público 2026, Partida 13, Ministerio de Agricultura. Cuadro resumen: PDF p. 651 (página impresa 639); detalle de capítulos: PDF pp. 653–689.</p>
  <p>2. Presupuesto Abierto, datos de pagos por institución. El HTML original declara descarga del 30/11/2026 y corte al 30/09/2026. Debe adjuntarse y conservarse el CSV descargado originalmente.</p>
  <p>3. Instrucciones del Desafío de Macroeconomía I: análisis interactivo del presupuesto ministerial 2026, UCN.</p>
 </details>
 <details><summary>Registro de uso de IA (completar con el trabajo real del grupo)</summary>
  <p>Apoyo utilizado: revisión de estructura HTML, organización visual, incorporación de filtros y gráficos, compactación de cifras y comprobación aritmética de los registros incrustados. El grupo debe registrar los prompts efectivamente utilizados, las modificaciones aceptadas o rechazadas y las comprobaciones manuales realizadas.</p>
 </details>
</section>
</main>
<footer class="footer"><div class="footer-inner"><span>Macroeconomía I · Ministerio de Agricultura · Presupuesto 2026</span><span>Recurso autocontenido · funciona sin conexión · HTML + CSS + JavaScript</span></div></footer>

<script>
const RAW = __ROWS__;
const LAW = __LAW__;
const names = {"01":"Subsecretaría de Agricultura","02":"ODEPA","03":"INDAP","04":"SAG","05":"CONAF","06":"CNR"};
const moneyFmt = n => {
 const a=Math.abs(n);
 if(a>=1e9) return (n/1e9).toLocaleString("es-CL",{minimumFractionDigits:2,maximumFractionDigits:2})+" mil MM";
 if(a>=1e6) return (n/1e6).toLocaleString("es-CL",{minimumFractionDigits:1,maximumFractionDigits:1})+" MM";
 return "$"+Math.round(n).toLocaleString("es-CL");
};
const numFmt = n => Math.round(n).toLocaleString("es-CL");
const pctFmt = n => n.toLocaleString("es-CL",{minimumFractionDigits:2,maximumFractionDigits:2})+"%";
const ppFmt = n => (n>0?"+":"")+n.toLocaleString("es-CL",{minimumFractionDigits:2,maximumFractionDigits:2})+" pp";
const records = RAW.map(r=>({code:r[0],area:r[1],areaName:r[2],tx:r[3],pay:r[4]}));
const totalPay = records.reduce((a,r)=>a+r.pay,0);
const totalTx = records.reduce((a,r)=>a+r.tx,0);
const chapters = Object.keys(LAW).map(code=>{
 const rs=records.filter(r=>r.code===code);
 const pay=rs.reduce((a,r)=>a+r.pay,0),tx=rs.reduce((a,r)=>a+r.tx,0);
 return {code,name:names[code],areas:rs.length,tx,pay,share:pay/totalPay*100,law:LAW[code].miles*1000,rate:pay/(LAW[code].miles*1000)*100};
});
const indap = records.filter(r=>r.code==="03").map(r=>({...r,share:r.pay/chapters.find(c=>c.code==="03").pay*100,avg:r.pay/r.tx}));
let selectedCode=null;
function el(id){return document.getElementById(id)}
function setKpis(){
 const top=[...chapters].sort((a,b)=>b.pay-a.pay),top3=top.slice(0,3).reduce((a,c)=>a+c.share,0);
 const cards=[
 ["Pagos registrados",moneyFmt(totalPay),"Corte declarado: 30/09/2026"],
 ["Transacciones",numFmt(totalTx),"Suma de count en 106 filas"],
 ["Capítulos y áreas","6 · 106","Partida 13 · Agricultura"],
 ["Presupuesto inicial",moneyFmt(chapters.reduce((a,c)=>a+c.law,0)),"Ley 2026 · total bruto"]
 ];
 el("kpis").innerHTML=cards.map((c,i)=>`<article class="card kpi"><div class="label">${c[0]}</div><div class="value">${c[1]}</div><div class="sub">${c[2]}</div></article>`).join("");
 el("legend").innerHTML=top.map((c,i)=>`<span><span><i class="dot" style="background:${["#176b45","#2f9864","#d8a83e","#6f9cb6","#b7c9a9","#a9a9a9"][i]}"></i>${c.name}</span><strong>${pctFmt(c.share)}</strong></span>`).join("");
 el("topThree").textContent=pctFmt(top3);el("topTwo").textContent=pctFmt(top.slice(0,2).reduce((a,c)=>a+c.share,0));
 let acc=0,min=0;for(const c of top){acc+=c.share;min++;if(acc>=80)break}el("min80").textContent=min;
}
function renderChapters(){
 const q=el("capSearch").value.trim().toLocaleLowerCase("es-CL"),sort=el("capSort").value;
 let list=chapters.filter(c=>(c.code+" "+c.name).toLocaleLowerCase("es-CL").includes(q));
 list.sort((a,b)=>sort==="paymentsAsc"?a.pay-b.pay:sort==="transactions"?b.tx-a.tx:sort==="code"?a.code.localeCompare(b.code):b.pay-a.pay);
 let acc=0;el("chapterTable").innerHTML=list.map(c=>{acc+=c.share;return `<tr data-code="${c.code}" class="${selectedCode===c.code?"selected":""}"><td>${c.code}</td><td>${c.name}</td><td class="num">${c.areas}</td><td class="num">${numFmt(c.tx)}</td><td class="num">${moneyFmt(c.pay)}</td><td class="num">${pctFmt(c.share)}</td><td class="num">${pctFmt(acc)}</td></tr>`}).join("");
 el("capEmpty").style.display=list.length?"none":"block";
 el("chapterBars").innerHTML=list.map(c=>`<div class="bar-item ${selectedCode===c.code?"selected":""}"><div><strong>${c.code}</strong> · ${c.name}</div><div class="bar-track"><div class="bar-fill" style="width:${c.pay/Math.max(...chapters.map(x=>x.pay))*100}%"></div></div><div class="bar-value">${moneyFmt(c.pay)}</div></div>`).join("");
 el("chapterTable").querySelectorAll("tr").forEach(tr=>tr.addEventListener("click",()=>{selectedCode=selectedCode===tr.dataset.code?null:tr.dataset.code;renderChapters()}));
}
function renderIndap(){
 const top=[...indap].sort((a,b)=>b.pay-a.pay),first=top[0],second=top[1],sum=chapters.find(c=>c.code==="03");
 el("indapKpis").innerHTML=[
  ["Área con más pagos",first.areaName.replace("INDAP ",""),moneyFmt(first.pay)+" · "+pctFmt(first.share)],
  ["Segunda área",second.areaName.replace("INDAP ",""),moneyFmt(second.pay)+" · "+pctFmt(second.share)],
  ["Promedio por transacción",moneyFmt(sum.pay/sum.tx),"Pagos INDAP / transacciones INDAP"]
 ].map(x=>`<article class="card kpi"><div class="label">${x[0]}</div><div class="value">${x[1]}</div><div class="sub">${x[2]}</div></article>`).join("");
 const q=el("areaSearch").value.trim().toLocaleLowerCase("es-CL"),sort=el("areaSort").value;
 let list=indap.filter(a=>(a.area+" "+a.areaName).toLocaleLowerCase("es-CL").includes(q));
 list.sort((a,b)=>sort==="paymentsAsc"?a.pay-b.pay:sort==="average"?b.avg-a.avg:sort==="transactions"?b.tx-a.tx:b.pay-a.pay);
 el("areaTable").innerHTML=list.map(a=>`<tr><td>${a.area}</td><td>${a.areaName}</td><td class="num">${numFmt(a.tx)}</td><td class="num">${moneyFmt(a.pay)}</td><td class="num">${pctFmt(a.share)}</td><td class="num">${moneyFmt(a.avg)}</td></tr>`).join("");
 el("areaEmpty").style.display=list.length?"none":"block";
 el("indapBars").innerHTML=[...list].sort((a,b)=>b.pay-a.pay).map(a=>`<div class="bar-item"><div>${a.areaName}</div><div class="bar-track"><div class="bar-fill" style="width:${a.share}%"></div></div><div class="bar-value">${pctFmt(a.share)}</div></div>`).join("");
}
function renderLegal(){
 el("legalBars").innerHTML=chapters.map(c=>`<div class="bar-item"><div><strong>${c.code}</strong> · ${c.name}</div><div class="bar-track"><div class="bar-fill" style="width:${Math.min(c.rate,100)}%;background:${c.rate>=75?"linear-gradient(90deg,#176b45,#83b95e)":"linear-gradient(90deg,#c66b35,#e6a45d)"}"></div></div><div class="bar-value">${pctFmt(c.rate)}</div></div>`).join("");
 el("legalTable").innerHTML=chapters.map(c=>`<tr><td>${c.code}</td><td>${c.name}</td><td class="num">${moneyFmt(c.law)}</td><td class="num">${moneyFmt(c.pay)}</td><td class="num"><strong>${pctFmt(c.rate)}</strong></td><td class="num">${ppFmt(c.rate-75)}</td><td>PDF pp. ${LAW[c.code].pdf} (impresas ${LAW[c.code].printed})</td></tr>`).join("");
 const sources=[
 ["Aporte fiscal",805940039000,78.50],
 ["Recuperación de préstamos",116390928000,11.34],
 ["Ingresos de operación",72203902000,7.03],
 ["Endeudamiento externo",3509969000,.34]
 ];
 el("funding").innerHTML=sources.map(x=>`<div class="metric-row"><span>${x[0]}</span><strong>${moneyFmt(x[1])} · ${pctFmt(x[2])}</strong></div>`).join("")+"<p class='source'>Se muestran las principales fuentes. El porcentaje se calcula sobre el presupuesto bruto total; las demás categorías completan el 100%.</p>";
}
function updateSim(){
 const code=el("simChapter").value||"03",target=Math.max(0,Math.min(150,Number(el("simTarget").value)||0)),c=chapters.find(x=>x.code===code);
 el("simSlider").value=target;el("simLabel").textContent=target.toLocaleString("es-CL",{minimumFractionDigits:1,maximumFractionDigits:1})+"%";
 const goal=c.law*target/100,gap=goal-c.pay,rate=c.rate;
 const result=[["Presupuesto Ley",moneyFmt(c.law)],["Monto objetivo",moneyFmt(goal)],["Pagos registrados",moneyFmt(c.pay)],["Diferencia objetivo − pagos",(gap>=0?"+":"")+moneyFmt(gap)]];
 el("simResults").innerHTML=result.map((x,i)=>`<article class="card kpi"><div class="label">${x[0]}</div><div class="value">${x[1]}</div><div class="sub">${i===0?"Presupuesto inicial":i===1?"Meta simulada":i===2?"Tasa actual: "+pctFmt(rate):gap>=0?"Monto adicional hipotético":"Pagos por sobre la meta simulada"}</div></article>`).join("");
}
function downloadCSV(){
 const header=["partida","capitulo","area","nombre_partida","nombre_capitulo","nombre_area","count","sum"];
 const csv=[header,...RAW.map(r=>["13",r[0],r[1],"MINISTERIO DE AGRICULTURA",names[r[0]],r[2],r[3],r[4]])].map(row=>row.map(v=>'"'+String(v).replaceAll('"','""')+'"').join(",")).join("\r\n");
 const blob=new Blob(["\ufeff"+csv],{type:"text/csv;charset=utf-8"}),url=URL.createObjectURL(blob),a=document.createElement("a");a.href=url;a.download="agricultura_2026_base_incrustada.csv";a.click();URL.revokeObjectURL(url);
}
document.querySelectorAll(".tab").forEach(btn=>btn.addEventListener("click",()=>{document.querySelectorAll(".tab").forEach(b=>b.classList.toggle("active",b===btn));document.querySelectorAll(".panel").forEach(p=>p.classList.toggle("active",p.id===btn.dataset.tab));window.scrollTo({top:0,behavior:"smooth"})}));
el("capSearch").addEventListener("input",renderChapters);el("capSort").addEventListener("change",renderChapters);el("resetCaps").addEventListener("click",()=>{el("capSearch").value="";el("capSort").value="payments";selectedCode=null;renderChapters()});
el("areaSearch").addEventListener("input",renderIndap);el("areaSort").addEventListener("change",renderIndap);el("resetAreas").addEventListener("click",()=>{el("areaSearch").value="";el("areaSort").value="payments";renderIndap()});
el("simChapter").innerHTML=chapters.map(c=>`<option value="${c.code}">${c.code} · ${c.name}</option>`).join("");el("simChapter").value="03";
el("simChapter").addEventListener("change",updateSim);el("simTarget").addEventListener("input",updateSim);el("simSlider").addEventListener("input",()=>{el("simTarget").value=el("simSlider").value;updateSim()});el("resetSim").addEventListener("click",()=>{el("simTarget").value=75;el("simSlider").value=75;el("simChapter").value="03";updateSim()});
el("downloadCsv").addEventListener("click",downloadCSV);
setKpis();renderChapters();renderIndap();renderLegal();updateSim();
</script>
</body></html>'''
html_doc = html_doc.replace("__ROWS__", rows_json).replace("__LAW__", law_json)
out=Path('/mnt/data/index_mejorado.html')
out.write_text(html_doc,encoding='utf-8')
# Generate matching clean CSV for convenience (from the embedded data, not original download)
csv_path=Path('/mnt/data/agricultura_2026_base_incrustada.csv')
with csv_path.open('w',encoding='utf-8-sig',newline='') as f:
    w=csv.writer(f)
    w.writerow(["partida","capitulo","area","nombre_partida","nombre_capitulo","nombre_area","count","sum"])
    for r in rows_raw:
        w.writerow(["13",r[0],r[1],"MINISTERIO DE AGRICULTURA",
                    {"01":"Subsecretaría de Agricultura","02":"ODEPA","03":"INDAP","04":"SAG","05":"CONAF","06":"CNR"}[r[0]],r[2],r[3],r[4]])
out.stat().st_size, csv_path.stat().st_size, len(rows_raw)

