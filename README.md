<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AQUA-WAVE | Smart Water System</title>

<style>
:root {
    --blue: #087fbd;
    --navy: #073763;
    --cyan: #27c2df;
    --bg: #f2f8fc;
    --green: #12a878;
    --red: #e35b67;
    --orange: #e99a32;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
}

body {
    background: var(--bg);
    color: #12324d;
}

.app {
    display: grid;
    grid-template-columns: 230px 1fr;
    min-height: 100vh;
}

/* SIDEBAR */

aside {
    background: linear-gradient(180deg, #073763, #075b87);
    color: white;
    padding: 25px 17px;
}

.brand {
    padding: 10px;
    margin-bottom: 25px;
}

.brand h1 {
    font-size: 24px;
    letter-spacing: 2px;
}

.brand p {
    font-size: 11px;
    color: #bfeaff;
    margin-top: 5px;
}

nav {
    display: grid;
    gap: 9px;
}

nav button {
    background: transparent;
    color: white;
    text-align: left;
    border: none;
    padding: 14px;
    border-radius: 10px;
    cursor: pointer;
}

nav button.active,
nav button:hover {
    background: #ffffff25;
}

/* MAIN */

main {
    padding: 25px;
    min-width: 0;
}

.topbar {
    display: flex;
    justify-content: space-between;
    margin-bottom: 22px;
    gap: 15px;
}

.topbar h2 {
    margin-top: 7px;
}

.online {
    background: white;
    padding: 12px;
    border-radius: 20px;
    font-size: 12px;
}

.dot {
    display: inline-block;
    background: #12bb83;
    width: 8px;
    height: 8px;
    border-radius: 50%;
}

/* HERO */

.hero {
    background: linear-gradient(110deg, #063b70, #078bc2, #39c7dc);
    color: white;
    padding: 30px;
    border-radius: 20px;
    margin-bottom: 20px;
}

.hero h1 {
    font-size: 29px;
    margin-bottom: 10px;
}

.hero p {
    line-height: 1.6;
}

/* DASHBOARD */

.grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 14px;
    margin-bottom: 20px;
}

.card, .panel {
    background: white;
    border: 1px solid #d8eaf5;
    border-radius: 17px;
    padding: 20px;
    box-shadow: 0 5px 18px #164e6c0a;
}

.metric .label {
    color: #668198;
    font-size: 12px;
    font-weight: bold;
}

.metric .value {
    font-size: 27px;
    font-weight: bold;
    margin: 12px 0;
    color: var(--navy);
}

.content {
    display: grid;
    grid-template-columns: 1.5fr 1fr;
    gap: 16px;
}

.panel {
    margin-bottom: 16px;
}

.panel h3 {
    margin-bottom: 15px;
}

.sub {
    font-size: 12px;
    color: #668198;
    margin-bottom: 15px;
}

.hidden {
    display: none !important;
}

/* FORM */

.formgrid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
}

.field label {
    display: block;
    font-size: 13px;
    margin-bottom: 7px;
    font-weight: bold;
}

.field input {
    width: 100%;
    padding: 12px;
    border: 1px solid #cfe1ed;
    border-radius: 10px;
    outline: none;
}

.field input:focus {
    border-color: var(--blue);
}

button {
    cursor: pointer;
}

.action {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    margin-top: 18px;
}

.btn {
    background: var(--blue);
    color: white;
    border: none;
    border-radius: 10px;
    padding: 12px 17px;
    font-weight: bold;
}

.btn:hover {
    background: var(--navy);
}

.secondary {
    background: #e7f4fb;
    color: var(--navy);
    border: 1px solid #d8eaf5;
}

/* ANALYSIS */

.result {
    padding: 18px;
    border-radius: 13px;
    background: #eafaf4;
    border: 1px solid #c8f0df;
    margin-top: 15px;
    line-height: 1.7;
}

.warning {
    background: #fff7e9;
    border-color: #f6dfb8;
}

.danger {
    background: #fff0f1;
    border-color: #f4cbd0;
}

/* PURIFICATION */

.process {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
}

.step {
    border: 1px solid #d8eaf5;
    border-radius: 14px;
    padding: 17px;
    background: #fafdff;
}

.step h4 {
    margin: 10px 0;
}

.step p {
    font-size: 12px;
    color: #668198;
    line-height: 1.5;
}

.step.done {
    background: #eafaf4;
    border-color: var(--green);
}

/* HISTORY */

table {
    width: 100%;
    border-collapse: collapse;
    font-size: 12px;
}

th, td {
    padding: 12px 8px;
    border-bottom: 1px solid #edf3f7;
    text-align: left;
}

th {
    color: #668198;
}

/* FOOTER */

footer {
    text-align: center;
    color: #8298a8;
    font-size: 12px;
    padding: 20px;
}

.notice {
    font-size: 11px;
    color: #71899b;
    line-height: 1.6;
    margin-top: 15px;
}

@media(max-width:950px) {
    .app {
        grid-template-columns: 1fr;
    }

    nav {
        display: flex;
        overflow-x: auto;
    }

    nav button {
        white-space: nowrap;
    }

    .grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media(max-width:650px) {
    main {
        padding: 15px;
    }

    .content {
        grid-template-columns: 1fr;
    }

    .process,
    .formgrid {
        grid-template-columns: 1fr;
    }

    .hero h1 {
        font-size: 22px;
    }
}
</style>
</head>

<body>

<div class="app">

<!-- SIDEBAR -->

<aside>
    <div class="brand">
        <h1>💧 AQUA-WAVE</h1>
        <p>CLEAN WATER. BETTER TOMORROW.</p>
    </div>

    <nav>
        <button class="active" onclick="showPage('dashboard',this)">⌂ Dashboard</button>
        <button onclick="showPage('monitoring',this)">◉ Monitoring</button>
        <button onclick="showPage('purification',this)">♧ Purification</button>
        <button onclick="showPage('analysis',this)">⌁ Analysis</button>
        <button onclick="showPage('history',this)">◷ History</button>
    </nav>
</aside>

<!-- MAIN -->

<main>

<div class="topbar">
    <div>
        <small>SMART ENVIRONMENTAL TECHNOLOGY</small>
        <h2 id="pageTitle">Water Intelligence Dashboard</h2>
    </div>

    <div class="online">
        <span class="dot"></span> Prototype Active
    </div>
</div>

<!-- DASHBOARD -->

<section id="dashboard" class="page">

<div class="hero">
    <h1>Every Drop Tells a Story.</h1>
    <p>
        AQUA-WAVE integrates water monitoring,
        chemical analysis, and purification technology
        into one intelligent system.
    </p>
</div>

<div class="grid">

    <div class="card metric">
        <div class="label">💧 pH LEVEL</div>
        <div class="value" id="mPH">7.0</div>
        <small id="sPH">Sample value</small>
    </div>

    <div class="card metric">
        <div class="label">🌫 TURBIDITY</div>
        <div class="value" id="mTurb">2 NTU</div>
        <small id="sTurb">Sample value</small>
    </div>

    <div class="card metric">
        <div class="label">🌡 TEMPERATURE</div>
        <div class="value" id="mTemp">27°C</div>
        <small>Latest measurement</small>
    </div>

    <div class="card metric">
        <div class="label">📊 WATER STATUS</div>
        <div class="value" id="mStatus">Waiting</div>
        <small>Preliminary screening</small>
    </div>

</div>

<div class="content">

<div>
    <div class="panel">
        <h3>Latest Measurement</h3>
        <div id="latestRows">
            No measurement data yet.
        </div>
    </div>

    <div class="panel">
        <h3>Water Monitoring Trend</h3>
        <canvas id="chart" height="130"></canvas>
    </div>
</div>

<div>
    <div class="panel">
        <h3>🧪 Water Analysis</h3>
        <div id="analysisBox" class="result warning">
            Enter measurement data to begin analysis.
        </div>

        <p class="notice">
            Preliminary screening only.
            This result does not certify drinking-water safety.
        </p>
    </div>

    <div class="panel">
        <h3>Purification Progress</h3>
        <p id="progress">0 / 3 stages completed</p>
        <button class="btn" onclick="showPage('purification')">
            Open Process →
        </button>
    </div>
</div>

</div>
</section>

<!-- MONITORING -->

<section id="monitoring" class="page hidden">

<div class="panel">

    <h3>📡 Water Monitoring Input</h3>

    <p class="sub">
        Enter the results obtained from your water sample.
    </p>

    <div class="formgrid">

        <div class="field">
            <label>pH Level (0–14)</label>
            <input type="number" id="ph" min="0" max="14" step="0.1" value="7">
        </div>

        <div class="field">
            <label>Turbidity (NTU)</label>
            <input type="number" id="turb" min="0" step="0.1" value="2">
        </div>

        <div class="field">
            <label>Temperature (°C)</label>
            <input type="number" id="temp" min="0" step="0.1" value="27">
        </div>

        <div class="field">
            <label>TDS (mg/L)</label>
            <input type="number" id="tds" min="0" step="0.1" value="150">
        </div>

        <div class="field">
            <label>Dissolved Oxygen / DO (mg/L)</label>
            <input type="number" id="do" min="0" step="0.1" value="6">
        </div>

    </div>

    <div class="action">
        <button class="btn" onclick="analyzeWater()">
            Analyze & Save Data
        </button>

        <button class="btn secondary" onclick="generateData()">
            Generate Demo Data
        </button>

        <button class="btn secondary" onclick="resetForm()">
            Reset
        </button>
    </div>

    <div id="message" class="notice">
        Data dapat dimasukkan secara manual.
    </div>

</div>

</section>

<!-- PURIFICATION -->

<section id="purification" class="page hidden">

<div class="panel">

    <h3>♧ Water Purification System</h3>

    <p class="sub">
        Simulasi tiga tahapan pengolahan air.
    </p>

    <div class="process">

        <div class="step" id="step1">
            <h4>01. Filtration</h4>

            <p>
                Penyaringan awal untuk memisahkan
                partikel dan kotoran.
            </p>

            <button class="btn" onclick="completeStep(1)">
                Complete Stage
            </button>
        </div>

        <div class="step" id="step2">
            <h4>02. Activated Carbon</h4>

            <p>
                Proses adsorpsi untuk membantu
                mengurangi bau dan senyawa tertentu.
            </p>

            <button class="btn" onclick="completeStep(2)">
                Complete Stage
            </button>
        </div>

        <div class="step" id="step3">
            <h4>03. Disinfection</h4>

            <p>
                Tahap disinfeksi untuk membantu
                menonaktifkan mikroorganisme.
            </p>

            <button class="btn" onclick="completeStep(3)">
                Complete Stage
            </button>
        </div>

    </div>

    <div class="action">
        <button class="btn secondary" onclick="resetProcess()">
            Reset Process
        </button>
    </div>

    <p class="notice">
        Ini merupakan simulasi digital.
        Menyelesaikan tahapan pada website tidak berarti
        air sudah benar-benar dimurnikan.
    </p>

</div>

</section>

<!-- ANALYSIS -->

<section id="analysis" class="page hidden">

<div class="panel">

    <h3>🧪 Water Quality Analysis</h3>

    <p class="sub">
        Automated preliminary screening based on entered parameters.
    </p>

    <div id="analysisDetail" class="result warning">
        Belum ada data pengukuran.
    </div>

    <p class="notice">
        Pemeriksaan ini menggunakan aturan sederhana.
        Kualitas air juga perlu diuji berdasarkan parameter
        mikrobiologi dan kimia lainnya.
    </p>

</div>

</section>

<!-- HISTORY -->

<section id="history" class="page hidden">

<div class="panel">

    <h3>◷ Measurement History</h3>

    <div class="action">
        <button class="btn" onclick="exportCSV()">
            Export CSV
        </button>

        <button class="btn secondary" onclick="clearHistory()">
            Clear History
        </button>
    </div>

    <br>

    <div style="overflow-x:auto">

    <table>
        <thead>
            <tr>
                <th>Date</th>
                <th>pH</th>
                <th>Turbidity</th>
                <th>Temp</th>
                <th>TDS</th>
                <th>DO</th>
                <th>Status</th>
            </tr>
        </thead>

        <tbody id="historyBody"></tbody>
    </table>

    </div>

</div>

</section>

<footer>
    AQUA-WAVE © 2026<br>
    Innovation for Cleaner Water, Better Future.
</footer>

</main>
</div>

<script>

/* NAVIGATION */

function showPage(id,button) {

    document.querySelectorAll('.page')
    .forEach(p=>p.classList.add('hidden'));

    document.getElementById(id)
    .classList.remove('hidden');

    document.querySelectorAll('nav button')
    .forEach(b=>b.classList.remove('active'));

    if(button) button.classList.add('active');

    const titles = {
        dashboard:'Water Intelligence Dashboard',
        monitoring:'Water Monitoring',
        purification:'Purification Process',
        analysis:'Water Quality Analysis',
        history:'Measurement History'
    };

    document.getElementById('pageTitle').innerText=titles[id];

    if(id==='history') renderHistory();
}

/* DATA STORAGE */

let records = JSON.parse(
    localStorage.getItem('aquaWaveData') || '[]'
);

let completed = [false,false,false];

/* ANALYSIS */

function getStatus(d) {

    let problems=[];

    if(d.ph<6.5 || d.ph>8.5)
        problems.push('pH di luar rentang acuan');

    if(d.turb>5)
        problems.push('Kekeruhan melebihi acuan');

    if(problems.length===0) {
        return {
            status:'Within screening range',
            problems:[],
            class:''
        };
    }

    return {
        status:'Needs further testing',
        problems:problems,
        class:'warning'
    };
}

function analyzeWater() {

    let d = {
        ph:Number(document.getElementById('ph').value),
        turb:Number(document.getElementById('turb').value),
        temp:Number(document.getElementById('temp').value),
        tds:Number(document.getElementById('tds').value),
        do:Number(document.getElementById('do').value)
    };

    let fields=['ph','turb','temp','tds','do'];

    let invalid=fields.some(id=>{
        let el=document.getElementById(id);
        return el.value==='' || !Number.isFinite(Number(el.value))
        || Number(el.value)<0;
    });

    if(invalid || d.ph>14) {
        document.getElementById('message').innerText=
        'Please enter valid measurement values.';
        return;
    }

    let result=getStatus(d);

    d.date=new Date().toLocaleString('id-ID');
    d.status=result.status;

    records.unshift(d);

    localStorage.setItem(
        'aquaWaveData',
        JSON.stringify(records)
    );

    updateDashboard(d,result);

    document.getElementById('message').innerText=
    'Data berhasil dianalisis dan disimpan!';

    showPage('dashboard');
}

/* DASHBOARD */

function updateDashboard(d,result) {

    document.getElementById('mPH').innerText=d.ph;
    document.getElementById('mTurb').innerText=d.turb+' NTU';
    document.getElementById('mTemp').innerText=d.temp+'°C';

    document.getElementById('mStatus').innerText=
    result.status==='Within screening range'
    ?'In Range':'Review';

    document.getElementById('sPH').innerText=
    d.ph>=6.5 && d.ph<=8.5
    ?'Within reference range':'Outside reference range';

    document.getElementById('sTurb').innerText=
    d.turb<=5
    ?'Within reference range':'Above reference range';

    document.getElementById('latestRows').innerHTML=`
        <p>Date: ${d.date}</p>
        <p>pH: ${d.ph}</p>
        <p>Turbidity: ${d.turb} NTU</p>
        <p>Temperature: ${d.temp} °C</p>
        <p>TDS: ${d.tds} mg/L</p>
        <p>DO: ${d.do} mg/L</p>
    `;

    let message=result.status;

    if(result.problems.length>0)
        message+='<br>'+result.problems.join('<br>');

    message+='<br><br>Screening ini belum membuktikan air aman diminum.';

    document.getElementById('analysisBox').innerHTML=message;
    document.getElementById('analysisDetail').innerHTML=message;

    document.getElementById('analysisBox').className=
    'result '+result.class;

    document.getElementById('analysisDetail').className=
    'result '+result.class;

    drawChart();
    renderHistory();
}

/* DEMO DATA */

function generateData() {

    document.getElementById('ph').value=
    (5.5+Math.random()*3.5).toFixed(1);

    document.getElementById('turb').value=
    (Math.random()*10).toFixed(1);

    document.getElementById('temp').value=
    (24+Math.random()*8).toFixed(1);

    document.getElementById('tds').value=
    (100+Math.random()*300).toFixed(1);

    document.getElementById('do').value=
    (3+Math.random()*6).toFixed(1);

    document.getElementById('message').innerText=
    'Demo data generated. Click Analyze & Save Data.';
}

function resetForm() {

    document.getElementById('ph').value=7;
    document.getElementById('turb').value=2;
    document.getElementById('temp').value=27;
    document.getElementById('tds').value=150;
    document.getElementById('do').value=6;

}

/* HISTORY */

function renderHistory() {

    let body=document.getElementById('historyBody');

    if(records.length===0) {
        body.innerHTML='<tr><td colspan="7">No data available.</td></tr>';
        return;
    }

    body.innerHTML=records.map(d=>`

        <tr>
            <td>${d.date}</td>
            <td>${d.ph}</td>
            <td>${d.turb}</td>
            <td>${d.temp}</td>
            <td>${d.tds}</td>
            <td>${d.do}</td>
            <td>${d.status}</td>
        </tr>

    `).join('');
}

/* EXPORT CSV */

function exportCSV() {

    if(records.length===0) {
        alert('No measurement data.');
        return;
    }

    let csv=[
        ['Date','pH','Turbidity','Temperature','TDS','DO','Status'],
        ...records.map(d=>[
            d.date,d.ph,d.turb,d.temp,d.tds,d.do,d.status
        ])
    ].map(row=>row.join(',')).join('\n');

    let blob=new Blob([csv],{
        type:'text/csv;charset=utf-8;'
    });

    let url=URL.createObjectURL(blob);

    let a=document.createElement('a');

    a.href=url;
    a.download='AQUA-WAVE-Data.csv';
    a.click();

    URL.revokeObjectURL(url);
}

/* PURIFICATION */

function completeStep(n) {

    completed[n-1]=!completed[n-1];

    let step=document.getElementById('step'+n);

    step.classList.toggle('done',completed[n-1]);

    step.querySelector('button').innerText=
    completed[n-1]?'Completed ✓':'Complete Stage';

    document.getElementById('progress').innerText=
    completed.filter(Boolean).length+' / 3 stages completed';
}

function resetProcess() {

    completed=[false,false,false];

    for(let i=1;i<=3;i++) {

        let step=document.getElementById('step'+i);

        step.classList.remove('done');

        step.querySelector('button').innerText='Complete Stage';
    }

    document.getElementById('progress').innerText=
    '0 / 3 stages completed';
}

/* CHART */

function drawChart() {

    let canvas=document.getElementById('chart');

    let ctx=canvas.getContext('2d');

    let data=records.slice(0,10).reverse();

    let width=canvas.clientWidth || 400;
    let height=220;

    canvas.width=width;
    canvas.height=height;

    ctx.clearRect(0,0,width,height);

    let pad=35;
    let chartWidth=width-pad*2;
    let chartHeight=height-pad*2;

    ctx.strokeStyle='#e2edf5';
    ctx.fillStyle='#668198';
    ctx.font='11px Arial';

    for(let i=0;i<=4;i++) {

        let y=pad+i*chartHeight/4;

        ctx.beginPath();
        ctx.moveTo(pad,y);
        ctx.lineTo(width-pad,y);
        ctx.stroke();

        ctx.fillText(
            (14-i*3.5).toFixed(1),
            2,
            y+4
        );
    }

    if(data.length===0) return;

    ctx.strokeStyle='#087fbd';
    ctx.lineWidth=3;
    ctx.beginPath();

    data.forEach((d,i)=>{

        let x=pad+(data.length===1?chartWidth/2:
        i*chartWidth/(data.length-1));

        let y=pad+chartHeight*(1-d.ph/14);

        if(i===0) ctx.moveTo(x,y);
        else ctx.lineTo(x,y);

    });

    ctx.stroke();

    data.forEach((d,i)=>{

        let x=pad+(data.length===1?chartWidth/2:
        i*chartWidth/(data.length-1));

        let y=pad+chartHeight*(1-d.ph/14);

        ctx.fillStyle='#087fbd';

        ctx.beginPath();
        ctx.arc(x,y,4,0,Math.PI*2);
        ctx.fill();

    });

}

/* INITIALIZATION */

if(records.length>0) {

    updateDashboard(
        records[0],
        getStatus(records[0])
    );

} else {

    drawChart();
    renderHistory();

}

window.addEventListener('resize',drawChart);

</script>

</body>
</html>
