<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>MAP PANIKI BAWAH</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Poppins:wght@300;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/>

<style>
html,body{
    margin:0;
    height:100%;
    font-family:'Poppins',sans-serif;
    background:#fff0f5;
}

/* HEADER */
.header{
    text-align:center;
    padding:18px;
    background:linear-gradient(135deg,#ffb6c1,#ffd6e7);
    box-shadow:0 0 20px rgba(255,105,180,0.4);
}

.header h1{
    margin:0;
    font-family:'Playfair Display',serif;
    color:#b30059;
    text-shadow:0 0 10px rgba(255,105,180,0.6);
}

.header span{
    font-size:15px;
    color:#800040;
}

/* LAYOUT */
.layout{
    display:grid;
    grid-template-columns:1fr 2fr; /* KIRI (info) - KANAN (map) */
    gap:15px;
    padding:15px;
}

/* MAP */
#map{
    height:calc(100vh - 120px);
    border-radius:20px;
    border:3px solid #ff69b4;
    box-shadow:0 0 25px rgba(255,105,180,0.5);
}

/* SIDE */
.side{
    display:flex;
    flex-direction:column;
    gap:12px;
}

.card{
    padding:15px;
    border-radius:15px;
    background:rgba(255,255,255,0.85);
    border:1px solid rgba(255,105,180,0.3);
    box-shadow:0 0 12px rgba(255,105,180,0.2);
}

.card h3{
    margin:0 0 8px;
    color:#cc0066;
}

.card p, .card li{
    font-size:13px;
    line-height:1.6;
}

/* IDENTITAS */
.identitas{
    border:2px solid #ff69b4;
    border-radius:12px;
    padding:10px;
    background:#fff;
    box-shadow:0 0 10px rgba(255,105,180,0.3);
}

/* FOOTER */
.footer{
    text-align:center;
    font-size:12px;
    padding:10px;
}

/* POPUP */
.popup-title{
    font-weight:bold;
    color:#cc0066;
}
</style>
</head>

<body>

<div class="header">
    <h1>PEMETAAN WILAYAH PANIKI BAWAH</h1>
    <span>Kecamatan Mapanget • Kota Manado</span>
</div>

<div class="layout">

<!-- KIRI -->
<div class="side">

<div class="card">
<h3>📌 Penjelasan Singkat</h3>
<p>
Paniki Bawah merupakan wilayah berkembang di Kecamatan Mapanget yang memiliki
kombinasi pemukiman padat, pusat aktivitas, serta lahan yang sedang dikembangkan.
Perubahan penggunaan lahan menyebabkan beberapa area memiliki potensi kerawanan
bencana seperti banjir dan longsor.
</p>
</div>

<div class="card">
<h3>⚠️ Objek Pemetaan</h3>
<ul>
<li>Rawan Banjir (dataran rendah & drainase)</li>
<li>Rawan Longsor (lereng & timbunan)</li>
<li>Pemukiman Padat</li>
<li>Pusat Paniki Bawah (Jl. A.A. Maramis)</li>
</ul>
</div>

<div class="card identitas">
<h3>👩‍💻 Pembuat</h3>
<p>Nama: Larissa Hamzir</p>
<p>NIM: 241011060006</p>
<p>Sistem Informasi A</p>
</div>

</div>

<!-- KANAN -->
<div id="map"></div>

</div>

<div class="footer">
Web GIS Paniki Bawah • 2026
</div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>

var map = L.map('map').setView([1.52,124.90],13);

// BASEMAP
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(map);

// POPUP
function popup(title,desc){
    return "<div class='popup-title'>"+title+"</div>"+desc;
}

// LAYER
var banjir = L.layerGroup();
var longsor = L.layerGroup();
var pemukiman = L.layerGroup();
var pusat = L.layerGroup();

// DATA
L.circle([1.515,124.89],{
    radius:120,
    color:'red',
    fillOpacity:0.4
}).bindPopup(popup("Rawan Banjir","Area rendah dekat saluran air")).addTo(banjir);

L.circle([1.53,124.91],{
    radius:120,
    color:'orange',
    fillOpacity:0.4
}).bindPopup(popup("Rawan Longsor","Akibat penimbunan lahan")).addTo(longsor);

L.marker([1.518,124.90])
.bindPopup(popup("Pemukiman Padat","Dekat irigasi Paniki-Buha"))
.addTo(pemukiman);

L.marker([1.525,124.93])
.bindPopup(popup("Pusat Paniki Bawah","Jl. A.A. Maramis"))
.addTo(pusat);

// DEFAULT
banjir.addTo(map);
pemukiman.addTo(map);

// CONTROL
L.control.layers(null,{
"🔴 Rawan Banjir":banjir,
"🟠 Rawan Longsor":longsor,
"🏠 Pemukiman":pemukiman,
"📍 Pusat Paniki":pusat
},{collapsed:false}).addTo(map);

</script>

</body>
</html>[WEBNew.index.html](https://github.com/user-attachments/files/26943364/WEBNew.index.html)
