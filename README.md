<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SALAHELDIN DASHBOARD</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
:root {
    --bg:#0d1117; --card:#161b22; --blue:#58a6ff; --green:#2ea043; --red:#da3633; --text:#c9d1d9; --border:#30363d;
}
body{margin:0;font-family:sans-serif;background:var(--bg);color:var(--text);}
.header{background:var(--card);padding:15px;display:flex;justify-content:space-between;align-items:center;border-bottom:2px solid var(--blue);}
.header h1{margin:0;font-size:20px;color:var(--blue);}
.menu-btn{font-size:24px;cursor:pointer;}
.container{padding:15px;max-width:600px;margin:auto;}
.dashboard-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:15px;}
.stat-card{background:var(--card);padding:10px;border-radius:10px;text-align:center;border:1px solid var(--border);}
.chart-container,.form-card,.table-container{background:var(--card);padding:10px;border-radius:10px;margin-bottom:15px;border:1px solid var(--border);}
input,select,textarea{width:100%;padding:8px;margin:5px 0;border-radius:5px;border:1px solid var(--border);background:var(--bg);color:white;}
button{width:100%;padding:10px;background:var(--blue);color:var(--bg);border:none;border-radius:5px;font-weight:bold;cursor:pointer;margin-top:5px;}
table{width:100%;border-collapse:collapse;font-size:13px;}
th,td{padding:8px;text-align:center;border-bottom:1px solid var(--border);}
th{background:#21262d;color:#8b949e;}
.profit{color:var(--green);font-weight:bold;}
.loss{color:var(--red);font-weight:bold;}
.note-cell{font-size:11px;color:#8b949e;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
.delete-btn{background:none;color:var(--red);border:1px solid var(--red);padding:5px 10px;font-size:11px;width:auto;margin-top:10px;}
.menu-content{display:none;flex-direction:column;gap:5px;margin-top:10px;}
</style>
</head>
<body>

<div class="header">
    <h1>SALAHELDIN DASHBOARD 🚀</h1>
    <div class="menu-btn" onclick="toggleMenu()">☰</div>
</div>
<div class="container">
    <div id="menu" class="menu-content">
        <button onclick="scrollToSection('dashboard')">📊 الإحصائيات</button>
        <button onclick="scrollToSection('form')">📝 إضافة صفقة</button>
        <button onclick="scrollToSection('table')">📋 جدول الصفقات</button>
        <button class="delete-btn" onclick="clearData()">🗑️ مسح جميع البيانات</button>
    </div>

    <div id="dashboard" class="dashboard-grid">
        <div class="stat-card"><span>عدد الصفقات</span><b id="count">0</b></div>
        <div class="stat-card"><span>نسبة النجاح</span><b id="winRate" style="color:var(--green)">0%</b></div>
        <div class="stat-card"><span>صافي الربح</span><b id="netPnl">$0.00</b></div>
        <div class="stat-card"><span>عامل الربح (PF)</span><b id="pf">0.00</b></div>
    </div>

    <div class="chart-container">
        <canvas id="equityChart"></canvas>
    </div>

    <div id="form" class="form-card">
        <h3>📝 تدوين صفقة جديدة</h3>
        <input type="text" id="asset" placeholder="اسم الأصل">
        <select id="type"><option value="buy">شراء</option><option value="sell">بيع</option></select>
        <div style="display:flex;gap:5px;">
            <input type="number" id="entry" placeholder="سعر الدخول">
            <input type="number" id="exit" placeholder="سعر الخروج">
        </div>
        <input type="number" id="risk" placeholder="المخاطرة بالدولار">
        <textarea id="notes" placeholder="ملاحظاتك"></textarea>
        <button onclick="saveTrade()">حفظ وتحليل البيانات</button>
    </div>

    <div id="table" class="table-container">
        <table>
            <thead>
                <tr><th>الأصل</th><th>R:R</th><th>الربح/الخسارة</th><th>ملاحظات</th></tr>
            </thead>
            <tbody id="tradeTableBody"></tbody>
        </table>
    </div>
</div>

<script>
let trades = JSON.parse(localStorage.getItem('salaheldin_trades'))||[]; let myChart;

function toggleMenu(){const m=document.getElementById('menu');m.style.display=(m.style.display==='flex')?'none':'flex';}
function scrollToSection(id){document.getElementById(id).scrollIntoView({behavior:'smooth'});}

function saveTrade(){
    const asset=document.getElementById('asset').value;
    const type=document.getElementById('type').value;
    const entry=parseFloat(document.getElementById('entry').value);
    const exit=parseFloat(document.getElementById('exit').value);
    const risk=parseFloat(document.getElementById('risk').value);
    const notes=document.getElementById('notes').value||"لا توجد ملاحظات";

    if(!asset||!entry||!exit||!risk){alert("أكمل جميع البيانات");return;}

    let finalPnl=(type==='buy'?(exit-entry):(entry-exit))*(risk/entry);
    let rr=(finalPnl/risk).toFixed(2);

    trades.push({asset,type,finalPnl,rr,notes});
    localStorage.setItem('salaheldin_trades',JSON.stringify(trades));

    document.getElementById('asset').value=''; document.getElementById('entry').value=''; document.getElementById('exit').value=''; document.getElementById('risk').value=''; document.getElementById('notes').value='';
    updateUI();
}

function updateUI(){
    const tbody=document.getElementById('tradeTableBody'); tbody.innerHTML='';
    let totalPnl=0,wins=0,grossWin=0,grossLoss=0,equityData=[0];
    [...trades].reverse().forEach(t=>{
        tbody.innerHTML+=`<tr><td><b>${t.asset}</b></td><td>${t.rr}</td><td class="${t.finalPnl>=0?'profit':'loss'}">${t.finalPnl.toFixed(2)}$</td><td class="note-cell">${t.notes}</td></tr>`;
    });
    trades.forEach(t=>{
        totalPnl+=t.finalPnl; equityData.push(totalPnl);
        if(t.finalPnl>0){wins++;grossWin+=t.finalPnl;}else{grossLoss+=Math.abs(t.finalPnl);}
    });
    document.getElementById('count').innerText=trades.length;
    document.getElementById('winRate').innerText=trades.length?((wins/trades.length)*100).toFixed(1)+'%':'0%';
    document.getElementById('netPnl').innerText='$'+totalPnl.toFixed(2);
    document.getElementById('pf').innerText=grossLoss>0?(grossWin/grossLoss).toFixed(2):grossWin.toFixed(1);
    renderChart(equityData);
}

function renderChart(data){
    const ctx=document.getElementById('equityChart').getContext('2d');
    if(myChart)myChart.destroy();
    myChart=new Chart(ctx,{type:'line',data:{labels:data.map((_,i)=>i),datasets:[{label:'نمو المحفظة',data:data,borderColor:'#58a6ff',backgroundColor:'rgba(88,166,255,0.1)',fill:true,tension:0.3}]},options:{responsive:true,plugins:{legend:{display:false}},scales:{x:{display:false},y:{grid:{color:'#30363d'}}}}});
}

function clearData(){if(confirm("هل أنت متأكد؟")){localStorage.removeItem('salaheldin_trades');trades=[];updateUI();}}
updateUI();
</script>

</body>
</html>
```