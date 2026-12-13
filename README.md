<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Einstein’ın Defteri: Keşifler ve İcatlar</title>
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@600&family=Literata:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{--paper:#e8edf4;--ink:#14284b;--board:#102a4c;--amber:#f2b134}
*{box-sizing:border-box}
body{margin:0;background:var(--paper);color:var(--ink);font:17px/1.65 Literata,Georgia,serif}
main{max-width:1100px;margin:auto;padding:24px 16px;display:grid;gap:24px;grid-template-columns:minmax(0,2fr) minmax(0,1fr)}
header{grid-column:1/-1}
h1{font:600 clamp(3rem,9vw,6rem)/1 Caveat,cursive;margin:0}
h2{margin:14px 0 4px;line-height:1.3}
.player{position:sticky;top:0;align-self:start;background:var(--paper);padding-top:8px}
canvas{width:100%;aspect-ratio:16/9;background:var(--board);border:8px solid var(--ink);border-radius:6px;display:block}
.bar{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
button{font:inherit;cursor:pointer;color:var(--ink);background:transparent;border:2px solid var(--ink);border-radius:6px;padding:6px 14px}
button:focus-visible{outline:3px solid var(--amber)}
input{flex:1;min-width:120px;accent-color:var(--ink)}
#list button{display:block;width:100%;text-align:left;border:0;border-bottom:1px solid #9fb0c8;border-radius:0;padding:10px 6px}
#list button[aria-current=true]{background:var(--ink);color:#fff}
@media(max-width:760px){main{grid-template-columns:1fr}.player{z-index:1}}

:root{--paper:#0b1630;--ink:#eef3ff}
body{background:radial-gradient(#ffffff55 1px,transparent 1.5px) 0 0/47px 47px,var(--paper)}
header{text-align:center;padding:24px 0}
h1{color:var(--amber);text-shadow:0 0 30px #f2b13488}
canvas{border-color:#35528c;box-shadow:0 0 40px #4f8cff55}
#list button{color:var(--ink);border:1px solid #35528c;border-radius:10px;margin-bottom:8px;background:#132448}
#list button:hover{border-color:var(--amber)}
#list button[aria-current=true]{background:var(--amber);color:#0b1630}
#lab{grid-column:1/-1;text-align:center;border-top:2px solid #35528c;padding-top:12px}
#lab input{width:min(100%,500px)}
#out{font:600 2rem/1.4 Caveat,cursive;color:var(--amber)}
#quiz{grid-column:1/-1;text-align:center;border-top:2px solid #35528c;padding-top:12px}
#opts button{color:var(--ink);border-color:#35528c;margin:5px}
#opts button.ok{background:#1f7a4d}#opts button.no{background:#a23b3b}
#test{width:100%;height:100%;max-width:100%;max-height:100%;margin:0;border:0;padding:20px;background:#0b1630;color:var(--ink);text-align:center}
#name{font:inherit;padding:8px;margin:4px;max-width:100%}
#start button{color:var(--ink);border-color:var(--amber)}
#close,#go,#open{color:var(--ink);border-color:var(--amber)}
table{margin:auto;border-collapse:collapse;width:min(100%,520px)}
th,td{border-bottom:1px solid #35528c;padding:6px}
#life{grid-column:1/-1}
#life h2{text-align:center}
#life ol{list-style:none;max-width:600px;margin:auto;padding:0;border-left:3px solid var(--amber)}
#life li{padding:8px 0 8px 18px}
#life b{color:var(--amber);margin-right:8px}
.player{grid-column:1/-1;position:static;width:min(100%,760px);justify-self:center}
#menu{width:min(94%,560px);max-height:85vh;background:#0b1630;color:var(--ink);border:2px solid var(--amber);border-radius:10px}
#shut{color:var(--ink);border-color:var(--amber)}
#trip{color:var(--ink);border-color:var(--amber)}
#time{width:100%;height:100%;max-width:100%;max-height:100%;margin:0;border:0;padding:20px;background:#0b1630;color:var(--ink);text-align:center}
#back{color:var(--ink);border-color:var(--amber)}
#v{width:min(100%,500px)}
.clocks{display:flex;justify-content:center;gap:40px;margin:20px}
.clocks i{display:block;width:100px;height:100px;border:4px solid var(--amber);border-radius:50%;position:relative;margin-bottom:8px}
.clocks i::after{content:"";position:absolute;left:44px;top:6px;width:4px;height:40px;background:#fff;transform-origin:bottom;animation:spin var(--s,2s) linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
@media(prefers-reduced-motion:reduce){.clocks i::after{animation:none}}
#res{font:600 2rem/1.4 Caveat,cursive;color:var(--amber)}
.screen{width:100%;height:100%;max-width:100%;max-height:100%;margin:0;border:0;padding:20px;background:#0b1630;color:var(--ink);text-align:center}
.exp,.x{color:var(--ink);border-color:var(--amber);margin:4px}
.screen input{width:min(100%,500px)}
.big{font:600 1.8rem/1.4 Caveat,cursive;color:var(--amber)}
.x2{color:var(--ink);border-color:var(--amber)}
#planets{white-space:pre-line}
#cards{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;max-width:480px;margin:12px auto}
#cards button{color:var(--ink);border-color:var(--amber);min-height:80px;padding:4px;font-size:15px;overflow-wrap:anywhere}
#cards{grid-template-columns:repeat(4,1fr)}
#cards button{background:linear-gradient(145deg,#1d3a72,#132448);min-height:90px;font-size:14px;transition:transform .15s}
#cards button:active{transform:scale(.93)}
#cards button.up{background:var(--amber);color:#0b1630;font-weight:700;font-size:15px;animation:flip .35s}
#cards button.tam{background:#22e07a;color:#062414;border:5px solid #fff;box-shadow:0 0 18px 4px #22e07a;position:relative}
#cards button.tam::after{content:"✓";position:absolute;top:0;right:6px;font-size:22px}
@keyframes flip{from{transform:rotateY(90deg)}}
@media(prefers-reduced-motion:reduce){#cards button{animation:none!important;transition:none}}
#ev button{display:block;width:min(100%,480px);margin:8px auto;color:var(--ink);border-color:var(--amber)}
#ev button:disabled{background:#1f7a4d}
#actlist button,#gamelist button{display:block;width:min(100%,420px);margin:10px auto;color:var(--ink);border-color:var(--amber);background:#132448;padding:12px}
#actb,#gameb{font-size:1.2rem;margin:4px}
#area{position:relative;height:45vh;max-width:600px;margin:auto;border:2px solid #35528c;border-radius:10px;overflow:hidden}
#area button{position:absolute;width:64px;height:64px;padding:0;border:0;font-size:40px}
#area button[hidden]{display:none}
#pad{width:220px;height:220px;border-radius:50%;background:#a23b3b;color:#fff;border:6px solid #fff;font-size:1.3rem}
#pads{display:grid;grid-template-columns:1fr 1fr;gap:12px;max-width:320px;margin:12px auto}
#pads button{font-size:60px;height:120px;border-color:#35528c}
#pads button.lit{background:#fff;box-shadow:0 0 30px 8px #fff}
</style>
</head>
<body>
<main>
<header>
<h1>Einstein’ın Defteri</h1>
<p>Albert Einstein’ın (1879–1955) başlıca keşifleri, kuramları ve icatları, kısa animasyonlu anlatımlarla. Bir konu seç ve oynat.</p>
<button id="actb" class="x2">🧪 Etkinlikler</button>
<button id="gameb" class="x2">🎮 Oyunlar</button>
</header>
<section class="player">
<canvas id="c" width="960" height="540" aria-label="Animasyonlu anlatım"></canvas>
<div class="bar">
<button id="play">Oynat</button>
<button id="konu">📚 Konular</button>
<button id="next">Sonraki konu</button>
<button id="voice" aria-pressed="true">Sesli anlatımı kapat</button>
<input id="seek" type="range" min="0" max="18" step="0.1" value="0" aria-label="İlerleme">
</div>
<h2 id="title"></h2>
<p id="text" aria-live="polite"></p>
</section>
<dialog id="menu" aria-label="Konular">
<button id="shut">✕ Kapat</button>
<h2>Konular</h2>
<nav id="list"></nav>
</dialog>
<section id="life">
<h2>Einstein’ın hayatı</h2>
<ol><li><b>1879</b> Almanya’nın Ulm şehrinde doğdu.</li><li><b>1896</b> Zürih’teki Federal Politeknik’e girdi.</li><li><b>1902</b> Bern Patent Ofisi’nde çalışmaya başladı.</li><li><b>1905</b> Mucize yılı: ışık, atomlar, görelilik ve E = mc².</li><li><b>1915</b> Genel görelilik kuramını tamamladı.</li><li><b>1919</b> Güneş tutulması gözlemiyle dünyaca ünlü oldu.</li><li><b>1922</b> 1921 Nobel Fizik Ödülü kendisine verildi.</li><li><b>1933</b> Almanya’dan ayrılıp ABD’ye yerleşti.</li><li><b>1940</b> ABD vatandaşı oldu.</li><li><b>1955</b> Princeton’da hayatını kaybetti.</li></ol>
</section>
<section id="lab">
<h2>Sen dene: E = mc²</h2>
<p>Bir miktar kütlenin tamamı enerjiye dönüşseydi ne olurdu?</p>
<input id="g" type="range" min="1" max="1000" value="1" aria-label="Kütle (gram)">
<p id="out" aria-live="polite"></p>
</section>

<dialog id="test" aria-label="Test">
<button id="close">✕ Kapat</button>
<form id="start">
<h2>Einstein testi</h2>
<p><label for="name">Adını yaz:</label></p>
<input id="name" maxlength="20" required autocomplete="off">
<button>Testi başlat</button>
</form>
<div id="play6" hidden>
<p id="q" aria-live="polite"></p>
<div id="opts"></div>
<button id="go" type="button" hidden></button>
</div>
<h2>Puan tablosu</h2>
<table><thead><tr><th>Sıra</th><th>İsim</th><th>Toplam puan</th><th>Test sayısı</th></tr></thead><tbody id="board"></tbody></table>
</dialog>
<dialog id="time" aria-label="Zaman yolculuğu deneyi">
<button id="back">✕ Kapat</button>
<h2>Zaman yolculuğu deneyi</h2>
<p>Uzay gemisinin hızını seç. Gemide 10 yıl geçirirsen Dünya’da kaç yıl geçer?</p>
<div class="clocks"><div><i id="c1"></i>Dünya</div><div><i id="c2"></i>Gemi</div></div>
<label for="v">Işık hızının yüzdesi</label><br>
<input id="v" type="range" min="0" max="99.9" step="0.1" value="50">
<p id="res" aria-live="polite"></p>
</dialog>
<dialog id="foto" class="screen" aria-label="Fotoelektrik deneyi">
<button class="x">✕ Kapat</button>
<h2>Fotoelektrik deneyi</h2>
<p>Sodyum metaline ışık tut. Hangi ışık elektron koparıyor?</p>
<p><label>Dalga boyu (nm)<br><input id="wl" type="range" min="200" max="700" value="650"></label></p>
<p><label>Işık şiddeti<br><input id="it" type="range" min="1" max="10" value="5"></label></p>
<p id="fr" class="big" aria-live="polite"></p>
</dialog>
<dialog id="lens" class="screen" aria-label="Işığı bükme deneyi">
<button class="x">✕ Kapat</button>
<h2>Işığı bükme deneyi</h2>
<p>Cismin kütlesini artır ve yıldız ışığının yolunu izle. Çizim anlaşılsın diye abartılıdır.</p>
<svg viewBox="0 0 400 200" width="100%" style="max-width:600px" role="img" aria-label="Kütlenin yanından geçen ışık"><text x="5" y="55" font-size="24">⭐</text><path id="ray" fill="none" stroke="#f2b134" stroke-width="3"/><circle id="sun" cx="200" cy="130" fill="#7fd1ff"/></svg>
<p><label>Kütle<br><input id="ms" type="range" min="0" max="100" value="20"></label></p>
</dialog>
<dialog id="info" class="screen" aria-label="İlginç bilgiler">
<button class="x">✕ Kapat</button>
<h2>Biliyor muydun?</h2>
<p id="fact" class="big" aria-live="polite">Einstein keman çalmayı çok severdi.</p>
<button id="more" class="x2">Başka bir bilgi</button>
</dialog>
<dialog id="grav" class="screen" aria-label="Gezegenlerde ağırlık">
<button class="x">✕ Kapat</button>
<h2>Bir cisim başka yerlerde ne kadar ağır gelir?</h2>
<p><label>Cismin Dünya’daki ağırlığı: <b id="kgv"></b><br><input id="kg" type="range" min="1" max="100" value="10"></label></p>
<p id="planets" class="big" aria-live="polite"></p>
</dialog>
<dialog id="iq" class="screen" aria-label="IQ tarzı test">
<button class="x">✕ Kapat</button>
<h2>IQ tarzı bulmaca testi</h2>
<p>Eğlence amaçlıdır, gerçek bir IQ ölçümü değildir.</p>
<p id="iqq" class="big" aria-live="polite">15 rastgele soru seni bekliyor.</p>
<div id="iqo"></div>
<button id="iqs" class="x2">Başla</button>
</dialog>
<dialog id="mem" class="screen" aria-label="Eşleştirme oyunu">
<button class="x">✕ Kapat</button>
<h2>Keşfi simgesiyle eşleştir</h2>
<p id="ms2" aria-live="polite"></p>
<div id="cards"></div>
<button id="again" class="x2">Yeniden karıştır</button>
</dialog>
<dialog id="dy" class="screen" aria-label="Doğru mu yanlış mı">
<button class="x">✕ Kapat</button>
<h2>Doğru mu, yanlış mı?</h2>
<p id="dyq" class="big"></p>
<button id="yes" class="x2">Doğru</button> <button id="nope" class="x2">Yanlış</button>
<p id="dyr" aria-live="polite"></p>
</dialog>
<dialog id="sira" class="screen" aria-label="Olayları sırala">
<button class="x">✕ Kapat</button>
<h2>En eskisinden başlayarak dokun</h2>
<div id="ev"></div>
<p id="evr" aria-live="polite"></p>
<button id="evn" class="x2">Yeniden karıştır</button>
</dialog>
<dialog id="acts" class="screen" aria-label="Etkinlikler">
<button class="x">✕ Kapat</button>
<h2>Etkinlikler</h2>
<div id="actlist">
<button id="open">🧠 Einstein testi ve puan tablosu</button>
<button id="trip">🚀 Zaman yolculuğu deneyi</button>
<button class="exp" data-d="foto">💡 Fotoelektrik deneyi</button>
<button class="exp" data-d="lens">🪐 Işığı bükme deneyi</button>
<button class="exp" data-d="info">🎲 İlginç bilgiler</button>
<button class="exp" data-d="grav">⚖️ Gezegenlerde ağırlık</button>
<button class="exp" data-d="iq">🧩 IQ tarzı test</button>
</div>
</dialog>
<dialog id="catch" class="screen" aria-label="Foton yakala">
<button class="x">✕ Kapat</button>
<h2>Foton yakala</h2>
<p>💡 foton 1 puan kazandırır. 🕳️ kara deliğe dokunursan 3 puan gider.</p>
<p id="cs" class="big" aria-live="polite"></p>
<div id="area"><button id="ph" hidden></button><button id="bh" hidden>🕳️</button></div>
<button id="cgo" class="x2">Başla</button>
</dialog>
<dialog id="ref" class="screen" aria-label="Refleks yarışı">
<button class="x">✕ Kapat</button>
<h2>Refleks yarışı</h2>
<p>Daireye dokun, bekle, yeşil olunca hemen tekrar dokun.</p>
<button id="pad">Başla</button>
</dialog>
<dialog id="rock" class="screen" aria-label="Göktaşından kaç">
<button class="x">✕ Kapat</button>
<h2>Göktaşından kaç</h2>
<p id="rs" aria-live="polite">Parmağını sağa sola sürükle.</p>
<canvas id="rc" width="360" height="480" style="max-width:340px;margin:auto;touch-action:none"></canvas>
<button id="rgo" class="x2">Başla</button>
</dialog>
<dialog id="simon" class="screen" aria-label="Işık sırasını hatırla">
<button class="x">✕ Kapat</button>
<h2>Işık sırasını hatırla</h2>
<p id="ss" class="big" aria-live="polite">Yanan renkleri aynı sırayla dokun.</p>
<div id="pads"><button aria-label="Kırmızı">🔴</button><button aria-label="Mavi">🔵</button><button aria-label="Yeşil">🟢</button><button aria-label="Sarı">🟡</button></div>
<button id="sgo" class="x2">Başla</button>
</dialog>
<dialog id="games" class="screen" aria-label="Oyunlar">
<button class="x">✕ Kapat</button>
<h2>Oyunlar</h2>
<div id="gamelist">
<button class="exp" data-d="rock">🚀 Göktaşından kaç</button>
<button class="exp" data-d="simon">🌈 Işık sırasını hatırla</button>
<button class="exp" data-d="catch">💡 Foton yakala</button>
<button class="exp" data-d="ref">⚡ Refleks yarışı</button>
<button class="exp" data-d="mem">🃏 Eşleştirme oyunu</button>
<button class="exp" data-d="dy">✅ Doğru mu, yanlış mı?</button>
<button class="exp" data-d="sira">⏳ Olayları sırala</button>
</div>
</dialog>
</main>
<script>
// [yıl, başlık, sahne, 3 anlatım cümlesi, formül]
const T=[
[1905,"Fotoelektrik etki","photo",["Işık bir metale çarptığında elektron koparabilir.","Einstein, ışığın foton denen enerji paketlerinden oluştuğunu öne sürdü.","Bu açıklama ona 1921 Nobel Fizik Ödülü’nü kazandırdı."],"E = h·f"],
[1905,"Brown hareketi","brown",["Sudaki küçük tanecikler rastgele titreşir.","Einstein bunun sebebinin görünmeyen moleküllerin çarpmaları olduğunu hesapladı.","Bu, atomların varlığına güçlü bir kanıt oldu."],""],
[1905,"Özel görelilik","train",["Işığın boşluktaki hızı her gözlemci için aynıdır.","Bu yüzden hızla hareket eden bir saat, duran gözlemciye göre yavaş işler.","Zaman ve uzunluk, gözlemciye göre değişir."],"t' = t / √(1 − v²/c²)"],
[1905,"Kütle-enerji eşdeğerliği","energy",["Kütle ve enerji aynı şeyin iki yüzüdür.","Çok küçük bir kütle, muazzam bir enerjiye karşılık gelir.","Güneş’in parlaması bu ilkeyle açıklanır."],"E = mc²"],
[1907,"Katıların öz ısısı","lattice",["Katılardaki atomlar yerlerinde titreşir.","Einstein bu titreşimlerin enerjisinin paketler hâlinde olduğunu varsaydı.","Böylece soğukta öz ısının neden düştüğünü açıkladı."],""],
[1908,"Maschinchen: küçük makine","gear",["Einstein çok küçük elektrik gerilimlerini ölçmek istiyordu.","Habicht kardeşlerle yükü çoğaltan hassas bir cihaz geliştirdi.","Adı Almanca “küçük makine” anlamına gelir."],""],
[1910,"Gökyüzü ve kritik opalışma","brown",["Kritik noktadaki bir akışkan süt gibi bulanıklaşır.","Einstein bunu yoğunluktaki küçük dalgalanmaların ışığı saçmasıyla açıkladı.","Aynı fikir gökyüzünün maviliğiyle de bağlantılıdır."],""],
[1915,"Einstein–de Haas deneyi","gear",["Asılı bir demir çubuk mıknatıslanınca hafifçe döner.","Einstein ve de Haas bu dönmeyi deneyle gösterdi.","Mıknatıslığın elektronların açısal momentumuyla ilgisi ortaya kondu."],""],
[1915,"Genel görelilik","gravity",["Kütle, uzay-zamanı büker.","Cisimler ve ışık bu eğri yapıyı izler; buna kütle çekimi deriz.","1919 Güneş tutulması gözlemleri ışığın büküldüğünü doğruladı."],"Gμν + Λgμν = (8πG/c⁴) Tμν"],
[1916,"Kütle çekim dalgaları","wave",["Hızlanan dev kütleler uzay-zamanda dalgalar yaratır.","Einstein bu dalgaları 1916’da öngördü.","LIGO onları 2015’te ilk kez doğrudan algıladı."],""],
[1917,"Uyarılmış ışıma","laser",["Uyarılmış bir atoma foton çarparsa atom ikinci bir foton yayar.","İki foton aynı yönde ve uyumlu ilerler.","Lazerin temelindeki ilke budur."],""],
[1917,"Kozmoloji ve Λ","space",["Einstein denklemlerini tüm evrene uyguladı.","Durağan bir evren için kozmolojik sabiti ekledi.","Bugün bu sabit, evrenin hızlanan genişlemesini anlatmakta kullanılıyor."],"Λ"],
[1925,"Bose–Einstein yoğuşması","bec",["Bazı parçacıklar aşırı soğukta aynı kuantum durumunda toplanır.","Einstein bunu Bose’un çalışmasından yola çıkarak öngördü.","Bu madde hâli 1995’te laboratuvarda üretildi."],""],
[1930,"Einstein–Szilard buzdolabı","fridge",["Einstein ve Leo Szilard hareketli parçasız bir buzdolabı tasarladı.","Sistem elektrikli kompresör yerine ısı kaynağıyla çalışıyordu.","1930’da ABD patentini aldılar."],""],
[1934,"İşitme cihazı","wave",["Einstein, Rudolf Goldschmidt ile bir işitme cihazı düzeni tasarladı.","Fikir, elektrik sinyalini titreşime çevirmeye dayanıyordu.","Tasarım için Almanya’da patent alındı."],""],
[1935,"Kuantum dolanıklık (EPR)","pair",["Einstein, Podolsky ve Rosen bir düşünce deneyi önerdi.","Amaçları kuantum kuramının eksik olduğunu göstermekti.","Sonraki deneyler dolanıklığın gerçek olduğunu gösterdi."],""],
[1936,"Kendini ayarlayan kamera","camera",["Einstein ve Gustav Bucky ışığa göre ayarlanan bir kamera tasarladı.","Bir fotosel ortamdaki ışığı algılıyordu.","Cihaz pozlamayı buna göre düzenliyordu."],""],
[1936,"Bluz tasarımı","shirt",["Einstein’ın bir giysi tasarım patenti de vardır.","Yanlardaki açıklıklar aynı zamanda kol deliği olarak kullanılıyordu.","Fizik dışındaki en şaşırtıcı çalışmalarından biridir."],""],
[1950,"Birleşik alan kuramı","space",["Einstein kütle çekimi ile elektromanyetizmayı birleştirmek istedi.","Ömrünün son yıllarına kadar bunun üzerinde çalıştı.","Kuramı tamamlayamadı; bu arayış bugün de sürüyor."],"?"]
];
const $=id=>document.getElementById(id),x=$('c').getContext('2d');
let i=0,t=0,on=false,voice=true,said=-1,last=0;
const dot=(a,b,r,c='#f2b134')=>{x.fillStyle=c;x.beginPath();x.arc(a,b,r,0,7);x.fill()};
const line=(p,c='#f2f5f9',w=4)=>{x.strokeStyle=c;x.lineWidth=w;x.beginPath();p.forEach((q,k)=>k?x.lineTo(...q):x.moveTo(...q));x.stroke()};
const box=(a,b,w,h)=>line([[a,b],[a+w,b],[a+w,b+h],[a,b+h],[a,b]]);
const txt=(s,a,b,n=30)=>{x.fillStyle='#f2f5f9';x.font=n+'px Literata,serif';x.textAlign='center';x.fillText(s,a,b)};
const wave=(a,b,y,amp,c)=>{const p=[];for(let k=a;k<=b;k+=5)p.push([k,y+Math.sin(k/22-t*6)*amp]);line(p,c)};
const S={
photo(){box(180,390,600,50);txt("metal",480,425);for(let k=0;k<5;k++){const u=(t/2+k/5)%1;dot(150+u*330,60+u*330,9);if(u>.5)dot(480+(u-.5)*500,390-(u-.5)*500,7,'#7fd1ff')}},
brown(){for(let k=0;k<60;k++)dot((k*157+Math.sin(t*3+k)*40+960)%960,(k*89+Math.cos(t*4+k*2)*40+440)%440,6,'#7fd1ff');dot(480+Math.sin(t*2.3)*60+Math.sin(t*7)*15,230+Math.cos(t*3.1)*50,30)},
train(){const a=100+(t*130)%500;box(a,200,280,140);dot(a+60,355,18);dot(a+220,355,18);const y=220+Math.abs((t*150)%200-100);dot(a+140,y,10);line([[60,378],[900,378]]);txt("Yerdeki saat: "+t.toFixed(1),240,80);txt("Tren
