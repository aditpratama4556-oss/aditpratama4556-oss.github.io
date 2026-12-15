<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Januar Aditya Pratama | Profil & Portofolio MPLB</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-page: #f4f7fb;
      --bg-card: #ffffff;
      --text-main: #0f172a;
      --text-muted: #475569;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --primary-soft: #eff6ff;
      --accent: #0d9488;
      --border: #e2e8f0;
      --shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.06), 0 4px 10px -6px rgba(15, 23, 42, 0.04);
      --radius: 16px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.65;
      -webkit-font-smoothing: antialiased;
    }

    /* Navigasi */
    nav {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(255, 255, 255, 0.9);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .nav-container {
      max-width: 920px;
      margin: 0 auto;
      padding: 0.9rem 1.25rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .brand {
      font-weight: 800;
      font-size: 1.05rem;
      color: var(--primary);
      text-decoration: none;
      letter-spacing: -0.02em;
    }

    .nav-links {
      display: flex;
      gap: 1.25rem;
      list-style: none;
    }

    .nav-links a {
      text-decoration: none;
      color: var(--text-muted);
      font-size: 0.9rem;
      font-weight: 600;
      transition: color 0.2s;
    }

    .nav-links a:hover {
      color: var(--primary);
    }

    /* Container Utama */
    .container {
      max-width: 920px;
      margin: 0 auto;
      padding: 2rem 1.25rem 4rem;
    }

    /* Hero / Perkenalan */
    .hero {
      background: linear-gradient(135deg, #ffffff 0%, #eff6ff 100%);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 2.5rem 2rem;
      box-shadow: var(--shadow);
      margin-bottom: 2.25rem;
    }

    .badge {
      display: inline-block;
      background: var(--primary-soft);
      color: var(--primary);
      font-size: 0.8rem;
      font-weight: 700;
      padding: 0.35rem 0.85rem;
      border-radius: 999px;
      border: 1px solid #bfdbfe;
      margin-bottom: 1rem;
    }

    .hero h1 {
      font-size: clamp(1.85rem, 4vw, 2.5rem);
      font-weight: 800;
      letter-spacing: -0.03em;
      color: var(--text-main);
      margin-bottom: 0.75rem;
      line-height: 1.2;
    }

    .hero p.intro {
      color: var(--text-muted);
      font-size: 1.02rem;
      max-width: 680px;
      margin-bottom: 1.5rem;
    }

    /* Kutipan */
    .quote-box {
      background: #ffffff;
      border-left: 4px solid var(--primary);
      padding: 1rem 1.25rem;
      border-radius: 0 12px 12px 0;
      margin-bottom: 1.75rem;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.04);
    }

    .quote-box p {
      font-style: italic;
      font-weight: 600;
      color: var(--text-main);
      font-size: 0.96rem;
    }

    /* Tombol Aksi */
    .cta-group {
      display: flex;
      flex-wrap: wrap;
      gap: 0.85rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.75rem 1.3rem;
      border-radius: 12px;
      font-weight: 600;
      font-size: 0.92rem;
      text-decoration: none;
      transition: transform 0.15s, background-color 0.2s, box-shadow 0.2s;
      cursor: pointer;
      border: none;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .btn-wa {
      background-color: #16a34a;
      color: #ffffff;
      box-shadow: 0 6px 15px -3px rgba(22, 163, 74, 0.35);
    }

    .btn-wa:hover {
      background-color: #15803d;
    }

    .btn-ig {
      background: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
      color: #ffffff;
      box-shadow: 0 6px 15px -3px rgba(220, 39, 67, 0.3);
    }

    .btn-ig:hover {
      opacity: 0.94;
    }

    /* Section Header */
    section {
      margin-bottom: 2.5rem;
    }

    .section-title {
      font-size: 1.35rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 1.1rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .section-title::before {
      content: "";
      display: inline-block;
      width: 6px;
      height: 22px;
      background: var(--primary);
      border-radius: 4px;
    }

    /* Grid Keahlian */
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1rem;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.35rem;
      box-shadow: var(--shadow);
      transition: transform 0.2s, border-color 0.2s;
    }

    .card:hover {
      transform: translateY(-3px);
      border-color: #93c5fd;
    }

    .card h3 {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--primary);
      margin-bottom: 0.45rem;
    }

    .card p {
      font-size: 0.92rem;
      color: var(--text-muted);
    }

    /* Organisasi */
    .org-list {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    .org-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.5rem;
      box-shadow: var(--shadow);
    }

    .org-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 0.5rem;
      margin-bottom: 0.6rem;
    }

    .org-name {
      font-size: 1.12rem;
      font-weight: 800;
      color: var(--text-main);
    }

    .org-period {
      font-size: 0.82rem;
      font-weight: 700;
      background: var(--primary-soft);
      color: var(--primary);
      padding: 0.25rem 0.75rem;
      border-radius: 999px;
    }

    .org-role {
      font-weight: 700;
      color: var(--accent);
      font-size: 0.94rem;
      margin-bottom: 0.6rem;
    }

    .org-desc-note {
      background: #f8fafc;
      border: 1px dashed #cbd5e1;
      border-radius: 10px;
      padding: 0.65rem 0.9rem;
      font-size: 0.88rem;
      color: #334155;
      margin-bottom: 0.65rem;
      font-style: italic;
    }

    .org-task {
      font-size: 0.93rem;
      color: var(--text-muted);
    }

    /* Kontak */
    .contact-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1rem;
    }

    .contact-item {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.25rem;
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
      box-shadow: var(--shadow);
    }

    .contact-label {
      font-size: 0.8rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
    }

    .contact-value {
      font-size: 1.02rem;
      font-weight: 700;
      color: var(--text-main);
      text-decoration: none;
    }

    .contact-value:hover {
      color: var(--primary);
    }

    .copy-btn {
      margin-top: 0.4rem;
      align-self: flex-start;
      background: var(--primary-soft);
      color: var(--primary);
      border: 1px solid #bfdbfe;
      padding: 0.35rem 0.75rem;
      border-radius: 8px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
    }

    .copy-btn:hover {
      background: #dbeafe;
    }

    footer {
      text-align: center;
      color: var(--text-muted);
      font-size: 0.85rem;
      padding-top: 1.5rem;
      border-top: 1px solid var(--border);
    }

    @media (max-width: 600px) {
      .hero {
        padding: 1.75rem 1.25rem;
      }
      .nav-links {
        gap: 0.85rem;
      }
    }
  </style>
</head>
<body>

  <!-- Navigasi Atas -->
  <nav>
    <div class="nav-container">
      <a href="#" class="brand">Januar.</a>
      <ul class="nav-links">
        <li><a href="#keahlian">Keahlian</a></li>
        <li><a href="#organisasi">Organisasi</a></li>
        <li><a href="#kontak">Kontak</a></li>
      </ul>
    </div>
  </nav>

  <main class="container">
    <!-- Bagian Perkenalan -->
    <header class="hero">
      <span class="badge">Manajemen Perkantoran dan Layanan Bisnis (MPLB)</span>
      <h1>Januar Aditya Pratama</h1>
      <p class="intro">
        Halo! Saya Januar, memiliki minat dan keahlian di bidang administrasi perkantoran, pelayanan tamu, korespondensi, serta administrasi keuangan. Senang membangun komunikasi yang ramah, rapi, dan profesional.
      </p>

      <div class="quote-box">
        <p>“Belajar, berproses, dan memberi manfaat di setiap ruang yang dipercayakan.”</p>
      </div>

      <div class="cta-group">
        <a href="https://wa.me/6285228504546" target="_blank" rel="noopener noreferrer" class="btn btn-wa">
          Hubungi via WhatsApp
        </a>
        <a href="https://instagram.com/januaradityapratamaaa" target="_blank" rel="noopener noreferrer" class="btn btn-ig">
          Instagram @januaradityapratamaaa
        </a>
      </div>
    </header>

    <!-- Bagian Keahlian -->
    <section id="keahlian">
      <h2 class="section-title">Keahlian Saya</h2>
      <div class="skills-grid">
        <article class="card">
          <h3>Front Office</h3>
          <p>Menyambut dan melayani tamu dengan ramah, sopan, serta komunikatif untuk memberikan kesan pertama yang baik.</p>
        </article>

        <article class="card">
          <h3>Korespondensi & Surat Menyurat</h3>
          <p>Menyusun surat resmi, surat bisnis, maupun pesan formal dengan struktur bahasa yang baik, rapi, dan sesuai standar perkantoran.</p>
        </article>

        <article class="card">
          <h3>Kearsipan & Administrasi Dokumen</h3>
          <p>Mengelola, mengelompokkan, dan menyimpan dokumen fisik maupun digital agar tertata rapi dan mudah ditemukan kembali.</p>
        </article>

        <article class="card">
          <h3>Administrasi Keuangan & Laporan</h3>
          <p>Membuat rekap pemasukan dan pengeluaran, memeriksa bukti transaksi, serta menyiapkan laporan keuangan sederhana secara teliti menggunakan aplikasi pengolah angka.</p>
        </article>

        <article class="card">
          <h3>Pengoperasian Aplikasi Perkantoran</h3>
          <p>Terampil menggunakan Microsoft Word, Excel, dan PowerPoint untuk mengetik naskah, mengolah data administrasi dan keuangan, serta menyiapkan materi presentasi.</p>
        </article>
      </div>
    </section>

    <!-- Bagian Organisasi -->
    <section id="organisasi">
      <h2 class="section-title">Organisasi</h2>
      <div class="org-list">
        <article class="org-card">
          <div class="org-header">
            <h3 class="org-name">OSIS</h3>
            <span class="org-period">Periode 2025 – 2026</span>
          </div>
          <p class="org-role">Sekretaris (Stand OSKASTA & Acara Wisuda)</p>
          <p class="org-task">
            Menangani administrasi kesekretariatan, penyusunan surat dan pendataan kebutuhan kegiatan, serta membantu koordinasi dokumen untuk stand OSKASTA dan acara wisuda.
          </p>
        </article>

        <article class="org-card">
          <div class="org-header">
            <h3 class="org-name">PIK-R ARUNIKA SKASTA</h3>
            <span class="org-period">Periode 2026 – 2027</span>
          </div>
          <p class="org-role">Bendahara</p>
          <p class="org-desc-note">
            PIK-R (Pusat Informasi dan Konseling Remaja) adalah wadah kegiatan remaja yang berfokus pada edukasi, informasi positif, serta pendampingan sebaya.
          </p>
          <p class="org-task">
            Mengelola pencatatan pemasukan dan pengeluaran organisasi, mengatur anggaran kegiatan, serta menyusun laporan keuangan secara tertib dan transparan.
          </p>
        </article>
      </div>
    </section>

    <!-- Bagian Kontak -->
    <section id="kontak">
      <h2 class="section-title">Kontak & Media Sosial</h2>
      <div class="contact-grid">
        <div class="contact-item">
          <span class="contact-label">Instagram</span>
          <a href="https://instagram.com/januaradityapratamaaa" target="_blank" rel="noopener noreferrer" class="contact-value">
            @januaradityapratamaaa
          </a>
        </div>

        <div class="contact-item">
          <span class="contact-label">Telepon / WhatsApp</span>
          <a href="https://wa.me/6285228504546" target="_blank" rel="noopener noreferrer" class="contact-value">
            085228504546
          </a>
          <button type="button" class="copy-btn" onclick="salinNomor(this)">Salin Nomor</button>
        </div>
      </div>
    </section>

    <footer>
      <p>&copy; 2026 Januar Aditya Pratama. Manajemen Perkantoran dan Layanan Bisnis.</p>
    </footer>
  </main>

  <script>
    function salinNomor(tombol) {
      navigator.clipboard.writeText('085228504546').then(function() {
        const teksAsli = tombol.textContent;
        tombol.textContent = 'Nomor Tersalin!';
        setTimeout(function() {
          tombol.textContent = teksAsli;
        }, 2000);
      });
    }
  </script>

</body>
</html>
