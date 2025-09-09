# WebProfileDavid
Web
[tugaswebprofil_david.html](https://github.com/user-attachments/files/22235098/tugaswebprofil_david.html)
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Profil — David Karno Wijaya</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg1: #0f172a;
      --card: rgba(255,255,255,0.06);
      --accent: #7c3aed;
      --glass: rgba(255,255,255,0.06);
      --glass-2: rgba(255,255,255,0.03);
      --text: #e6eef8;
      --muted: #b8c6d8;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:'Poppins',system-ui,Segoe UI,Roboto,Helvetica,Arial,sans-serif;background:radial-gradient( circle at 10% 10%, rgba(124,58,237,0.12), transparent 8% ), linear-gradient(120deg,#071024 0%, #071a2a 50%, #02111a 100%);color:var(--text)}

    /* floating shapes background */
    .bg-shapes{position:fixed;inset:0;overflow:hidden;pointer-events:none}
    .shape{
      position:absolute;border-radius:50%;opacity:0.14;filter:blur(30px);transform:translate3d(0,0,0);
      animation: float 10s ease-in-out infinite;
    }
    .shape.s1{width:420px;height:420px;background:linear-gradient(90deg,#7c3aed,#06b6d4);left:-10%;top:5%;}
    .shape.s2{width:300px;height:300px;background:linear-gradient(90deg,#ef4444,#f97316);right:-5%;bottom:10%;animation-duration:14s}
    .shape.s3{width:220px;height:220px;background:linear-gradient(90deg,#34d399,#60a5fa);left:60%;top:55%;animation-duration:12s}
    @keyframes float{0%{transform:translateY(0) rotate(0deg)}50%{transform:translateY(-30px) rotate(25deg)}100%{transform:translateY(0) rotate(0deg)}}

    /* layout */
    .container{max-width:1000px;margin:6vh auto;padding:28px;display:grid;grid-template-columns:320px 1fr;gap:28px;align-items:start}
    @media (max-width:800px){.container{grid-template-columns:1fr;padding:18px;}}

    /* profile card */
    .card{background:linear-gradient(180deg,var(--glass),var(--glass-2));backdrop-filter:blur(8px);border-radius:16px;padding:22px;box-shadow:0 8px 30px rgba(2,6,23,0.6);border:1px solid rgba(255,255,255,0.03)}

    .avatar{width:100%;height:220px;border-radius:12px;background:linear-gradient(135deg,#111827,#0b1220);display:flex;align-items:center;justify-content:center;color:var(--muted);font-weight:600;font-size:18px}

    h1{margin:8px 0 4px;font-size:22px}
    .meta{color:var(--muted);font-size:14px;margin-bottom:12px}
    .info{display:flex;flex-direction:column;gap:10px}
    .info .row{display:flex;justify-content:space-between;align-items:center;padding:10px;border-radius:10px;background:rgba(255,255,255,0.02);font-size:14px}

    /* right column */
    .about h2{margin-top:0}
    .about p{color:var(--muted);line-height:1.5}
    .skills{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
    .chip{padding:8px 12px;border-radius:999px;background:rgba(255,255,255,0.03);font-size:13px}

    .contacts{display:flex;flex-wrap:wrap;gap:12px;margin-top:16px}
    .contact-btn{display:inline-flex;align-items:center;gap:10px;padding:10px 12px;border-radius:10px;background:linear-gradient(90deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border:1px solid rgba(255,255,255,0.03);text-decoration:none;color:var(--text);font-weight:600}

    footer{margin-top:22px;color:var(--muted);font-size:13px}

    /* entrance animations */
    .fade-in{opacity:0;transform:translateY(18px);animation:enter 700ms forwards cubic-bezier(.2,.9,.2,1)}
    .stagger-1{animation-delay:120ms}
    .stagger-2{animation-delay:240ms}
    .stagger-3{animation-delay:360ms}
    .stagger-4{animation-delay:480ms}
    .stagger-5{animation-delay:600ms}

    @keyframes enter{to{opacity:1;transform:none}}

    /* subtle hover */
    .card:hover{transform:translateY(-4px);transition:transform 240ms}

    /* small screen tweaks */
    @media (max-width:420px){.avatar{height:160px}.container{margin-top:4vh}}
  </style>
</head>
<body>
  <div class="bg-shapes" aria-hidden="true">
    <div class="shape s1"></div>
    <div class="shape s2"></div>
    <div class="shape s3"></div>
  </div>

  <main class="container" role="main">
    <section class="card fade-in stagger-1" aria-label="Kartu profil ringkas">
      <div class="avatar">David Karno Wijaya</div>
      <h1 class="fade-in stagger-2">David Karno Wijaya</h1>
      <div class="meta fade-in stagger-3">Smkn 7 Batam • Perumahan Bida Kharisma</div>

      <div class="info">
        <div class="row fade-in stagger-4"><strong>Tempat, Tanggal Lahir</strong><span>Batam, 09 Juni 2010</span></div>
        <div class="row fade-in stagger-5"><strong>Alamat</strong><span>Perumahan Bida Kharisma Blok A-12</span></div>
        <div class="row fade-in stagger-1"><strong>Sekolah</strong><span>SMKN 7 Batam</span></div>
      </div>

      <div style="margin-top:12px" class="fade-in stagger-2">
        <h3 style="margin:0 0 8px 0">Hobi</h3>
        <div class="skills">
          <div class="chip">Main motor</div>
          <div class="chip">Bermain piano</div>
        </div>
      </div>

      <div style="margin-top:14px" class="fade-in stagger-3">
        <h3 style="margin:0 0 8px 0">Kontak</h3>
        <div class="contacts">
          <a class="contact-btn" href="mailto:davidaja478@gmail.com">✉️ Email</a>
          <a class="contact-btn" href="tel:081267469998">📞 WhatsApp</a>
          <a class="contact-btn" href="https://instagram.com/davidwijayaa._" target="_blank" rel="noopener">📸 Instagram</a>
          <a class="contact-btn" href="https://www.tiktok.com/@davidwijayaa._" target="_blank" rel="noopener">🎵 TikTok</a>
        </div>
      </div>

    </section>

    <aside class="card about fade-in stagger-4" aria-label="Detail profil">
      <h2>Halo — saya David 👋</h2>
      <p>Perkenalkan nama saya <strong>David Karno Wijaya</strong>. Saya lahir di Batam pada <strong>09 Juni 2010</strong> dan saat ini belajar di <strong>SMKN 7 Batam</strong>. Saya tinggal di Perumahan Bida Kharisma Blok A-12.</p>

      <p>Saya memiliki ketertarikan pada otomotif (suka main motor) dan musik (bermain piano). Di masa depan saya ingin terus mengasah keterampilan praktis saya dan mengeksplor kreativitas melalui musik serta petualangan berkendara yang aman.</p>

      <div style="margin-top:10px">
        <h3>Media Sosial</h3>
        <div class="contacts">
          <a class="contact-btn" href="https://instagram.com/davidwijayaa._" target="_blank" rel="noopener">@davidwijayaa._</a>
          <a class="contact-btn" href="https://www.tiktok.com/@davidwijayaa._" target="_blank" rel="noopener">@davidwijayaa._</a>
        </div>
      </div>

      <footer>
        <div>Email: <a href="mailto:davidaja478@gmail.com" style="color:inherit;text-decoration:underline">davidaja478@gmail.com</a></div>
        <div>WA: <a href="tel:081267469998" style="color:inherit;text-decoration:underline">081267469998</a></div>
      </footer>
    </aside>
  </main>

  <script>
    // small helper: when page loads, add a tiny class to reflow animations nicely (optional)
    window.addEventListener('load', function(){
      document.documentElement.classList.add('loaded');
    });

    // optional: open WhatsApp chat (desktop/mobile) when clicking WA button
    document.querySelectorAll('a[href^="tel:"]').forEach(a=>{
      a.addEventListener('click', function(e){
        // allow default behavior; this snippet kept for future customization
      });
    });
  </script>
</body>
</html>
