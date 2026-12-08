<!DOCTYPE html><html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AQUA-WAVE | Smart Water System</title><script src="https://cdn.jsdelivr.net/npm/chart.js"></script><style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #eef8fc;
    color: #12344a;
}

header {
    background: linear-gradient(120deg, #006994, #00b4d8);
    color: white;
    padding: 30px 8%;
}

header h1 {
    font-size: 35px;
    letter-spacing: 3px;
}

header p {
    margin-top: 8px;
}

nav {
    background: #023e58;
    padding: 15px 8%;
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 14px;
}

.container {
    padding: 35px 8%;
}

.welcome {
    margin-bottom: 30px;
}

.welcome h2 {
    font-size: 25px;
    margin-bottom: 10px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
    gap: 20px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 15px;
    box-shadow: 0 4px 15px #b8dce8;
}

.card h3 {
    font-size: 15px;
    color: #527487;
}

.value {
    font-size: 30px;
    font-weight: bold;
    color: #0077a8;
    margin: 15px 0;
}

.status {
    color: #159447;
    font-size: 13px;
    font-weight: bold;
}

.section {
    margin-top: 35px;
}

.section h2 {
    margin-bottom: 20px;
}

.panel {
    background: white;
    border-radius: 15px;
    padding: 25px;
    box-shadow: 0 4px 15px #b8dce8;
}

button {
    background: #0077a8;
    color: white;
    border: none;
    padding: 13px 22px;
    border-radius: 8px;
    cursor: pointer;
    margin-top: 15px;
}

button:hover {
    background: #023e58;
}

select {
    padding: 10px;
    border-radius: 7px;
    border: 1px solid #8dbbc9;
    margin: 10px 0;
}

footer {
    text-align: center;
    background: #023e58;
    color: white;
    padding: 25px;
    margin-top: 40px;
}

#result {
    margin-top: 15px;
    font-weight: bold;
    line-height: 1.6;
}

canvas {
    max-height: 300px;
}

@media(max-width:600px) {
    header h1 { font-size: 27px; }
    .container { padding: 25px 5%; }
}
</style></head><body><header>
    <h1>🌊 AQUA-WAVE</h1>
    <p>Smart Water Monitoring & Quality Analysis System</p>
</header><nav>
    <a href="#dashboard">Dashboard</a>
    <a href="#monitoring">Monitoring</a>
    <a href="#analysis">Water Analysis</a>
    <a href="#about">About Us</a>
</nav><div class="container"><section class="welcome">
    <h2>Welcome to AQUA-WAVE!</h2>
    <p>Monitor water quality through smart technology and chemical analysis.</p>
</section><section id="dashboard">
    <h2>Water Quality Dashboard</h2><div class="cards">

    <div class="card">
        <h3>💧 pH Level</h3>
        <div class="value" id="ph">7.0</div>
        <div class="status">● Sample value</div>
    </div>

    <div class="card">
        <h3>🌫 Turbidity</h3>
        <div class="value" id="turbidity">2 NTU</div>
        <div class="status">● Sample value</div>
    </div>

    <div class="card">
        <h3>🌡 Temperature</h3>
        <div class="value" id="temperature">27°C</div>
        <div class="status">● Sample value</div>
    </div>

    <div class="card">
        <h3>📊 Water Quality</h3>
        <div class="value" id="quality">Good</div>
        <div class="status">● Demo assessment</div>
    </div>

</div>

</section><section class="section" id="monitoring">
    <h2>📡 Water Monitoring</h2><div class="panel">
    <p>Simulate water quality measurements.</p>

    <button onclick="randomData()">Start Monitoring</button>

    <canvas id="waterChart"></canvas>
</div>

</section><section class="section" id="analysis">
    <h2>🧪 Water Quality Analysis</h2><div class="panel">
    <p>Enter sample water measurements:</p>

    <label>pH Level</label><br>
    <input type="number" id="inputPH" value="7" step="0.1"><br>

    <label>Turbidity (NTU)</label><br>
    <input type="number" id="inputTurbidity" value="2" step="0.1"><br>

    <label>Temperature (°C)</label><br>
    <input type="number" id="inputTemp" value="27" step="0.1"><br>

    <button onclick="analyzeWater()">Analyze Water</button>

    <div id="result"></div>
</div>

</section><section class="section" id="about">
    <h2>About AQUA-WAVE</h2><div class="panel">
    <p>
    AQUA-WAVE is a technology-based innovation designed
    to monitor and analyze water quality using chemical
    parameters and digital monitoring.
    </p>
    <br>
    <p><b>Our Mission:</b> Supporting clean water awareness
    through science, chemistry, and technology.</p>
</div>

</section></div><footer>
    <h3>AQUA-WAVE 🌊</h3>
    <p>Innovation for Cleaner Water, Better Future.</p>
    <p>© 2026 AQUA-WAVE Project</p>
</footer><script>

let chart = new Chart(document.getElementById('waterChart'), {
    type: 'line',
    data: {
        labels: ['1','2','3','4','5'],
        datasets: [{
            label: 'pH Level',
            data: [7, 6.8, 7.1, 7, 7.2],
            borderWidth: 3,
            tension: 0.4
        }]
    },
    options: {
        responsive: true,
        scales: {
            y: {
                min: 0,
                max: 14
            }
        }
    }
});

function randomData() {

    let ph = (Math.random() * 4 + 5).toFixed(1);
    let turbidity = (Math.random() * 10).toFixed(1);
    let temp = (Math.random() * 10 + 23).toFixed(1);

    document.getElementById('ph').innerText = ph;
    document.getElementById('turbidity').innerText = turbidity + ' NTU';
    document.getElementById('temperature').innerText = temp + '°C';

    chart.data.labels.push('New');
    chart.data.datasets[0].data.push(Number(ph));

    if(chart.data.labels.length > 10) {
        chart.data.labels.shift();
        chart.data.datasets[0].data.shift();
    }

    chart.update();
}

function analyzeWater() {

    let ph = Number(document.getElementById('inputPH').value);
    let turbidity = Number(document.getElementById('inputTurbidity').value);
    let temp = Number(document.getElementById('inputTemp').value);

    let result = document.getElementById('result');

    if (
        document.getElementById('inputPH').value === '' ||
        document.getElementById('inputTurbidity').value === '' ||
        document.getElementById('inputTemp').value === '' ||
        !Number.isFinite(ph) ||
        !Number.isFinite(turbidity) ||
        !Number.isFinite(temp) ||
        ph < 0 || ph > 14 ||
        turbidity < 0 ||
        temp < 0
    ) {
        result.innerHTML = "⚠️ Please enter valid measurement values.";
        return;
    }

    if(ph >= 6.5 && ph <= 8.5 && turbidity <= 5) {

        result.innerHTML =
        "✅ Sample meets the selected pH and turbidity screening criteria.<br>" +
        "pH: " + ph + "<br>" +
        "Turbidity: " + turbidity + " NTU<br>" +
        "Temperature: " + temp + "°C<br>" +
        "Note: This is only a preliminary screening, not proof that water is safe to drink.";

    } else {

        result.innerHTML =
        "⚠️ Sample does not meet one or more selected screening criteria.<br>" +
        "Further testing and water treatment may be required.";
    }

}

</script></body>
</html>p
