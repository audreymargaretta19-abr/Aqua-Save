
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AQUA SAVE | Water Quality Monitor</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
}

body {
    background: #eef7fa;
    color: #17324d;
}

header {
    background: linear-gradient(120deg, #006b83, #00a6a6);
    color: white;
    padding: 28px 8%;
}

header h1 {
    font-size: 32px;
    letter-spacing: 2px;
}

header p {
    margin-top: 8px;
}

main {
    max-width: 1100px;
    margin: 30px auto;
    padding: 0 20px;
}

.status {
    background: white;
    padding: 20px;
    border-radius: 12px;
    margin-bottom: 22px;
    box-shadow: 0 3px 12px #00000010;
}

.status h2 {
    margin-bottom: 8px;
}

.metrics {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 18px;
}

.metric {
    background: white;
    padding: 23px;
    border-radius: 13px;
    box-shadow: 0 3px 12px #00000010;
    border-left: 5px solid #00a6a6;
}

.metric h3 {
    font-size: 15px;
    color: #587080;
}

.value {
    font-size: 30px;
    font-weight: bold;
    margin: 15px 0 8px;
    color: #007b83;
}

.unit {
    font-size: 13px;
    color: #758995;
}

.metric small {
    color: #758995;
}

.controls {
    background: white;
    padding: 22px;
    margin-top: 22px;
    border-radius: 12px;
    box-shadow: 0 3px 12px #00000010;
}

button {
    border: none;
    padding: 12px 18px;
    border-radius: 8px;
    background: #008c95;
    color: white;
    cursor: pointer;
    margin: 8px 5px 0 0;
    font-weight: bold;
}

button:hover {
    background: #006b83;
}

#connection {
    margin-top: 12px;
    font-weight: bold;
}

#alert {
    margin-top: 15px;
    padding: 13px;
    border-radius: 8px;
    background: #e6f5f5;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 18px;
    background: white;
}

th, td {
    padding: 12px;
    border-bottom: 1px solid #e5eeee;
    text-align: left;
}

th {
    background: #e4f4f5;
}

footer {
    text-align: center;
    padding: 25px;
    color: #758995;
    font-size: 13px;
}
</style>
</head>

<body>

<header>
    <h1>AQUA SAVE</h1>
    <p>Real-Time Water Quality & Sanitation Monitoring System</p>
</header>

<main>

<section class="status">
    <h2>Water Quality Dashboard</h2>
    <p>Monitoring kondisi air berdasarkan data sensor.</p>
    <div id="connection">Status: Belum terhubung ke perangkat</div>
    <div id="alert">Menunggu data pengukuran...</div>
</section>

<section class="metrics">

    <div class="metric">
        <h3>pH Level</h3>
        <div class="value" id="ph">--</div>
        <div class="unit">Skala pH</div>
        <small id="phStatus">Menunggu data</small>
    </div>

    <div class="metric">
        <h3>Turbidity</h3>
        <div class="value" id="turbidity">--</div>
        <div class="unit">NTU</div>
        <small id="turbidityStatus">Menunggu data</small>
    </div>

    <div class="metric">
        <h3>Total Dissolved Solids</h3>
        <div class="value" id="tds">--</div>
        <div class="unit">ppm</div>
        <small>Konsentrasi padatan terlarut</small>
    </div>

    <div class="metric">
        <h3>Electrical Conductivity</h3>
        <div class="value" id="ec">--</div>
        <div class="unit">µS/cm</div>
        <small>Daya hantar listrik</small>
    </div>

    <div class="metric">
        <h3>Free Chlorine</h3>
        <div class="value" id="chlorine">--</div>
        <div class="unit">mg/L</div>
        <small id="chlorineStatus">Menunggu data</small>
    </div>

    <div class="metric">
        <h3>Water Temperature</h3>
        <div class="value" id="temperature">--</div>
        <div class="unit">°C</div>
        <small>Suhu sampel air</small>
    </div>

</section>

<section class="controls">
    <h2>Device Connection</h2>
    <p>Hubungkan AQUA SAVE dengan ESP32 melalui USB.</p>

    <button onclick="connectDevice()">Connect ESP32</button>
    <button onclick="disconnectDevice()">Disconnect</button>
    <button onclick="simulateData()">Simulate Data</button>
    <button onclick="downloadCSV()">Export CSV</button>

    <div id="connection"></div>

    <h3 style="margin-top:25px;">Measurement History</h3>

    <table>
        <thead>
            <tr>
                <th>Time</th>
                <th>pH</th>
                <th>Turbidity</th>
                <th>TDS</th>
                <th>Chlorine</th>
            </tr>
        </thead>
        <tbody id="history">
            <tr>
                <td colspan="5">Belum ada data.</td>
            </tr>
        </tbody>
    </table>
</section>

<section class="controls">
    <h2>How AQUA SAVE Works</h2>
    <p style="margin-top:12px; line-height:1.7;">
        1. Sampel air dimasukkan ke ruang pengukuran.
        <br>2. Sensor membaca karakteristik fisik dan kimia air.
        <br>3. ESP32 mengirimkan data sensor ke dashboard.
        <br>4. Dashboard menampilkan hasil dan memberikan peringatan
        apabila nilai berada di luar rentang yang ditentukan.
    </p>
</section>

<section class="controls">
    <h3>Important Safety Information</h3>
    <p style="margin-top:10px; line-height:1.7;">
        AQUA SAVE merupakan sistem pemantauan parameter kualitas air.
        Hasil pH, turbidity, TDS, EC, dan chlorine tidak dapat memastikan
        bahwa air bebas dari bakteri, virus, atau kontaminan lainnya.
        Pengujian mikrobiologi dan kimia laboratorium tetap diperlukan
        untuk memastikan keamanan air.
    </p>
</section>

</main>

<footer>
    AQUA SAVE © 2026 | Water Quality Innovation Project
</footer>

<script>
let port;
let reader;
let historyData = [];

function updateDashboard(data) {
    const ph = Number(data.ph);
    const turbidity = Number(data.turbidity_ntu ?? data.turbidity ?? data.ntu);
    const tds = Number(data.tds_ppm ?? data.tds);
    const ec = Number(data.ec_us_cm ?? data.ec);
    const chlorine = Number(data.free_chlorine_mg_l ?? data.chlorine);
    const temperature = Number(data.temperature_c ?? data.temperature ?? data.temp);

    setValue("ph", ph);
    setValue("turbidity", turbidity);
    setValue("tds", tds);
    setValue("ec", ec);
    setValue("chlorine", chlorine);
    setValue("temperature", temperature);

    document.getElementById("phStatus").textContent =
        ph >= 6.5 && ph <= 8.5 ? "Dalam rentang acuan" : "Perlu diperiksa";

    document.getElementById("turbidityStatus").textContent =
        turbidity <= 5 ? "Dalam rentang acuan" : "Kekeruhan meningkat";

    document.getElementById("chlorineStatus").textContent =
        chlorine >= 0.2 && chlorine <= 0.5
        ? "Dalam rentang contoh"
        : "Perlu diperiksa";

    const warning = [];
    if (ph < 6.5 || ph > 8.5) warning.push("pH di luar rentang acuan");
    if (turbidity > 5) warning.push("Kekeruhan meningkat");
    if (chlorine < 0.2) warning.push("Klorin di bawah rentang contoh");

    document.getElementById("alert").textContent =
        warning.length ? "PERHATIAN: " + warning.join("; ")
        : "Parameter terukur berada dalam rentang contoh.";

    const time = new Date().toLocaleTimeString("id-ID");

    historyData.push({
        time, ph, turbidity, tds, chlorine
    });

    const row = document.createElement("tr");
    [time, ph, turbidity, tds, chlorine].forEach(value => {
        const cell = document.createElement("td");
        cell.textContent = value;
        row.appendChild(cell);
    });

    const table = document.getElementById("history");
    if (historyData.length === 1) table.innerHTML = "";
    table.prepend(row);
}

function setValue(id, value) {
    document.getElementById(id).textContent =
        Number.isFinite(value) ? value.toFixed(2) : "--";
}

async function connectDevice() {
    if (!("serial" in navigator)) {
        alert("Gunakan Chrome atau Edge pada komputer untuk Web Serial.");
        return;
    }

    try {
        port = await navigator.serial.requestPort();
        await port.open({ baudRate: 115200 });

        document.getElementById("connection").textContent =
            "Terhubung ke ESP32";

        readSerial();
    } catch (error) {
        document.getElementById("connection").textContent =
            "Koneksi gagal: " + error.message;
    }
}

async function readSerial() {
    const decoder = new TextDecoderStream();
    port.readable.pipeTo(decoder.writable).catch(() => {});
    reader = decoder.readable.getReader();

    let buffer = "";

    try {
        while (true) {
            const { value, done } = await reader.read();
            if (done) break;

            buffer += value;
            const lines = buffer.split("\n");
            buffer = lines.pop();

            for (const line of lines) {
                try {
                    const data = JSON.parse(line.trim());
                    updateDashboard(data);
                } catch (error) {
                    console.log("Data tidak valid:", line);
                }
            }
        }
    } catch (error) {
        console.log(error);
    }
}

async function disconnectDevice() {
    if (reader) {
        await reader.cancel();
        reader = null;
    }

    if (port) {
        await port.close();
        port = null;
    }

    document.getElementById("connection").textContent =
        "Perangkat terputus";
}

function simulateData() {
    const data = {
        ph: 7.1,
        turbidity_ntu: 2.4,
        tds_ppm: 150,
        ec_us_cm: 300,
        free_chlorine_mg_l: 0.3,
        temperature_c: 27.5
    };

    updateDashboard(data);

    document.getElementById("connection").textContent =
        "Mode simulasi — bukan pengukuran sensor nyata";
}

function downloadCSV() {
    if (!historyData.length) {
        alert("Belum ada data untuk diekspor.");
        return;
    }

    const header = "Time,pH,Turbidity,TDS,Chlorine";
    const rows = historyData.map(d =>
        [d.time, d.ph, d.turbidity, d.tds, d.chlorine].join(",")
    );

    const csv = [header, ...rows].join("\n");
    const blob = new Blob([csv], { type: "text/csv" });
    const url = URL.createObjectURL(blob);

    const link = document.createElement("a");
    link.href = url;
    link.download = "aqua_save_data.csv";
    link.click();

    URL.revokeObjectURL(url);
}
</script>

</body>
</html>
