<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Template Web Sederhana</title>
  <meta name="description" content="Template web responsif sederhana — header, fitur, about, kontak" />
  <style>
    /* ===== Reset & dasar ===== */
    :root{
      --bg: #f7fafc;
      --card: #ffffff;
      --accent: #2563eb;
      --muted: #6b7280;
      --radius: 12px;
      --glass: rgba(255,255,255,0.6);
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;background:var(--bg);color:#0f172a}
    a{color:var(--accent);text-decoration:none}
    img{max-width:100%;display:block}

    /* ===== Layout ===== */
    .container{max-width:1100px;margin:0 auto;padding:28px}
    header{display:flex;align-items:center;justify-content:space-between;padding:12px 0}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#7c3aed);display:flex;align-items:center;justify-content:center;color:white;font-weight:700}
    nav ul{display:flex;gap:18px;list-style:none;padding:0;margin:0}
    .btn{background:var(--accent);color:white;padding:10px 14px;border-radius:10px;border:0;cursor:pointer}

    /* ===== Hero ===== */
    .hero{display:grid;grid-template-columns:1fr 420px;gap:28px;align-items:center;margin-top:24px}
    .hero h1{font-size:2.1rem;margin:0 0 12px}
    .lead{color:var(--muted);line-height:1.6}
    .card{background:var(--card);border-radius:var(--radius);padding:18px;box-shadow:0 6px 18px rgba(15,23,42,0.06)}

    /* ===== Grid fitur ===== */
    .features{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px;margin-top:20px}
    .feature{padding:16px;border-radius:12px;background:linear-gradient(180deg,rgba(37,99,235,0.06),transparent)}
    .feature h3{margin:0 0 8px}

    /* ===== About & contact ===== */
    .two-col{display:grid;grid-template-columns:1fr 360px;gap:18px;margin-top:22px}
    form label{display:block;font-size:0.9rem;color:var(--muted);margin-bottom:6px}
    input,textarea,select{width:100%;padding:10px;border-radius:8px;border:1px solid #e6edf3;background:#fbfdff}
    textarea{min-height:120px}

    footer{margin-top:30px;padding:18px 0;text-align:center;color:var(--muted);font-size:0.9rem}

    /* ===== Responsif ===== */
    @media (max-width:900px){
      .hero{grid-template-columns:1fr}
      .two-col{grid-template-columns:1fr}
      nav ul{display:none}
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">WT</div>
        <div>
          <div style="font-weight:700">WebTemplate</div>
          <div style="font-size:0.85rem;color:var(--muted)">Sebuah starting point untuk website sederhana</div>
        </div>
      </div>

      <nav>
        <ul>
          <li><a href="#features">Fitur</a></li>
          <li><a href="#about">Tentang</a></li>
          <li><a href="#contact">Kontak</a></li>
        </ul>
      </nav>

      <div>
        <button class="btn" id="cta">Hubungi</button>
      </div>
    </header>

    <main>
      <section class="hero">
        <div>
          <h1>Buat Website Sederhana — Cepat dan Responsif</h1>
          <p class="lead">Template ini menyediakan struktur dasar: header, bagian fitur, tentang, form kontak, beserta gaya minimal agar mudah dikustomisasi untuk tugas, portofolio, atau landing page sederhana.</p>

          <div class="card" style="margin-top:16px">
            <strong>Kenapa pakai template ini?</strong>
            <ul style="margin:10px 0 0;padding-left:18px;color:var(--muted)">
              <li>File tunggal HTML — mudah dibuka di browser</li>
              <li>Responsif — bekerja pada ponsel & desktop</li>
              <li>Struktur jelas — gampang dikembangkan</li>
            </ul>
          </div>

          <div class="features" id="features" style="margin-top:16px">
            <div class="feature card">
              <h3>Desain responsif</h3>
              <p class="lead">Grid otomatis mengikuti lebar layar.</p>
            </div>
            <div class="feature card">
              <h3>Form Kontak</h3>
              <p class="lead">Form sederhana dengan validasi klien (JS).</p>
            </div>
            <div class="feature card">
              <h3>Mudah dikustom</h3>
              <p class="lead">Ganti teks, warna, atau tambahkan komponen baru.</p>
            </div>
          </div>
        </div>

        <aside>
          <div class="card">
            <h2 style="margin-top:0">Mulai Sekarang</h2>
            <p class="lead">Unduh atau salin file ini ke index.html lalu buka di browser untuk melihat hasilnya.</p>
            <ul style="padding-left:18px;color:var(--muted)">
              <li>Edit judul & konten</li>
              <li>Tambahkan gambar pada <code>&lt;img&gt;</code></li>
              <li>Hubungkan ke server atau hosting statis</li>
            </ul>
            <div style="margin-top:12px;text-align:right">
              <button class="btn" id="downloadBtn">Salin/Unduh</button>
            </div>
          </div>
        </aside>
      </section>

      <section class="two-col" id="about" style="margin-top:28px">
        <div class="card">
          <h2>Tentang Template</h2>
          <p class="lead">Template ini dibuat untuk pembelajaran dan prototyping cepat. Cocok untuk tugas kuliah, portofolio sederhana, atau sebagai landing awal sebelum menambahkan framework CSS.</p>

          <h4 style="margin-top:12px">Langkah berikutnya</h4>
          <ol style="color:var(--muted)">
            <li>Hubungkan Google Fonts atau variable fonts jika perlu.</li>
            <li>Tambahkan icon library (mis. FontAwesome) bila ingin ikon.</li>
            <li>Jika perlu performa, pisahkan CSS ke file terpisah dan minify.</li>
          </ol>
        </div>

        <div class="card" id="contact">
          <h3>Kontak</h3>
          <form id="contactForm">
            <div style="margin-bottom:10px">
              <label for="name">Nama</label>
              <input type="text" id="name" name="name" placeholder="Nama lengkap" required />
            </div>
            <div style="margin-bottom:10px">
              <label for="email">Email</label>
              <input type="email" id="email" name="email" placeholder="email@anda.com" required />
            </div>
            <div style="margin-bottom:10px">
              <label for="message">Pesan</label>
              <textarea id="message" name="message" placeholder="Tulis pesan..." required></textarea>
            </div>
            <div style="text-align:right">
              <button type="submit" class="btn">Kirim</button>
            </div>
            <p id="formMsg" style="display:none;margin-top:8px;color:green"></p>
          </form>
        </div>
      </section>

    </main>

    <footer>
      &copy; <span id="year"></span> WebTemplate • Dibuat untuk belajar
    </footer>
  </div>

  <script>
    // update tahun pada footer
    document.getElementById('year').textContent = new Date().getFullYear();

    // CTA scroll ke kontak
    document.getElementById('cta').addEventListener('click', function(){
      document.getElementById('contact').scrollIntoView({behavior:'smooth'});
    });

    // Form: validasi sederhana dan simulasi kirim
    document.getElementById('contactForm').addEventListener('submit', function(e){
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const message = document.getElementById('message').value.trim();
      const msgEl = document.getElementById('formMsg');

      if(!name || !email || !message){
        msgEl.style.display='block';
        msgEl.style.color='red';
        msgEl.textContent = 'Semua kolom wajib diisi.';
        return;
      }

      // Simulasi kirim — di dunia nyata, gunakan fetch() ke endpoint server
      msgEl.style.display='block';
      msgEl.style.color='green';
      msgEl.textContent = 'Terima kasih! Pesan Anda telah disimpan (simulasi).';
      this.reset();
    });

    // Tombol salin: salin isi file HTML ke clipboard
    document.getElementById('downloadBtn').addEventListener('click', async function(){
      try{
        const html = new XMLSerializer().serializeToString(document.doctype) + '\n' + document.documentElement.outerHTML;
        await navigator.clipboard.writeText(html);
        alert('HTML halaman ini disalin ke clipboard. Anda bisa menempelkannya ke file index.html.');
      }catch(err){
        alert('Gagal menyalin otomatis. Silakan gunakan save as pada browser.');
      }
    });
  </script>
</body>
</html>
