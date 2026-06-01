#     index.html  
  
<!DOCTYPE html>  
<html lang="tr">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>The Revolution Archive</title>  
  
<style>  
:root{  
  --bg:#070b0a;  
  --panel:#0d1714;  
  --panel2:#101f1a;  
  --green:#1fa26b;  
  --green2:#38e08f;  
  --teal:#12343b;  
  --gold:#bfa14a;  
  --text:#d7e1dd;  
  --muted:#8fa39b;  
  --red:#d94b3d;  
  --purple:#9b5cff;  
}  
  
*{  
  margin:0;  
  padding:0;  
  box-sizing:border-box;  
  font-family:Arial, Helvetica, sans-serif;  
}  
  
body{  
  background:  
    radial-gradient(circle at top, rgba(31,162,107,.15), transparent 35%),  
    linear-gradient(180deg,#07100d,#030504);  
  color:var(--text);  
  min-height:100vh;  
}  
  
body::before{  
  content:"";  
  position:fixed;  
  inset:0;  
  background:repeating-linear-gradient(  
    to bottom,  
    rgba(255,255,255,.03) 0px,  
    rgba(255,255,255,.03) 1px,  
    transparent 2px,  
    transparent 5px  
  );  
  pointer-events:none;  
  opacity:.18;  
  z-index:999;  
}  
  
a{  
  color:inherit;  
  text-decoration:none;  
}  
  
.wrapper{  
  width:95%;  
  max-width:1500px;  
  margin:auto;  
  padding:18px 0;  
}  
  
/* HEADER */  
  
.header{  
  display:flex;  
  align-items:center;  
  justify-content:space-between;  
  background:rgba(8,15,13,.92);  
  border:1px solid rgba(31,162,107,.35);  
  border-radius:10px;  
  padding:16px 24px;  
  box-shadow:0 0 25px rgba(31,162,107,.08);  
  position:sticky;  
  top:10px;  
  z-index:50;  
  backdrop-filter:blur(8px);  
}  
  
.logo-area{  
  display:flex;  
  align-items:center;  
  gap:14px;  
}  
  
.logo{  
  width:66px;  
  height:66px;  
  border-radius:50%;  
  border:2px solid var(--green);  
  display:grid;  
  place-items:center;  
  font-size:34px;  
  color:var(--green2);  
  box-shadow:0 0 22px rgba(31,162,107,.4);  
}  
  
.site-title h1{  
  font-family:Georgia, serif;  
  font-size:28px;  
  letter-spacing:2px;  
}  
  
.site-title p{  
  font-size:12px;  
  color:var(--muted);  
  margin-top:4px;  
  letter-spacing:1px;  
}  
  
.nav{  
  display:flex;  
  gap:20px;  
  font-size:14px;  
  color:var(--muted);  
}  
  
.nav a{  
  transition:.2s;  
}  
  
.nav a:hover{  
  color:var(--green2);  
}  
  
.auth{  
  display:flex;  
  gap:10px;  
}  
  
.btn{  
  border:1px solid rgba(31,162,107,.55);  
  background:rgba(31,162,107,.08);  
  color:var(--text);  
  padding:10px 16px;  
  border-radius:6px;  
  cursor:pointer;  
  transition:.2s;  
}  
  
.btn:hover{  
  background:var(--green);  
  color:#06100c;  
}  
  
.btn.fill{  
  background:var(--green);  
  color:#06100c;  
  font-weight:bold;  
}  
  
/* GRID */  
  
.layout{  
  display:grid;  
  grid-template-columns:270px 1fr 290px;  
  gap:18px;  
  margin-top:18px;  
}  
  
.panel{  
  background:rgba(12,23,20,.88);  
  border:1px solid rgba(31,162,107,.28);  
  border-radius:10px;  
  padding:16px;  
  box-shadow:0 0 20px rgba(0,0,0,.3);  
}  
  
.panel-title{  
  color:var(--green2);  
  font-size:15px;  
  letter-spacing:1px;  
  margin-bottom:14px;  
  border-bottom:1px solid rgba(31,162,107,.25);  
  padding-bottom:10px;  
}  
  
/* LEFT */  
  
.status-item,  
.quick-item,  
.rank-item{  
  display:flex;  
  align-items:center;  
  gap:10px;  
  color:var(--muted);  
  font-size:14px;  
  margin:12px 0;  
}  
  
.dot{  
  width:10px;  
  height:10px;  
  border-radius:50%;  
  background:var(--green2);  
  box-shadow:0 0 10px var(--green2);  
}  
  
.warning{  
  border-color:rgba(217,75,61,.45);  
  background:rgba(217,75,61,.06);  
}  
  
.warning strong{  
  color:var(--red);  
}  
  
.quote{  
  font-size:13px;  
  color:var(--muted);  
  line-height:1.6;  
  font-style:italic;  
}  
  
/* HERO */  
  
.hero{  
  min-height:260px;  
  border-radius:12px;  
  overflow:hidden;  
  border:1px solid rgba(31,162,107,.35);  
  background:  
    linear-gradient(90deg,rgba(4,10,8,.95),rgba(4,10,8,.35)),  
    url("https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=1400&q=80");  
  background-size:cover;  
  background-position:center;  
  position:relative;  
  padding:32px;  
  display:flex;  
  justify-content:space-between;  
  align-items:center;  
}  
  
.hero::after{  
  content:"";  
  position:absolute;  
  inset:0;  
  background:radial-gradient(circle at 70% 30%, rgba(31,162,107,.22), transparent 30%);  
}  
  
.hero-text,  
.hero-alert{  
  position:relative;  
  z-index:2;  
}  
  
.hero-text small{  
  color:var(--green2);  
  letter-spacing:2px;  
}  
  
.hero-text h2{  
  font-family:Georgia, serif;  
  font-size:44px;  
  margin:10px 0;  
}  
  
.hero-text p{  
  color:var(--green2);  
  font-size:21px;  
  letter-spacing:2px;  
}  
  
.hero-alert{  
  border:1px solid var(--red);  
  background:rgba(30,5,5,.75);  
  padding:18px;  
  width:260px;  
  color:#ff8b7f;  
}  
  
.hero-alert h3{  
  color:var(--red);  
  margin-bottom:8px;  
}  
  
.news-bar{  
  margin-top:12px;  
  background:rgba(13,23,20,.92);  
  border:1px solid rgba(31,162,107,.25);  
  border-radius:8px;  
  padding:12px 16px;  
  color:var(--muted);  
  font-size:14px;  
}  
  
/* CATEGORIES */  
  
.category-list{  
  margin-top:18px;  
}  
  
.category{  
  display:grid;  
  grid-template-columns:60px 1fr 130px 260px;  
  align-items:center;  
  gap:14px;  
  padding:16px;  
  border-bottom:1px solid rgba(31,162,107,.17);  
  transition:.2s;  
}  
  
.category:hover{  
  background:rgba(31,162,107,.07);  
}  
  
.cat-icon{  
  width:48px;  
  height:48px;  
  border:1px solid rgba(31,162,107,.5);  
  border-radius:8px;  
  display:grid;  
  place-items:center;  
  font-size:25px;  
  color:var(--green2);  
}  
  
.category h3{  
  font-size:20px;  
  margin-bottom:5px;  
}  
  
.category p{  
  color:var(--muted);  
  font-size:14px;  
  line-height:1.4;  
}  
  
.stats{  
  color:var(--muted);  
  font-size:13px;  
  line-height:1.7;  
}  
  
.last-topic{  
  font-size:13px;  
  color:var(--muted);  
}  
  
.last-topic strong{  
  color:var(--text);  
}  
  
.tag{  
  display:inline-block;  
  padding:4px 8px;  
  border-radius:4px;  
  font-size:11px;  
  margin-top:6px;  
  border:1px solid;  
}  
  
.low{color:var(--green2);border-color:var(--green);}  
.secret{color:var(--gold);border-color:var(--gold);}  
.forbidden{color:#ff8a3d;border-color:#ff8a3d;}  
.censored{color:var(--red);border-color:var(--red);}  
.god{color:var(--purple);border-color:var(--purple);}  
  
/* BOTTOM */  
  
.bottom-grid{  
  display:grid;  
  grid-template-columns:1fr 1.4fr;  
  gap:18px;  
  margin-top:18px;  
}  
  
.badges{  
  display:grid;  
  grid-template-columns:repeat(4,1fr);  
  gap:12px;  
}  
  
.badge{  
  text-align:center;  
  border:1px solid rgba(31,162,107,.3);  
  padding:12px;  
  border-radius:8px;  
  background:rgba(31,162,107,.04);  
}  
  
.badge span{  
  font-size:28px;  
}  
  
.badge p{  
  font-size:12px;  
  color:var(--muted);  
  margin-top:6px;  
}  
  
.topic{  
  display:flex;  
  justify-content:space-between;  
  gap:12px;  
  padding:12px 0;  
  border-bottom:1px solid rgba(31,162,107,.15);  
  font-size:14px;  
}  
  
.topic small{  
  color:var(--muted);  
}  
  
/* RIGHT */  
  
.threat li{  
  list-style:none;  
  padding:10px;  
  border-bottom:1px solid rgba(31,162,107,.14);  
  font-size:14px;  
}  
  
.file-card{  
  text-align:center;  
  border:1px solid rgba(191,161,74,.35);  
  background:rgba(191,161,74,.06);  
  padding:18px;  
  border-radius:8px;  
}  
  
.file-image{  
  width:100%;  
  height:150px;  
  background:  
    linear-gradient(rgba(0,0,0,.4),rgba(0,0,0,.7)),  
    url("https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=800&q=80");  
  background-size:cover;  
  background-position:center;  
  border-radius:6px;  
  margin-bottom:12px;  
}  
  
.file-card h3{  
  color:var(--gold);  
  margin-bottom:8px;  
}  
  
.audio{  
  height:80px;  
  border:1px solid rgba(31,162,107,.3);  
  border-radius:8px;  
  display:grid;  
  place-items:center;  
  color:var(--green2);  
  font-size:28px;  
  margin-bottom:10px;  
}  
  
.leader{  
  margin:12px 0;  
}  
  
.leader span{  
  display:flex;  
  justify-content:space-between;  
  font-size:13px;  
  color:var(--muted);  
}  
  
.bar{  
  height:6px;  
  background:#17231f;  
  border-radius:10px;  
  margin-top:6px;  
  overflow:hidden;  
}  
  
.bar div{  
  height:100%;  
  background:var(--green);  
}  
  
/* FOOTER */  
  
.footer{  
  margin-top:18px;  
  text-align:center;  
  color:var(--muted);  
  font-size:13px;  
  padding:16px;  
  border-top:1px solid rgba(31,162,107,.2);  
}  
  
/* MODAL */  
  
.modal{  
  position:fixed;  
  inset:0;  
  background:rgba(0,0,0,.75);  
  display:none;  
  align-items:center;  
  justify-content:center;  
  z-index:1000;  
}  
  
.modal.active{  
  display:flex;  
}  
  
.modal-box{  
  background:#0d1714;  
  border:1px solid var(--green);  
  border-radius:10px;  
  padding:24px;  
  width:90%;  
  max-width:420px;  
  box-shadow:0 0 40px rgba(31,162,107,.25);  
}  
  
.modal-box h2{  
  color:var(--green2);  
  margin-bottom:14px;  
}  
  
.modal-box input{  
  width:100%;  
  margin:8px 0;  
  padding:12px;  
  background:#06100c;  
  border:1px solid rgba(31,162,107,.35);  
  color:var(--text);  
  border-radius:6px;  
}  
  
.close{  
  margin-top:10px;  
  width:100%;  
}  
  
/* RESPONSIVE */  
  
@media(max-width:1100px){  
  .layout{  
    grid-template-columns:1fr;  
  }  
  
  .nav{  
    display:none;  
  }  
  
  .category{  
    grid-template-columns:50px 1fr;  
  }  
  
  .stats,.last-topic{  
    display:none;  
  }  
  
  .bottom-grid{  
    grid-template-columns:1fr;  
  }  
  
  .hero{  
    flex-direction:column;  
    align-items:flex-start;  
    gap:20px;  
  }  
  
  .hero-alert{  
    width:100%;  
  }  
}  
  
@media(max-width:600px){  
  .header{  
    flex-direction:column;  
    gap:14px;  
    text-align:center;  
  }  
  
  .hero-text h2{  
    font-size:32px;  
  }  
  
  .badges{  
    grid-template-columns:repeat(2,1fr);  
  }  
}  
</style>  
</head>  
  
<body>  
  
<div class="wrapper">  
  
  <header class="header">  
    <div class="logo-area">  
      <div class="logo">🌪</div>  
      <div class="site-title">  
        <h1>THE REVOLUTION ARCHIVE</h1>  
        <p>RÜZGAR YALNIZCA YAKLAŞAN FIRTINANIN HABERCİSİDİR.</p>  
      </div>  
    </div>  
  
    <nav class="nav">  
      <a href="#">Ana Sayfa</a>  
      <a href="#">Forumlar</a>  
      <a href="#">Arşiv</a>  
      <a href="#">İstihbarat</a>  
      <a href="#">Rütbeler</a>  
    </nav>  
  
    <div class="auth">  
      <button class="btn" onclick="openModal('login')">Giriş Yap</button>  
      <button class="btn fill" onclick="openModal('register')">Kayıt Ol</button>  
    </div>  
  </header>  
  
  <main class="layout">  
  
    <!-- SOL -->  
    <aside>  
      <section class="panel">  
        <h3 class="panel-title">AĞ DURUMU</h3>  
        <div class="status-item"><span class="dot"></span>Bağlantı Güvende</div>  
        <div class="status-item"><span class="dot"></span>Devrim Ağı Aktif</div>  
        <div class="status-item"><span class="dot"></span>17.582 Kişi Çevrimiçi</div>  
      </section>  
  
      <section class="panel" style="margin-top:18px;">  
        <h3 class="panel-title">HIZLI ERİŞİM</h3>  
        <div class="quick-item">✉ Yeni Mesajlar</div>  
        <div class="quick-item">⭐ Popüler Konular</div>  
        <div class="quick-item">🔍 Arşivde Ara</div>  
        <div class="quick-item">📻 Devrim Radyo</div>  
      </section>  
  
      <section class="panel warning" style="margin-top:18px;">  
        <h3 class="panel-title">HÜKÜMET UYARISI</h3>  
        <p class="quote">  
          Bu platform Dünya Hükümeti tarafından yasaklanmıştır.  
          <br><br>  
          <strong>Yetkisiz erişim ölümle sonuçlanır.</strong>  
        </p>  
      </section>  
  
      <section class="panel" style="margin-top:18px;">  
        <h3 class="panel-title">RÜTBE SİSTEMİ</h3>  
        <div class="rank-item">⚪ Sivil</div>  
        <div class="rank-item">📜 Bilgi Taşıyıcısı</div>  
        <div class="rank-item">🕵 Arşiv Gözcüsü</div>  
        <div class="rank-item">⚔ Devrimci Ajan</div>  
        <div class="rank-item">🌪 Fırtına Elçisi</div>  
        <div class="rank-item">👑 Dünyanın En Tehlikeli Suçlusu</div>  
      </section>  
    </aside>  
  
    <!-- ORTA -->  
    <section>  
  
      <section class="hero">  
        <div class="hero-text">  
          <small>HEDEFİMİZ NET</small>  
          <h2>ÖZGÜRLÜK.</h2>  
          <p>DÜNYA HÜKÜMETİ'Nİ YIKACAĞIZ.</p>  
        </div>  
  
        <div class="hero-alert">  
          <h3>WORLD GOVERNMENT</h3>  
          <strong>BLOCKED ACCESS</strong>  
          <p style="margin-top:10px;">Seviye: Tanrı Tehdidi</p>  
          <p>Hedef: Monkey D. Dragon</p>  
        </div>  
      </section>  
  
      <div class="news-bar">  
        Son İstihbarat: Kamabakka Krallığı'nda hareketlilik artıyor • Yeni Dünya'da Devrim Ordusu faaliyetleri artmakta.  
      </div>  
  
      <section class="panel category-list">  
        <h3 class="panel-title">ARŞİV KATEGORİLERİ</h3>  
  
        <div class="category">  
          <div class="cat-icon">📁</div>  
          <div>  
            <h3>Kutsal Arşivler</h3>  
            <p>Dünya tarihinin gizli gerçekleri, Kayıp Yüzyıl ve yasak belgeler.</p>  
          </div>  
          <div class="stats">128 Konu<br>3.452 Mesaj</div>  
          <div class="last-topic"><strong>İmu'nun Gerçek Kimliği</strong><br><span class="tag forbidden">Yasaklı Dosya</span></div>  
        </div>  
  
        <div class="category">  
          <div class="cat-icon">🌪</div>  
          <div>  
            <h3>Fırtına Merkezi</h3>  
            <p>Dragon güç analizleri, teori savaşları ve final savaş senaryoları.</p>  
          </div>  
          <div class="stats">96 Konu<br>2.718 Mesaj</div>  
          <div class="last-topic"><strong>Dragon vs Akainu</strong><br><span class="tag censored">Hükümet Sansürlü</span></div>  
        </div>  
  
        <div class="category">  
          <div class="cat-icon">🕵</div>  
          <div>  
            <h3>İstihbarat Ağı</h3>  
            <p>Spoilerlar, sızıntılar, bölüm analizleri ve Oda tahminleri.</p>  
          </div>  
          <div class="stats">203 Konu<br>6.991 Mesaj</div>  
          <div class="last-topic"><strong>1114. Bölüm Spoilerları</strong><br><span class="tag secret">Gizli Bilgi</span></div>  
        </div>  
  
        <div class="category">  
          <div class="cat-icon">⚔</div>  
          <div>  
            <h3>Devrim Karargâhı</h3>  
            <p>Fanart, RP senaryoları, What If konuları ve topluluk alanı.</p>  
          </div>  
          <div class="stats">87 Konu<br>1.845 Mesaj</div>  
          <div class="last-topic"><strong>Kutsal Toprak Baskını RP</strong><br><span class="tag low">Düşük Risk</span></div>  
        </div>  
  
        <div class="category">  
          <div class="cat-icon">☠</div>  
          <div>  
            <h3>Hükümet Raporları</h3>  
            <p>Amiral lobisi, Yonko tartışmaları, propaganda ve troll savaş alanı.</p>  
          </div>  
          <div class="stats">156 Konu<br>4.201 Mesaj</div>  
          <div class="last-topic"><strong>Dragon Fraud mu?</strong><br><span class="tag forbidden">Yasaklı Dosya</span></div>  
        </div>  
      </section>  
  
      <div class="bottom-grid">  
        <section class="panel">  
          <h3 class="panel-title">SEÇİLMİŞ ROZETLER</h3>  
          <div class="badges">  
            <div class="badge"><span>🌪</span><p>Fırtına Taşıyıcısı</p></div>  
            <div class="badge"><span>📜</span><p>Yasak Bilgi Uzmanı</p></div>  
            <div class="badge"><span>☠</span><p>Hükümet Düşmanı</p></div>  
            <div class="badge"><span>🐉</span><p>Dragon Lobisi</p></div>  
          </div>  
        </section>  
  
        <section class="panel">  
          <h3 class="panel-title">SON AKTİF KONULAR</h3>  
          <div class="topic"><div>Dragon'un Meyvesi Uranus mu?<br><small>Arşiv Gözcüsü</small></div><span class="tag god">Tanrı Seviyesi</span></div>  
          <div class="topic"><div>Devrim Ordusu'nun Gerçek Gücü<br><small>Fırtına Elçisi</small></div><span class="tag censored">Sansürlü</span></div>  
          <div class="topic"><div>Loguetown Olayı ve Dragon<br><small>Bilgi Taşıyıcısı</small></div><span class="tag secret">Gizli Bilgi</span></div>  
        </section>  
      </div>  
  
    </section>  
  
    <!-- SAĞ -->  
    <aside>  
      <section class="panel">  
        <h3 class="panel-title">TEHDİT SEVİYESİ SİSTEMİ</h3>  
        <ul class="threat">  
          <li>🟢 Düşük Risk</li>  
          <li>🟡 Gizli Bilgi</li>  
          <li>🟠 Yasaklı Dosya</li>  
          <li>🔴 Hükümet Sansürlü</li>  
          <li>🟣 Tanrı Seviyesi</li>  
        </ul>  
      </section>  
  
      <section class="panel" style="margin-top:18px;">  
        <h3 class="panel-title">GÜNÜN DOSYASI</h3>  
        <div class="file-card">  
          <div class="file-image"></div>  
          <h3>DOSYA #0001</h3>  
          <p>Kod Adı: DRAGON</p>  
          <p style="margin:10px 0;">Tehdit Seviyesi: 🟣🟣🟣🟣🟣</p>  
          <button class="btn fill" onclick="alert('Dosya açılıyor: Monkey D. Dragon')">Dosyayı İncele</button>  
        </div>  
      </section>  
  
      <section class="panel" style="margin-top:18px;">  
        <h3 class="panel-title">DEVRİM RADYO</h3>  
        <div class="audio">▂▃▅▇▆▅▃▂</div>  
        <p style="color:var(--muted);font-size:13px;">Wind of Freedom - Live</p>  
      </section>  
  
      <section class="panel" style="margin-top:18px;">  
        <h3 class="panel-title">EN ÇOK MESAJ YAZANLAR</h3>  
        <div class="leader"><span><b>Fırtına Elçisi</b><b>4.221</b></span><div class="bar"><div style="width:95%"></div></div></div>  
        <div class="leader"><span><b>Arşiv Gözcüsü</b><b>3.712</b></span><div class="bar"><div style="width:82%"></div></div></div>  
        <div class="leader"><span><b>Devrimci Ajan</b><b>2.981</b></span><div class="bar"><div style="width:70%"></div></div></div>  
      </section>  
    </aside>  
  
  </main>  
  
  <footer class="footer">  
    “Gerçek tarih susturulamaz.” — Monkey D. Dragon    
    <br><br>  
    THE REVOLUTION ARCHIVE © Devrim Ağı  
  </footer>  
  
</div>  
  
<!-- MODAL -->  
<div class="modal" id="modal">  
  <div class="modal-box">  
    <h2 id="modalTitle">Giriş Yap</h2>  
    <input type="text" placeholder="Kullanıcı adı">  
    <input type="password" placeholder="Şifre">  
    <button class="btn fill" style="width:100%;margin-top:10px;">Devam Et</button>  
    <button class="btn close" onclick="closeModal()">Kapat</button>  
  </div>  
</div>  
  
<script>  
function openModal(type){  
  const modal = document.getElementById("modal");  
  const title = document.getElementById("modalTitle");  
  
  if(type === "register"){  
    title.innerText = "Devrim Ağına Katıl";  
  }else{  
    title.innerText = "Giriş Yap";  
  }  
  
  modal.classList.add("active");  
}  
  
function closeModal(){  
  document.getElementById("modal").classList.remove("active");  
}  
  
document.addEventListener("keydown", function(e){  
  if(e.key === "Escape"){  
    closeModal();  
  }  
});  
</script>  
  
</body>  
</html>  
