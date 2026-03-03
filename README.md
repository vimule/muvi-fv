
<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>MUVI FV - Professional Solar Designer</title>
    
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <style>
        :root {
            --primary: #27ae60;
            --primary-dark: #1e8449;
            --secondary: #2980b9;
            --dark: #2c3e50;
            --light: #f4f7f6;
            --white: #ffffff;
            --shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        body { font-family: 'Inter', 'Segoe UI', sans-serif; background-color: var(--light); color: var(--dark); margin: 0; padding: 10px; }
        .container { max-width: 1100px; margin: 20px auto; background: var(--white); padding: 30px; border-radius: 20px; box-shadow: var(--shadow); }
        
        header { text-align: center; margin-bottom: 30px; }
        header h1 { font-size: 2.5rem; margin: 0; font-weight: 800; letter-spacing: -1px; }
        header h1 span { color: var(--primary); }
        header p { color: #7f8c8d; margin-top: 5px; font-weight: 500; }

        .section { background: var(--white); padding: 20px; border-radius: 15px; border: 1px solid #edf2f7; margin-bottom: 20px; transition: 0.3s; }
        .section:hover { border-color: var(--secondary); }
        
        h3 { font-size: 0.9rem; text-transform: uppercase; letter-spacing: 1px; color: var(--secondary); border-bottom: 2px solid #f1f5f9; padding-bottom: 10px; margin-bottom: 15px; }

        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 20px; }
        
        label { font-size: 0.8rem; font-weight: 700; display: block; margin-top: 15px; color: #64748b; }
        input, select, textarea { width: 100%; padding: 12px; border: 2px solid #e2e8f0; border-radius: 10px; box-sizing: border-box; font-size: 16px; }
        input:focus { border-color: var(--primary); outline: none; }

        #canvas-container { background: #2d3436; border-radius: 12px; position: relative; margin-top: 10px; touch-action: none; overflow: hidden; }
        canvas { display: block; width: 100%; height: auto; cursor: crosshair; }

        .btn-group { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 20px; }
        button { flex: 1; padding: 15px; border: none; border-radius: 10px; font-weight: 800; cursor: pointer; transition: 0.3s; text-transform: uppercase; font-size: 13px; }
        
        .btn-calc { background: var(--primary); color: white; }
        .btn-pdf { background: var(--secondary); color: white; }
        .btn-save { background: #f39c12; color: white; }
        .btn-reset { background: #e74c3c; color: white; }
        button:hover { opacity: 0.9; transform: translateY(-2px); }

        #riepilogo { margin-top: 25px; padding: 20px; border-radius: 15px; background: #ebfbee; display: none; border-left: 6px solid var(--primary); }
        
        /* Archivio Styles */
        .archivio-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; }
        .progetto-item { display: flex; justify-content: space-between; align-items: center; padding: 12px; background: #f8fafc; border: 1px solid #e2e8f0; border-radius: 10px; margin-bottom: 8px; font-size: 0.9rem; }
        .btn-mini { padding: 5px 10px; font-size: 11px; width: auto; flex: none; margin-left: 5px; }

        @media (max-width: 600px) { .btn-group { flex-direction: column; } }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>MUVI<span> FV</span></h1>
        <p>Sistema Professionale di Progettazione Fotovoltaica</p>
    </header>

    <div class="section" style="border-top: 4px solid var(--secondary);">
        <h3>Impostazioni Aziendali</h3>
        <div class="grid">
            <div>
                <label>Carica Logo (PNG/JPG):</label>
                <input type="file" id="logoAzienda" accept="image/*">
            </div>
            <div>
                <label>Dati Intestazione:</label>
                <input type="text" id="aziendaNome" placeholder="Nome Azienda">
                <input type="text" id="aziendaInfo" placeholder="P.IVA / Indirizzo / Contatti" style="margin-top:5px;">
            </div>
        </div>
    </div>

    <div class="grid">
        <div class="section">
            <h3>Parametri Preventivo</h3>
            <label>Cliente:</label>
            <input type="text" id="cliente" placeholder="Nome del cliente">
            
            <label>Tipo Installazione:</label>
            <select id="tipoFv">
                <option value="tetto">Tetto Residenziale</option>
                <option value="terra">Impianto a Terra</option>
                <option value="agri">Agrivoltaico (Elevato)</option>
            </select>

            <label>Potenza Impianto (kWp):</label>
            <input type="number" id="p_kw" value="3.0" step="0.1">

            <label>Accumulo (Batteria):</label>
            <select id="batt_kwh">
                <option value="0">Nessuno</option>
                <option value="3600">5 kWh (€ 3.600)</option>
                <option value="6800">10 kWh (€ 6.800)</option>
            </select>

            <div style="display:flex; gap:10px;">
                <div style="flex:1;">
                    <label>IVA:</label>
                    <select id="iva_val"><option value="0.1">10%</option><option value="0.22">22%</option></select>
                </div>
                <div style="flex:1;">
                    <label>Detrazione:</label>
                    <select id="bonus_val"><option value="0.5">50%</option><option value="0">0%</option></select>
                </div>
            </div>

            <label>Note aggiuntive:</label>
            <textarea id="note_text" rows="2"></textarea>

            <div class="btn-group">
                <button class="btn-calc" onclick="elaboraCalcoli()">Calcola Progetto</button>
                <button class="btn-save" onclick="salvaInArchivio()">Salva Progetto</button>
            </div>
        </div>

        <div class="section">
            <h3>Layout e Proiezione</h3>
            <label>Carica Foto Area/Tetto:</label>
            <input type="file" id="inputSfondo" accept="image/*">
            <div id="canvas-container">
                <canvas id="canvasMappa" width="500" height="350"></canvas>
            </div>
            <div class="btn-group">
                <button class="btn-reset" onclick="resetCanvas()">Reset Moduli</button>
                <button class="btn-pdf" onclick="generaPDF()">Esporta Brochure PDF</button>
            </div>
            <div style="height: 180px; margin-top:15px;">
                <canvas id="roiChart"></canvas>
            </div>
        </div>
    </div>

    <div id="riepilogo">
        <div id="boxRisultati"></div>
    </div>

    <div class="section" id="archivio-box">
        <div class="archivio-header">
            <h3>📁 Archivio Progetti Svolti</h3>
            <button onclick="esportaCSV()" style="width:auto; background:#27ae60; padding:8px 15px;">📊 Esporta Excel (CSV)</button>
        </div>
        <div id="lista-progetti">
            <p style="color:gray; font-size:0.8rem;">Nessun progetto salvato localmente.</p>
        </div>
    </div>
</div>

<script>
    const cvs = document.getElementById('canvasMappa');
    const ctx = cvs.getContext('2d');
    let imgSfondo = new Image();
    let myChart = null;

    // --- GESTIONE IMMAGINE E DISEGNO ---
    document.getElementById('inputSfondo').onchange = (e) => {
        const r = new FileReader();
        r.onload = (ev) => { imgSfondo.onload = () => ctx.drawImage(imgSfondo, 0, 0, 500, 350); imgSfondo.src = ev.target.result; };
        r.readAsDataURL(e.target.files[0]);
    };

    function piazzaModulo(ex, ey) {
        const r = cvs.getBoundingClientRect();
        const x = (ex - r.left) * (cvs.width / r.width);
        const y = (ey - r.top) * (cvs.height / r.height);
        ctx.fillStyle = "rgba(52, 152, 219, 0.75)";
        ctx.fillRect(x - 12, y - 18, 24, 36);
        ctx.strokeStyle = "white"; ctx.strokeRect(x - 12, y - 18, 24, 36);
    }
    cvs.addEventListener('mousedown', (e) => piazzaModulo(e.clientX, e.clientY));
    cvs.addEventListener('touchstart', (e) => { e.preventDefault(); piazzaModulo(e.touches[0].clientX, e.touches[0].clientY); });

    function resetCanvas() {
        ctx.clearRect(0, 0, cvs.width, cvs.height);
        if(imgSfondo.src) ctx.drawImage(imgSfondo, 0, 0, 500, 350);
    }

    // --- LOGICA CALCOLI ---
    function elaboraCalcoli() {
        const kw = parseFloat(document.getElementById('p_kw').value);
        const batt = parseFloat(document.getElementById('batt_kwh').value);
        const iva = parseFloat(document.getElementById('iva_val').value);
        const bonus = parseFloat(document.getElementById('bonus_val').value);
        const tipo = document.getElementById('tipoFv').value;

        let costoNetto = (kw * 1500 + batt + 500) * 1.30;
        if(tipo === 'agri') costoNetto += kw * 400;

        const totIvato = costoNetto * (1 + iva);
        const rispAnn = kw * 1300 * 0.70 * 0.28;
        const detrAnn = (totIvato * bonus) / 10;
        const roi = totIvato / (rispAnn + detrAnn);

        document.getElementById('boxRisultati').innerHTML = `
            <div style="display:flex; justify-content:space-between; flex-wrap:wrap;">
                <div><h2 style="color:var(--primary); margin:0;">€ ${totIvato.toLocaleString('it-IT')}</h2><p>Investimento Totale</p></div>
                <div style="text-align:right;"><p>Rientro stimato: <strong>${roi.toFixed(1)} anni</strong></p></div>
            </div>`;
        document.getElementById('riepilogo').style.display = 'block';

        updateChart(totIvato, rispAnn, detrAnn);
        return { totIvato, kw, tipo, roi, rispAnn, detrAnn, nMod: Math.ceil(kw*1000/400) };
    }

    function updateChart(tot, risp, detr) {
        const ctg = document.getElementById('roiChart').getContext('2d');
        if(myChart) myChart.destroy();
        myChart = new Chart(ctg, {
            type: 'line',
            data: {
                labels: [0,5,10,15,20],
                datasets: [
                    { label: 'Costo', data: Array(5).fill(tot), borderColor: '#e74c3c', borderDash:[5,5] },
                    { label: 'Rientro', data: [0,5,10,15,20].map(a => (risp*a) + (a<=10?detr*a:detr*10)), borderColor: '#27ae60', fill:true, backgroundColor: 'rgba(39,174,96,0.1)' }
                ]
            },
            options: { maintainAspectRatio: false }
        });
    }

    // --- ARCHIVIO E CSV ---
    function salvaInArchivio() {
        const p = {
            id: Date.now(),
            cliente: document.getElementById('cliente').value || "


